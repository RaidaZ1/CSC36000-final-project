# Individual report: Use Case 2 — AI writing assistant

- **Student:** Raida Uddin
- **Group:** Individual — Raida 
- **Final exam choice:** 100-question multiple-choice quiz
- **Repository commit:** `fa924436cb4ed1cb952ccf6c1494e3d0eafe059d`

## 1. Use case and required outcomes

An AI writing assistant returns revisions to a user who may request further edits. The user needs the latest revision and a record of previous versions. My design sends requests directly to AI workers and uses a retained stream for two independent readers: memory (latest revision) and archive (all revisions).

The request handler sends the draft to a simulated AI worker, writes and reads the revision through three storage nodes (n0, n1, n2), saves the local result in SQLite and publishes one completion event. Memory and archive process the event independently. A completed caller response alone does not prove the distributed write or read succeeded.

This deterministic, single-machine lab uses fixed responses and simulated times. It does not test writing quality, real inference, history comprehension, authorization, prompt safety or privacy.

### Acceptance criteria

Case 2 uses 60 requests at 3 arrivals/s, ordered fault starts at 5, 10 and 15 s, recovery at 25 s and a 60-second run. The 2-second baseline and 6-second failure targets are assessed separately. Each linked evidence folder includes the exact command in config.json, summary.json, observations.jsonl, events.jsonl and SQLite state.

| Required condition | Verdict for recommended configuration | Evidence |
| --- | --- | --- |
| Normal service: all 60 submissions receive fresh revisions within 2 seconds. | **Met** — 60/60; maximum 0.335228 s. | [Summary](submission_evidence/use_case_2/protected/00-baseline/summary.json) · [Command](submission_evidence/use_case_2/protected/00-baseline/config.json) · [Observations](submission_evidence/use_case_2/protected/00-baseline/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/00-baseline/state.sqlite3) |
| Failure service: all 60 submissions receive fresh revisions within 6 seconds, including all three singles, six ordered pairs, and six ordered triples. No reduced response counts. | **Met** — 60/60 in each of the 15 schedules; worst individual response 0.833096 s; no refused, timed-out, or pending requests. | [Protected matrix](submission_evidence/use_case_2/protected/matrix.json); per-schedule table in Section 5. |
| Every completed revision must have an acknowledged distributed write and immediate matching read. | **Met** — every recorded protected submission has both flags true. | Per-submission observations for each schedule linked in Section 5. |
| Lost worker reply: retries bounded, without creating extra logical revisions. | **Met** — 105 worker attempts, 45 retries, 60 stored results, and 60 unique archived revisions in the lost-reply single. | [Summary](submission_evidence/use_case_2/protected/01-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/protected/01-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/protected/01-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/01-lost-reply/state.sqlite3) |
| Slow history reader cannot force the interactive conversation to wait for backlog completion. | **Met** — 60 fresh calls, maximum 0.335228 s, required readers finish at 26.72 s. | [Summary](submission_evidence/use_case_2/protected/02-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/protected/02-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/protected/02-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/02-consumer-slow/state.sqlite3) / [reader timings](submission_evidence/use_case_2/protected/02-consumer-slow/events.jsonl) |
| Temporarily unreachable storage node: demonstrate safe retry/availability and matching storage evidence. | **Met** — 60 acknowledgments and matching reads; storage node's data was not erased; no worker retry was required in this isolated storage fault. | [Summary](submission_evidence/use_case_2/protected/03-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/protected/03-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/protected/03-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/03-storage-loss/state.sqlite3) |
| Memory and archive both enabled; archive contains every unique generated revision exactly once by 60 seconds. | **Met** — archived request IDs equal generated SQLite result IDs and retained completion-event IDs; 60 records, 60 unique IDs per protected schedule. | Section 5; each state database and summary. |
| Memory contains the greatest completed sequence per conversation, not merely eight arbitrary values. | **Met** — checked version and text against the greatest generated event sequence for every conversation in each protected schedule. | Section 5; expected versions below. |
| Delayed older revision must never replace the latest revision. | **Met in the additional delayed-event probe** — 15 delayed publications, 11 stale memory updates ignored, correct eight final versions. | [Summary](submission_evidence/use_case_2/late-order/summary.json) · [Command](submission_evidence/use_case_2/late-order/config.json) · [Observations](submission_evidence/use_case_2/late-order/observations.jsonl) · [Records](submission_evidence/use_case_2/late-order/state.sqlite3) |
| Every offered submission has a terminal outcome; no required undelivered events or unexplained records at the stopping time. | **Met** — zero pending callers, required-reader lag and outbox records at 60 s in the protected schedules. Every generated logical ID is accounted for. | Section 5; matrix summaries and state. |

The baseline and every protected schedule contain these latest sequence numbers (computed from the generated completion events and matched to the memory view):

| Conversation | Greatest sequence |
| --- | ---: |
| alpha-conversation-0 | 168 |
| alpha-conversation-1 | 177 |
| alpha-conversation-2 | 174 |
| alpha-conversation-3 | 147 |
| beta-conversation-0 | 96 |
| beta-conversation-1 | 141 |
| beta-conversation-2 | 90 |
| beta-conversation-3 | 171 |

For every run, I compared each submission’s time, status, write acknowledgment and read match in observations.jsonl; archive IDs and text against SQLite requests/events; and memory version/text against the greatest completed event sequence in each conversation.

## 2. Storage and coordination decisions

Each storage probe changes one default flag with n2 unreachable from 5–25 s. The workload and stream settings stay fixed. All seven probes show 60 caller completions, but the write/read evidence reveals failures.

| Storage probe | Write failures | Read mismatches | Run failures | Simulated RPCs | Evidence |
| --- | ---: | ---: | ---: | ---: | --- |
| Default owner routing | 18 | 18 | 18 | 948 | [Summary](submission_evidence/use_case_2/storage-default/summary.json) · [Command](submission_evidence/use_case_2/storage-default/config.json) · [Observations](submission_evidence/use_case_2/storage-default/observations.jsonl) · [Records](submission_evidence/use_case_2/storage-default/state.sqlite3) |
| SINGLE_LEADER | 0 | 0 | 0 | 1120 | [Summary](submission_evidence/use_case_2/storage-single-leader/summary.json) · [Command](submission_evidence/use_case_2/storage-single-leader/config.json) · [Observations](submission_evidence/use_case_2/storage-single-leader/observations.jsonl) · [Records](submission_evidence/use_case_2/storage-single-leader/state.sqlite3) |
| LEADERLESS | 0 | 0 | 0 | 1120 | [Summary](submission_evidence/use_case_2/storage-leaderless/summary.json) · [Command](submission_evidence/use_case_2/storage-leaderless/config.json) · [Observations](submission_evidence/use_case_2/storage-leaderless/observations.jsonl) · [Records](submission_evidence/use_case_2/storage-leaderless/state.sqlite3) |
| ACK_ONE | 18 | 18 | 18 | 948 | [Summary](submission_evidence/use_case_2/storage-ack-one/summary.json) · [Command](submission_evidence/use_case_2/storage-ack-one/config.json) · [Observations](submission_evidence/use_case_2/storage-ack-one/observations.jsonl) · [Records](submission_evidence/use_case_2/storage-ack-one/state.sqlite3) |
| ITEM partitioning | 2 | 2 | 2 | 1058 | [Summary](submission_evidence/use_case_2/storage-item/summary.json) · [Command](submission_evidence/use_case_2/storage-item/config.json) · [Observations](submission_evidence/use_case_2/storage-item/observations.jsonl) · [Records](submission_evidence/use_case_2/storage-item/state.sqlite3) |
| DIRECTORY_TIER routing | 18 | 18 | 18 | 948 | [Summary](submission_evidence/use_case_2/storage-directory-routing/summary.json) · [Command](submission_evidence/use_case_2/storage-directory-routing/config.json) · [Observations](submission_evidence/use_case_2/storage-directory-routing/observations.jsonl) · [Records](submission_evidence/use_case_2/storage-directory-routing/state.sqlite3) |
| NO_SESSION | 18 | 18 | 18 | 946 | [Summary](submission_evidence/use_case_2/storage-no-session/summary.json) · [Command](submission_evidence/use_case_2/storage-no-session/config.json) · [Observations](submission_evidence/use_case_2/storage-no-session/observations.jsonl) · [Records](submission_evidence/use_case_2/storage-no-session/state.sqlite3) |

SINGLE_LEADER and LEADERLESS eliminated write/read failures at 1,120 simulated RPCs versus 948 for the failing default. I chose SINGLE_LEADER because n0 stayed reachable and a single writer fits full-revision replacements. RPC counts are not production benchmarks.

| Topic | Final setting | Alternative, tradeoff and justification |
| --- | --- | --- |
| Partitioning | SLOTS | Conversation keys map to storage slots so work can be distributed. ITEM reduced default-owner storage-loss failures from 18 to 2 but did not eliminate them. Retain slots with successful single-leader routing; skew is still possible. |
| Request routing | FORWARD | A contacted node forwards work; client-aware routing can avoid a hop but needs reliable placement information. DIRECTORY_TIER still produced 18 failures under the default owner setup, so no reason to add directory indirection here. |
| Leader replication | SINGLE_LEADER | One leader coordinates writes, reducing competing full-text updates. Owner mode produced 18 failures; LEADERLESS also had zero failures in the measured single but can introduce concurrent-writer reconciliation concerns in a real service. A failed leader could be a bottleneck. |
| Replication | STATE | Copies the current value, which fits replacing a revision. LOG or LOG_WITH_SNAPSHOT can represent change history, but add log/snapshot complexity. The archive independently retains earlier revisions. STATE does not establish disk durability. |
| Write completion | ACK_QUORUM | Requires a quorum rather than every node, balancing availability and confirmation; ACK_ALL can block on a missing replica and ACK_ONE confirms fewer copies. Isolated ACK_ONE still had 18 failures because changing acknowledgment does not fix reaching an unavailable owner. It may still try peers. |
| Conflict resolution | APP_RECONCILE | Timestamp-based replacement is appropriate for a full revision, unlike the supplied token-set CRDT modes, which merge independent comma-separated additions. Timestamp order is not guaranteed to represent a user's intent in a real system. The stream memory version check is separate. |
| Processing guarantees and resume | AT_LEAST_ONCE, LOG | Repeating an uncertain storage step may help recovery, but requires idempotent effects. AT_MOST_ONCE risks dropping uncertain work; EXACTLY_ONCE is an instructor policy, not universal exactly-once. Resume LOG is an in-memory teaching mechanism; no process-crash durability claim. Worker retry is separate middleware. |
| Session models | READ_OWN_WRITES | A conversation should see its just-saved revision. NO_SESSION had the same 18 mismatches as default under storage loss, so relaxation alone did not help. A matching immediate read, not the policy name, establishes this requirement. |
| Leader election | RAFT_STYLE | Selects a coordinator on setup and relevant fault changes. The observed elected leader remained n0; RING/BULLY would make different election assumptions. This is not a production consensus proof. |
| Atomic commit | SINGLE_KEY_ONLY | This case does not exercise the two-key transaction operation. TWO_PC or SAGA would be relevant for a booking or charge, not evidence of atomicity between the revision and history here. Outbox/inbox protect separate local boundaries instead. |

Both matrices use the selected combination. The remaining settings were retained rather than changing options without supporting evidence.

## 3. Messaging and streaming

Each completion event contains the request ID, conversation and sequence. STREAM events feed independent memory and archive groups; memory rejects older versions. I use conversation keys, four partitions and consumers, outbox/inbox, producer acknowledgments of `all`, 120-second retention and no compaction.

QUEUE supports only one result activity in this lab, whereas STREAM supports both required activities. DIRECT makes callers wait for the history activities. This comparison uses outbox off for both transports because DIRECT cannot use it.

| Configuration | Fault | Caller completed / offered | Max caller elapsed (s) | Last reader processed (s) | AI starts | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| DIRECT | None | 60/60 | 0.355228 | 19.914 | 60 | [Summary](submission_evidence/use_case_2/direct-transport-normal/summary.json) · [Command](submission_evidence/use_case_2/direct-transport-normal/config.json) · [Observations](submission_evidence/use_case_2/direct-transport-normal/observations.jsonl) · [Records](submission_evidence/use_case_2/direct-transport-normal/state.sqlite3) |
| STREAM events | None | 60/60 | 0.335228 | 19.920 | 60 | [Summary](submission_evidence/use_case_2/stream-transport-normal/summary.json) · [Command](submission_evidence/use_case_2/stream-transport-normal/config.json) · [Observations](submission_evidence/use_case_2/stream-transport-normal/observations.jsonl) · [Records](submission_evidence/use_case_2/stream-transport-normal/state.sqlite3) |
| DIRECT | Slow reader | 15/60 | 3.184221 | 24.478 | 149 | [Summary](submission_evidence/use_case_2/direct-transport-slow/summary.json) · [Command](submission_evidence/use_case_2/direct-transport-slow/config.json) · [Observations](submission_evidence/use_case_2/direct-transport-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/direct-transport-slow/state.sqlite3) |
| STREAM events | Slow reader | 60/60 | 0.335228 | 26.920 | 60 | [Summary](submission_evidence/use_case_2/stream-transport-slow/summary.json) · [Command](submission_evidence/use_case_2/stream-transport-slow/config.json) · [Observations](submission_evidence/use_case_2/stream-transport-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/stream-transport-slow/state.sqlite3) |

Both designs served all callers normally. With a slow reader, DIRECT timed out 45 callers despite storing 60 local results and archive records. Its 600 ms inner timer includes reader work, triggering 90 retries and 149 worker starts. STREAM returned all 60 revisions, allowing readers to finish later at 26.92 s in this comparison.

### Getting requests to the AI worker

Only `--messaging-use events` versus `both` changed, keeping event transport, readers, resource limits and protections fixed.

| Work delivery | Fault | Completed | Timeout | P95 (s) | Worker starts | Pending at 60 s | Evidence |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| Direct | None | 60/60 | 0 | 0.331266 | 60 | 0 | [Summary](submission_evidence/use_case_2/protected/00-baseline/summary.json) · [Command](submission_evidence/use_case_2/protected/00-baseline/config.json) · [Observations](submission_evidence/use_case_2/protected/00-baseline/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/00-baseline/state.sqlite3) |
| Stream | None | 60/60 | 0 | 0.536056 | 60 | 0 | [Summary](submission_evidence/use_case_2/stream-requests-normal/summary.json) · [Command](submission_evidence/use_case_2/stream-requests-normal/config.json) · [Observations](submission_evidence/use_case_2/stream-requests-normal/observations.jsonl) · [Records](submission_evidence/use_case_2/stream-requests-normal/state.sqlite3) |
| Direct | Broker outage | 60/60 | 0 | 0.331266 | 60 | 0 | [Summary](submission_evidence/use_case_2/direct-requests-broker/summary.json) · [Command](submission_evidence/use_case_2/direct-requests-broker/config.json) · [Observations](submission_evidence/use_case_2/direct-requests-broker/observations.jsonl) · [Records](submission_evidence/use_case_2/direct-requests-broker/state.sqlite3) |
| Stream | Broker outage | 15/60 | 45 | 6.000000 | 15 | 0 | [Summary](submission_evidence/use_case_2/stream-requests-broker/summary.json) · [Command](submission_evidence/use_case_2/stream-requests-broker/config.json) · [Observations](submission_evidence/use_case_2/stream-requests-broker/observations.jsonl) · [Records](submission_evidence/use_case_2/stream-requests-broker/state.sqlite3) |

Streamed work added polling/partition waiting: healthy p95 was 0.536056 s versus 0.331266 s for direct requests. During the outage (5–25 s), direct requests all succeeded and the outbox held up to 45 completion notices before publishing them. Streamed work timed out 45 requests before dispatch; expired jobs were discarded and only 15 model computations started. Worker retry cannot fix a broker handoff that never reached the handler. I therefore keep the broker off the request path.

### Demand surge

Additional surge probe: the last 45 base arrivals each produce two extra submissions during 5–25 s, giving 150 total.

| Metric | Healthy | Surge |
| --- | ---: | ---: |
| Offered and completed | 60 / 60 | 150 / 150 |
| AI worker starts | 60 | 150 |
| Peak active AI computations | 2 | 6 |
| Peak active application queue slots | 2 | 6 |
| Peak waiting requests | 0 | 0 |
| Refusals, timeouts, pending | 0 | 0 |
| Maximum response time (s) | 0.335228 | 0.335228 |
| Archive records | 60 | 150 |

Evidence: [Summary](submission_evidence/use_case_2/protected/00-baseline/summary.json) · [Command](submission_evidence/use_case_2/protected/00-baseline/config.json) · [Observations](submission_evidence/use_case_2/protected/00-baseline/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/00-baseline/state.sqlite3) and [Summary](submission_evidence/use_case_2/surge/summary.json) · [Command](submission_evidence/use_case_2/surge/config.json) · [Observations](submission_evidence/use_case_2/surge/observations.jsonl) · [Records](submission_evidence/use_case_2/surge/state.sqlite3).

The surge used all six AI slots with no waiting or refusals. Higher or slower demand could fill the queue; more capacity costs resources, but dropping requests violates this case’s contract. Backoff and jitter can reduce synchronized retries, not eliminate overload.

## 4. Three selected problems and predictions

| Label | Fault name | Meaning and prediction |
| --- | --- | --- |
| A | `lost-reply` | The first worker computation finishes but its reply is lost before the local result is committed. Without retry, calls that arrive during the fault should fail. Retrying should recover them, but will increase computation attempts. |
| B | `consumer-slow` | A reader takes 2 s per message rather than 0.02 s. A retained stream should allow responses to finish normally while history temporarily falls behind, then drain once recovered. |
| C | `storage-loss` | n2 becomes unreachable, without deletion of its data. With owner routing, writes to n2 may fail even when the model answers. With a reachable single leader and quorum, I expect the matching read and acknowledgment to succeed. |

Earlier A should affect more arrivals: 45 at 5 s, 30 at 10 s and 15 at 15 s. B and C should not cause fresh-result failure with the selected event and storage design, even during overlapping faults.

## 5. Experiments and evidence

Both 16-run matrices use identical seed (7), capacity, messaging and storage settings. “Unprotected” disables only ordered request middleware, keeping event protections fixed.

Resource budget: 3 AI workers × 2 concurrent computations (limit 4 × 2), 6 application workers (limit 8), 20 waiting requests (limit 60), 200 outbox records, 4 partitions and 4 consumers per group (limits 6), and 3 attempts (limit 5).

Run these commands from the repository root. Use a fresh output directory when reproducing results. Each evidence folder records the complete command and settings in config.json.

```bash
python -m pip install -r final_project/requirements.txt

python final_project/distributed_ai_lab.py matrix \
  --use-case 2 --requests 60 --rate 3 --duration 60s --recover-at 25s \
  --messaging-streaming STREAM --messaging-use events \
  --event-use memory --event-use archive \
  --runners 3 --runner-capacity 2 --workers 6 \
  --partitions 4 --consumers 4 --outbox on --inbox on \
  --problems lost-reply consumer-slow storage-loss --fault-spacing 5s \
  --leader-replication SINGLE_LEADER \
  --output final_project/submission_evidence/use_case_2/unprotected

python final_project/distributed_ai_lab.py matrix \
  --use-case 2 --requests 60 --rate 3 --duration 60s --recover-at 25s \
  --messaging-streaming STREAM --messaging-use events \
  --event-use memory --event-use archive \
  --runners 3 --runner-capacity 2 --workers 6 \
  --partitions 4 --consumers 4 --outbox on --inbox on \
  --problems lost-reply consumer-slow storage-loss --fault-spacing 5s \
  --leader-replication SINGLE_LEADER \
  --mitigation deadline --mitigation queue --mitigation retry \
  --mitigation attempt-timeout --deadline 6s --attempt-timeout 600ms \
  --max-attempts 3 --backoff exponential --jitter on \
  --output final_project/submission_evidence/use_case_2/protected
```

[Unprotected matrix and all schedules](submission_evidence/use_case_2/unprotected/matrix.json) · [Protected matrix and all schedules](submission_evidence/use_case_2/protected/matrix.json).

**Per-schedule acceptance:** Fresh means timely completion with acknowledged write and matching read. In every row of both matrices, archive counts equal the number of generated logical revisions (the fresh count), archive IDs/text match, memory contains the greatest completed sequence and correct text, and recovery has zero pending required events or submissions. These data conditions do not excuse failed caller submissions. All times are simulated seconds; the verdict includes both service and data conditions.

| Schedule | Prediction: unprotected / protected | Unprotected: fresh; failed; max time; verdict | Protected: fresh; retries; max time; verdict |
| --- | --- | --- | --- |
| Baseline | 60/60 vs 60/60 | 60/60; 0 failed; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/unprotected/00-baseline/summary.json) · [Command](submission_evidence/use_case_2/unprotected/00-baseline/config.json) · [Observations](submission_evidence/use_case_2/unprotected/00-baseline/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/00-baseline/state.sqlite3) | 60/60; 0 retries; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/protected/00-baseline/summary.json) · [Command](submission_evidence/use_case_2/protected/00-baseline/config.json) · [Observations](submission_evidence/use_case_2/protected/00-baseline/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/00-baseline/state.sqlite3) |
| A | 15/60 vs 60/60 | 15/60; 45 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/01-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/unprotected/01-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/unprotected/01-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/01-lost-reply/state.sqlite3) | 60/60; 45 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/01-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/protected/01-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/protected/01-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/01-lost-reply/state.sqlite3) |
| B | 60/60 vs 60/60 | 60/60; 0 failed; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/unprotected/02-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/unprotected/02-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/unprotected/02-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/02-consumer-slow/state.sqlite3) | 60/60; 0 retries; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/protected/02-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/protected/02-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/protected/02-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/02-consumer-slow/state.sqlite3) |
| C | 60/60 vs 60/60 | 60/60; 0 failed; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/unprotected/03-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/unprotected/03-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/unprotected/03-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/03-storage-loss/state.sqlite3) | 60/60; 0 retries; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/protected/03-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/protected/03-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/protected/03-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/03-storage-loss/state.sqlite3) |
| A→B | 15/60 vs 60/60 | 15/60; 45 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/04-lost-reply-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/unprotected/04-lost-reply-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/unprotected/04-lost-reply-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/04-lost-reply-then-consumer-slow/state.sqlite3) | 60/60; 45 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/04-lost-reply-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/protected/04-lost-reply-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/protected/04-lost-reply-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/04-lost-reply-then-consumer-slow/state.sqlite3) |
| A→C | 15/60 vs 60/60 | 15/60; 45 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/05-lost-reply-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/unprotected/05-lost-reply-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/unprotected/05-lost-reply-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/05-lost-reply-then-storage-loss/state.sqlite3) | 60/60; 45 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/05-lost-reply-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/protected/05-lost-reply-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/protected/05-lost-reply-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/05-lost-reply-then-storage-loss/state.sqlite3) |
| B→A | 30/60 vs 60/60 | 30/60; 30 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/06-consumer-slow-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/unprotected/06-consumer-slow-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/unprotected/06-consumer-slow-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/06-consumer-slow-then-lost-reply/state.sqlite3) | 60/60; 30 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/06-consumer-slow-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/protected/06-consumer-slow-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/protected/06-consumer-slow-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/06-consumer-slow-then-lost-reply/state.sqlite3) |
| B→C | 60/60 vs 60/60 | 60/60; 0 failed; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/unprotected/07-consumer-slow-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/unprotected/07-consumer-slow-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/unprotected/07-consumer-slow-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/07-consumer-slow-then-storage-loss/state.sqlite3) | 60/60; 0 retries; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/protected/07-consumer-slow-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/protected/07-consumer-slow-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/protected/07-consumer-slow-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/07-consumer-slow-then-storage-loss/state.sqlite3) |
| C→A | 30/60 vs 60/60 | 30/60; 30 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/08-storage-loss-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/unprotected/08-storage-loss-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/unprotected/08-storage-loss-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/08-storage-loss-then-lost-reply/state.sqlite3) | 60/60; 30 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/08-storage-loss-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/protected/08-storage-loss-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/protected/08-storage-loss-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/08-storage-loss-then-lost-reply/state.sqlite3) |
| C→B | 60/60 vs 60/60 | 60/60; 0 failed; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/unprotected/09-storage-loss-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/unprotected/09-storage-loss-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/unprotected/09-storage-loss-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/09-storage-loss-then-consumer-slow/state.sqlite3) | 60/60; 0 retries; 0.335228s; **met** — [Summary](submission_evidence/use_case_2/protected/09-storage-loss-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/protected/09-storage-loss-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/protected/09-storage-loss-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/09-storage-loss-then-consumer-slow/state.sqlite3) |
| A→B→C | 15/60 vs 60/60 | 15/60; 45 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/10-lost-reply-then-consumer-slow-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/unprotected/10-lost-reply-then-consumer-slow-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/unprotected/10-lost-reply-then-consumer-slow-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/10-lost-reply-then-consumer-slow-then-storage-loss/state.sqlite3) | 60/60; 45 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/10-lost-reply-then-consumer-slow-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/protected/10-lost-reply-then-consumer-slow-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/protected/10-lost-reply-then-consumer-slow-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/10-lost-reply-then-consumer-slow-then-storage-loss/state.sqlite3) |
| A→C→B | 15/60 vs 60/60 | 15/60; 45 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/11-lost-reply-then-storage-loss-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/unprotected/11-lost-reply-then-storage-loss-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/unprotected/11-lost-reply-then-storage-loss-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/11-lost-reply-then-storage-loss-then-consumer-slow/state.sqlite3) | 60/60; 45 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/11-lost-reply-then-storage-loss-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/protected/11-lost-reply-then-storage-loss-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/protected/11-lost-reply-then-storage-loss-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/11-lost-reply-then-storage-loss-then-consumer-slow/state.sqlite3) |
| B→A→C | 30/60 vs 60/60 | 30/60; 30 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/12-consumer-slow-then-lost-reply-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/unprotected/12-consumer-slow-then-lost-reply-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/unprotected/12-consumer-slow-then-lost-reply-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/12-consumer-slow-then-lost-reply-then-storage-loss/state.sqlite3) | 60/60; 30 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/12-consumer-slow-then-lost-reply-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/protected/12-consumer-slow-then-lost-reply-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/protected/12-consumer-slow-then-lost-reply-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/12-consumer-slow-then-lost-reply-then-storage-loss/state.sqlite3) |
| B→C→A | 45/60 vs 60/60 | 45/60; 15 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/13-consumer-slow-then-storage-loss-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/unprotected/13-consumer-slow-then-storage-loss-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/unprotected/13-consumer-slow-then-storage-loss-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/13-consumer-slow-then-storage-loss-then-lost-reply/state.sqlite3) | 60/60; 15 retries; 0.816466s; **met** — [Summary](submission_evidence/use_case_2/protected/13-consumer-slow-then-storage-loss-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/protected/13-consumer-slow-then-storage-loss-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/protected/13-consumer-slow-then-storage-loss-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/13-consumer-slow-then-storage-loss-then-lost-reply/state.sqlite3) |
| C→A→B | 30/60 vs 60/60 | 30/60; 30 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/14-storage-loss-then-lost-reply-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/unprotected/14-storage-loss-then-lost-reply-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/unprotected/14-storage-loss-then-lost-reply-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/14-storage-loss-then-lost-reply-then-consumer-slow/state.sqlite3) | 60/60; 30 retries; 0.833096s; **met** — [Summary](submission_evidence/use_case_2/protected/14-storage-loss-then-lost-reply-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/protected/14-storage-loss-then-lost-reply-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/protected/14-storage-loss-then-lost-reply-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/14-storage-loss-then-lost-reply-then-consumer-slow/state.sqlite3) |
| C→B→A | 45/60 vs 60/60 | 45/60; 15 failed; 0.335228s; **not met** — [Summary](submission_evidence/use_case_2/unprotected/15-storage-loss-then-consumer-slow-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/unprotected/15-storage-loss-then-consumer-slow-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/unprotected/15-storage-loss-then-consumer-slow-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/unprotected/15-storage-loss-then-consumer-slow-then-lost-reply/state.sqlite3) | 60/60; 15 retries; 0.816466s; **met** — [Summary](submission_evidence/use_case_2/protected/15-storage-loss-then-consumer-slow-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/protected/15-storage-loss-then-consumer-slow-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/protected/15-storage-loss-then-consumer-slow-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/15-storage-loss-then-consumer-slow-then-lost-reply/state.sqlite3) |

Without protection, all 11 schedules containing A failed; the 5 without A passed. All failed submissions were dependency errors, not pending requests. Archive and memory were correct for committed results only. Quick failures explain the deceptively low unprotected latency.

With protection, A starting first, second or third required 45, 30 or 15 retries (105, 90 or 75 starts). B-only and C-only required none. Every protected run had 60 acknowledged writes, matching reads and unique archive entries, correct memory, and zero pending work. The latest B-related reader completion was 26.8 s.

An independent [pilot triple](submission_evidence/use_case_2/pilot-protected/) reproduced A→B→C: 105 starts, 60 completed and 60 archive records.

## 6. Protection order

My chosen order is:

```text
deadline (6 s from original submission)
  → queue (6 active admissions, up to 20 waiting)
    → retry (max 3 attempts, exponential backoff, jitter)
      → attempt-timeout (600 ms per attempt)
        → AI worker and result path
```

The outer deadline covers queueing, waits and retries. Queue admission stays occupied during backoff. The inner 600 ms timeout gives each attempt a new budget, while retry remains bounded by six seconds overall. A lost reply can require duplicate compute, but the lab commits one logical revision. Outbox/inbox are separate event-boundary protections.

I excluded a circuit breaker because brief lost replies are recoverable; opening it might reject useful requests. A sustained outage could justify one, but I did not test that. Degradation would violate the fresh-revision requirement.

The comparison changes only the order to `deadline → queue → attempt-timeout → retry`. The 600 ms timer now covers the entire retry sequence, including backoff, rather than each attempt.

| Schedule | Chosen order: completed / timeouts / starts / max latency | Changed order: completed / timeouts / starts / max latency | Comparison evidence |
| --- | --- | --- | --- |

| A→B | 60 / 0 / 105 / 0.833096s | 25 / 35 / 105 / 0.600000s | [Summary](submission_evidence/use_case_2/protected/04-lost-reply-then-consumer-slow/summary.json) · [Command](submission_evidence/use_case_2/protected/04-lost-reply-then-consumer-slow/config.json) · [Observations](submission_evidence/use_case_2/protected/04-lost-reply-then-consumer-slow/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/04-lost-reply-then-consumer-slow/state.sqlite3); [Summary](submission_evidence/use_case_2/order-ab/summary.json) · [Command](submission_evidence/use_case_2/order-ab/config.json) · [Observations](submission_evidence/use_case_2/order-ab/observations.jsonl) · [Records](submission_evidence/use_case_2/order-ab/state.sqlite3) |
| A→B→C | 60 / 0 / 105 / 0.833096s | 25 / 35 / 105 / 0.600000s | [Summary](submission_evidence/use_case_2/protected/10-lost-reply-then-consumer-slow-then-storage-loss/summary.json) · [Command](submission_evidence/use_case_2/protected/10-lost-reply-then-consumer-slow-then-storage-loss/config.json) · [Observations](submission_evidence/use_case_2/protected/10-lost-reply-then-consumer-slow-then-storage-loss/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/10-lost-reply-then-consumer-slow-then-storage-loss/state.sqlite3); [Summary](submission_evidence/use_case_2/order-abc/summary.json) · [Command](submission_evidence/use_case_2/order-abc/config.json) · [Observations](submission_evidence/use_case_2/order-abc/observations.jsonl) · [Records](submission_evidence/use_case_2/order-abc/state.sqlite3) |
| C→B→A | 60 / 0 / 75 / 0.816466s | 49 / 11 / 75 / 0.600000s | [Summary](submission_evidence/use_case_2/protected/15-storage-loss-then-consumer-slow-then-lost-reply/summary.json) · [Command](submission_evidence/use_case_2/protected/15-storage-loss-then-consumer-slow-then-lost-reply/config.json) · [Observations](submission_evidence/use_case_2/protected/15-storage-loss-then-consumer-slow-then-lost-reply/observations.jsonl) · [Records](submission_evidence/use_case_2/protected/15-storage-loss-then-consumer-slow-then-lost-reply/state.sqlite3); [Summary](submission_evidence/use_case_2/order-cba/summary.json) · [Command](submission_evidence/use_case_2/order-cba/config.json) · [Observations](submission_evidence/use_case_2/order-cba/observations.jsonl) · [Records](submission_evidence/use_case_2/order-cba/state.sqlite3) |

The changed order timed out 35 callers in A→B and A→B→C, and 11 in C→B→A. A→B also recorded 35 late worker completions: an expired caller slot does not necessarily cancel remote work. All three runs fail the useful-completion contract; a lower 0.600 s max time is not an improvement.

## 7. Recovery and streaming investigation

### Investigation 1: keys, partitions and parallelism

Conversation keys keep a conversation’s events in one partition, without implying global ordering. Under the slow-reader fault, four partitions/consumers finished by 26.72 s, versus 29.12 s with one. Both returned 60 fresh responses within 0.335228 s and processed all unique revisions. Four consumers provide backlog headroom at added resource cost; consumers exceeding partitions add no partition-level parallelism. Evidence: [Four partitions](submission_evidence/use_case_2/protected/02-consumer-slow/) and [one partition](submission_evidence/use_case_2/partitions-one/).

### Investigation 2: retention and replay

Two healthy replay runs changed only retention. At 120 s, all 60 events remain and the replay reader reconstructs eight correct keys, texts, versions and deletion fields without new AI requests. Replay omits the live view’s empty reference field, so records are not byte-identical. At 10 s, all events have expired by the stop time: live memory still has eight entries but replay rebuilds none.

| Retention | Retained event count at stop | Rebuilt records | New requests | Recovery verdict |
| --- | ---: | ---: | ---: | --- |
| 120 s | 60 | 8 | 0 | Met for replay of this workload |
| 10 s | 0 | 0 | 0 | Not met for full replay |

Evidence: [Summary](submission_evidence/use_case_2/replay-long/summary.json) · [Command](submission_evidence/use_case_2/replay-long/config.json) · [Observations](submission_evidence/use_case_2/replay-long/observations.jsonl) · [Records](submission_evidence/use_case_2/replay-long/state.sqlite3); [Summary](submission_evidence/use_case_2/replay-short/summary.json) · [Command](submission_evidence/use_case_2/replay-short/config.json) · [Observations](submission_evidence/use_case_2/replay-short/observations.jsonl) · [Records](submission_evidence/use_case_2/replay-short/state.sqlite3). I retain 120 seconds in the final configuration and do not compact because the archive needs every revision. In production, the retention duration must be negotiated with storage cost, privacy policy, and maximum recovery interval.

### Investigation 3: duplicate messages and delayed old versions

Duplicate delivery is allowed in Case 2; delayed-event testing is an extra probe, not a substitute for the required matrix.

| Probe | Observed result | Verdict | Evidence |
| --- | --- | --- | --- |
| Duplicate delivery, inbox on | 105 published copies, 90 duplicate reader effects suppressed across two readers, 60 unique archive entries, correct memory. | Met | [Summary](submission_evidence/use_case_2/duplicates-inbox/summary.json) · [Command](submission_evidence/use_case_2/duplicates-inbox/config.json) · [Observations](submission_evidence/use_case_2/duplicates-inbox/observations.jsonl) · [Records](submission_evidence/use_case_2/duplicates-inbox/state.sqlite3) |
| Same fault, inbox off | 105 archive records for 60 unique IDs, 45 repeated records; correct memory versions alone do not prove archive correctness. | Not met | [Summary](submission_evidence/use_case_2/duplicates-no-inbox/summary.json) · [Command](submission_evidence/use_case_2/duplicates-no-inbox/config.json) · [Observations](submission_evidence/use_case_2/duplicates-no-inbox/observations.jsonl) · [Records](submission_evidence/use_case_2/duplicates-no-inbox/state.sqlite3) |
| Delayed older events, inbox on | 15 delayed publications and 11 older memory updates ignored; 60 unique archive records and correct final memory values. | Met in this probe | [Summary](submission_evidence/use_case_2/late-order/summary.json) · [Command](submission_evidence/use_case_2/late-order/config.json) · [Observations](submission_evidence/use_case_2/late-order/observations.jsonl) · [Records](submission_evidence/use_case_2/late-order/state.sqlite3) |

Inbox deduplicates local reader effects by event ID; broker acknowledgment does not establish reader completion. STREAM decouples slow history processing from interactive responses. Outbox preserves publication intentions during an outage but cannot guarantee arbitrary external effects exactly once or extend the caller deadline.

Slow direct handling induced 90 retries and three waiting requests, illustrating overload and progressive collapse. Asynchronous history and bounded retries avoid that coupling in the selected configuration. Backoff and jitter reduce synchronized retry risk; production cell isolation or standby sites are untested design alternatives.

## 8. Recommendation and limitations

I recommend direct requests, STREAM result events, SINGLE_LEADER with ACK_QUORUM and READ_OWN_WRITES, outbox/inbox, and deadline → queue → retry → attempt-timeout. This command reproduces the representative triple; omit fault flags for the baseline.

```bash
python final_project/distributed_ai_lab.py run \
  --use-case 2 --requests 60 --rate 3 --duration 60s --recover-at 25s \
  --partitioning SLOTS --request-routing FORWARD \
  --leader-replication SINGLE_LEADER --replication STATE \
  --write-completion ACK_QUORUM --conflicts APP_RECONCILE \
  --processing-guarantees AT_LEAST_ONCE --resume LOG \
  --session-models READ_OWN_WRITES --leader-election RAFT_STYLE \
  --atomic-commit SINGLE_KEY_ONLY \
  --messaging-streaming STREAM --messaging-use events \
  --event-use memory --event-use archive --event-key conversation \
  --outbox on --inbox on --retention 120s --producer-acks all \
  --runners 3 --runner-capacity 2 --workers 6 --queue-limit 20 \
  --partitions 4 --consumers 4 --pending-limit 200 \
  --mitigation deadline --mitigation queue --mitigation retry \
  --mitigation attempt-timeout --deadline 6s --attempt-timeout 600ms \
  --max-attempts 3 --backoff exponential --jitter on \
  --fault lost-reply@5s --fault consumer-slow@10s --fault storage-loss@15s
```

This uses the protected matrix settings plus explicit defaults. The normal 2-second target was verified per request, even though the configured deadline is 6 seconds for failure service.

All assessed normal and failure schedules passed with the recommended configuration, and delayed events did not overwrite newer revisions in the extra probe. Failed alternatives are documented above. Leader failure, isolation of the leader, longer outages, process crashes, slower inference and demand beyond available capacity remain untested.

In production, inference time depends on prompt and answer lengths; the lab uses fixed timing, strict worker rotation, repeated answers and no conversation-history input. Simulated storage and broker acknowledgments do not prove consensus or durability. SQLite provides local transactions only; reader recovery preserves the simulated journal/offset store. A real retained stream requires durable replicated logs, partition leadership, consumer coordination, access control and appropriate retention. External exactly-once effects require separate business idempotency.

Offline document analysis might favor queued requests and buffering. Interactive writing benefits from the measured short request path and independent history recovery.

## 9. Individual Contribution and Sources

For my individual project, I focused on Use Case 2, evaluating how an AI writing assistant can remain responsive while maintaining consistent conversation history during system failures. With AI assistance, I compared different storage configurations, messaging methods, and resilience strategies to develop a recommended configuration. 

The course materials used for this project include:

- Case 2 description and requirements
- Final Project README
- Lab Reference Guide
- Resilience Study Guide
- Messaging and Streaming Outline

All supporting experiment results and configuration files are included in the [submission_evidence/use_case_2/](submission_evidence/use_case_2/) folder.
