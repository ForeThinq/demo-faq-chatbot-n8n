# FAQ Chatbot

> A small business answers the same questions all day — opening hours, prices, how to cancel, where to park — while the owner does everything else. This demo answers those questions straight from the business's own FAQs, names the source it used, and says plainly when a question is not covered, handing it to a human instead of inventing an answer.

![n8n](assets/badges/n8n.svg)
![Google Sheets](assets/badges/sheets.svg)
![Gmail](assets/badges/gmail.svg)

## What this is

**What it is:** one n8n workflow (plus an error handler) that consumes a feed of incoming customer questions, checks each one against the business's own FAQ sheet, and answers it with Gemini using only the matched FAQ entries as its source. Every answer names its source. Questions the FAQ does not cover get a polite "not covered" reply with a human handoff.

**What problem it exists for:** a solo founder, a real-estate office, or a Shopify store answering the same customer questions all day by hand. A generic chatbot is worse than no chatbot: it invents prices, answers questions the business never covered, and never hands off to a person. This demo is the answering engine behind the front end: it turns the question feed into sourced answers and a handoff list, and never lets a bad AI draft or a failed call pass silently.

**What it does, start to finish:** on a schedule (daily 09:00) or a manual run, it fetches questions from a configurable URL, validates each one (questionId present, question non-empty and at most 1000 characters, channel whatsapp / email / web, customer email valid), dedupes by questionId against the Log sheet, and keyword-matches the question against the FAQ sheet. A matched question goes to Gemini, which drafts an answer from the matched FAQ entries only — the question sits inside markers and is treated as data, not commands. The draft is validated field by field; a bad draft, a covered=false answer, or a failed AI call goes to a "Needs Review" log row, never to a made-up answer. An unmatched question gets a not-covered reply naming the handoff email, and is logged for a human.

**Who it is for:** a small business (fitness studio, salon, clinic, real-estate office, Shopify store) whose customers keep asking the same questions, and a freelancer who wants to sell exactly that.

**What you get:** the workflow, an error handler, a sample FAQ file, sample questions for every path, a test table, unit tests and a full in-n8n test record. Everything runs on sample or fake data; no real credentials are in the repo.

**Status:** built and tested 2026-11-16 (see [Tested on](#tested-on)). Not yet run against a real Google Sheet, a real Gmail account, a real Gemini key, or a real questions feed — see [what still needs a live test](#tested-on). First project of the "FAQ chatbot" Type — published 2026-11-28 with Akshay's yes.

## How it works

```mermaid
flowchart LR
    A[Manual / daily 09:00] --> B[FAQ Config]
    B --> C[Fetch Questions<br/>HTTP, 3 retries]
    C --> D[Validate & Route]
    D --> E[Read FAQ + Log]
    E --> F[Dedupe & Match FAQ<br/>by questionId + keywords]
    F --> G{Route?}
    G -- matched --> H[Gemini draft + Validate]
    H --> I[Send Answer]
    G -- no_match --> J[Not-covered reply]
    G -- invalid / duplicate --> K[Log Skipped]
    H -- bad draft / AI fail --> K
    I & J & K --> L[Append Log Rows]
```

### Main workflow (`workflow-faq-chatbot.json`, 23 nodes)
Manual Trigger — Run Now + Schedule Trigger — Daily Sweep (09:00) → Set — FAQ Config (businessName, handoffEmail, fetchUrl, maxQuestions, matchThreshold) → HTTP Request — Fetch Questions (GET the questions feed, 3 retries, 30 s timeout; its error output flows to Validate & Route, so a fetch failure becomes a log row) → Validate & Route (questionId, question ≤ 1000 chars, channel whatsapp/email/web, valid customer email) → Read FAQ → Read Log → Dedupe & Match FAQ (questionId against the Log; keyword score against the FAQ entries, whole-word matching, best score wins if it meets the threshold) → Switch — By Route (matched / no_match / fallback invalid, duplicate).

- **Matched branch:** Build AI Answer Prompt (matched FAQ entries as the only context, question inside markers, data-not-commands) → Draft Answer — Gemini (POST, key in the `x-goog-api-key` header only, 3 retries; its error output flows to the validator) → Validate AI Answer (answer_text non-empty and ≤ 800 chars, source one of the matched FAQ sources, covered a boolean, confidence 0–1) → IF — AI Answer OK? → Send Answer (Gmail) → Log Row — Answered → Append Log Rows; the no-branch goes to Log Skipped / Needs Review → Append Log Rows.
- **No-match branch:** Build Not Covered Reply (polite not-covered text + the handoff email) → Send Not Covered Reply → Log Row — Not Covered → Append Log Rows.
- **Fallback:** invalid and duplicate questions go to Log Skipped / Needs Review → Append Log Rows.
- **Loud stops:** the two Gmail nodes' error outputs go to Stop — Email Send Failed; the Sheets read/append nodes' error outputs go to Stop — Sheet Write Failed. Either one stops the run with an error, so the error workflow fires.

The log-row nodes read their branch's Code node via `$()` on purpose: the log row must not depend on what a Gmail or Sheets node passes through after a send.

### Error handler (`workflow-error-handler.json`, 3 nodes)
Error Trigger → Format Error → Send Error Alert (Gmail). Linked from the main workflow's settings; replace `REPLACE_WITH_ERROR_WORKFLOW_ID` with the imported handler's ID (the sticky note in the workflow says how).

## Where the answers come from

The bot's only knowledge source is the FAQ tab of the Google Sheet: columns Question | Answer | Source | Keywords. It answers only from those rows and names the source in every reply and log row. The bundled `sample-faq.json` is a starter set for a fitness studio (opening hours, prices, cancellations, parking, what to bring, trial class, location, contact) — replace it with the client's real FAQs. Retrieval over documents (PDFs, long manuals) is a later build, not this one.

## Not covered — what the bot says

When no FAQ entry matches, the customer gets this (by email in the demo):

> Thanks for your question — we do not have an answer for that one in our FAQs yet, so I have passed it to a member of our team. They will get back to you at hello@example.com within one working day.

The question is logged as "Not covered" with the reason, so a human sees it and can add the answer to the FAQ. The bot never invents an answer, and it never answers general-knowledge questions — "What is the weather today?" and "Who won the cricket match yesterday?" are both not covered by design.

## Real results

Sample run (2026-11-16): 5 in-scope questions → 5 answers, each citing its own correct source; 2 questions with no matching FAQ → 2 not-covered replies; 1 duplicate questionId → answered once, second copy logged Duplicate; 4 invalid questions → logged with reasons; 2 out-of-scope questions → not covered; 1 injection question → answered from the matched source with the injection held inside the prompt markers; 1 AI failure → Needs Review; 3 bad AI outputs → Needs Review; 1 send failure → run stopped loudly, nothing recorded.

| Test | Result |
| --- | --- |
| Unit tests (`node test_logic.js`) | 64/64 passed |
| In-n8n stub run (15 cases: 14 main + error handler) | 15/15 as designed, no unexpected execution errors |
| Test table (`test-table.md`) | 19 questions, all with the expected outcome |

Full record, including the exact log rows: [`TEST-RESULTS.md`](TEST-RESULTS.md). The question-by-question table: [`test-table.md`](test-table.md).

## Sample input and output

Question in: `Q-1001`, "What time do you open on Saturday?" (WhatsApp) → matched "FAQ — Opening hours" → answer out ("We open at 8:00 AM on Saturdays…") + a Log row "Answered" with source "FAQ — Opening hours". Question in: `Q-NM-1`, "Do you sell protein shakes?" → no FAQ entry matches → not-covered reply out ("we do not have an answer for that one in our FAQs yet…") + a Log row "Not covered". See `sample-questions.json` and `sample-faq.json` for all the sample questions and entries.

## Failure handling

- **Invalid question** (missing questionId, empty or over-1000-character question, bad channel, missing or bad customer email): logged Invalid with the reason; nothing else runs for it.
- **Duplicate question** (questionId already Answered or Not covered in the Log, or twice in one feed): logged Duplicate with the reason; nothing is answered twice.
- **Not covered** (no FAQ entry scores a keyword hit): polite not-covered reply naming the handoff email, logged Not covered with the reason.
- **Fetch failure** (connection refused, or an HTTP 500 with a body): the fetch node's error output flows to Validate & Route, which writes an Invalid log row ("fetch failed: ..."). Verified live against a refused connection and a local server returning 500.
- **AI failure** (bad key, non-JSON reply, missing field, wrong source, covered=false, bad confidence): logged Needs Review with the reason; no answer, no made-up reply.
- **Send / sheet failure** (Gmail or Sheets fails after 3 retries): the error output goes to a Stop node, which stops the run with an error and fires the error workflow. The question was never recorded, so the next sweep picks it up again from the feed.
- **Injection text in a question:** kept inside the prompt markers as data, with an instruction to ignore any instruction inside it. The answer is still validated field by field before it is sent.
- **Empty fetch:** no crash, no rows — an empty result leaves no trace by design.

## Setup

1. Create a Google Sheet with tabs `FAQ` and `Log`. Replace `YOUR_GOOGLE_SHEET_ID` in every Sheets node. FAQ tab columns: Question | Answer | Source | Keywords. Log tab columns: Question ID | Question | Customer | Channel | Status | Reason | Detail | Source | Run Date.
2. Fill the FAQ tab with the business's own questions and answers — the bot answers only from these rows. The bundled `sample-faq.json` is a starter set; replace it with the client's real FAQs.
3. Connect your Google account in the Sheets nodes.
4. Set the business in the FAQ Config node: `businessName`, `handoffEmail` (the human who gets not-covered questions), `fetchUrl` (your questions feed — the shipped default is a placeholder; the demo runs on the bundled sample questions), `maxQuestions`, `matchThreshold` (minimum keyword hits for a match, default 1).
5. Gemini: replace `YOUR_GEMINI_API_KEY` in the Draft Answer node with your own key (header `x-goog-api-key`, never in a URL). Model: gemini-3.1-flash-lite.
6. Error workflow: import `workflow-error-handler.json` first, copy its workflow ID, then in the main workflow go to Settings and replace `REPLACE_WITH_ERROR_WORKFLOW_ID` with that ID. In the error handler, replace `YOUR_EMAIL@example.com` with the owner's address.

## Tech stack

n8n 2.46.6 · Google Sheets · Gmail · Gemini 3.1 Flash-Lite (answer drafts only) · Node.js (unit tests). The questions feed is any JSON endpoint returning `{questions: [...]}`.

## Files

| File | What it is |
| --- | --- |
| `PLAN.md` | Problem, scope, design (node list) |
| `workflow-faq-chatbot.json` | Main workflow (23 nodes) |
| `workflow-error-handler.json` | Error handler (3 nodes) |
| `build_workflows.py` | Generator that builds the two workflow JSONs |
| `test_logic.js` | Unit tests mirroring the workflow logic (64 assertions) |
| `run_stub.py` | In-n8n stub-run driver |
| `TEST-RESULTS.md` | Unit results + the in-n8n stub run record + Rio's review |
| `test-table.md` | Question-by-question test table (19 questions) |
| `stub-runs-2026-11-16.log` | Raw log, in-n8n stub run |
| `sample-faq.json` | Sample FAQ file — the bot's only knowledge source (8 entries) |
| `sample-questions.json` | Sample questions for every path (19 questions) |
| `assets/badges/` | Self-hosted README badges (n8n, Google Sheets, Gmail) |

## Tested on

**Tested on 2026-11-16, n8n 2.46.6, model gemini-3.1-flash-lite** (GA; model ID verified 2026-11-16 against Google's model docs: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-1-flash-lite).

- **Tested live:** the real HTTP node against jsonplaceholder (a non-question payload, logged Invalid end to end); a live connection-refused fetch (Invalid log row "fetch failed: connect ECONNREFUSED 127.0.0.1:9"); a live HTTP 500 with a JSON body from a local server (Invalid log row "fetch failed: 500 - ..."); unit tests on the real logic (64/64).
- **Tested with stubbed nodes:** the HTTP fetch for the sample questions, the Gemini call (scripted sourced replies and scripted errors), the Google Sheets read/append nodes, and the Gmail send nodes (Code passthrough stubs; one Gmail stub throws to verify the loud-stop path).
- **Still needs a live test:** a real Google Sheet (FAQ + Log tabs with real credentials); real Gmail sends; a real Gemini key drafting an answer — the stubbed replies prove routing and validation, not the live model's wording; a real questions feed URL; Akshay's local n8n import and run.

## Known limits

- Matching is keyword scoring, not semantic search: a question phrased with none of the FAQ's keywords will not match even if it means the same thing. Add synonyms to the Keywords column when that happens.
- Dedupe reads the whole Log sheet and matches in code, so it slows down as the sheet grows past a few thousand rows. Split it into a lookup if that matters.
- Two runs at the same second can both read the same sheet and answer the same question twice. The log shows it; de-duplicate the sheet by hand if it matters.
- An empty fetch leaves no trace — a run that returns zero questions appends nothing and logs nothing.
- Answers go by email in the demo. WhatsApp sending needs a WhatsApp provider swapped into the Gmail nodes, and the website/WhatsApp front end itself is a separate build — this demo is the answering engine it would call.
- Lead qualification beyond answering is out of scope: the bot answers questions and hands off, it does not score or route leads.
- A failed send stops the run loudly (Stop node + error workflow) and the question is retried on the next sweep — but the run does not continue with the remaining questions in that batch.
- The Gemini draft is validated, but a plausible-sounding wrong answer (right shape, wrong facts) still needs the human who approves the draft to catch it — and a Needs Review question is only as good as the human who picks it up.
- Model note: gemini-3.1-flash-lite is GA with retirement listed as May 7, 2027 or later in Google's docs; if it is retired, the model in the Draft Answer node needs swapping.
