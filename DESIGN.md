# Two-way sync: Salesforce and the finance/CS portal (Postgres)

Status: work in progress. Sections 1 to 12 are written and were reviewed by the author. The fixes from the interviewer review (step 7) are in: contact-to-customer wait (6.2), record lock before the time is read (6.1), first load (A17), inbound lanes (10.11), wording of "two services". The last question of that review, why 90/s and not 100/s, was answered by the author (A2). No second review pass and no code were done, by the author's choice.

## 1. Assumptions and questions

The brief does not give most of the numbers or Salesforce behaviours below. Every row is an
assumption made by the author, not a fact about Salesforce. "If wrong" says what in the design would change.

### Numbers

| # | Assumption | Reason | If wrong |
|---|------------|--------|----------|
| A1 | Peak 150 edits/s: 60 from the portal, 90 from Salesforce. Quiet hour 5/s. Peak is assumed to last the whole 6 h outage (worst case). | A low number (20 portal / 30 Salesforce) would hide the drain problem. | Backlog and drain time scale with the portal rate. At 20/s portal: backlog 432,000, drain at 70/s is about 103 min. At 80/s portal: backlog 1,728,000, drain at 10/s is 48 h. At 90/s portal or more, the backlog never drains. |
| A2 | We send Salesforce at most 90 req/s. The other 10/s is kept for retries and for slowing down after a 429. | The 100/s limit includes retries, so running at 100 breaks it on the first retry. The brief says to slow down when told and keep the work, so we must never go above the limit. 10/s is kept for retries and 429 answers, and the rest (90 minus live traffic) goes to the drain. The brief also says to drain as fast as the limit allows. Running at 90 is slower than running at 100 (k = 3: 240 min instead of 180 min for the backlog rows, without the repair lane). The author accepts this for safety. | Drain rate is 90 minus the live portal rate: 90 - 60 = 30/s. Backlog 60 x 21,600 = 1,296,000 calls, drain 43,200 s = 720 min (12 h). This is longer than the 6 h outage, so the design must shrink the backlog (merging, see section 10). Whether merging helps depends on how many edits hit the same record, which is not yet known. |

### Behaviour of the two systems

| # | Assumption | Reason | If wrong |
|---|------------|--------|----------|
| A3 | A webhook carries only the fields that changed (`changedFields`), not the whole record. | Conflicts are decided per field. A full record would carry an old value of a field that the other side changed meanwhile, and overwrite it. | If a full record arrives, compare each field with `lastSalesforceValue` (the last value we know Salesforce holds, kept in `field_version`) and treat only the fields that differ as changed (section 5). Comparing with our own current value was rejected: a newer portal edit that Salesforce has not received yet would look like a change on the Salesforce side, and the old value would overwrite it. If Salesforce can never send a partial change, every webhook costs one read of `field_version`. When `lastSalesforceValue` is updated: section 6.7. |
| A4 | Salesforce lets us query records modified since a given time. | Without it, a missed webhook can only be found by scanning all 5,000,000 records: 5,000,000 / 100 per s = 50,000 s, about 14 h of the whole budget. | Missed webhooks cannot be recovered cheaply and some fields stay out of sync. The fallback is not yet proven: see open point O1. |
| A5 | We write to Salesforce as one fixed integration user. We store that actor as `sync-service`. A webhook is our own echo only if `changedBy = sync-service` **and** it matches a write we sent: same record, same field, same value (5.2, section 9). Otherwise it is applied as a real change. | The actor alone is not enough: Salesforce automation started by our write may also run as `sync-service`, and what it changes is real. | If the integration user is not fixed, the actor test fails and every echo is applied as a real change. If Salesforce changes the value we send (O8), the match fails in the same way. A sync ID sent with every write would be another check. See also open point O4. |
| A8 | The portal is ours to change: its save path writes the edit and an outbox row in one Postgres transaction. The portal and the sync service use the same Postgres database. | This is the only way to be sure no saved edit is missing from the queue. | If the portal cannot be changed, outbox rows must be created by a database trigger on the portal tables. If it is a different database, the one-transaction guarantee is lost and a missed edit needs the reconcile job (section 10). |
| A9 | Portal IDs and Salesforce IDs stay different. We keep our own mapping table `portalId <-> salesforceId`. After a create, the ID Salesforce returns is written to it. A webhook that creates a record is stored once, because `salesforceId` is unique in the mapping table. | A shared key would need a new field in Salesforce, and the brief says Salesforce cannot be changed. | A lost reply to a create leaves us not knowing the new ID. See A10. |
| A10 | If the reply to a create is lost, the outbox row is marked `unknown`. Before any retry we ask Salesforce whether a record created by `sync-service` in that time window has matching fields. If it exists, its ID goes into the mapping table. If not, the create is retried. This applies to creates only. An update is simply repeated, because writing the same value again changes nothing. | We cannot delete Salesforce records (out of scope), so a duplicate would stay for ever. | Depends on A4 (the query works) and A5 (we write as `sync-service`). The extra queries count against the 90/s budget. If either assumption fails, a lost create can only be retried blindly and may duplicate. See open point O5. |

### What decides which edit is current

| # | Assumption | Reason | If wrong |
|---|------------|--------|----------|
| A6 | Time decides. Webhook: `occurredAt`. Portal edit: `receivedAt`, the Postgres clock time taken in the same transaction as the save, after the lock of the record (6.1), never when the worker sends it. | Both sides must be compared by one thing. A version number cannot be compared with a Salesforce time. Stamping at save time keeps an edit made before an outage older than a Salesforce edit made during it. | If the two clocks differ, an older edit can beat a newer one inside that gap. See open point O2. |
| A7 | Two portal users, same field: the later `receivedAt` is the current value, both edits stay in history, only the current value is sent. The earlier user's edit is overwritten, and the field is flagged on the next read so they can see it. | It follows from A6: one current value plus history. A version check that rejects the second save would need an "expected old value" in the portal API, which the brief does not give. | If users must never lose an edit silently, the portal API has to carry the old value and reject stale saves. |
| A11 | If a Salesforce edit and a portal edit have exactly the same time, Salesforce wins. The rule is fixed, so both systems end with the same value. | If the portal value won a tie, we would write it to Salesforce and overwrite a Salesforce user's edit. If Salesforce wins, we update the portal; a correction write goes back only when our own write had already reached Salesforce (6.6). The brief does not say Salesforce is the master. This is the author's choice. | Any fixed rule keeps both sides equal. Only which side wins would change. Comparing edit IDs was rejected: a portal edit ID and a Salesforce `eventId` cannot be compared with each other. |
| A12 | Edits are compared by their raw times: the later time wins, and an exact tie goes to Salesforce (A11). There is no allowance for a difference between the two clocks. We assume both servers are kept in time by NTP, so the difference is small. The difference is watched as a metric (section 11). | A fixed allowance (for example 2 s added to Salesforce times) would be a guess without evidence, and it would make a really newer edit lose. A "tie window" was also rejected: it is not transitive (a ties with b, b ties with c, but a does not tie with c). | Two edits closer in time than the clock difference can be put in the wrong order. The bigger the difference, the more edits are affected. If the metric shows a large difference, an allowance has to be added. |
| A13 | A webhook for a record we do not know is a create only if its `changedFields` lists every field of that object (3 for a customer, 6 for a contact, blank ones included). | The webhook has no create or update flag in the brief. This is the only way to tell a create from an update that arrived before its create. | If a create lists only its non-blank fields, it looks like an update of an unknown record. It then waits until the limits in section 5 fire, and the reconcile read fetches the record. |
| A14 | A duplicated webhook has the same `eventId` as the original. | The brief says webhooks may be duplicated and gives an `eventId`; we take it as the key for that. | If a duplicate came with a new `eventId`, the unique key would not stop it. Applying it again still changes nothing: same field, same time, same value is `superseded` (5.3). The cost is one extra `history` row (8.1). |
| A15 | One Salesforce query for records modified since a given time returns up to N = 200 records per request, each with all its fields and a last-modified time. | Needed for the reconcile job (10.6) and for the fallback scan (10.9). The brief does not say how many records a request can return. N is the author's assumption, to be confirmed. | The cost of both is per request. If N is 1, the reconcile job after an outage takes hours and the scan does not fit a quiet hour. See 10.8 and 10.9. |
| A16 | In an outage, the pending edits of the portal (and the missed edits of Salesforce) hit on average k = 3 edits per record that is edited at all. The author's reason: people change the same record again and again. | Merging pending edits of one record into one call (10.4) only saves what is repeated. k = 3 is the headline number of 10.8; the table there shows other values. To be confirmed by the author. | If every edit is on a different record (k = 1), merging saves nothing and the drain takes 725 min (10.8). |
| A17 | At go-live both systems already hold the same records, and we are given the matching of the two sets of IDs (`id_map`). `field_version` is filled from the current values: `lastSalesforceValue` is the value, `eventTime` is the last-modified time of the record. | The brief gives no common key to match existing records, so we cannot build the matching ourselves. | If we had to read every Salesforce record: 5,000,000 / N requests. At N = 200 that is 25,000, about 5 minutes at the quiet-hour spare of 88/s. At N = 1 it is 5,000,000, about 16 hours. Matching the existing records is a separate task and is not designed here (section 12). |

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

- **O1. Fallback for A4.** The idea of a full compare scan in a quiet hour does not fit: about 14 h at 100 req/s. It would only work if one request can read many records, which the brief does not say. With the numbers of 10.9: the scan fits one quiet hour only if one request returns at least 35 records (A15); otherwise it runs over several nights.
- **O8. Lost-create matching assumes Salesforce stores values as we sent them.** If Salesforce changes a value (for example the format of a phone number), the lookup in 6.5 finds no match and the create is sent again: a duplicate. Not in the brief. The safety net in 6.5 (step 7) would call a person.
- **O3. Sharing the 30/s.** The 30 req/s left after live traffic is shared by the backlog drain and the reconcile job. The split is proposed in 10.7 (a repair lane with priority, at most 10/s). The author has not confirmed it.
- **O4. Automation that writes the same value (weakness of the echo rule).** If Salesforce automation writes exactly the value we just sent, to the same field, as `sync-service`, it looks like our echo and is dropped. The author considers this rare. It is mostly harmless: the portal already holds that value, because we sent it. What is lost is one `history` row for the Salesforce-side change. Whether such automation exists is not in the brief. To describe in section 9.
- **O5. Matching after a lost create (A10).** Two `unknown` creates with identical fields in the same time window cannot be told apart by fields. One found record could be linked to the wrong portal ID, and later updates of the two portal records would go to the wrong Salesforce records. Rule (6.5, 9.3): one found record is linked to at most one `unknown` row, taken in the order the creates were attempted (not proven correct). The webhook of the new record now links it early (9.3), but two creates with identical fields stay ambiguous.

## 2. Systems and interfaces

```
Salesforce --- HTTPS webhook ---> [endpoint] --- insert --> Postgres: inbox
                                                                |
Portal app --- one transaction: edit + receivedAt + outbox row -> Postgres: records, history, outbox
                                                                |
                                                          [sync worker]
Salesforce <--- HTTPS record API (create, update), at most 90/s --- [sync worker]
```

**Two services, one repository:** the **endpoint** and the **sync worker**. They run as separate processes and are started and restarted separately. The only thing between them is rows in Postgres.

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
| `field_version` | For each record and field, which edit made the current value current. Needed by the ordering rule (section 5). | `portalId`, `field`, `eventTime`, `source` (`portal` or `salesforce`), `actor`, `lastSalesforceValue` and `lastSalesforceTime` (A3, 6.7). Key: `portalId` + `field`. |
| `history` | One row per field change, including changes that lost (A6, A7). Never updated, never deleted. | see below |
| `id_map` | `portalId <-> salesforceId` (A9). | `portalId`, `salesforceId`, `objectType`. Both IDs are unique. |
| `inbox` | Webhooks as received, one row each. | `eventId` (unique), `salesforceId`, `objectType`, `changedFields` (with values), `occurredAt`, `changedBy`, `storedAt`, `status` (`new`, `waiting`, `applied`, `ignored`), `waitingSince`, `nextAttemptAt`, `appliedAt` |
| `outbox` | Calls waiting to go to Salesforce. | `outboxId`, `portalId`, `objectType`, `operation` (`create` or `update`), `kind` (`edit` or `correction`, 6.6), `changedFields` (with values), `receivedAt`, `actor`, `status` (`pending`, `sent`, `unknown`, `failed`, `cancelled`), `attempts`, `attemptedAt`, `nextAttemptAt`, `sentAt`, `echoSeenAt` (5.2), `lastError` |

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

Old `inbox` rows may be removed after a retention time (assumed 7 days). Duplicate webhooks are still safe after that because of `eventKey`. `outbox` rows with status `sent` are also kept 7 days (assumption), because the echo check (5.2) matches webhooks against them. A webhook that arrives late after an outage still has an `occurredAt` close to our `sentAt`, so 7 days is far more than needed.

## 5. Inbound path (Salesforce to portal)

### 5.1 Endpoint

1. A webhook arrives over HTTPS. The endpoint checks that `eventId`, `recordId`, `objectType`, `occurredAt`, `changedBy` and `changedFields` are all present. If not, it answers with a 4xx error and stores nothing.
2. It inserts one `inbox` row with status `new`. If the `eventId` is already there, the insert is skipped and the endpoint still answers success. The duplicate has been handled.
3. If the database insert fails, it answers 5xx. What Salesforce does with a 5xx is not in the brief; we assume it may send the webhook again, and a webhook that never comes is covered by the reconcile job (section 10).

The endpoint does nothing else. No ordering, no lookups.

### 5.2 Worker: apply loop

The inbox loop (section 2) looks for rows that are `new`, or `waiting` with `nextAttemptAt` in the past, at least once a second. Rows whose `occurredAt` is at most 30 s old go first (10.11). It takes a batch (assumed 100 rows) with `FOR UPDATE SKIP LOCKED`, so two worker processes never take the same row. Each row is applied in one transaction. Within it, a Postgres advisory lock on the record stops two events for the same record from being applied at the same time. A portal save (6.1) takes the same lock, so a save and an apply of one record never overlap. The order of rows in a batch does not matter for the result, because every field is judged by its own time (5.3).

For one row:

1. **Echo check, field by field.** Only if `changedBy` is `sync-service`. A field is our echo if it matches a write we sent: an `outbox` row with status `sent` (or still in flight; the apply waits for the row lock, as in 6.6) for the same record, whose `changedFields` has the same field with the same value, whose `echoSeenAt` is empty, and with `occurredAt` between `sentAt` minus 2 s and `sentAt` plus 60 s (assumption). A match sets `echoSeenAt`, so one write explains only one webhook, and the field is dropped. The fields that do not match are applied as real changes in the next steps. If all fields were dropped, the row is marked `ignored` and nothing else happens. A `sync-service` webhook that matches nothing is a real change. For a record that is not in `id_map` yet, the create-echo check of 9.3 runs first, so the echo of one of our creates is never stored as a new portal record. More in section 9 (weakness: O4).
2. **Find the record.** Look up `salesforceId` in `id_map`.
   - Known: go on.
   - Unknown and `changedFields` lists every field of the object (A13): it is a **create**. Insert the portal record, one `field_version` row per field, one `history` row per field (`previousValueSeen` empty, outcome `applied`), and the `id_map` row. `salesforceId` is unique in `id_map`, so a second worker cannot create it twice.
   - Unknown and not a full set: the row becomes `waiting` (5.5).
3. **Contact only.** The `customer` field holds a Salesforce ID. Translate it with `id_map`. If that customer is unknown, the row becomes `waiting`.
4. **Full record or not.** If `changedFields` lists every field of the object and the record is known, the event may be a full record (A3). For each field, compare the value with `lastSalesforceValue`. A field with the same value is dropped as not changed. If the event lists fewer fields, all of them count as changed.
5. **Each changed field is judged on its own** (5.3).
6. Mark the row `applied` and commit. If anything fails, the transaction is rolled back, the row stays as it was, and it is tried again in the next pass.

An applied Salesforce change creates no `outbox` row, with one exception: if it won against a portal change that was already sent, a correction write is added (6.6).

### 5.3 The ordering rule, per field

For one field with new value `v` and time `t = occurredAt`, compare with the `field_version` row (time `e`, source `s`):

| Case | Result |
|------|--------|
| `t` is later than `e` | **applied** |
| `t` equals `e` and `s` is `portal` | **applied** (A11: Salesforce wins a tie) |
| `t` equals `e` and `s` is `salesforce` | **superseded**: the stored change stays. Two Salesforce edits at the same instant cannot be ordered; this is a known limit. |
| `t` is earlier than `e` | **superseded** |

- **Applied:** the column in `customer` or `contact` gets `v`. `field_version` gets `eventTime = t`, `source = salesforce`, `actor = changedBy`. `lastSalesforceValue` and `lastSalesforceTime` are set as in 6.7. One `history` row with outcome `applied` and `previousValueSeen` = the value we had.
- **Superseded:** the column does not change. One `history` row with outcome `superseded`. `lastSalesforceValue` and `lastSalesforceTime` are set as in 6.7, because the event still tells us what Salesforce holds. They are not changed blindly: a late old event must not set them back (6.7).

A change that was `applied` and later replaced by a newer one keeps its `applied` row. `superseded` only means "never became current".

If the `history` insert for a field hits an existing `eventKey`, that field was already handled. Skip it and change nothing, including `lastSalesforceValue` and `lastSalesforceTime` (section 8).

### 5.4 Scenarios (timestamps in one day, `hh:mm:ss`)

| # | Events | Result |
|---|--------|--------|
| 1 | Portal sets phone at 10:00:00. Salesforce sets email at 10:00:03. | Both survive: different fields. |
| 2 | Portal sets phone at 10:00:05. A Salesforce phone change with `occurredAt` 10:00:03 reaches us at 10:00:08. | The portal phone stays. The Salesforce row is `superseded`. |
| 3 | Portal sets phone at 10:00:05. A Salesforce phone change with `occurredAt` 10:00:05. | Tie: Salesforce wins. The portal phone is replaced, and the portal edit stays in history as `applied`. |
| 4 | `lastSalesforceValue` of email is `a@old`. Portal sets email to `b@new` at 10:01:00, not yet in Salesforce. At 10:02:00 Salesforce changes phone and sends the full record, with email `a@old`. | Email equals `lastSalesforceValue`, so it is not changed. The portal email stays `b@new`. Only phone changes. |
| 5 | Salesforce creates customer C (full field set) at 10:00:00 and changes its status at 10:00:02. The status webhook arrives first. | The status row waits. When the create is applied, the waiting row is tried again at once and applied. |

Duplicates and the full set of out-of-order cases are in section 8.

### 5.5 The `waiting` rule and its limits

A row waits when it needs a record that is not there yet (an update before its create, or a contact before its customer). It is tried again every 5 seconds. When the missing record is created, its waiting rows are tried again at once. A row is never dropped.

| Waiting time | What happens |
|--------------|--------------|
| 30 s | Counted in the metric "waiting longer than 30 s" (section 11). This is already past the 30 s target. |
| 5 min | The reconcile job is asked to read the missing record from Salesforce. This costs one read from the 30/s that are left (A2, O3). A single read of a record is not in the brief; it is the same kind of assumption as A4. |
| 15 min | A person is called. The row stays `waiting`. |
| More than 1,000 waiting rows at once | A person is called, even if no single row is old. It means create webhooks are not arriving. |

All of these numbers are the author's assumptions, not from the brief.

### 5.6 Time budget on our side

Endpoint ack, then up to 1 s until the worker polls, then one transaction. A transaction of a few statements is assumed to take about 10 ms, so one applier handles about 100 rows/s. The Salesforce peak is 90 events/s (A1), so we run 4 appliers for room. The time Salesforce takes to deliver a webhook is not ours and not in the brief. There was no load test (out of scope); these are estimates.

## 6. Outbound path (portal to Salesforce)

Draft for review. All the numbers in 6.9 are assumptions of the author.

### 6.1 Portal save

One Postgres transaction (A8):

1. The transaction first takes the advisory lock of the record, the same lock the apply loop uses (5.2). Only then is `receivedAt` read, from the clock of Postgres (`clock_timestamp()`), not from the clock of a portal app server (several app servers can have different clocks). Because the lock comes first, saves of one record are stamped in the order in which they get the lock, and a save never judges against a `field_version` row that another save is about to change (A6).
2. Every field in `changedFields` is judged with the rule of 5.3, with source `portal`: the later time wins, and an exact tie with a Salesforce change is lost by the portal (A11). A field that loses gets a `history` row `superseded` and goes no further.
3. A field that wins: the column is updated, `field_version` gets `eventTime = receivedAt`, `source = portal`, `actor = editedBy`, and `history` gets a row `applied` with `previousValueSeen`.
4. If at least one field won, the winning fields are merged into the record's `pending` row of kind `edit` if there is one that is not in flight (10.4). Otherwise one `outbox` row is written: `operation` is `update` (or `create` for a new record), with only the winning fields and their values, `receivedAt`, the actor `editedBy`, and status `pending`.

If the transaction fails, nothing is saved. An edit can never exist without its outbox row. Two portal users on one field: A7.

### 6.2 The sender

- **One sender at a time.** The outbound loop runs under a Postgres advisory lock. A second worker waits and takes over if the first stops. Reason: a rate limit kept per process would add up to more than 90/s with two senders.
- **One token bucket of 90/s** (A2). Every request to Salesforce takes a token: updates, creates, the lookups of 6.5 and the reconcile reads. Live sends take tokens first. What is left goes to the lookups and the reconcile job (split: O3).
- **Order.** Rows are taken by `receivedAt`. Only one call per record is in flight. The next row of the same record waits for the answer, because two calls for one record sent together can swap in Salesforce. A row for a record whose create is still `pending` or `unknown` waits too (it needs the Salesforce ID). **A row that refers to another record waits for it too.** A contact's `customer` value is a portal ID. At send time it is translated into the Salesforce ID with `id_map`. If the customer has no Salesforce ID yet (its create is `pending`, in flight or `unknown`), the contact row waits. If the customer's row is `failed`, the contact row keeps waiting and is counted as an alarm (11.4 b). Example: the portal creates customer C at 10:00:00 and contact K (customer C) at 10:00:01. C is sent at 10:00:01.2 and the reply comes at 10:00:01.5, so `id_map` has C. K is sent at 10:00:01.5 or later, with the Salesforce ID of C. Different records go in parallel, up to 100 calls in flight (6.9). One record is limited to one call at a time, so a record with many pending rows drains at about 1 / reply time (about 3 calls/s); merging (section 10) matters most for such records.
- **Merging.** A record has at most one `pending` row of kind `edit`. New edits are merged into it when they are saved (6.1, 10.4). A row that is in flight is never changed.
- **Live first.** Rows whose newest edit is at most 30 s old go before older rows (10.5).
- **On success (2xx).** The row becomes `sent` with `sentAt`. For a create, the ID in the reply goes into `id_map` in the same transaction. `lastSalesforceValue` and `lastSalesforceTime` of the sent fields are updated as in 6.7.

### 6.3 The 429 rule

Salesforce says "slow down". The work is not lost: the row stays `pending` on disk.

1. Stop all sending for the time Salesforce asks for. If the answer gives no time, stop for 1 s. (That the answer may carry a wait time is an assumption; the brief only says to slow down when told.)
2. Restart at half the rate (45/s) and raise it by 5/s every second without a 429, until 90/s again.
3. The 429 request itself counted against the 100/s limit. That is what the 10/s kept free in A2 is for.
4. Rows that got the 429 are not failures. `attempts` is not counted against them.

### 6.4 Other errors

| Situation | Update | Create |
|-----------|--------|--------|
| No reply, timeout, connection lost, or 5xx | Back to `pending`, tried again after 1 s, 2 s, 4 s and so on, at most 60 s. A repeat is safe: the same value written again changes nothing. | `unknown`, see 6.5. Never repeated blindly. |
| 4xx other than 429 (Salesforce refuses the data) | `failed`, `lastError` kept, a person is called. Not repeated. The portal keeps its value, so the two sides differ until a person acts. | Same. |
| 5 failures in a row within 10 s | Salesforce is treated as down. Sending stops, one probe call every 10 s, and sending starts again when a probe works. Rows stay `pending` on disk. More in section 10. | Same. |
| Login rejected | Out of scope (Salesforce login). Sending stops and a person is called. | Same. |

### 6.5 Create with a lost reply (A10)

1. A create gets no reply. The row becomes `unknown` and `attemptedAt` is kept.
2. Nothing else is sent for that record, and no retry is made.
3. At least 30 s after `attemptedAt` (so a slow create has time to land; assumption), the worker asks Salesforce for records of that object type created by `sync-service` since `attemptedAt` minus 60 s (assumption). One lookup serves all `unknown` rows of that object type.
4. Each `unknown` row, in the order of `attemptedAt`, is matched to a found record that has the same values in all its fields and is not yet in `id_map`. A found record is linked to at most one row (O5). A match writes `id_map` and the row becomes `sent`.
5. No match: the row becomes `pending` and the create is sent again.
6. If Salesforce cannot be reached, the row stays `unknown`. Still no blind retry.
7. Safety net: if the reconcile job finds a record created by `sync-service` that is not in `id_map`, a person is called. It means a duplicate was made.

Lookups use the same 90/s bucket and depend on A4 and A5. If the webhook of the new record arrives first, it links the record without the lookup (9.3).

### 6.6 Our write overwrites a newer Salesforce edit: the correction write

**The problem.** We cannot see the Salesforce value before we write. Example: Salesforce edit at 10:00:05, portal edit at 10:00:00, and we send the portal edit at 10:00:08, before the 10:00:05 webhook has reached us. Salesforce now holds the portal value. When the webhook arrives, the rule says Salesforce wins (its time is later), and the portal takes the Salesforce value. Without a fix the two sides end different, with no error.

**The rule (author's decision).** When a Salesforce change wins over a portal change for a field (5.3), look at the `outbox` row of that portal change (only rows with `kind = edit`; a correction row is never looked at, so a correction can never start a loop, even if its echo is not recognised):

| State of the portal change | What happens |
|----------------------------|--------------|
| Still `pending` | The field is taken out of the outbox row. If the row has no fields left, it becomes `cancelled`. Nothing is sent. |
| Already sent, and `sentAt` is not earlier than the Salesforce `occurredAt` minus 2 s | A **correction write** is added to the outbox: the winning Salesforce value, `kind = correction`, actor `sync-service`. It goes out like any other row (6.2). |
| Already sent, and `sentAt` is more than 2 s before the Salesforce `occurredAt` | Nothing. Our write reached Salesforce before the Salesforce edit, so Salesforce holds its own value. |

- `sentAt` is the time the call was started. The 2 s allows for the time a call takes to arrive (assumption). If it is too small, a correction is missed; if it is too large, an unneeded correction is sent, and that is harmless because the same value is written again.
- If a call for that row is in flight, the apply transaction waits for the lock on the row, then sees `sent` and decides.
- The portal change keeps its `history` row `applied`. It was the current value for a while.
- A correction goes through the same 90/s bucket (6.2). The echo of the correction has `changedBy = sync-service` and is dropped (A5).
- A correction can be overwritten in the same way by a newer Salesforce edit made while it is in flight. The same rule then applies again, and each round needs a new Salesforce edit, so it ends when the edits stop.
- Result: both sides hold the same value a few seconds after the late webhook.

### 6.7 When `lastSalesforceValue` changes

`field_version` keeps, for each field, the last value we know Salesforce holds (`lastSalesforceValue`) and the time of that knowledge (`lastSalesforceTime`). They change in two cases:

- when a webhook brings a value for the field, even if that change lost the ordering (5.3);
- when our write for that field gets a 2xx (6.2).

In both cases the value is replaced only if the new time is later than `lastSalesforceTime`. Time used: for a webhook, `occurredAt`; for our write, `sentAt` (the time the call was started, the same time 6.6 uses). A late old webhook (for example `occurredAt` 10:00:05 after one with 10:00:09 has been seen) therefore does not set the value back.

Why `sentAt` for our write: Salesforce applies the write somewhere between `sentAt` and the reply. The reply time would be too late and would treat a Salesforce edit made just after our write as older. `sentAt` can be a little too early; then a Salesforce edit made just before our write lands looks newer than it is. That is the case the correction write of 6.6 covers, because it uses the same `sentAt`. The clocks differ (A12): `sentAt` is our clock, `occurredAt` is Salesforce's.

Until a correction arrives, the value can be wrong for a few seconds. That is accepted.

### 6.8 Time budget

Poll at most 1 s, then send at once if a token is free. At the portal peak of 60/s there are 30 tokens left, so rows do not queue. Only a 429 pause (6.3) or an outage (section 10) makes a row wait longer than a few seconds, and then the 30 s target can be missed. That is the case in which "worst case while both are up" does not hold, and it is shown by the metrics of section 11.

### 6.9 Numbers in this section (assumptions, none from the brief)

| Number | Value |
|--------|-------|
| Reply time of Salesforce, typical | 0.3 s |
| Call timeout (no reply by then counts as a lost reply) | 10 s |
| Calls in flight, at most | 100 |
| Pause after a 429 without a given time | 1 s |
| Restart rate after a 429 | 45/s, +5/s every second |
| Backoff for an update | 1 s, doubling, at most 60 s |
| Outage detection | 5 failures in a row within 10 s, then one probe every 10 s |
| Wait before the lookup of a lost create | 30 s |
| Lookup window before `attemptedAt` | 60 s |
| Echo match window | `sentAt` minus 2 s to `sentAt` plus 60 s |

**How 90/s is reached.** The limit counts requests per second, not calls in flight. With calls in flight `N` and reply time `R`, we can send at most `N / R` requests per second.

| Reply time | Calls in flight needed for 90/s (90 x R) | Most we can send with 100 in flight (100 / R) |
|------------|------------------------------------------|-----------------------------------------------|
| 0.3 s (typical, assumed) | 27 | 333/s |
| 1 s | 90 | 100/s |
| 1.11 s | 100 | 90/s |
| 2 s | 180 | 50/s |

So 100 calls in flight is enough for 90/s as long as the reply takes up to 1.1 s. At the portal peak of 60/s the reply may take up to 1.67 s (100 / 60). Beyond that we cannot send at the rate we are allowed, and the cap has to be raised. During the drain we send 30/s, which needs only 9 calls in flight at 0.3 s. A hanging Salesforce holds every call for the timeout of 10 s, so 100 calls in flight then give only 10/s until the outage detection of 6.4 stops the sending.

## 7. Both sides change the same record

Draft for review. It adds no new rule. It shows the rules of sections 5 and 6 at work and states what must be true at the end.

**The principle.** Each field is judged alone, by time (A6, A12). Edits to different fields never compete. For one field, the later time wins, and an exact tie goes to Salesforce (A11). The loser stays in `history`.

### 7.1 Scenarios

One contact. P is a portal value and S a Salesforce value. `sent` is `sentAt`, the time we started the call. Times are `hh:mm:ss`.

| # | Timeline | Portal ends with | Salesforce ends with | Why |
|---|----------|------------------|----------------------|-----|
| 1 | Portal sets phone P at 10:00:00 (sent 10:00:01). Salesforce sets email S at 10:00:03. | phone P, email S | phone P, email S | Different fields, both survive (5.3, 6.1). |
| 2 | Portal sets phone P at 10:00:05 (sent 10:00:06). Salesforce set phone S at 10:00:03. Its webhook reaches us at 10:00:08. | P | P | Portal is later. The Salesforce change is `superseded`. Our write reached Salesforce after S, so Salesforce holds P. No correction. |
| 3 | Salesforce sets phone S at 10:00:05. Portal sets P at 10:00:00 and we send it at 10:00:08, before the webhook reaches us. The webhook arrives at 10:00:10. | S | S | Salesforce is later and wins. The portal change was already sent, and `sent` 10:00:08 is not earlier than 10:00:03 (S minus 2 s), so a correction write sends S. |
| 4 | Portal sets P at 10:00:00 (sent 10:00:01). Salesforce sets S at 10:05:00. | S | S | Salesforce is later and wins. `sent` 10:00:01 is more than 2 s before 10:04:58, so Salesforce already held its own value after the edit. No correction. |
| 5 | Portal sets P at 10:00:05 and Salesforce sets S at 10:00:05. | S | S | Exact tie, Salesforce wins (A11). If the portal change is still `pending`, it is `cancelled`. If it was sent, a correction write sends S. |
| 6 | Salesforce API is down. Portal sets P at 10:00:00, row stays `pending`. Salesforce set S at 10:00:05, and its webhook reaches us only at 10:20:00. | S | S | Salesforce is later. The row is still `pending`, so it is `cancelled` and P is never sent. |
| 7 | User A sets phone A at 10:00:00 and user B sets phone B at 10:00:02, same field. | B | B | A7: the later one wins and both stay in `history`. If A's row was already sent, B's row follows as a second call, in order (6.2). If both are `pending`, they may be merged (section 10). |
| 8 | Salesforce set S at 10:00:06 and we have stored it. Portal saves P with `receivedAt` 10:00:04 (the clocks differ). | S | S | At save (6.1) P is earlier than the stored S, so P is `superseded` and no row is written for that field. |
| 9 | Users A and B save the same phone. A presses save at 10:00:00.100, B at 10:00:00.200. A gets the record lock at 10:00:00.101 and stamps `receivedAt` .101. B waits for the lock, gets it at .130 after A has committed, and stamps .131. | B | B | B is the later save and wins, and A stays in `history`. Because the lock comes before the time is read (6.1), B judges against A's result. Without the lock, both could read the old value and the one that commits last would silently replace the other. |

A row of the `outbox` can hold several fields. Each field is handled on its own: in scenario 5, the phone can be cancelled while the city in the same row is still sent.

### 7.2 What must be true at the end

When both queues are empty and nobody edits any more, every field holds the same value in the portal and in Salesforce: the value of the edit with the latest time, or the Salesforce one at an exact tie.

This is the rule the tests of section 3 (step 1) and the demo check. It does not hold in these cases, which are known:

- the clocks differ by more than the gap between two edits (A12);
- two Salesforce edits of one field at the same instant (5.3);
- a lost create is matched wrongly or not at all (O5, O8);
- a row is `failed` because Salesforce refused the value (6.4);
- a correction write is itself overwritten by a newer Salesforce edit. The rule of 6.6 repeats until the edits stop.

## 8. Duplicate webhook; older webhook after newer

Draft for review. No new rule except the skip of 5.3 and the assumption A14. Times are `hh:mm:ss`.

### 8.1 Duplicate webhooks

Two layers stop a duplicate. The `inbox` has a unique `eventId` (5.1). If that is not enough, `history` has a unique `eventKey` (event ID plus field), and a field whose `eventKey` already exists is skipped (5.3).

| # | Timeline | Result |
|---|----------|--------|
| D1 | Event E1 (contact K, phone X, `occurredAt` 10:00:05) is delivered at 10:00:06 and again at 10:00:07, before the first is applied. | One `inbox` row. The second insert is skipped and the endpoint still answers success. One `history` row. |
| D2 | E1 is delivered at 10:00:06, applied at 10:00:07, delivered again at 10:00:30. | The insert is skipped, the row already exists. Nothing changes. |
| D3 | E1 was applied on day 1. Its `inbox` row is removed after 7 days. E1 is delivered again on day 9. | The insert works, the apply starts. The phone is judged: E1 is older than the current value, or equal to it, so it is `superseded`. The `history` insert hits `eventKey` E1 + phone, so the field is skipped. Nothing changes, including `lastSalesforceValue`. |
| D4 | The two deliveries of E1 arrive in the same millisecond. | The unique key lets one insert win. The other is skipped. |
| D5 | (A14 broken) The duplicate has a new `eventId`: same record, phone X, `occurredAt` 10:00:05. | Not stopped by the keys. Same field, same time, same value from Salesforce is `superseded` (5.3). One extra `history` row, no change of value. |

**Our own repeats.** A portal edit is saved once, in one transaction, so it cannot be duplicated by us. A repeated call to Salesforce is safe for an update (the same value is written again, 6.4) and is handled by 6.5 for a create. A repeated update can cause a second webhook that does not match a write of ours (the first echo already used up the match, 5.2). It is then applied as a real change with the same value: one extra `history` row, and at most one correction write (6.6), whose echo is matched. There is no loop (section 9).

### 8.2 Older webhook after a newer one

The ordering rule judges each field by its own time (5.3), not by the order of arrival. So an old event that comes late cannot win.

| # | Timeline | Result |
|---|----------|--------|
| O1 | Salesforce sets phone W at 10:00:03 (E1) and X at 10:00:05 (E2). E2 arrives at 10:00:06, E1 at 10:00:09. | After E2: phone X, `eventTime` 10:00:05. E1 is older, so it is `superseded`. `history` has a row for it with `previousValueSeen` X. The phone stays X. `lastSalesforceValue` is not set back (6.7). |
| O2 | E1 changes email at 10:00:03 and E2 changes phone at 10:00:05. E2 arrives first. | Different fields. Both are applied, in whatever order. |
| O3 | Portal sets phone P at 10:00:05. A Salesforce phone change from 10:00:03 arrives at 10:00:08. | See 5.4 (2) and 7.1 (2). The portal value stays. |
| O4 | The update of a status at 10:00:02 arrives before the create of the record at 10:00:00. | See 5.4 (5). The update waits, the create is applied, the update is tried again. |
| O5 | Three phone changes: A at 10:00:01, B at 10:00:02, C at 10:00:03. Arrival order C, A, B. | C is applied. A and B are `superseded`. Final value C. |
| O6 | The same three, arrival order A, B, C. | All three are applied, each replaces the last. Final value C. `history` has three rows too, but with other outcomes than in O5. |

**What is guaranteed.** Whatever the order of arrival, the final value of a field is that of the event with the latest time. What can differ with the order is only `previousValueSeen` and `outcome` in `history` (section 4). This is the property the tests of section 3 (step 1) shuffle events to check. It does not hold for two Salesforce events of one field at exactly the same instant (5.3).

## 9. Loop prevention

Draft for review. Most of the work is done by the echo rule (5.2). Times are `hh:mm:ss`.

### 9.1 Why there can be no endless loop

A loop needs a Salesforce change to cause a write back to Salesforce, which causes a webhook, and so on. Here:

1. **A change from Salesforce never creates an `outbox` row**, except a correction write (6.6).
2. **A correction is made only for a row with `kind = edit`.** A correction row is never looked at again. So a correction cannot cause another correction on its own.
3. A new write needs a **new** portal edit or a **new** Salesforce edit with a later time. Without them, the traffic ends.

This holds even if no echo is recognised. The echo rule (9.2) is not what stops the loop. It keeps our own writes out of `history` and stops them being taken as changes.

### 9.2 The echo rule at work

The rule is in 5.2: `changedBy = sync-service` and a match with a write we sent (same record, field and value, once, within the window).

| # | Timeline | Result |
|---|----------|--------|
| L1 | Portal sets phone P at 10:00:00, sent at 10:00:01. Webhook: phone P, `changedBy = sync-service`, `occurredAt` 10:00:01, arrives at 10:00:02. | Echo. The field is dropped, `echoSeenAt` is set, no `history` row, no `outbox` row. |
| L2 | The same webhook arrives at 10:00:01.4. The reply to the call is processed at 10:00:01.5. | The apply waits for the row lock, then the row is `sent`, and the webhook matches (5.2). |
| L3 | After our phone write, Salesforce automation running as `sync-service` sets status to `Active`. | The status does not match any write of ours. It is a real change and is applied. This is the case that the actor alone got wrong. |
| L4 | Automation as `sync-service` writes exactly the phone value we just sent. | Taken as our echo and dropped. The weakness O4. The portal already holds the value. |
| L5 | We send phone `0123` at 10:00:01. Salesforce stores `+91 0123` and sends a webhook with `changedBy = sync-service`, `occurredAt` 10:00:01. | The value differs, so no match: a real change. It is later than the portal edit (10:00:00) and wins. The portal takes `+91 0123`. The portal change was already sent (`sentAt` 10:00:01, not more than 2 s before 10:00:01), so a correction write sends `+91 0123` at 10:00:03. If its echo comes, it matches the correction row and is dropped. The traffic ends after one extra write (O8). |
| L6 | The echo of that correction write arrives. | It matches the correction row (same field and value) and is dropped. |

### 9.3 Echo of a create (the check for O5)

A create is the hard case: the Salesforce ID of the new record is not known to us yet, so the webhook cannot be matched by record. Without a check, the webhook of our own create would be taken (A13) as a create made in Salesforce, and the portal would get a second record.

For a webhook with `changedBy = sync-service` whose `recordId` is not in `id_map`, and whose `changedFields` lists every field of the object (A13):

1. Look for `outbox` rows with `operation = create` and status `unknown`, or `pending` with an attempt in flight (the apply waits for the row lock, as in L2), of the same `objectType`, with the same value in every field, and with `occurredAt` between `attemptedAt` minus 2 s and `attemptedAt` plus 60 s (assumption). For a contact, the `customer` value is compared after translating the Salesforce customer ID with `id_map`; if that customer is not mapped yet, the row waits (5.2, step 3).
2. If one row matches, write `id_map` (portal ID of the row, `recordId` of the webhook), set the row to `sent`, and drop the webhook as an echo. No portal record is made and no lookup of 6.5 is needed.
3. If several rows match (identical creates), take the one with the earliest `attemptedAt` that is not yet linked, and link the webhook to it. One row is linked to one webhook only.
4. If no row matches, it is a create made in Salesforce, and 5.2 goes on as for any create.

| # | Timeline | Result |
|---|----------|--------|
| C1 | Portal creates contact K at 10:00:00. Sent at 10:00:01, the reply is received, `id_map` has the new ID `003X`. The webhook for `003X` arrives at 10:00:03. | The record is known. It is the normal echo of 9.2: every field matches the create row. Dropped. |
| C2 | The same, but the reply is lost (timeout at 10:00:11, row `unknown`). The webhook for `003X`, `occurredAt` 10:00:01, arrives at 10:00:03 and waits for the row lock until 10:00:11. | One `unknown` row matches. `id_map` gets K and `003X`, the row becomes `sent`. No second record, no retry. |
| C3 | The reply is lost and no webhook ever arrives. | After 30 s (6.5) the lookup finds the record, or does not, and then the create is sent again. |
| C4 | A sales user, `changedBy = ravi`, creates a contact in Salesforce. | `changedBy` is not `sync-service`. It is a create made in Salesforce and the portal creates its record (5.2). |
| C5 | Two creates with the same values: row R1 attempted at 10:00:01, row R2 at 10:00:02. Webhooks `003A` (`occurredAt` 10:00:01.5) and `003B` (10:00:02.5) arrive, both replies lost. | `003A` goes to R1, `003B` to R2. If `003B` arrives first, it goes to R1. The records have the same values, so no value is wrong, but later edits of R1 and R2 go to the crossed records. This is the part of O5 that stays open. |

### 9.4 Backstop

A loop alarm (section 11): if one field receives more than 10 applied changes within 1 minute, a person is called. The numbers are assumptions. It is a backstop in case something that is not described here keeps the traffic going.

## 10. Six-hour outage: on disk, drain, arithmetic

Draft for review. Three parts are the author's rules (merge idea, assumption k, run rate 90/s). Two are proposals by Claude and are marked **proposed**: 10.5 (live first) and 10.7 (split of the 30/s, O3). The numbers N (A15) and k (A16) are assumptions to be confirmed.

### 10.1 What happens

Salesforce's API is down for 6 h (21,600 s).

- The portal keeps working. It does not need Salesforce to save an edit (A8). Edits pile up in the `outbox`.
- Webhooks from Salesforce made during the outage may never arrive. What does arrive is stored and applied as usual. What does not arrive is found afterwards by the reconcile job (10.6).
- The sender notices the outage by 5 failures in a row within 10 s (6.4), stops sending, and probes once every 10 s. Over 6 h that is 2,160 probes.
- Salesforce users see old portal values until the catch-up is done. Portal users see everything, including the Salesforce changes that did arrive.

### 10.2 What is on disk, and a restart

Everything that must not be lost is a row in Postgres: `outbox`, `inbox`, `history`, `id_map`, `field_version`. The sender keeps nothing only in memory except the token bucket and the 429 slow-down state.

Restart of the sender or the machine at any time:

| State of a row at the kill | After the restart |
|---------------------------|-------------------|
| `pending`, not sent | Still `pending`. It goes out as normal. |
| An update that was in flight (reply not seen) | Still `pending`, because it is marked `sent` only after the reply. It is sent again, which is safe (6.4). |
| A create that was in flight | Before a create is sent, `attemptedAt` is saved in the database. On restart, a create with `attemptedAt` set and no reply is changed to `unknown`, and 6.5 and 9.3 decide. It is not sent again blindly. |
| Token bucket and slow-down state | Lost. The sender restarts at 45/s and raises by 5/s every second to 90/s (6.3). |

The endpoint keeps no state. It can be restarted at any time.

### 10.3 The arithmetic: inputs

| Input | Value | Source |
|-------|-------|--------|
| Outage | 6 h = 21,600 s | brief |
| Portal edits at peak | 60/s | A1 |
| We send at most | 90/s | A2 |
| Spare after live traffic | 90 - 60 = 30/s | A1, A2 |
| Edits in the outage, no merge | 60 x 21,600 = 1,296,000 rows, one call each | |
| Salesforce edits that may be missed, worst case | 90 x 21,600 = 1,944,000 | A1 |

Peak is assumed to last the whole outage (A1). That is the worst case, not the usual one.

### 10.4 Merging pending edits

A record has at most one `pending` row of kind `edit`. When a portal edit is saved and the record already has such a row that is not in flight, the winning fields are merged into it, in the same transaction: for each field the newest value is kept, and the row's `receivedAt` is that of the newest edit. If no such row exists, a new row is written. A row in flight is never changed; the next edit gets a new row, and goes after it (6.2).

Nothing is lost by merging. `history` already has every edit with its time (6.1). Salesforce only needs the final value. A merged create takes the new field values too.

**What merging saves depends on how many edits fall on the same record (A16).** If k is the average number of edits per edited record, the number of rows is `1,296,000 / k`. In the worst case, every edit is on a different record (k = 1), and merging saves nothing.

### 10.5 Live first, backlog second (proposed)

The 30 s target holds "while both are up". After the outage both are up, so an edit made now must reach Salesforce within 30 s even though a backlog of hours is waiting. If rows were sent in the order of arrival only, a fresh edit would wait behind the whole backlog: up to 720 min.

So there are two kinds of row, by the age of the newest edit in the row:

- **live**: age 30 s or less;
- **backlog**: older.

Each second the sender spends its 90 tokens in this order: live rows, then the repair lane (10.7), then backlog rows, oldest first. Live traffic is 60/s at the peak, so live rows go out at once and the backlog uses what is left. Because a record has one pending row, a fresh edit to a record that is waiting in the backlog is merged into that row, which then counts as live and goes at once. Per-record order is kept (10.4, 6.2).

If live traffic grows past 80/s, the repair lane and the backlog are squeezed out. That is the same sensitivity as in A1.

### 10.6 The reconcile job

It finds Salesforce changes whose webhook never arrived (A4, A15).

1. The start time is when the sender went into the outage state, minus 5 minutes (assumption). It runs when a probe works again.
2. It asks Salesforce for the records of both types modified since then. Each answer has up to N records (A15), each with its fields and last-modified time.
3. Each record becomes one synthetic row in the `inbox`: `eventId` = `reconcile:<recordId>:<last-modified time>` (unique, so a repeat is harmless), `occurredAt` = the last-modified time, all fields, `changedBy` empty.
4. The normal apply loop takes it (5.2). It is a full record (A3), so only fields that differ from `lastSalesforceValue` count as changed, and each is judged by the ordering rule. Our own writes made after the outage are the same as `lastSalesforceValue` (6.7), so they do not show up as changes.

Limit: the last-modified time is for the whole record. A field that was changed earlier gets that later time. So a portal edit made between the real time and the last-modified time can lose when it should have won. This is a known limit and is in section 12.

### 10.7 Sharing the spare 30/s (O3, proposed)

Three things want the spare tokens: the backlog, the reconcile job, and the lookups of lost creates (6.5).

**Proposed rule:** reconcile and lookups form one **repair lane**. The repair lane goes before the backlog and may use at most 10/s. The backlog gets the rest: at least 20/s, and the full 30/s as soon as the repair lane has nothing to do.

Why: the repair job is small if N is large (see below), and the sooner it is done, the sooner every missed change is applied. A fixed split (for example 25 and 5) would keep tokens unused after the repair is done. Repair first with a cap keeps the backlog moving and wastes nothing.

### 10.8 Drain time, in minutes

Backlog rows = `1,296,000 / k`. Reconcile requests = `(1,944,000 / k) / N`. Repair time = reconcile requests / 10 per second. While repair runs, the backlog gets 20/s, after that 30/s.

N = 200 (A15):

| k | Rows | Reconcile requests | Repair time | Backlog time | **Total** |
|---|------|--------------------|-------------|--------------|-----------|
| 1 (no saving) | 1,296,000 | 9,720 | 972 s = 16.2 min | (1,296,000 - 19,440) / 30 = 42,552 s = 709.2 min | **725.4 min** |
| 3 (headline) | 432,000 | 3,240 | 324 s = 5.4 min | (432,000 - 6,480) / 30 = 14,184 s = 236.4 min | **241.8 min** |
| 10 | 129,600 | 972 | 97.2 s = 1.6 min | (129,600 - 1,944) / 30 = 4,255 s = 70.9 min | **72.5 min** |

The headline: at the portal peak for 6 h, with k = 3, the backlog is gone about **242 min (4 h)** after the API is back. With k = 1 it is 725 min (12 h), longer than the outage itself.

Other cases:

- **N = 1** (no batch), k = 3: reconcile needs 648,000 requests; at 10/s that is 64,800 s = 1,080 min (18 h). The backlog (432,000 rows at 20/s = 21,600 s = 360 min) is done long before. The reconcile job decides the total.
- **Outage in a quiet hour:** portal 2/s (40% of the 5/s, assumption). Rows 2 x 21,600 = 43,200, spare 88/s, drain 43,200 / 88 = 491 s = **8.2 min**.

How long a Salesforce user waits for the last edit of the outage: the backlog is served oldest first, so the oldest edit waits about 6 h + the time until its turn, and the last edit of the backlog about 6 h + the total above. These are not covered by the 30 s target. The target holds only for live rows (10.5).

### 10.9 The fallback scan (O1)

The idea of a periodic full compare, in case A4 is wrong or a webhook is lost outside an outage: read all 5,000,000 records through the query and compare every field with `lastSalesforceValue`, as in 10.6.

In a quiet hour the spare is 90 - 2 = 88/s. At most 40/s are used for the scan (assumption): 40 x 3,600 = 144,000 requests per hour.

| N | Requests for 5,000,000 records | Quiet hours (nights) to cover all |
|---|--------------------------------|-----------------------------------|
| 200 | 25,000 | 1 (a few minutes of the hour) |
| 16 | 312,500 | 3 |
| 1 | 5,000,000 | 35 |

The scan fits one quiet hour only if one request returns at least 35 records (5,000,000 / 144,000). With N = 1 it needs 35 nights. So the fallback depends on N (A15), which is not in the brief. If N is small, the scan is run in slices over several nights, and a lost change can stay unseen for as long as that cycle.

### 10.10 Order of events when the API is back

1. A probe works. The sender leaves the outage state. The rate restarts at 45/s and rises by 5/s per second (6.3).
2. Creates with status `unknown` are looked up (6.5). This is part of the repair lane.
3. The reconcile job starts (10.6), in the repair lane.
4. Live rows go first, the backlog uses the rest (10.5).
5. When the backlog and the repair lane are empty, the system is in its normal state again.

### 10.11 Late webhooks after an outage, and the inbound side (proposed)

Section 10 so far covered what we send. The inbox can also get a burst: the brief says the webhooks of the outage "may never arrive", but they may also arrive late, all at once. Worst case, all 1,944,000 Salesforce edits of the outage (10.3) arrive after the recovery.

The 100/s limit is only for our calls to Salesforce. Applying inbox rows only costs Postgres. With 4 appliers at about 100 rows/s each (5.6) we apply about 400 rows/s.

| Case | Calculation | Time |
|------|-------------|------|
| No lanes: the burst is applied oldest first, and fresh webhooks wait behind it | 1,944,000 / 400 | 4,860 s = **81 min** for a fresh webhook to be applied |
| Lanes: rows with `occurredAt` at most 30 s old go first. Fresh Salesforce traffic is 90/s at the peak, so the burst gets 400 - 90 = 310/s | 1,944,000 / 310 | 6,271 s = **104.5 min** for the burst, and a few seconds for a fresh webhook |

**Rule (proposed):** the apply loop (5.2) takes `new` rows whose `occurredAt` is at most 30 s old first, then the others. This is the inbound twin of 10.5. The order of rows does not change the result (8.2). The rows made by the reconcile job (10.6) have an old `occurredAt` and so go in the second group.

If Salesforce does not resend anything, this case does not happen, and the reconcile job of 10.6 finds the changes instead.

## 11. Metrics and when we call someone

Draft for review. Three metrics, each checked every 10 s. "Call" means the person on duty is called. All the values below are assumptions of the author's design, to be tuned with real traffic. How the call is sent is out of scope.

### 11.1 The three metrics

| # | Metric | How it is measured | Normal | Call at |
|---|--------|--------------------|--------|---------|
| M1 | **Outbound lag** (portal to Salesforce) | Age of the oldest `pending` row in `outbox`, now minus its newest `receivedAt`. Its meaning depends on the state of the sender (below). | Under 5 s | See 11.2 |
| M2 | **Inbound lag** (Salesforce to portal) | Age of the oldest `inbox` row with status `new`, now minus `storedAt`. Also the `waiting` rows (5.5) and the endpoint errors. | Under 3 s | See 11.3 |
| M3 | **Correctness alarms** | A count of conditions that mean data may be wrong. Any one of them is a call. | 0 | At 1 or more, see 11.4 |

### 11.2 M1, outbound lag, by state of the sender

| State | Call when | Why |
|-------|-----------|-----|
| Sender up, no backlog (no `pending` row older than 30 s) | Oldest `pending` row is older than **60 s** for 1 minute | The target is 30 s. 60 s is twice that, held long enough not to fire on one slow call. It catches a stuck sender, a long 429 pause, a slow Salesforce. |
| Sender in the outage state (6.4) | The state lasts **5 minutes**. One call, no repeats. | The outage is known; the call is to tell a person. |
| Sender up, draining a backlog | The number of backlog rows has **not gone down in 10 minutes**, or the drain ETA is above **720 min**. | During a drain the oldest row is old by design, so its age is not used. ETA = backlog rows / 30 per second. 720 min is the drain with no merge (10.8); more than that means something is wrong. |

Shown on the dashboard, no call: the number of backlog rows, the drain ETA, tokens used per second, the number of 429 answers.

### 11.3 M2, inbound lag

Call when any of these holds:

- the oldest `new` row in `inbox` whose `occurredAt` is at most 30 s old (the live group of 10.11) is older than **60 s** for 1 minute (the apply loop is stuck or too slow, 5.6). While a burst of late webhooks is applied, the other rows are not counted by age: the call is made if their number has not gone down in **10 minutes**;
- a row has been `waiting` for more than **15 minutes**, or more than **1,000** rows are `waiting` (5.5);
- the endpoint answers 5xx to webhooks for more than **1 minute** (the insert fails, 5.1).

### 11.4 M3, correctness alarms

| # | Condition | Call at | Where it comes from |
|---|-----------|---------|---------------------|
| a | A duplicate record: the reconcile job finds a record made by `sync-service` that is not in `id_map` | at once | 6.5 step 7. We cannot delete Salesforce records, so it stays until a person acts. |
| b | An `outbox` row is `failed` (Salesforce refused the data), or a row waits for a `failed` row (6.2) | older than 15 min | 6.4. The two sides differ for that field. |
| c | A create is `unknown` while the sender is up | older than 10 min | 6.5. The lookup runs after 30 s, so 10 min means it did not resolve. |
| d | **Clock difference.** For each echo we matched (5.2), take `occurredAt` minus the middle of our call (between `sentAt` and the reply). The median over 5 min. | absolute value above **2 s** | A12. Normal is close to 0 (about the time a call takes). The 2 s is the same as in 6.6. If it is reached, an allowance for the difference has to be added to the ordering rule. |
| e | **Loop alarm**: one field has more than 10 applied changes in 1 minute | at once | 9.4 |
| f | Our requests to Salesforce in one second | above **100** | A2. Counted by us, including retries and lookups. |

### 11.5 What this does not watch

A silent mistake that none of these conditions shows, for example a wrong match of two identical creates (O5) or a value that Salesforce changed (O8). These are found only by the fallback scan (10.9) or by a person.

## 12. What is left out

### 12.1 Out of scope in the brief

- Deletes of records, in either system.
- Salesforce login (how the sender gets and renews its session).
- Any visual user interface. The flag for an overwritten edit (A7) is data, not a screen.
- A second region.
- A load test against a real Salesforce. The numbers in this design (about 10 ms per apply, 0.3 s reply time) are estimates and have not been measured.

### 12.2 Left out by the author's choice

- **The first load (A17).** `id_map` and `field_version` for the 5,000,000 existing records are assumed to be given. How the existing records of the two systems are matched is not designed.
- **Who is allowed to send a webhook.** The endpoint checks the shape of a payload (5.1), not who sent it. A way to check the sender has to be added before real use. Not designed here, because the brief does not say what Salesforce offers.
- **Who is allowed to edit in the portal.** `editedBy` is taken as given.
- **The `owner` field.** It is treated as a plain value. How a portal user maps to a Salesforce user is not designed (assumption).
- **Formats and checks of values.** Phone, email, city and status are copied as they are. Salesforce may refuse or change a value (6.4, O8).
- **Time zones.** All times are taken as UTC, as an assumption.
- **Old data.** `history` grows without end (about 0.1 GB a day in quiet use, 2.9 GB a day in the worst case, section 4). Splitting it by month is mentioned but not designed. No rule for deleting history, because the brief says to keep it.
- **More than one sender.** Only one sender sends at a time (6.2). A second one only waits. A busier system would need a shared rate limit.

### 12.3 Known limits of the design

| Limit | Where | What happens |
|-------|-------|--------------|
| **The reconcile job uses the last-modified time of the whole record.** Salesforce gives one time for a record, not for each field. A field that changed earlier gets the later time of the record. | 10.6 | Salesforce looks newer than it was, so a portal edit made in between can lose when it should have won. Example below. |
| The clocks of the two systems differ by more than the gap between two edits | A12 | The older edit can be put first. Watched by 11.4 (d). |
| Two Salesforce edits of one field at exactly the same instant | 5.3 | The one applied first stays. |
| Two creates with identical values and replies lost | O5, 9.3 | A record can be linked to the wrong portal record, and later edits cross. |
| Salesforce automation writes exactly the value we just sent | O4 | Taken as our echo. The portal already holds that value. One `history` row is lost. |
| Salesforce changes a value we send | O8 | The create lookup finds no match and may make a duplicate. A different value is applied as a real change. |
| A row is `failed` because Salesforce refused the data | 6.4 | The two sides differ until a person acts. |
| The fallback scan runs over several nights if N is small | 10.9 | A lost change can stay unseen as long as the cycle. |
| The 30 s target is not met during an outage, a 429 pause or the drain of a backlog | 6.8, 10.8 | It holds for live rows once both systems are up (10.5). |
| The peak (A1) and the repeat of edits per record (A16, k) are assumptions | A1, A16 | If k is 1, the drain after a 6 h peak takes 725 min. |

**Example of the first limit.** At 10:00:00 a Salesforce user sets the email of record K to S. The webhook is lost in the outage. At 10:05:00 a portal user sets it to P (still `pending`). At 10:10:00 a Salesforce user sets the city. That webhook is lost too. After the outage, the reconcile job reads K with `lastModified` 10:10:00 and sees email S, different from `lastSalesforceValue`. It gives the email the time 10:10:00. That is later than the portal's 10:05:00, so Salesforce wins and P is taken out of the `outbox` (6.6). By the real times the portal should have won (10:05:00 is later than 10:00:00). The edit P stays in `history`, but it is not the current value. The error always goes the same way: Salesforce looks newer than it was, so portal edits are the ones that can be lost.

### 12.4 Questions that would change the design most

| Question | If the answer differs | See |
|----------|-----------------------|-----|
| How many records does one query return (N)? | Reconcile and the fallback scan take hours instead of minutes. | A15, 10.8, 10.9 |
| Is there a query for records modified since a time? | No cheap way to find missed webhooks. | A4 |
| Does a create webhook list every field? | Creates wait until the reconcile job fetches them. | A13 |
| Is there one fixed integration user? | The echo check cannot use `changedBy`. | A5 |
| Does Salesforce change the values we send? | The create lookup and the echo match fail. | O8 |
| Does Salesforce resend a webhook after an error, and for which errors? | Missed webhooks cannot be reduced to the outage gap. | 5.1 |
| How are the existing records of the two systems matched at go-live? | We cannot build `id_map`, and nothing starts. | A17 |
| What is the real peak, and how often is the same record edited (k)? | The drain times of 10.8 change. | A1, A16 |
