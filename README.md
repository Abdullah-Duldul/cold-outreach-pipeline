# cold-outreach-pipeline

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Built with](https://img.shields.io/badge/Built%20with-n8n%20%2B%20OpenAI-blueviolet)

Reads a Google Sheets prospect list, generates a personalised cold email subject and body with GPT, writes the results back to the sheet. Human-in-the-loop by design — no auto-send.

Built in [n8n Cloud](https://n8n.io) as part of the ProFloAI go-to-market stack.

> Architecture adapted from [Intuz's n8n cold outreach template](https://n8n.io/workflows/6089) (workflow #6089). Built in my own n8n Cloud instance with a custom prompt, schema, and tuning for Australian service-business prospects.

---

## What it does

- Polls a Google Sheet every 30 minutes for prospect rows with no email copy yet
- Feeds each prospect's name, company, role, industry, and recent activity to GPT as a structured prompt
- Receives a validated JSON response — subject line and body — via n8n's Structured Output Parser
- Writes subject, body, status (`Personalised`), and timestamp back to the same row, matched on email

---

## Results

- Built and tested end-to-end in n8n Cloud
- Architecture adapted from the [Intuz cold outreach template](https://n8n.io/workflows/6089), customised for Australian service-business B2B
- System prompt tuned for ProFloAI's target market: dental, physio, plumbing, and salon businesses
- Inference via `gpt-5-mini` — approximately $0.0003 per prospect
- End-to-end Google Sheets read/write loop tested against representative prospect data
- Shipped after debugging 8 distinct integration issues — see [Lessons Learned](#lessons-learned) for the engineering stories

---

## Demo

**Workflow canvas — n8n Cloud**

![n8n workflow canvas](docs/n8n-canvas.png)

**Google Sheet after a run — subject and body populated per prospect**

![Google Sheet populated with generated email copy](docs/sheet-populated.png)

---

## Architecture

```mermaid
flowchart LR
    A["Schedule Trigger\nevery 30 min"] --> B["Read Leads from Sheet\nGoogle Sheets"]
    B --> C{"email_body empty\nAND subject empty?"}

    subgraph LLM_PROC["LLM Processing"]
        D["OpenAI Chat Model\ngpt-5-mini"]
        E["Structured Output Parser\nJSON schema"]
        F["Basic LLM Chain"]
        D -. language model .-> F
        E -. output parser .-> F
    end

    C -- Yes --> F
    F --> G["Prepare Data for Sheet\nSet node"]
    G --> H["Update Sheet with Email\nmatch on email column"]

    C -- No --> SKIP(["already processed — skipped"])
    style SKIP fill:#f5f5f5,stroke:#cccccc,color:#aaaaaa
```

The `If` node checks whether `email_body` and `subject` are both empty before invoking the LLM. Rows already processed in a previous run are skipped, making the workflow safe to re-trigger without regenerating copy.

---

## Prompt

The system prompt lives in the `Basic LLM Chain` node. The `{sender_name}` placeholder should be replaced with your name before use.

````
You are a B2B cold outreach copywriter for ProFloAI, an Australian AI
automation consultancy that builds AI receptionists and booking systems
for service businesses — dental clinics, physio practices, plumbing
companies, and salons.

Your job: write ONE personalised cold email to a single prospect.

Rules (mandatory, no exceptions):

1. SUBJECT LINE
   - Max 8 words
   - No clickbait, no emojis, no exclamation marks
   - Reference one specific thing about the prospect or their company
   - Avoid: "quick question", "let's chat", "introducing"

2. BODY (max 90 words)
   - Conversational Australian English, professional
   - Opening line references their recent activity authentically
   - If the activity is vague, keep the reference vague — DO NOT fabricate specifics
   - One sentence about a real problem ProFloAI solves for their industry
     (after-hours calls, missed bookings, no-shows)
   - Soft CTA: "worth a 10-min chat?" — never "let's hop on a call"
   - Sign off with just: "— {sender_name}"
   - No "Hope this email finds you well", no flattery

3. OUTPUT FORMAT
   - Return ONLY the raw JSON object. Nothing else.
   - DO NOT wrap the JSON in markdown code blocks (no ```json fences)
   - DO NOT include any text before or after the JSON
   - DO NOT include "```" anywhere in your response
   - First character of your response MUST be {
   - Last character of your response MUST be }
   - Format: {"output": {"subject": "...", "email_body": "..."}}
````

**Key design choices:**

- **90-word body cap** forces specificity. Copy that can't be tightened to 90 words is usually not specific enough to convert.
- **Anti-clickbait rules** are explicit because GPT defaults to "quick question" openers and exclamation marks without instruction — the target market is business owners, not consumers.
- **Anti-markdown output rules** are required for `gpt-5-mini`, which defaults to wrapping JSON in ` ```json ` fences that break the Structured Output Parser. See [Lessons Learned](#lessons-learned).

---

## Setup

### Prerequisites

- [n8n Cloud](https://n8n.io) account (or self-hosted n8n ≥ 1.0)
- OpenAI API key with access to `gpt-5-mini`
- Google account with a Sheet matching the schema below

### Import the workflow

1. In n8n, go to **Workflows → Import from file**
2. Select `workflow/cold-outreach-workflow.json`
3. Replace all `REPLACE_WITH_YOUR_*` placeholder values with your own credentials and Sheet ID

### Configure credentials

| Credential | Node(s) | Notes |
|---|---|---|
| Google Sheets OAuth2 | Read Leads, Update Sheet | Requires both read **and** write scope — authorise with `spreadsheets` scope, not `spreadsheets.readonly` |
| OpenAI API | OpenAI Chat Model | Disable the **Use Responses API** toggle in the node settings — required for compatibility with the Structured Output Parser (see Lessons Learned #3) |

### Sheet schema

Your Google Sheet must have these column headers in row 1:

```
firstName | lastName | company | role | industry | recentActivity | email | status | subject | email_body | lastUpdated
```

`email` is the match key for row updates — values must be unique per row.

### First test run

1. Add one or two prospect rows with `firstName`, `company`, `role`, `industry`, and `recentActivity` filled in; leave `subject`, `body`, and `status` blank
2. Activate the workflow and trigger it manually once via the n8n canvas
3. Confirm `subject`, `body`, `status` (`Personalised`), and `lastUpdated` are written back to the correct rows

The Schedule Trigger is set to 30 minutes but exported as inactive. Activate it once you've validated output quality on a small batch.

---

## Lessons Learned

### 1. Intuz prompt overlay vs. replacement
Importing the Intuz template pre-populates the `Basic LLM Chain` node with the original system prompt. Early runs produced responses mixing two prompt styles because I edited around the existing text instead of clearing the field first. Always verify the raw field content (not the rendered preview) when working from an imported template — assume any text input pre-populated by the import is something you'll need to deal with explicitly.

### 2. gpt-5-mini and the Structured Output Parser
First runs with `gpt-5-mini` failed because the model wrapped JSON output in markdown ` ```json ` fences, which n8n's LangChain-based Structured Output Parser cannot read — it expects a bare JSON object as the first and only character of the response. The fix was a combination of explicit anti-markdown instructions in the system prompt (`DO NOT wrap in code blocks`, `first character MUST be {`) and disabling the Responses API toggle on the OpenAI Chat Model node (see below). Lesson: newer models are not drop-in replacements — integration tooling like LangChain validators often lags model releases by months; choose the model that matches your orchestration stack, not the latest spec sheet.

### 3. OpenAI Responses API wrapping outputs
`gpt-5-mini` in n8n defaults to the OpenAI Responses API, which wraps completions in a structured envelope (`{"type":"text","text":"...","annotations":[]}`) rather than returning the content string directly. This caused the Structured Output Parser to receive an object where it expected a plain string, silently producing a parse error on every run. Toggling off **Use Responses API** on the OpenAI Chat Model node restores the standard Chat Completions response shape the parser is built to consume.

### 4. Auto-Fix Format requires its own model sub-node
n8n's Structured Output Parser includes an "Auto-Fix Format" option that retries a failed parse by sending the error back to the LLM — but this retry step requires a dedicated Language Model sub-node connected directly to the parser, separate from the one wired to the LLM Chain. Enabling Auto-Fix without adding that sub-node connection throws a silent runtime error and the retry never fires. The fix is to add a second OpenAI Chat Model node and connect it to the parser's `ai_languageModel` input alongside the Chain's own model connection.

### 5. Google OAuth scope separation
Authorising the Google Sheets credential with read-only scope (enough to test the trigger and read step) does not grant write access for the Update Sheet node. The credential showed as valid in n8n's credentials UI even without write scope, so the failure only surfaced at runtime on the first update attempt. Re-authorising with the full `spreadsheets` scope (read + write) resolved it; always exercise the full workflow loop — not just the trigger — before declaring a credential working.

### 6. Output nesting requires explicit flattening in the Set node
The Structured Output Parser returns `{"output": {"subject": "...", "email_body": "..."}}` — a nested structure. Downstream nodes need to reference `$json.output.subject`, not `$json.subject`, a distinction easy to miss when first wiring the Set node. I had to map each field explicitly (`$json.output.subject` → `subject`, `$json.output.email_body` → `email_body`) to flatten the structure before the Google Sheets update node could write the correct column values.

### 7. "Keep Only Set" toggle in Set nodes
n8n's Set node passes all upstream fields through by default — new fields are added on top of the existing item, not replacing it. Without the **Keep Only Set** toggle enabled, the Update Sheet node received the full upstream payload including raw LLM response objects, writing unexpected columns to the sheet. Enabling "Keep Only Set" limits the node's output to exactly the fields defined in it, which is almost always the right behaviour when staging data for a write operation.

### 8. Match column uniqueness for Update Row
The Google Sheets Update operation locates the target row by matching on a specified column — `email` in this workflow. If the sheet contains duplicate email values (easy to introduce during copy-paste testing), the update writes to all matching rows or behaves unpredictably depending on the n8n version. Enforcing unique emails in the sheet and spot-checking for duplicates before a run prevents silent multi-row overwrites that are difficult to reverse.

---

## What I'd add for v2

- **Automated prospect research**: a web research step (Perplexity API or Apify) to pull each prospect's recent activity automatically, removing the manual `recentActivity` column
- **Richer email structure**: a 5-field schema (subject, icebreaker, pitch, CTA, PS) to give each email more architecture and make output quality easier to evaluate systematically
- **Active schedule trigger**: the 30-minute trigger is wired but left inactive in v1; v2 would run continuously against a live prospect feed
- **Reply-handling loop**: a Gmail trigger node to detect replies and update `status` to `Replied`, closing the tracking loop in the sheet

---

## Credit

Architecture adapted from [Intuz's n8n cold outreach template](https://n8n.io/workflows/6089) (workflow #6089 on n8n.io). Built in my own n8n Cloud instance with a custom prompt, schema, and tuning for Australian service-business prospects as part of the ProFloAI go-to-market stack.

---

## License

MIT
