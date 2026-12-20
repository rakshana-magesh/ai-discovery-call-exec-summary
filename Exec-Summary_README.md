# AI Discovery-Call Executive Summary (Franchise)

An n8n workflow that turns a BDM's discovery-call notes in GoHighLevel into a standard, one-glance executive summary and posts it to Microsoft Teams as soon as the call is marked complete.

![n8n canvas](docs/canvas.png)

**Status:** Live at Renegade Insurance. This repo has a sanitized copy of the workflow: credentials, IDs, webhook URLs and names are removed.

---

## The problem

- After every discovery call, the BDM fills around 10 CRM fields (what the prospect wants, capital available, objections and so on). Leadership still had to open each contact record to find the key facts.
- Summaries written by hand vary from person to person, so comparing prospects was slow.
- The people who decide next steps (VP, team manager) need the same facts, in the same order, every time.

## Why I prioritised this

It sits right between data entry and decisions. The BDM has already captured the information, so the missing step was turning it into something a leader can read in under a minute, without adding work for the BDM.

## How it works

```mermaid
flowchart LR
  A[BDM marks discovery call complete in GHL] --> B[GHL webhook to n8n]
  B --> C[Map contact fields, keep non-empty ones as notes]
  C --> D[LLM chain gpt-4o-mini, fixed table format]
  D --> E[Parse table to HTML, add GHL contact link and BDM name]
  E --> F{Route by BDM}
  F --> G[Post to Teams chat]
  E --> H[Append row to Excel log]
```

1. A GoHighLevel workflow sends the contact's fields to an n8n webhook when the call is marked complete.
2. n8n keeps only the fields that were filled in and turns them into a notes block.
3. An LLM chain (gpt-4o-mini) converts the notes into a two-column table with a fixed row order (location, licence, non-compete status, available capital, motivation, goals, experience, referral network, timeline, decision-makers and more).
4. A code step converts the table to HTML, adds a link to the GHL contact and the BDM's name.
5. A switch routes the message to the right Teams chat, and a row is appended to an Excel sheet.

## Design decisions

- **Fixed format in the prompt.** The prompt lists every row, its order, and which CRM field feeds it, so summaries look the same every time.
- **Only non-empty fields go to the model.** Less noise, and fewer invented answers.
- **Link back to the CRM record** so a reader can go straight to the prospect.
- **Routing by BDM** so each message reaches the right audience.

## Outcome

Leadership gets a structured summary in Teams within minutes of a call, and BDMs no longer write one by hand.

**Impact:** [add your measured result here, for example summaries per week, or time saved per call. Delete this line if you don't have a number.]

## Setup

1. Import `workflow.json` into n8n.
2. Add your own credentials for OpenAI, Microsoft Teams and Microsoft Excel in n8n.
3. Point the GHL workflow's webhook action at the n8n webhook URL (POST).
4. Set your Teams chat IDs and the BDM names in the Switch node.
5. Set your GHL location ID in the contact-link code step.

## Limitations and next steps

- Quality depends on the BDM filling the CRM fields.
- The table parser expects the model to return a markdown table. A failure alert would make it more robust.
- Summaries are a convenience, not a decision: a human still reviews the call.

## Tech

n8n, GoHighLevel (webhooks), OpenAI API (gpt-4o-mini), Microsoft Teams, Microsoft Excel, JavaScript
