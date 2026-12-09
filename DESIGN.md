# Two-way sync: Salesforce and the finance/CS portal (Postgres)

Status: work in progress. Only section 1 is written so far.

## 1. Assumptions and questions

The brief does not give most of the numbers or Salesforce behaviours below. Every row is an
assumption made by the author, not a fact about Salesforce. "If wrong" says what in the design would change.

### Numbers

| # | Assumption | Reason | If wrong |
|---|------------|--------|----------|
| A1 | Peak 150 edits/s: 60 from the portal, 90 from Salesforce. Quiet hour 5/s. Peak is assumed to last the whole 6 h outage (worst case). | A low number (20 portal / 30 Salesforce) would hide the drain problem. | Backlog and drain time scale with the portal rate. At 20/s portal: backlog 432,000, drain at 70/s is about 103 min. At 80/s portal: backlog 1,728,000, drain at 10/s is 48 h. At 90/s portal or more, the backlog never drains. |
| A2 | We send Salesforce at most 90 req/s. The other 10/s is kept for retries and for slowing down after a 429. | The 100/s limit includes retries, so running at 100 breaks it on the first retry. | Drain rate is 90 minus the live portal rate: 90 - 60 = 30/s. Backlog 60 x 21,600 = 1,296,000 calls, drain 43,200 s = 720 min (12 h). This is longer than the 6 h outage, so the design must shrink the backlog (merging, see section 10). Whether merging helps depends on how many edits hit the same record, which is not yet known. |

### Behaviour of the two systems

| # | Assumption | Reason | If wrong |
|---|------------|--------|----------|
| A3 | A webhook carries only the fields that changed (`changedFields`), not the whole record. | Conflicts are decided per field. A full record would carry an old value of a field that the other side changed meanwhile, and overwrite it. | If a full record arrives, compare it with our stored current values and treat only the differing fields as changed (section 5). If Salesforce can never send a partial change, every webhook costs one read of our stored record. |
| A4 | Salesforce lets us query records modified since a given time. | Without it, a missed webhook can only be found by scanning all 5,000,000 records: 5,000,000 / 100 per s = 50,000 s, about 14 h of the whole budget. | Missed webhooks cannot be recovered cheaply and some fields stay out of sync. The fallback is not yet proven: see open point O1. |
| A5 | We write to Salesforce as one fixed integration user. We store that actor as `sync-service`. A webhook with `changedBy = sync-service` is our own write and is not written back to the portal. | It is the simplest way to stop echoes (section 9). | We need another echo check, for example a sync ID sent with every write. See also open point O4. |

### What decides which edit is current

| # | Assumption | Reason | If wrong |
|---|------------|--------|----------|
| A6 | Time decides. Webhook: `occurredAt`. Portal edit: `receivedAt`, the server time at which the edit is saved, stamped in the same Postgres transaction as the save (never when the worker sends it). | Both sides must be compared by one thing. A version number cannot be compared with a Salesforce time. Stamping at save time keeps an edit made before an outage older than a Salesforce edit made during it. | If the two clocks differ, an older edit can beat a newer one inside that gap. See open point O2. |
| A7 | Two portal users, same field: the later `receivedAt` is the current value, both edits stay in history, only the current value is sent. The earlier user's edit is overwritten, and the field is flagged on the next read so they can see it. | It follows from A6: one current value plus history. A version check that rejects the second save would need an "expected old value" in the portal API, which the brief does not give. | If users must never lose an edit silently, the portal API has to carry the old value and reject stale saves. |

Note on A7: "send only the current value" applies to edits not yet sent. An edit already sent stays sent, and the later edit follows as a second call.

### Questions from the brief, and where they are answered

| Question | Answer |
|----------|--------|
| Peak and quiet-hour rate | A1 |
| Webhook payload shape | A3 |
| Can we query records changed during the outage | A4 |
| Two portal users on one field: what the other sees, what we send | A7 |
| What orders a portal edit | A6 |

### Open points (not decided, not claimed to work)

- **O1. Fallback for A4.** The idea of a full compare scan in a quiet hour does not fit: about 14 h at 100 req/s. It would only work if one request can read many records, which the brief does not say. To settle in section 10.
- **O2. Clock skew and tie-break.** The size of the skew we tolerate, and what happens when both times are equal, are not decided. To settle in section 5 with timestamped scenarios.
- **O3. Sharing the 30/s.** The 30 req/s left after live traffic is shared by the backlog drain and the reconcile job. The split is not decided (section 10).
- **O4. Echo hole.** If Salesforce automation changes another field because of our write, that webhook may also say `changedBy = sync-service` and be dropped as an echo although it is a real change. Not in the brief whether this can happen. To test in section 9.
