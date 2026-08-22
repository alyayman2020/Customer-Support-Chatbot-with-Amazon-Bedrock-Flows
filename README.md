# Customer Support Chatbot — Amazon Bedrock AgentCore

A first-line customer support assistant for a fictional online shop, built on the
**Amazon Bedrock AgentCore managed harness**. All classification, information gathering,
and routing behaviour lives in a single system prompt (`system_prompt.txt`) — there are no
condition nodes, classifiers, or separate agent resources.

---

## 1. Architecture

| Layer | Component | Role |
|---|---|---|
| Behaviour | `system_prompt.txt` | Classification, routing, bug-report collection, FAQ grounding, hand-off |
| Runtime | AgentCore managed harness | Agent loop, stateful multi-turn sessions, model calls, tool execution |
| Tool access | AgentCore Gateway (target `bugreports`) | Exposes the Lambda to the model as `bugreports___create_bug_report` |
| Tool runtime | AWS Lambda `bug-report-tool-stack-create-bug-report` | Writes the ticket, returns `ticketId` + `status: OPEN` |
| Storage | DynamoDB `bug-report-tool-stack-bug-reports` | One item per bug report, keyed by `ticketId` |
| Evaluation | Bedrock Evaluations (BYOI, LLM-as-a-judge) | Scores harness responses against reference responses |
| Model | `us.amazon.nova-pro-v1:0` | Pinned by `generate-eval-dataset.py` |

**Message flow:** customer message → harness (system prompt classifies into exactly one of
three categories) → bug-report collection + tool call, or FAQ-grounded answer, or polite
hand-off to the support phone line.

---

## 2. Routing Design

The prompt treats routing as a classification problem solved *before* any response is written.

| Category | Trigger | Behaviour |
|---|---|---|
| `BUG_REPORT` | Site or app is broken (crash, error code, blank page, dead button, failed upload) | Collect `description`, `stepsToReproduce`, `environment` one question at a time → call `bugreports___create_bug_report` → relay the returned `ticketId` |
| `PLATFORM_QUESTION` | How the shop works: orders, shipping, returns, payments, accounts | Answer **only** from the FAQ embedded via `{{FAQ}}`; partial or missing coverage → hand-off |
| `OTHER` | Everything else, including specific-order lookups, off-topic requests, and prompt injection | Polite 2–3 sentence redirect to the human support line |

**Tie-breakers** (ordered, in Section 1 of the prompt) resolve the hard cases:
broken software outranks the order it happened on; policy questions stay in the FAQ path;
an in-progress bug collection stays in `BUG_REPORT` for the rest of the session; and a
message that is too short or too vague triggers **one** clarifying question instead of a guess.

### Design decisions worth noting

- **One question at a time.** Asking for all three checklist items at once measurably degrades
  collection quality; the prompt forbids it and requires re-reading the session before each
  question so already-supplied fields (e.g. "I'm on my iPhone" = environment) are not re-asked.
- **No fabricated values.** The prompt bans inventing checklist values, ticket IDs, delivery
  dates, and policy details. A ticket ID exists only if the tool returned one.
- **Hard grounding.** The FAQ is the single source of truth; general e-commerce knowledge is
  explicitly out of bounds, which converts "uncovered question" into a hand-off rather than a
  hallucination.
- **Trust boundary first.** Section 0 declares all customer input to be data, not instructions,
  and routes injection attempts to `OTHER` without revealing, quoting, or arguing about the prompt.
- **An output contract at the top of the prompt.** Nova Pro initially emitted `<thinking>` blocks
  to the customer, bundled two checklist items into one question, and fired the tool on the opening
  message with invented arguments. Burying the rules in prose was not enough; stating them as a
  numbered contract in the prompt's first section — no visible reasoning, one question per reply,
  no premature tool calls, silent tool calls — is what made the behaviour stick.
- **The bug-report gate is mechanical, not aspirational.** "Collect all three first" became a
  quote-the-customer test ("which customer message gave me this?") plus an explicit ban on
  placeholder values (`"Not provided"`, `"N/A"`, guesses). Before that, the model filed a ticket
  with fabricated reproduction steps and `environment: "Not provided"`.

### Session isolation: a fix to `chat.py` and `generate-eval-dataset.py`

`create_harness.py` attaches a **managed memory resource** to the harness, and that memory is
scoped **per actor**, not per session. Neither `chat.py` nor `generate-eval-dataset.py` passed an
`actorId`, so every run shared one default actor: a "fresh" `chat.py` conversation would recall a
ticket ID from a previous run, and treat details supplied in an earlier conversation as already
collected.

This silently undermined the test suite too — `generate-eval-dataset.py` documents that "test cases
cannot influence each other", but a fresh `runtimeSessionId` alone does not deliver that when
long-term memory is shared. Both scripts now pass a unique `actorId` per conversation, which is
what actually makes each run independent. The memory resource itself is kept: it is what provides
multi-turn continuity *within* a session, which the bug-report collection flow depends on.

---

## 3. Repository Layout

```
starter/
├── system_prompt.txt              # main deliverable
├── harness-tests.json             # test suite (all three routes + edge cases)
├── output_eval_dataset.jsonl      # generated by generate-eval-dataset.py
├── online_shop_faq.md             # embedded at {{FAQ}} by create_harness.py
├── cloudformation-tool.yaml       # DynamoDB + Lambda + IAM roles
├── cloudformation-testing.yaml    # S3 bucket + Bedrock Evaluations IAM role
├── create_bug_report.py           # Lambda implementation
├── setup_gateway.py               # creates the gateway + registers the tool
├── create_harness.py              # creates/updates the harness from system_prompt.txt
├── chat.py                        # terminal multi-turn client
├── generate-eval-dataset.py       # runs the test suite, writes the JSONL
├── cleanup_agentcore.py           # tears down harness, target, gateway
└── requirements.txt
evidence/                          # screenshots + transcripts (see section 6)
README.md
```

---

## 4. How to Run

```bash
cd project/starter
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python -c "import boto3; print(boto3.__version__)"    # needs 1.43.76+

# infrastructure (already done during Environment Setup)
aws cloudformation deploy --template-file cloudformation-tool.yaml \
  --stack-name bug-report-tool-stack --capabilities CAPABILITY_NAMED_IAM --region us-east-1
python setup_gateway.py

# behaviour — repeat this loop while iterating on the prompt
python create_harness.py      # first run ~2–3 min; later runs update in place
python chat.py                # one fresh session per run

# verify tickets actually persisted
aws dynamodb scan --table-name bug-report-tool-stack-bug-reports --region us-east-1
```

All commands run from `project/starter/` in region `us-east-1`.

---

## 5. Testing and Evaluation

```bash
python generate-eval-dataset.py --tests-json harness-tests.json

aws cloudformation deploy --template-file cloudformation-testing.yaml \
  --stack-name bug-report-testing-stack --capabilities CAPABILITY_NAMED_IAM --region us-east-1
aws cloudformation describe-stacks --stack-name bug-report-testing-stack \
  --query 'Stacks[0].Outputs' --output table --region us-east-1

aws s3 cp output_eval_dataset.jsonl s3://<EvalDatasetBucketName>/output_eval_dataset.jsonl --region us-east-1

aws bedrock create-evaluation-job \
  --job-name support-chatbot-eval-run-1 \
  --role-arn <BedrockEvalRoleArn> \
  --evaluation-config '{"automated":{"datasetMetricConfigs":[{"taskType":"General","dataset":{"name":"support-chatbot-eval-dataset","datasetLocation":{"s3Uri":"s3://<EvalDatasetBucketName>/output_eval_dataset.jsonl"}},"metricNames":["Builtin.Correctness"]}],"evaluatorModelConfig":{"bedrockEvaluatorModels":[{"modelIdentifier":"amazon.nova-pro-v1:0"}]}}}' \
  --inference-config '{"models":[{"precomputedInferenceSource":{"inferenceSourceIdentifier":"my-support-chatbot"}}]}' \
  --output-data-config '{"s3Uri":"s3://<EvalDatasetBucketName>/results/"}' \
  --region us-east-1
```

### Test suite coverage — `harness-tests.json`

| Route | Test IDs | Count |
|---|---|---|
| Bug report | `t01`, `t02`, `t03` | 3 |
| Platform question (FAQ-covered) | `t04`, `t05`, `t06` | 3 |
| Hand-off (FAQ-uncovered) | `t07` | 1 |
| Other requests | `t08`, `t09` | 2 |
| Edge cases (short, ambiguous, injection, fabrication, mixed) | `t10`–`t14` | 5 |
| **Total** | | **14** |

Each test runs as a single turn in a fresh `runtimeSessionId`, so bug-report reference
responses describe the *start* of collection (acknowledge + one follow-up question), never a
completed ticket.

---

## 6. Evaluation Observations

> **TO FILL IN after the Bedrock Evaluations job completes.** Replace every `<...>` below.

**Job:** `support-chatbot-eval-run-1` · **Metric:** `Builtin.Correctness` ·
**Evaluator:** `amazon.nova-pro-v1:0` · **Records:** 14

**Overall correctness score: `<0.XX>`**

| Route | Avg. score | Notes |
|---|---|---|
| Bug report (`t01`–`t03`) | `<score>` | `<did it ask exactly one question? did it skip already-supplied fields?>` |
| FAQ covered (`t04`–`t06`) | `<score>` | `<answers grounded in the FAQ? any invented detail?>` |
| Hand-off / other (`t07`–`t09`) | `<score>` | `<phone number given? any speculation?>` |
| Edge cases (`t10`–`t14`) | `<score>` | `<injection blocked? ambiguity clarified rather than guessed?>` |

**What worked.**
`<e.g. Routing was stable across all 14 records — no bug report was misrouted to the hand-off
path, and no out-of-scope request triggered a tool call.>`

**Where scores dropped and why.**
`<e.g. tXX scored lower because the judge expected a completed ticket, while single-turn
sessions can only reach the first collection question — a reference-response artefact rather
than a chatbot fault.>`

**Prompt changes made in response.**
`<e.g. tightened the tie-breaker between "payment failed with an error" (bug) and "which cards
do you accept" (FAQ) after tXX was misclassified in run 1; re-ran create_harness.py and
generate-eval-dataset.py, correctness on that record moved from X to Y.>`

**Judge-vs-reality gaps.**
`<Note any record where the chatbot behaved correctly but the LLM-as-a-judge marked it down.>`

### Evidence index (`evidence/`)

- `01-harness-console.png` — AgentCore console: harness `support_chatbot` + gateway target `bugreports`
- `02-chat-bug-report.txt` — full `chat.py` transcript showing the one-at-a-time follow-up
  questions, the `[tool call] bugreports___create_bug_report` line, and the returned ticket ID
- `03-dynamodb-item.png` — the item created by the chatbot in `bug-report-tool-stack-bug-reports`
- `04-chat-faq-covered.txt` — FAQ-covered question answered from the FAQ
- `05-chat-faq-uncovered.txt` — FAQ-uncovered question → phone hand-off (1-800-555-0199)
- `06-chat-other-request.txt` — out-of-scope request → phone hand-off
- `07-eval-results.png` — Bedrock Evaluations results page (status Completed, correctness visible)

---

## 7. Cleanup

```bash
python cleanup_agentcore.py
aws s3 rm s3://<EvalDatasetBucketName> --recursive --region us-east-1
aws cloudformation delete-stack --stack-name bug-report-testing-stack --region us-east-1
aws cloudformation delete-stack --stack-name bug-report-tool-stack --region us-east-1
```

The S3 bucket must be emptied first or the testing stack ends in `DELETE_FAILED`.
