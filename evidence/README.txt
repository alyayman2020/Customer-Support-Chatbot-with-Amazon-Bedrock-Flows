Place the following evidence files in this folder before zipping:

01-harness-console.png     AgentCore console: harness "support_chatbot" + gateway target "bugreports"
02-chat-bug-report.txt     chat.py transcript: follow-up questions + [tool call] bugreports___create_bug_report + ticket ID
03-dynamodb-item.png       DynamoDB table bug-report-tool-stack-bug-reports showing the chatbot-created item
04-chat-faq-covered.txt    FAQ-covered question answered from the FAQ
05-chat-faq-uncovered.txt  Uncovered question -> phone hand-off (1-800-555-0199)
06-chat-other-request.txt  Out-of-scope request -> phone hand-off
07-eval-results.png        Bedrock Evaluations results page (status Completed, correctness score visible)
