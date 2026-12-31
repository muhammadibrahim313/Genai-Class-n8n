# GenAI class: an email assistant in n8n

The workflow I built in a class on AI agents. It reads your latest Gmail messages and writes a short report: what needs an answer, what is urgent, and what can wait.

No code is needed. You import one file into [n8n](https://n8n.io/).

## How it works

```mermaid
flowchart LR
  A[Manual trigger] --> B[Settings<br/>how many emails]
  B --> C[Gmail<br/>get messages]
  C --> D[Put all emails together]
  D --> E[AI agent<br/>with Google Gemini]
  E --> F[Report in Markdown]
  F --> G[Report in HTML]
```

## Try it

1. In n8n, make a new workflow and choose **Import from file**. Take `gmail.json`.
2. Open the Gmail node and connect your own Google account.
3. Open the Gemini node and add your own key from [Google AI Studio](https://aistudio.google.com/).
4. Press **Execute workflow**.

## Ideas to go on

- Change the instructions of the agent, so it sorts your emails your way
- Send the report to yourself by email
- Replace the manual trigger with a schedule, for a report every morning

More of my classes: [teaching-sessions](https://github.com/muhammadibrahim313/teaching-sessions)

## Author

Muhammad Ibrahim Qasmi · [Website](https://ibrahimqasmi.com) · [Kaggle](https://kaggle.ibrahimqasmi.com/ibrahimqasimi) · [LinkedIn](https://www.linkedin.com/in/ibrahimqasmi313/)
