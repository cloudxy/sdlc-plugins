# Data Collector Excellence & Review Rubric

Apply alongside [collect SKILL.md](../SKILL.md) across `01-define/tracking.md`, `02-shape/collect/*`, `data/tracking-plan.yaml`, `03-impl/collect-evidence.md` and `04-verify/collect-validation.md`.

## 1. Stage & Track Calibration

| Track | Excellence Bar | Reject (`major` / `blocker`) |
|---|---|---|
| `tracking` (`01-define/tracking.md` · `tracking-impl.md`) | Metric-derived `EV-n` anchored to `J-n` and `metrics.yaml`; `object_action` past-tense `snake_case`; server truth for money/orders; runnable `qa` checks | Button-named events (`click_btn`), duplicate events per behavior, unimplemented events marked `active`, or plaintext PII |
| `source` (`data-source-analysis.md`) | Explicit ToS/access contract, rate budget, schema, CDC/webhook ordering & replay boundaries, failure classification and recovery checkpoints | Bypassing CAPTCHAs/paywalls, unauthorized proxy/UA rotation pools, or copying third-party copyrighted works |
| `implement` & `validate` (`collect-validation.md`) | Scoped `source_writes`; real sample IDs traced across `emitted → accepted → persisted → queryable` with dedup and count/sum reconciliation | Claiming collection complete from design docs, mock runs, or client HTTP `200` alone |

## 2. Offline SDK, CDC & Webhook Engineering

- **Identity stitching & offline SDK isolation**: Signup/login links `anonymous_id` to `user_id` server-side; logout rotates `anonymous_id`. Offline-capable client SDKs bound ring-buffer size, record both `event_time_client` and `event_time_server` plus `client_seq`, never re-stamp pre-logout queued events with the next user's identity, and purge unconsented queues on opt-out.
- **CDC completeness**: Preserve source commit ordering (`LSN` / binlog offset / `op_ts`), hard-delete tombstones, and watermark-aligned snapshot-to-log handoff with idempotent `(pk, lsn)` merge — never rely on `updated_at` polling alone when deletes or sub-second updates exist.
- **Webhook durability**: Verify cryptographic signature and replay window over raw request bytes BEFORE parsing; persist raw payload + `delivery_id` to a durable inbox before returning fast `2xx` ACK; pair push with periodic cursor reconciliation.

## 3. External Crawler Hygiene & Recovery Boundaries

- **Identity vs payload hashing**: Separate `url_key` (deduplication by full URL and request body) from `content_hash` (normalized business payload digest for change detection), validating item types/ranges at source before queue handoff.
- **Ownership, blast radius & `confirmed-empty`**: Verify claim-to-pending recovery and commit rights under the actual storage permissions; bind checkpoints to business keys (never viewport pixels); halt tasks sharing a failed account/quota ledger while independent healthy sources continue; persist valid `data: []` as `confirmed-empty` distinct from `missing`/timeout.
- **Recurring sources**: Walk one real task through [selection, recovery and consumer readback](collection-cases.md). Check the producer and consumer versions, the resource sharing a limit, and the smallest group that can be replayed safely. Reject a proposed rollout presented as live, a retry that mixes old and new pages, or a destination claim based solely on a completion index.

## 4. Grouped and recurring collection

- **Prove ownership at acquisition.** Record the expected members, actual worker and batch per member, including targeted and resumed paths. A single final submitter can hide split work. Use a member-level baseline for member-level skipping. If it is unavailable, surface the skip policy for decision.
- **Trace admission and recovery separately.** Show the effective configuration after precedence resolution, including absent, empty and zero settings. Check that selection and dispatch agree on the authorized session and quota scope. Preserve attempts across retries. Recheck admission after restart and protect a refreshed credential against a late invalidation.
- **Check source coverage before promotion.** Contrast a successful empty response, a truncated list, a late response and a missing packet. Trace the first request after recovery. Separate end of page, task and worker. Within the approved deduplication scope, test changed request bodies and a later collection round that legitimately returns revised content.
- **Match the actual handoff.** Exercise the consumer's parser for strict operational events and the agreed source checks for raw business rows. Preserve task and source identities separately. Reconcile expected member keys and periods, including successful empty units, before releasing the group for downstream section updates.
