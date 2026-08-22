# Submission Notes — please read before reviewing

## 1. This project uses the AgentCore managed harness, not Bedrock Flows Classic

Bedrock Agents Classic was closed to new customers on **30 July 2026**, and the course materials
for this project direct students to the **Amazon Bedrock AgentCore managed harness** instead.

The project instructions state this explicitly:

> "The centerpiece of this project is prompt engineering: all of the routing, information
> gathering, and grounding behavior lives in a single system prompt that you design. The harness
> supplies the agent loop […] **There are no condition nodes or separate classifiers.**"

Because of that, several rubric evidence items that name Flows UI elements — the flow diagram,
the Condition node expressions, the classifier node configuration, the FAQ Prompt node template
— **have no counterpart in this implementation**. Nothing has been omitted. The table below maps
each rubric item to the artifact that fulfils it here.

| Rubric evidence item (Flows vocabulary) | Equivalent artifact in this submission |
|---|---|
| Full flow diagram | `README.md` §2 — routing diagram showing all three paths and three terminal outputs |
| Classifier prompt configuration | `project/starter/system_prompt.txt` → **SECTION 1** (three category definitions) |
| Condition node expressions | `system_prompt.txt` → **SECTION 1**, tie-breakers 1–6 — these *are* the routing conditions |
| Distinct paths, each ending at a separate Output node | `system_prompt.txt` → **SECTIONS 2 / 3 / 4**: ticket ID · FAQ answer · phone hand-off (labelled OUTPUT 1/2/3 in the §2 diagram) |
| FAQ Prompt node template showing embedded FAQ | `system_prompt.txt` → **SECTION 6**, the `{{FAQ}}` placeholder that `create_harness.py` substitutes with `online_shop_faq.md` |
| Flow test responses (covered / uncovered / other) | `evidence/04-chat-faq-covered.txt`, `evidence/05-chat-faq-uncovered.txt`, `evidence/06-chat-other-request.txt` |

## 2. Addressing the previous review

The previous review passed three of four criteria and flagged one item on **Testing and
Evaluation**:

> "You have written explanations about the evaluation results with a correctness score close to
> 1, however you should also include at least one strength and one failure pattern or area for
> improvement."

**This has been addressed in `README.md` §6 (Evaluation Observations).** That section now opens
with a summary box stating the strength and the failure pattern up front, followed by:

- **"Strengths observed in the results"** — three explicitly labelled strengths (Strength 1:
  routing correctness; Strength 2: FAQ grounding with zero hallucinated policy; Strength 3: the
  evaluation loop working as a diagnostic).
- **"Failure patterns and areas for improvement"** — the dominant failure pattern (the chatbot
  re-asking for information the customer had already given, which cost 4 of the 5 points lost in
  run 1 and produced one 0.0 record), with the per-test cause/fix table.
- **"Area for improvement: the one record still at 0.5"** — the remaining known limitation
  (`t14`, mixed bug + FAQ messages), why it happens, three concrete ranked next steps, and a
  broader improvement to the testing approach (multi-turn tests asserting on DynamoDB).

## 3. Evaluation results

Two Bedrock Evaluations jobs were run, both `Completed`, both LLM-as-a-judge (BYOI) with
`Builtin.Correctness` and `amazon.nova-pro-v1:0` as the evaluator:

| Job | Correctness | 1.0 | 0.5 | 0.0 |
|---|---|---|---|---|
| `support-chatbot-eval-run-1` | 0.786 | 9 | 4 | 1 |
| `support-chatbot-eval-run-2` (final) | **0.964** | 13 | 1 | 0 |

Run 1 is included deliberately: the improvement from 0.786 to 0.964 is what the written
observations analyse. The results page for the final run is `evidence/07-eval-results.png`.

## 4. Where to find each deliverable

| Deliverable | Path |
|---|---|
| System prompt | `project/starter/system_prompt.txt` |
| Test suite | `project/starter/flow-tests.json` (byte-identical to `harness-tests.json`) |
| Eval dataset (JSONL) | `project/starter/output_eval_dataset.jsonl` |
| Written observations | `README.md` §6 |
| Evidence | `evidence/01`–`evidence/07` (index in `README.md`) |

## 5. Note on the test-suite filename

`flow-tests.json` and `harness-tests.json` are kept byte-identical. The rubric names
`flow-tests.json`; the AgentCore tooling and `generate-eval-dataset.py` documentation name
`harness-tests.json`. Both are present so neither reference breaks.
