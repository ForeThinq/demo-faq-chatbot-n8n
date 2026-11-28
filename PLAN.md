# PLAN.md — FAQ Chatbot (Bob, 2026-11-15 plan; built 2026-11-16)

## The problem
A small business (a fitness studio, a salon, a clinic) answers the same
questions all day — opening hours, prices, how to cancel, where to park —
while the owner or the front desk does everything else. The questions
arrive on WhatsApp, email and the website, and the slow answers cost
bookings. A generic chatbot is worse than no chatbot: it invents prices,
answers questions the business never covered, and never hands off to a
person. What a small business actually needs is a bot that answers only
from its own FAQs, names the source it used, says plainly when a
question is not covered, and hands that question to a human.

## Buyer cases named in the Queue row (P8, "FAQ Chatbot")
1. Solo founder doing all customer support (Reddit, 2026-11-10): one
   person answering every customer question, needs the repetitive ones
   handled automatically.
2. Real-estate admin automation, incl. "lead qualifying chatbot?"
   (Reddit, 2026-11-11): admin work automated, including a chatbot
   that qualifies leads — the bot must answer from the business's own
   material and hand off what it cannot answer.
3. Connect Shopify, FAQs and an AI agent (Reddit, 2026-11-12):
   FAQ/support chatbot for a Shopify store — the bot's knowledge is the
   store's own FAQs.
4. Support queries at an online tutoring company (Reddit
   r/smallbusiness, 2026-11-16): WhatsApp auto-reply pointing parents
   to a chatbot/help page, self-service move/rebook of calls — the
   chatbot/help-page angle is a FAQ chatbot fit (noted by Kraven on the
   Booking row, 2026-11-16).

All four are in-offer: a FAQ chatbot that answers from the client's own
FAQs and documents, with a human handoff. This is the first project of
the "FAQ chatbot" Type, so it is built and gate-checked but not pushed
until Akshay says yes in the Kowalski chat.

## Scope
One n8n workflow + one error-handler workflow, plus a JavaScript mirror
of the logic with unit tests, sample inputs, a test table, and an in-n8n
stub-run driver — the same package pattern as the Scraping + Data
Cleanup and Booking + Reminders builds.

- The workflow consumes a feed of incoming questions (questionId,
  question, channel, customer name/email) from a configurable URL.
- Validate every question: questionId present, question non-empty and
  at most 1000 characters, channel one of whatsapp / email / web.
  Invalid questions get a log row with the reason.
- Dedupe by questionId against the Log sheet: the same question twice
  never gets two answers.
- FAQ match: keyword scoring against the FAQ sheet (tab `FAQ`: Question
  | Answer | Source | Keywords). The best-scoring entry wins if it scores
  at least 1 keyword hit; otherwise the question is not covered.
- Matched questions go to Gemini, which drafts the answer using only
  the matched FAQ entries as its source. The question goes inside
  markers and is treated as data, not commands. The model must return
  JSON: answer_text, source, covered, confidence.
- The AI answer is validated field by field: answer_text non-empty and
  at most 800 characters, source must be one of the matched FAQ
  sources, covered a boolean, confidence a number 0–1. A bad answer, a
  covered=false answer, or a failed AI call goes to a "Needs Review"
  log row with a reason — never to a made-up answer.
- Not covered: the bot replies with a polite "not covered" message
  naming the handoff email, and the question is logged for a human.
- Answered questions are sent by email in the demo (the Gmail nodes);
  WhatsApp is a swap in the send nodes, and the channel is recorded
  in the log either way. The bot stays business-scoped: it answers
  only from the FAQ sources, never as a general-purpose assistant.
- Every external call (HTTP fetch, Sheets, Gmail, AI) retries 3 times
  with a wait and has an error path.
- A fetch failure is handled two ways: an HTTP error response with a
  body writes a log row with the reason instead of dying quietly; a
  network-level failure stops the run at the fetch node and fires the
  shipped error workflow, which emails the owner. A failed Gmail send
  or Sheets read/write stops loudly through the Stop nodes, which
  fires the error workflow.

## Out of scope
- The WhatsApp / website front end itself. The demo is the answering
  engine; any chat front end posts questions to the same feed, and
  answers go out by email in the demo (WhatsApp send is a swap).
- Real Google Sheet, real Gmail, real Gemini key, real questions feed:
  all stubbed in tests; the live run is Akshay's local step.
- Retrieval over documents (PDFs, long manuals) — the demo's knowledge
  source is the FAQ sheet only. A document-reading source is a later
  build, not this one.
- Lead qualification beyond answering: the real-estate case's "lead
  qualifying" angle is out of scope for the demo; the bot answers
  questions and hands off, it does not score or route leads.

## Design — node list (workflow-faq-chatbot.json, 23 nodes)
1. Manual Trigger — Run Now (demo runs)
2. Schedule Trigger — Daily Sweep (09:00, the production trigger)
3. Set — FAQ Config (businessName, handoffEmail, fetchUrl,
   maxQuestions, matchThreshold)
4. HTTP Request — Fetch Questions (GET the questions feed, 3 retries,
   30 s timeout, error output continues so a failed fetch is logged,
   not lost)
5. Code — Validate & Route (validate per question; invalid questions
   carry invalid_reason and route "invalid")
6. Google Sheets — Read FAQ (the matching source: tab FAQ)
7. Google Sheets — Read Log (the dedupe lookup source)
8. Code — Dedupe & Match FAQ (questionId against the Log; keyword
   score against the FAQ entries; routes to "matched", "no_match",
   "duplicate" or "invalid")
9. Switch — By Route (matched / no_match / fallback invalid,
   duplicate)
10. Code — Build AI Answer Prompt (matched FAQ entries as the only
    context, question inside markers, data-not-commands)
11. HTTP Request — Draft Answer — Gemini (POST, key in the
    x-goog-api-key header only, never in a URL; 3 retries; error
    output continues to the validator)
12. Code — Validate AI Answer (parse JSON; answer_text non-empty and
    ≤ 800 chars, source in the matched FAQ sources, covered a
    boolean, confidence 0–1; anything else → ai_ok false)
13. IF — AI Answer OK?
14. Code — Log Row — Answered (reads Validate AI Answer via $())
15. Gmail — Send Answer
16. Code — Build Not Covered Reply (polite not-covered text + the
    handoff email)
17. Gmail — Send Not Covered Reply
18. Code — Log Row — Not Covered (reads Build Not Covered Reply
    via $())
19. Code — Log Skipped / Needs Review (one log row per skipped item,
    with its reason: Invalid / Duplicate / Needs Review)
20. Google Sheets — Append Log Rows
21. Sticky — Start Here (setup steps, failure behaviour, known limits)
22. Stop — Email Send Failed (StopAndError on the two Gmail nodes'
    error outputs — a failed send stops loudly and fires the error
    workflow)
23. Stop — Sheet Write Failed (StopAndError on the Sheets read/append
    nodes' error outputs)

Error outputs (index 1): the fetch node's error output flows to
Validate & Route (a fetch failure becomes an Invalid log row); the
Gemini node's error output flows to Validate AI Answer (an AI call
failure becomes a Needs Review row). The Gmail and Sheets nodes' error
outputs go to the Stop nodes above.

Log-row nodes read their branch's Code node via $() on purpose: the
log row must not depend on what a Gmail or Sheets node passes through
after a send — that passthrough is unverified, so the row is built from
the branch's own output.

Error handler (workflow-error-handler.json):
1. Error Trigger
2. Code — Format Error (workflow name, node, message, time)
3. Gmail — Send Error Alert (placeholder address; retries 3)

## Tests
- `test_logic.js` — unit tests mirroring the Code-node logic
  (Validate & Route, Dedupe & Match FAQ keyword scoring, Build AI
  Answer Prompt markers, Validate AI Answer, the log-row mapper):
  happy path, invalid input, duplicate, no match, out-of-scope,
  prompt-injection text, bad AI output, AI call failure.
- `test-table.md` — the route's test table: question | expected
  answer or "not covered" | result, covering in-scope, out-of-scope
  and prompt-injection questions.
- `run_stub.py` — in-n8n stub runs in the local n8n (2.46.6): the
  shipped JSONs are imported as-is; per-case variants replace the
  triggers with Manual Trigger + Seed, the HTTP nodes with Code stubs
  returning sample questions (or a Gemini-shaped reply, or an error),
  and the Sheets/Gmail nodes with passthrough stubs. The Sheets read
  nodes are seeded with the sample FAQ and with existing log rows
  where the case needs them. Cases: in-scope happy path, no match,
  duplicate question, invalid questions, out-of-scope question,
  prompt-injection question, AI failure, AI bad output, send failure,
  a live HTTP connectivity check (jsonplaceholder, proves the HTTP
  node live and lands as an invalid question), a live connection-
  refused fetch, a live HTTP 500 fetch, and the error handler with a
  seeded error.
- Results in TEST-RESULTS.md, including a section titled
  "n8n stub run — 2026-11-16".

## Package
`~/workspace/faq-chatbot-build/` — PLAN.md, README.md,
TEST-RESULTS.md, test-table.md, build_workflows.py, test_logic.js,
run_stub.py, workflow-faq-chatbot.json, workflow-error-handler.json,
sample-faq.json, sample-questions.json, stub-runs-2026-11-16.log,
assets/badges/.

## Repo shell needed
ForeThinq/demo-faq-chatbot-n8n (Akshay to create — empty shell).
First project of the "FAQ chatbot" Type: built and gate-checked, but
not pushed until Akshay says yes in the Kowalski chat.
