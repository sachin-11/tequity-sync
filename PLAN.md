# Plan: Tequity Round 1, two-way sync

Deadline: 9 Dec 2026, 5:57 PM IST. Target: submit by 5:00 PM.
Work one step at a time. Each decision is made by the author, then committed.

| Step | What | Output |
|------|------|--------|
| 0 | Setup: `git init`, empty DESIGN.md. Do not use /clear; keep the ~/.claude/projects .jsonl files | repo ready |
| 1 | Understand requirements | shared understanding, no decisions |
| 2 | Assumptions | DESIGN.md section 1; peak edits/s, portal rate, quiet hour, payload shape, query-after-outage |
| 3 | Systems and build order | sections 2, 3; one service or two; riskiest first |
| 4 | Data stored | section 4, incl. 5M record sizing |
| 5 | Paths and rules | sections 5 to 9; each rule tested with timestamped scenarios; portal edit time and actor |
| 6 | Outage, metrics, scope | sections 10 to 12; backlog = peak rate x 21,600 s; drain = backlog / (100 - normal traffic), in minutes |
| 7 | Strict interviewer review | list of holes, fixes |
| 8 | Optional code (only if doc is solid by about 4:00 PM) | TypeScript demo with fake Salesforce |
| 9 | Walkthrough practice and submit | 10-minute talk, checklist done |

Riskiest subproblems (first guess, to be confirmed in step 3): same-field conflict ordering, outage drain, loop prevention.

## Decisions (made by the author)
- Peak edit rate (assumption, not from the brief): option B. 150 edits/s total = 60 portal + 90 Salesforce. Quiet hour 5/s.
  - Rejected: option A (20 portal / 30 SF), too low to be convincing.
  - Consequence: if the peak lasts the whole 6 h outage, backlog = 60 x 21,600 = 1,296,000 calls; drain at 100 - 60 = 40/s takes 32,400 s = 540 min (9 h). The design must handle this (for example by merging several pending edits of one record into one call).
  - Why: B stresses the design. The drain does not close on its own (540 min > 6 h outage), so the design has to fix it. A would hide the problem.
  - Author's own words (summary): A shows no real problem. B is deliberately aggressive so the design is stress-tested. The number is an assumption, not from the brief.
  - Worst case used: peak lasts the whole 6 h outage (path 1). Peak-for-a-few-hours was not chosen.
- Webhook payload shape (assumption, brief only names `changedFields`): changed fields only, not the full record.
  - Rejected: full record. An old value from one side could overwrite the other side's newer edit. Example: portal changes phone, Salesforce changes email; sending the full record would bring the old email back.
  - Why: conflicts are decided per field. Merging pending edits of one record is also easy: union of changed fields, keep the latest value per field.
  - Weakness (author's own): if one event is missed, that field can stay out of sync. Needs a "modified since" reconcile after an outage. Whether Salesforce allows that query is NOT given in the brief, so it is an open assumption.
  - Still to write: behaviour when the other shape arrives (a full record). Plan: compare with the stored current values and treat only differing fields as changed.
- Query changed records after outage (assumption, NOT given in the brief): yes, Salesforce supports a "modified since" query.
  - Rejected: assume no query. Then only a full scan could find missed changes: 5,000,000 / 100 per s = 50,000 s = about 14 h of the whole budget.
  - Why: after an outage we look only at records changed in the gap and apply the diff of missed webhooks. No field stays out of sync for good. The reconcile job shares the 100 req/s limit.
  - Backup if the assumption is wrong (author's): periodic full-compare scan in a quiet hour.
  - Open hole (found in review, not yet fixed): the backup does not fit. A full scan is about 14 h at 100 req/s, so it cannot run in one quiet hour, and it would use the whole budget. It only works if one request can read many records (not given in the brief). To settle in section 10.
- Requests/s we run at: 90/s, 10/s kept free for retries and 429 responses (option 2).
  - Rejected: full 100/s. The first retry would push us over the limit, and the brief counts retries.
  - Consequence: drain = 90 - 60 = 30/s, so 1,296,000 / 30 = 43,200 s = 720 min (12 h), longer than option 1 (540 min).
  - Why: staying under the limit matters more than speed. Merging pending edits per record should shrink the backlog; by how much is NOT yet calculated (needs the records-per-edit assumption in section 10).
  - Open: the 30/s left over is shared by the drain and the reconcile job. Split to be decided in section 10.
- Riskiest part: A, same-field conflict ordering.
  - Rejected: B (outage drain), C (loop prevention).
  - Why: the brief gives no time field for portal edits, so the ordering field must be chosen by the author. If it is wrong, data goes bad silently and is found late. The duplicate, out-of-order and loop rules all rest on this ordering rule, so it is built and tested first.
- Ordering field (decides which edit is current): time. Webhook = `occurredAt`; portal save = server time `receivedAt`, the moment the edit reaches our server.
  - Rejected: portal version number. It only orders edits inside the portal and cannot be compared with Salesforce time.
  - Why: both sides must be compared by one thing, and that thing is time.
  - Author's risks: the two clocks can differ (skew); `receivedAt` can be later than the real edit time.
  - To write in section 5: skew rule, tie-break rule, and a timestamped test for each scenario.
  - Rule added in review: stamp `receivedAt` inside the same Postgres transaction that saves the edit, never when the worker sends it to Salesforce. Otherwise an edit made before the outage could get a time after it, and win wrongly.
- Two portal users on the same field: last write wins by `receivedAt`. Both edits are saved; the later one becomes the current value, the earlier one stays in history. We send Salesforce only the current value.
  - Rejected: version check that rejects the second save. It needs an "expected old value" in the portal API, which the brief does not give (extra assumption).
  - Why: it follows directly from the ordering rule: time decides, one current value plus history.
  - Weakness (author's own): the earlier user's edit is overwritten without warning. Mitigation: on the next read the field shows that someone else changed it before, and history keeps both edits. (Visual UI is out of scope, so this is a data flag, not a screen.)
  - Note: "send only the current value" holds for edits not yet sent. An edit already sent to Salesforce stays sent; the later edit follows as a second call.
- Actor: keep `editedBy` exactly as the portal sends it. When we write to Salesforce, store the actor "sync-service" separately. History reads: "Ravi changed it in the portal; sync-service wrote it to Salesforce".
  - Rejected: `editedBy` only. It gives no way to recognise our own echo.
  - Why: loop prevention gets easy. A Salesforce webhook with `changedBy = sync-service` is our own write, so it is not written back to the portal.
  - Assumption (not in the brief): we write to Salesforce as one fixed integration user.
  - Fallback if wrong (author's): another echo check in section 9, for example a sync ID sent with every write.
  - Hole found in review, to test in section 9: if Salesforce automation changes another field because of our write, that webhook may also carry `changedBy = sync-service` and would be dropped as an echo although it is a real change. Not in the brief whether this can happen; mark as assumption.
- Record IDs (step 4): keep portal and Salesforce IDs separate, with our own mapping table `portalId <-> salesforceId`; the ID returned by a create is written to it.
  - Rejected: one shared key stored in Salesforce. It needs a new Salesforce field and Salesforce cannot be changed.
  - Why: matches the brief's limits. A webhook create is stored once because `salesforceId` is unique.
  - Hole found in review: a lost reply to a create leaves the ID unknown, and a blind retry can duplicate the record.
- Lost reply to a create: mark the outbox row `unknown`; before a retry, query Salesforce for a record created by `sync-service` in that time window with matching fields; found means write its ID to the mapping table, not found means retry. Creates only; updates are just repeated (same value again changes nothing).
  - Rejected: blind retry and fix duplicates later. We cannot delete Salesforce records (out of scope), so a duplicate stays for ever.
  - Depends on A4 and A5. Extra queries count against 90/s.
  - Hole found in review (DESIGN.md O5): two unknown creates with identical fields cannot be told apart, so a record may be linked to the wrong portal ID.
- History (step 4): one row per field change: `recordId, field, oldValue, newValue, who, when, source`.
  - Rejected: a full snapshot of the record per edit. It can carry another field's old value, and it does not fit the field-level ordering rule and A3.
  - Why: ordering and A3 work per field, so history works per field. All values of one field and their times are visible directly; edits to different fields are separate rows, so nothing is overwritten.
  - Holes found in review, to settle before writing section 4: (1) an older event that loses must still be in history (a lost change is a lost edit), so a row needs a flag for "applied" or "superseded"; (2) `oldValue` is wrong if an older event arrives late and fits between two rows already stored; (3) `when` needs two times: when the edit happened (`occurredAt` / `receivedAt`) and when we stored it.
- History holes settled (author): store `previousValueSeen` (value we had when applying) instead of `oldValue`; a losing edit stays in history with outcome `superseded`; each row has two times (event time and stored time).
  - Rejected: compute the old value at read time. Every read needs a window query, and the result is derived, not the real record.
  - Added by Claude: `eventKey` (event or edit ID plus field, unique) so a duplicate cannot create a second history row.
- Tie-break (step 5): if a Salesforce edit and a portal edit have exactly the same time, Salesforce wins (DESIGN.md A11).
  - Rejected: portal wins on a tie (we would overwrite a Salesforce user's edit); ordering by edit ID (portal edit ID and Salesforce `eventId` cannot be compared).
  - Why (author): the rule is fixed, so both systems end equal. With Salesforce winning, we only update the portal and nothing goes back. The brief does not call Salesforce the master; this is a choice.
  - Hole found in review (DESIGN.md O6): an older portal edit sent before a newer Salesforce webhook arrives overwrites it in Salesforce, and the two sides end different. To settle in section 7.
- Clock skew (step 5, closes O2): compare raw times, later wins, exact tie goes to Salesforce; no allowance for clock difference (DESIGN.md A12).
  - Rejected: a fixed offset added to Salesforce times (an unproven guess; a really newer edit would lose). Also rejected by Claude: a "tie window" (not transitive).
  - Why (author): servers are normally kept in time by NTP, so the difference is small. Assumption, to be watched as a metric (section 11).
- Full record instead of changed fields (step 5): add `lastSalesforceValue` to `field_version`; only fields that differ from it count as changed (DESIGN.md A3).
  - Rejected: compare with our stored current value (a newer portal edit not yet in Salesforce looks like a Salesforce change, and the old value overwrites it); ignore full records (real changes are lost, and "ignore" is not a behaviour).
  - Found in review: this fixed an error in the first A3 text, which used the stored current value. Cost: field_version rows grow, live data about 5.6 GB instead of 4.2 GB.
  - Open (DESIGN.md O7): when `lastSalesforceValue` changes.
- Our write overwrites a newer Salesforce edit (step 5, closes O6): when a Salesforce change wins over a portal change, a still-pending portal field is taken out of the outbox; a portal change already sent gets a correction write with the winning Salesforce value (DESIGN.md 6.6).
  - Rejected: read before every write (at the 60/s portal peak that adds 60 reads, 120/s in all, above the 90/s cap); do nothing and wait for reconcile (the sides stay different for long).
  - Why (author): both sides are equal again a few seconds later.
  - Added by Claude: the correction is only sent if `sentAt` is not more than 2 s before the Salesforce `occurredAt`; otherwise every Salesforce edit after a portal edit would cause a useless correction. A correction can be overwritten the same way, and the rule applies again.
- When `lastSalesforceValue` changes (step 5, closes O7): when a Salesforce webhook arrives (even if it lost the ordering) and when our write gets a 2xx; both only if the new time is later than `lastSalesforceTime` (new column in `field_version`). DESIGN.md 6.7, 5.3 and section 4 changed to match.
  - Rejected: change the value on every webhook with no time check (a late old webhook would set it back; the first draft of 5.3 did this, found by Claude).
  - Time of our own write: `sentAt`, chosen by Claude after the author asked which time to use. Reply time rejected (too late, treats a Salesforce edit just after our write as older). `sentAt` can be a little early; the correction write of 6.6 covers that case because it uses the same `sentAt`.
- Echo rule (step 5, changes the actor decision): a webhook field is our echo only if `changedBy = sync-service` AND it matches a write we sent: same record, same field, same value. Otherwise it is applied as a real change. DESIGN.md A5, 5.2, O4.
  - Rejected: actor alone (Salesforce automation started by our write may also run as `sync-service`, and what it changes is real; this was the O4 hole).
  - Weakness (author's): automation that writes exactly the value we sent looks like an echo. Rare, and mostly harmless: the portal already holds that value; one history row of the Salesforce-side change is lost. Written in the doc.
  - Added by Claude: matching is one-to-one (`echoSeenAt` on the outbox row), a match window of `sentAt` minus 2 s to plus 60 s (assumption), sent outbox rows kept 7 days, check per field so a webhook can be part echo and part real change.
- Calls in flight (author asked to change the 20 in 6.9): reply time 0.3 s assumed, in flight at most 100, with the arithmetic `N / R` in the doc: 90/s needs 27 in flight at 0.3 s; 100 in flight is enough up to a 1.1 s reply; at the 60/s portal peak up to 1.67 s. Claude added: a call timeout of 10 s, and one record drains at about 3 calls/s because only one call per record is in flight, which is why merging matters.
- Run rate after the interviewer asked "why not 100/s" (step 7): stay at 90/s (option 1).
  - Why (author): the 100/s limit counts retries, and "keep the work" on a 429 means we can never go above the limit. So 10/s is kept for retries and 429 answers, and the rest (90 minus live traffic) goes to the drain.
  - Cost accepted: slower than 100/s (k = 3: 240 min instead of 180 min for the backlog rows). Written in A2.
- Author chose to skip a second interviewer pass and the optional code (11:47 on 9 Dec 2026).
- Step 2 decisions are all made. Next: write DESIGN.md section 1 from them.

## Notes carried to later sections (author's instructions)
- Section 10, merge: write the assumption "edits in 6 hours land on few unique records, because people change the same record again and again". State that the benefit of merging depends on it, and that in the worst case (all different records) merging saves nothing.
- Section 10: split of the 30/s between drain and reconcile job.
- Section 6: on a 429, drop below 90/s at once and keep pending calls on disk.
- Section 5: behaviour when a full record arrives instead of changed fields.

## Progress
- [x] Step 0
- [x] Step 1
- [x] Step 2
- [x] Step 3
- [x] Step 4
- [x] Step 5 (sections 5 to 9 written, reviewed by the author)
- [x] Step 6 (sections 10 to 12 written, reviewed by the author)
- [x] Step 7 (one interviewer pass; fixes 1, 2, 4, 5, 6 applied; question 3 answered: stay at 90/s)
- [x] Step 8 skipped by the author (no code; DESIGN.md only)
- [ ] Step 9
