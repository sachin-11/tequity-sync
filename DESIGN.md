# Two-way sync: Salesforce and the finance/CS portal (Postgres)

Status: work in progress. Sections 1 to 4 are written.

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
| A3 | A webhook carries only the fields that changed (`changedFields`), not the whole record. | Conflicts are decided per field. A full record would carry an old value of a field that the other side changed meanwhile, and overwrite it. | If a full record arrives, compare each field with `lastSalesforceValue` (the last value we know Salesforce holds, kept in `field_version`) and treat only the fields that differ as changed (section 5). Comparing with our own current value was rejected: a newer portal edit that Salesforce has not received yet would look like a change on the Salesforce side, and the old value would overwrite it. If Salesforce can never send a partial change, every webhook costs one read of `field_version`. When `lastSalesforceValue` is updated: open point O7. |
| A4 | Salesforce lets us query records modified since a given time. | Without it, a missed webhook can only be found by scanning all 5,000,000 records: 5,000,000 / 100 per s = 50,000 s, about 14 h of the whole budget. | Missed webhooks cannot be recovered cheaply and some fields stay out of sync. The fallback is not yet proven: see open point O1. |
| A5 | We write to Salesforce as one fixed integration user. We store that actor as `sync-service`. A webhook with `changedBy = sync-service` is our own write and is not written back to the portal. | It is the simplest way to stop echoes (section 9). | We need another echo check, for example a sync ID sent with every write. See also open point O4. |
| A8 | The portal is ours to change: its save path writes the edit and an outbox row in one Postgres transaction. The portal and the sync service use the same Postgres database. | This is the only way to be sure no saved edit is missing from the queue. | If the portal cannot be changed, outbox rows must be created by a database trigger on the portal tables. If it is a different database, the one-transaction guarantee is lost and a missed edit needs the reconcile job (section 10). |
| A9 | Portal IDs and Salesforce IDs stay different. We keep our own mapping table `portalId <-> salesforceId`. After a create, the ID Salesforce returns is written to it. A webhook that creates a record is stored once, because `salesforceId` is unique in the mapping table. | A shared key would need a new field in Salesforce, and the brief says Salesforce cannot be changed. | A lost reply to a create leaves us not knowing the new ID. See A10. |
| A10 | If the reply to a create is lost, the outbox row is marked `unknown`. Before any retry we ask Salesforce whether a record created by `sync-service` in that time window has matching fields. If it exists, its ID goes into the mapping table. If not, the create is retried. This applies to creates only. An update is simply repeated, because writing the same value again changes nothing. | We cannot delete Salesforce records (out of scope), so a duplicate would stay for ever. | Depends on A4 (the query works) and A5 (we write as `sync-service`). The extra queries count against the 90/s budget. If either assumption fails, a lost create can only be retried blindly and may duplicate. See open point O5. |

### What decides which edit is current

| # | Assumption | Reason | If wrong |
|---|------------|--------|----------|
| A6 | Time decides. Webhook: `occurredAt`. Portal edit: `receivedAt`, the server time at which the edit is saved, stamped in the same Postgres transaction as the save (never when the worker sends it). | Both sides must be compared by one thing. A version number cannot be compared with a Salesforce time. Stamping at save time keeps an edit made before an outage older than a Salesforce edit made during it. | If the two clocks differ, an older edit can beat a newer one inside that gap. See open point O2. |
| A7 | Two portal users, same field: the later `receivedAt` is the current value, both edits stay in history, only the current value is sent. The earlier user's edit is overwritten, and the field is flagged on the next read so they can see it. | It follows from A6: one current value plus history. A version check that rejects the second save would need an "expected old value" in the portal API, which the brief does not give. | If users must never lose an edit silently, the portal API has to carry the old value and reject stale saves. |
| A11 | If a Salesforce edit and a portal edit have exactly the same time, Salesforce wins. The rule is fixed, so both systems end with the same value. | If the portal value won a tie, we would write it to Salesforce and overwrite a Salesforce user's edit. If Salesforce wins, we only update the portal and nothing is sent back. The brief does not say Salesforce is the master. This is the author's choice. | Any fixed rule keeps both sides equal. Only which side wins would change. Comparing edit IDs was rejected: a portal edit ID and a Salesforce `eventId` cannot be compared with each other. |
| A12 | Edits are compared by their raw times: the later time wins, and an exact tie goes to Salesforce (A11). There is no allowance for a difference between the two clocks. We assume both servers are kept in time by NTP, so the difference is small. The difference is watched as a metric (section 11). | A fixed allowance (for example 2 s added to Salesforce times) would be a guess without evidence, and it would make a really newer edit lose. A "tie window" was also rejected: it is not transitive (a ties with b, b ties with c, but a does not tie with c). | Two edits closer in time than the clock difference can be put in the wrong order. The bigger the difference, the more edits are affected. If the metric shows a large difference, an allowance has to be added. |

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
- **O6. Our write can overwrite a newer Salesforce edit.** We cannot see Salesforce's current value before we send a portal edit, and Salesforce applies a write when it receives it. Example: Salesforce edit at 10:00:05, portal edit at 10:00:00, and we send the portal edit at 10:00:08 before the 10:00:05 webhook has reached us. Salesforce now holds the portal value. When the webhook arrives our rule says Salesforce wins and the portal takes the Salesforce value, but Salesforce itself holds the portal value, so the two sides differ. Not decided. To settle in section 7.
- **O7. When `lastSalesforceValue` changes.** Draft by Claude, not decided: (a) on every webhook value for that field, even when that change lost the ordering, because it tells us what Salesforce holds; (b) when a write of ours to Salesforce is confirmed, because its echo is dropped (A5). O6 shows it can still be wrong: after our write overwrites a newer Salesforce edit, we believe Salesforce holds the value from the webhook while it holds ours. To settle in sections 5 and 7.
- **O3. Sharing the 30/s.** The 30 req/s left after live traffic is shared by the backlog drain and the reconcile job. The split is not decided (section 10).
- **O4. Echo hole.** If Salesforce automation changes another field because of our write, that webhook may also say `changedBy = sync-service` and be dropped as an echo although it is a real change. Not in the brief whether this can happen. To test in section 9.
- **O5. Matching after a lost create (A10).** Two `unknown` creates with identical fields in the same time window cannot be told apart by fields. One found record could be linked to the wrong portal ID, and later updates of the two portal records would go to the wrong Salesforce records. Rule to write in section 6: one found record is linked to at most one `unknown` row, taken in the order the creates were attempted (not proven correct). Whether the webhook of a created record can help match it (it carries the Salesforce ID and `changedBy = sync-service`) is to be checked in section 9.

## 2. Systems and interfaces

```
Salesforce --- HTTPS webhook ---> [endpoint] --- insert --> Postgres: inbox
                                                                |
Portal app --- one transaction: edit + receivedAt + outbox row -> Postgres: records, history, outbox
                                                                |
                                                          [sync worker]
Salesforce <--- HTTPS record API (create, update), at most 90/s --- [sync worker]
```

Two processes, one codebase: the **endpoint** and the **sync worker**. The only thing between them is rows in Postgres.

| Who | Calls whom | How | Notes |
|-----|-----------|-----|-------|
| Salesforce | endpoint | HTTPS webhook | Only the endpoint is reachable from outside. |
| Endpoint | Postgres | insert into inbox, then ack | Checks the payload shape only. No other logic. A repeated `eventId` is ignored by a unique key. |
| Portal app | Postgres | one transaction | Saves the edit, `receivedAt`, history and an outbox row together (A8). |
| Sync worker | Postgres | reads inbox and outbox | Applies the ordering rule (section 5). |
| Sync worker | Salesforce | HTTPS record API | Outbound calls only. Salesforce login is out of scope; we assume the worker holds a valid session. |

**Why two processes.** The endpoint must ack quickly and keep accepting webhooks even while Salesforce is slow. The worker is limited to 90 req/s and must stop on a 429. If they were one process, a slow drain would slow the acks, and one crash would stop both.

**Why Postgres rows and not a separate queue.** A queue in another store would need two writes (edit and queue entry) with no common transaction, so a crash between them loses a change. With rows in the same database, one transaction covers both, and a restart loses nothing. It also avoids a new component.

**What crosses between the processes.**

| Direction | Row | Fields |
|-----------|-----|--------|
| Inbound (Salesforce to portal) | inbox | `eventId` (unique), `recordId`, `objectType`, changed fields with their values, `occurredAt`, `changedBy` |
| Outbound (portal to Salesforce) | outbox | `recordId`, `objectType`, changed fields with their values, `receivedAt`, actor (`editedBy`) |

Section 4 adds the columns for status and attempts.

**The worker has two separate loops**, one for the outbox and one for the inbox. They must not wait for each other: a 429 or an outage on the outbound side must never delay applying inbound events, or the 30 s limit breaks. The worker looks for new rows at least once a second (assumption; a shorter wait costs more database reads, a longer one eats into the 30 s).

## 3. Subproblems in build order

Riskiest first (the author chose same-field ordering as the riskiest part). No extra components: no broker, no cache, no scheduler. The reconcile job after an outage is a mode of the worker.

| # | Subproblem | Why in this place | Done when |
|---|-----------|-------------------|-----------|
| 1 | Ordering and conflict rule (sections 5, 7, 8) | Riskiest: a wrong rule damages data silently. Duplicate and out-of-order handling rest on it. | A pure function with timestamped tests: edits to different fields both survive; same field gives one current value plus history; a duplicate does nothing; an older event after a newer one does not win. |
| 2 | Outbound worker, rate cap and drain (sections 6, 10) | Second riskiest: the drain arithmetic does not close by itself (720 min). Needs the outbox and the 90/s cap. | At most 90/s; a 429 slows it and keeps the work; pending rows survive a restart. |
| 3 | Loop prevention (section 9) | Needs outbound writes to carry the `sync-service` actor (A5). | Our own write coming back as a webhook is not written to the portal again. |
| 4 | Inbound apply loop and the reconcile job (sections 5, 10) | Uses the rule from step 1. The reconcile job depends on A4 and is the least certain. | Inbox rows are applied in order; after an outage, changed records are compared and missed changes applied. |
| 5 | Endpoint | Last: it only validates and inserts, so it carries the least risk. | Valid webhook is stored and acked fast; a repeated `eventId` is stored once. |

Every step is tested before the next starts. Steps 1 to 4 can be tested without the endpoint by inserting rows directly.

## 4. Data stored

All tables are in the one Postgres database (A8).

| Table | What it holds | Columns |
|-------|---------------|---------|
| `customer` | Current values the portal reads. | `portalId`, `name`, `status`, `owner` |
| `contact` | Current values the portal reads. | `portalId`, `fullName`, `phone`, `email`, `city`, `owner`, `customerPortalId` |
| `field_version` | For each record and field, which edit made the current value current. Needed by the ordering rule (section 5). | `portalId`, `field`, `eventTime`, `source` (`portal` or `salesforce`), `actor`, `lastSalesforceValue` (A3). Key: `portalId` + `field`. |
| `history` | One row per field change, including changes that lost (A6, A7). Never updated, never deleted. | see below |
| `id_map` | `portalId <-> salesforceId` (A9). | `portalId`, `salesforceId`, `objectType`. Both IDs are unique. |
| `inbox` | Webhooks as received, one row each. | `eventId` (unique), `salesforceId`, `objectType`, `changedFields` (with values), `occurredAt`, `changedBy`, `storedAt`, `status` (`new`, `applied`, `ignored`), `appliedAt` |
| `outbox` | Calls waiting to go to Salesforce. | `outboxId`, `portalId`, `objectType`, `operation` (`create` or `update`), `changedFields` (with values), `receivedAt`, `actor`, `status` (`pending`, `sent`, `unknown`), `attempts`, `nextAttemptAt` |

`status = unknown` is the lost-reply case of a create (A10).

### The history table

One row per field change (author's decision). Columns: `portalId`, `field`, `newValue`, `previousValueSeen`, `actor`, `source`, `eventTime`, `storedAt`, `outcome`, `eventKey`.

- **`previousValueSeen`** is the value we had for that field at the moment we applied the change. It is not the value that was current at the event's own time. If an older event arrives late, it is stored with the value we had then, and rows already stored are not changed. This is a record of what we saw, and nothing more.
- **`outcome`** is `applied` (the change became the current value) or `superseded` (a later change was already current, so this one lost). A lost change stays in history, because losing a change is losing history.
- **`eventTime`** is when the edit happened: `occurredAt` for Salesforce, `receivedAt` for the portal. **`storedAt`** is when we stored the row. They differ for late events.
- **`eventKey`** (added by Claude, not in the author's list) is the `eventId` of a webhook, or an edit ID for a portal save, together with the field. It is unique. It makes a duplicate impossible even after old inbox rows are removed.

Echo events (A5) are dropped before history. Whether they get an inbox row with a status of their own is settled in section 9.

### Size

The brief gives 5 million records and nothing else. The rest is assumed.

| Assumption | Value |
|------------|-------|
| Split of the 5,000,000 records | 1,000,000 customers, 4,000,000 contacts (not in the brief) |
| Fields changed per edit, on average | 1.5 |
| Bytes per row, including indexes | rough estimates, shown below |

| Table | Rows | Bytes per row | Size |
|-------|------|---------------|------|
| `customer` + `contact` | 5,000,000 | about 200 | about 1 GB |
| `id_map` | 5,000,000 | about 100 | about 0.5 GB |
| `field_version` | 1,000,000 x 3 + 4,000,000 x 6 = 27,000,000 | about 150 (it now also holds `lastSalesforceValue`) | about 4.1 GB |
| Live data | | | about 5.6 GB |
| `outbox` after a 6 h outage at peak (A1) | 1,296,000 | about 300 | about 0.4 GB |

History grows for ever. Quiet hour: 5/s x 86,400 s = 432,000 edits a day, x 1.5 = 648,000 rows, about 0.1 GB a day. Worst case, peak all day: 150/s x 86,400 s = 12,960,000 edits, x 1.5 = 19,440,000 rows, about 2.9 GB a day (150 bytes a row). Real use is between the two. One Postgres handles this size. If the worst case were real, `history` would be split by month so old months can be moved, which does not change how the design works.

Old `inbox` rows may be removed after a retention time (assumed 7 days). Duplicate webhooks are still safe after that because of `eventKey`.
