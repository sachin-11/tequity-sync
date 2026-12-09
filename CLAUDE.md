# Project: Tequity Round 1, two-way sync of customer and contact records

Deadline: 9 Dec 2026, 5:57 PM IST (or before the interview call if earlier). Target: submit by 5:00 PM.

## How to work with me
- Explain in simple Hinglish when I ask. Write DESIGN.md in English.
- One section at a time. Never produce the whole design in one go.
- Before drafting a decision, ask what I think, give 2 options with trade-offs, wait for my choice.
- Challenge weak reasoning and test each rule with concrete timestamped scenarios.
- Don't invent facts about Salesforce. Mark anything the brief doesn't give as an assumption.
- Commit after each section; the message says what was decided and rejected. Never squash, amend or rewrite history.
- Update the Progress list below after each step.

## Requirements (summary of the brief, not the original text)
Salesforce (sales users) and our portal on Postgres (finance, customer success) must stay in sync over HTTPS. Salesforce cannot be changed. It calls our webhook; we call its record API (create, update). Webhook endpoint and sync worker: one service or two, state which and what crosses between them.

- Fields only: customer name, status, owner; contact full name, phone, email, city, owner, customer
- 5 million records total
- Create and update on both sides, visible on the other within 30 s worst case while both are up
- Keep earlier values, who, when. Losing history is losing a change
- No sync loops. Webhooks may be duplicated or out of order
- Edits to different fields both survive. Same field: one current value plus history
- Name the field that decides which edit is current, for webhooks and portal saves
- Max 100 requests/s to Salesforce including retries; slow down when told, keep the work
- Salesforce API down for 6 hours; those webhooks may never arrive; pending calls survive our restart
- Drain the backlog as fast as the limit allows; show the division in minutes
- Peak edit rate is ours to assume and use in the arithmetic
- Webhook fields: eventId, recordId, objectType, occurredAt, changedBy, changedFields
- Portal edit fields: recordId, objectType, editedBy, changedFields (no time field; decide time and actor)
- State changed-fields-only or full record, and the behaviour in the other case
- Out of scope: deletes, Salesforce login, visual UI, second region, load test on real Salesforce

## DESIGN.md outline (a few pages, buildable by a teammate)
1. Assumptions and questions (for each, what changes if wrong)
2. Systems, who calls whom, network boundary, interfaces
3. Subproblems in build order, riskiest first; components only when needed
4. Data stored
5. Inbound path
6. Outbound path
7. Both sides change the same record
8. Duplicate webhook; older webhook after newer
9. Loop prevention
10. 6-hour outage: on disk, drain, arithmetic
11. Three metrics and the value at which we call someone
12. What is left out

Questions that need an answer: peak and quiet-hour rate; payload shape; can we query records changed during the outage; two portal users on one field (what the other sees, what we send); what orders a portal edit.

## Optional code (only after the doc is solid)
TypeScript, Node 20+, fake Salesforce, one command demo. Show: duplicate, older event after newer, no echo back, pending call survives restart, configurable rate cap. Must match DESIGN.md.

## Evaluation
Subproblem breakdown and order; explicit design with numbers that close; how I prompt AI and where I pushed back. 10-minute walkthrough: assumptions, diagram, rules, arithmetic.

## Submission checklist
- [x] DESIGN.md
- [ ] Full AI chat history, unedited: every chat, prompt and reply, wrong turns included
  - [ ] Claude Code: `/export chat-history.txt` (don't use /clear; also keep the project .jsonl files from ~/.claude/projects/)
  - [ ] Browser side-panel chat: used to read the brief, plan steps, discuss early decisions and create this file
  - [ ] Separate chat that reviewed my assumptions template
  - [ ] Check for passwords, API keys or private data before sending; if something must be removed, say so openly
- [x] Git repo with all commits (private repo, or zip including .git)
- [ ] Reply All on the Tequity mail thread

## Progress
- [x] Step 1: understand requirements
- [x] Step 2: assumptions (section 1)
- [x] Step 3: systems and build order (2, 3)
- [x] Step 4: data (4)
- [x] Step 5: paths and rules (5 to 9)
- [x] Step 6: outage, metrics, scope (10 to 12)
- [x] Step 7: strict interviewer review (one pass)
- [x] Step 8: optional code (skipped by my choice, no code)
- [ ] Step 9: walkthrough practice and submit

## My decisions (I fill these)
All decisions are assumptions, not from the brief. The full list with the rejected options is in PLAN.md.
- Peak edits/s: 150 total (portal: 60, Salesforce: 90), quiet hour: 5/s
- Webhook payload: changed fields only because conflicts are decided per field, and a full record could bring an old value of another field back
- Query changed records after outage: yes, assume a "modified since" query works, because otherwise only a full scan of 5,000,000 records could find a missed webhook (about 14 h at 100/s). Weakness: the fallback scan depends on how many records one request returns (10.9)
- Riskiest part: same-field conflict ordering, because the brief gives no time for a portal edit, and a wrong rule damages data silently
- Requests/s we run at: 90 (10/s kept for retries and 429 answers)
