# Spending Summary with an AI Number Check (n8n)

An n8n workflow that takes monthly spending data, asks an LLM (Google Gemini) to write a short summary, then checks that every number in the summary actually exists in the input. If the model states a number that isn't in the data, the result is routed to a "needs review" branch instead of being approved.

Built as a hands-on project for LLM API integration, webhook automation, and guarding against made-up numbers in LLM output.

![Workflow canvas](docs/workflow.png)

## How it works

```
Webhook -> Prepare -> Gemini -> Check -> If -> Approved
                                          \-> Needs review
```

1. **Webhook** (POST): receives the month and category amounts.
2. **Prepare** (Code): sums the categories and builds an `allowed` list: every category amount plus the total.
3. **Message a model** (Google Gemini): writes a 3-sentence summary using only the numbers provided.
4. **Check** (Code): extracts every number from the summary and compares it to the `allowed` list. Anything not on the list goes into `bad`.
5. **If**: `ok` is true when `bad` is empty.
   - **Approved**: `status: approved` plus the summary.
   - **Needs review**: `status: needs review` plus the list of unexpected numbers.

## Example input

```json
{
  "month": "November",
  "categories": [
    { "name": "Food", "amount": 8500 },
    { "name": "Transport", "amount": 3200 },
    { "name": "Bills", "amount": 15700 }
  ]
}
```

Example summary that passes: "November expenses reached a total of 27400. Bills cost 15700 and Food cost 8500. Transport accounted for 3200."

I tested the failure path by editing the model output to say Food cost 9500. `Check` returned `ok: false, bad: [9500]` and the item went to **Needs review**.

## Run it locally

Requires Docker.

```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

1. Open http://localhost:5678.
2. Import `spending-summary-workflow.json` (workflow menu, then Import JSON).
3. Create a **Google Gemini (PaLM) API** credential with your own free key from https://aistudio.google.com/apikey, and select it on the **Message a model** node.
4. Click **Execute workflow**, then send a test request (PowerShell):

```powershell
$body = '{"month":"November","categories":[{"name":"Food","amount":8500},{"name":"Transport","amount":3200},{"name":"Bills","amount":15700}]}'
Invoke-RestMethod -Method Post -Uri "http://localhost:5678/webhook-test/<your-webhook-path>" -ContentType "application/json" -Body $body
```

Copy the exact test URL from the Webhook node. Test URLs listen for one call after you click Execute workflow.

## Security

- No API keys are stored in this repo. The exported JSON contains credential references only.
- Use your own key and keep it in n8n Credentials.

## Limitations

- The check only verifies numbers. It does not verify wording, such as the model saying "Food was the biggest expense" when it wasn't.
- Numbers must match exactly, so a model that rounds (for example "about 27.4k") will be flagged for review.
- The Approved and Needs review branches only set a status. Next step: send a notification (email or Slack) from each branch.
- Tested locally with n8n test URLs only. Not deployed.

## Stack

n8n (self-hosted in Docker), Google Gemini API (free tier), JavaScript Code nodes.
