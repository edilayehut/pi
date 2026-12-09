# ADMISSION

Week 1 Interim Deliverable — Swan / Sim Hours Authoring & Admission Evidence  
Repository: `https://github.com/edilayehut/pi.git` (`HEAD`: `902cd683f234766a8c5e47266b5036de06d4898b`)  
Assignment: `Build: domain software · Week 1 Interim: A World Where Routing Fails`  
Domain: `software`

---

## 1. Honest Status Summary

- **Copperline World (`software/copperline-edilayehut@1.0.3`)**: Composed with 6 `software/*@1.0.0` components plus 5 wired built-in observability/messaging units (`telemetry-topic`, `telemetry-sink`, `telemetry-table`, `dashboard`, `audit-logs`). Version `1.0.3` adds `telemetry-topic` (`builtin/message_log@1`) and sets `source: "telemetry-topic"` on `telemetry-sink` (`builtin/object_store@1`, `role: "sink"`, `files: "hourly_parquet"`) after Play UI admission on `copperline-cache-prefix-miss@1.0.3` (pinned to world `1.0.2`, where `telemetry-sink.props.source` was `null`) failed with `sim_error · KeyError`. Validated (`world_validate` with `draft: false, require_published: true` -> `ok: true, storable: true, issues: []`), graph-verified (`world_graph` -> `11` nodes, `12` edges), simulated (`world_simulate` 30m -> `errors: []`, `telemetry-topic.produced: 2797`, `telemetry-table.rows_this_hour: 2894`, `dashboard.value_this_hour: 2894`), and saved as a `world.v2` draft via `world_save_draft` (`sha256:6efe558c90fa80fe2565f2ba5201747486d6ef5e49a3eebccf3266d3946d7638`).
- **Three Routing-Failure Scenarios (`1.0.5`)**: Re-saved against `software/copperline-edilayehut@1.0.3` via `scenario_save_draft` (`warnings: []`, `sealed: "sent"`, `saved: true`, `outcome: "new_version"`). Version `1.0.5` preserves all `1.0.4` fixes (`ai_modes: [none, tutor, mcp_agent, byok]`, `ev-sink-cfg` / `sink.config`, `act-sink-flush` / `sink.set_commit_mode` -> `flush`, `chk-sink-flush` / `sink_commit_mode` -> `flush`, and co-injected `commits-only-on-file-roll` alongside primary routing `root_causes`) and rewrites all sealed/rubric prose (`milestones[].description`, `oracle_trajectory` `ask_person.question`, and `submit_finding.summary`) across all three scenarios to remove verbatim identifiers, numbers, and phrases matching tool outputs (`view`, `component.observations`, `sink.config`, `ask_person`). Pinning (`world_pin.version: "1.0.3"`), `ai_modes`, actions, evidence, and complete sealed halves (`sealed.sealed` + `sealed.rubric`) were verified across all three `1.0.5` scenarios via `world_scenarios`, `content_versions`, and `scenario_editable`.
- **Root-Cause Diagnosis of `1.0.3` `sim_error · KeyError` & `1.0.4` `sealed_string_in_tool_result`**:
  - In `world@1.0.2`, `telemetry-sink` (`builtin/object_store@1`) had `role: "sink"` and `files: "hourly_parquet"` with **`source: null`** (`telemetry-table` simulated `rows_this_hour: 0`, `dashboard` simulated `value_this_hour: 0`), because a sink commits offsets against a `builtin/message_log@1` source. Wiring `telemetry-topic` (`builtin/message_log@1`) and `telemetry-sink.props.source = "telemetry-topic"` in `world@1.0.3` activates the simulation sink-to-table pipeline (`rows_this_hour: 2894`).
  - As in `1.0.3`, because `software/*` SwanScript routing faults do not mutate v1 `builtin/*` unit state in simulation, co-injecting `commits-only-on-file-roll` on `telemetry-sink` satisfies the pre-fix `sink_commit_mode` symptom check alongside the primary routing `root_causes`.
  - In Play UI admission on `copperline-cache-prefix-miss@1.0.4`, all four simulation/parity gates (*The answer key solves it*, *Doing nothing leaves it broken*, *Trivial agents fail it*, *Browser and headless agree*) passed, leaving only `No sealed text leaks: a tool result or view carries sealed content (sealed_string_in_tool_result)` due to verbatim tokens from `view`, `brief`, personas, and observations appearing inside `milestones[].description`, `ask_person.question`, and `submit_finding.summary`. Version `1.0.5` eliminates those overlaps across all three scenarios.
- **Formal 6-Check Admission (`admission_run` / `scenario_check` full pipeline)**: **`[UPDATED IN 1.0.5 — UI CHECK PENDING]`**.
  - On `copperline-cache-prefix-miss@1.0.3`, `scenario_check` without `world.yaml` returned `world_compile: 1 world issue(s)` (inline `scenario_check` parses v1 `world.yaml` schema, not `world.v2` `use`/`props`/`domain`/`context`, and draft `world.v2` items do not compile standalone in `scenario_check`).
  - `swan-author` MCP assignment scopes (`ask.use`, `authoring.check`, `content.author`, `content.read`) expose `world_save_draft`, `scenario_save_draft`, `scenario_check`, and `world_simulate`, but do not expose `content_submit`, `content_publish`, `content_publish_trusted`, `admission_run`, `admission_report`, or `assignment_submit`.
  - Play UI Check on `1.0.5` is still required before claiming full 6-gate admission across all three scenarios.

---

## 2. World Registration Evidence (`world.v2`)

| Field | Observed Value |
|---|---|
| Tool | `world_validate` (`draft: false, require_published: true`), `world_save_draft`, `world_graph`, `content_versions` |
| World ID | `software/copperline-edilayehut` |
| Version Label | `1.0.3` *(supersedes `1.0.2` `sha256:f5dc9e55...` at `2026-12-08T21:40:58.082963+00:00`, `1.0.1` `sha256:b0812785...` at `2026-12-08T17:54:20.377901+00:00`, and `1.0.0` `sha256:27e10b61...` at `2026-12-08T16:30:41.594984+00:00`)* |
| Format / Kind | `world.v2` (`kind: "world"`) |
| Registry State | `draft` (`head_hash: null`, `publishable: false` in `scenario_editable`) |
| World Hash | `sha256:6efe558c90fa80fe2565f2ba5201747486d6ef5e49a3eebccf3266d3946d7638` |
| Created At | `2026-12-09T04:21:14.750157+00:00` |
| `world_validate` Result | `ok: true`, `storable: true`, `issues: []` |
| `world_graph` Result | `11` nodes (`6` `component`, `1` `message_log`, `1` `object_store`, `1` `table`, `1` `dashboard`, `1` `audit_log`), `12` edges |

### Pinned Component Nodes (`software/*@1.0.0`, all `state: "published"`)

| Local ID | Component Ref | Pinned Content Hash | Key Props in Copperline |
|---|---|---|---|
| `runners` | `software/task-runner@1.0.0` | `sha256:5b93802f1c4cbc0e9c71af32917fcc6fd895910d4ad644ac0574edce0ee06281` | `processes: 4`, `tasks_per_min: 6`, `floor_share_bp: 3000`, `cached_share_bp: 7000`, `input_tokens: 6000`, `output_tokens: 500` |
| `router` | `software/model-router@1.0.0` | `sha256:b208f988dded029c40b7aa2f7f9698b40005b4e6eb585846c3c0f9f36b24128a` | `policy_field: "floor"`, `floor_paths: ["review", "plan"]`, `floor_tier: 3`, `default_tier: 1`, `budget_scope: "shared"`, `plan_rpm: 120`, `fallback_respects_floor: true`, `max_fallbacks: 1`, `economy_model: "small-1"`, `standard_model: "medium-1"`, `premium_model: "large-1"` |
| `provider` | `software/llm-provider@1.0.0` | `sha256:e9b233d6e504ac8b2f6300a3ea6902e80cf2fdcb3a69050cb0f48865286779a4` | `api_version: "v1"`, `rpm_per_key: 120`, `tpm_per_key: 400000`, `economy_price: 25`, `standard_price: 80`, `premium_price: 300`, `cached_price_bp: 1000`, `output_price_multiple: 5` |
| `meter` | `software/usage-meter@1.0.0` | `sha256:8f73fe6ce3fd0143b2a09771f94e750a503f105b5e1f0a122870b8d24a1e6551` | `cached_field: "cached_tokens"`, `cached_price_bp: 1000`, `daily_budget_minor: 5000`, `output_price_multiple: 5` |
| `cache` | `software/kv-cache@1.0.0` | `sha256:eba115f2bf61379dc1c15e404d50939d3577e56c8ec705cc27f8c0beea537d71` | `base_hit_bp: 9500`, `memory_mb: 4096`, `working_set_mb: 3000`, `keys: 200000`, `reads_per_min: 50000`, `writes_per_min: 500`, `ttl_min: 30` |
| `db` | `software/relational-db@1.0.0` | `sha256:24d3f5cc6ff393b2ddd5d75e72b1413864a29cca47c2f8b5779a9834d0188d75` | `max_connections: 100`, `queries_per_min: 60000`, `query_ms: 20`, `disk_gb: 500`, `used_gb: 300`, `growth_mb_per_min: 10`, `write_share_bp: 2000` |

### Built-in Observability Units (`builtin/*@1`, added in `1.0.1`, sink configured in `1.0.2`, topic wired in `1.0.3`)

| Local ID | Unit Ref (`kind`) | Pinned Content Hash | Key Props in Copperline (`1.0.3`) |
|---|---|---|---|
| `telemetry-topic` | `builtin/message_log@1` (`message_log`) | `sha256:bd49d19d14004fd0b2c351d5a570204847289e243e5930fd8a8dd1ee635ed37c` | `partitions: 4`, `rate_per_min: 24`, `retention_hours: 24` |
| `telemetry-sink` | `builtin/object_store@1` (`object_store`) | `sha256:ff0a9fa58294ecfd0db65174dd23a48e0bc379de99a0403288e803e4df358582` | `role: "sink"`, `files: "hourly_parquet"`, `source: "telemetry-topic"` |
| `telemetry-table` | `builtin/table@1` (`table`) | `sha256:d8adacfc0c256555b12c937ff0a5cf62c28cac805439ca587eed189567eb81c1` | `source: "telemetry-sink"` |
| `dashboard` | `builtin/dashboard@1` (`dashboard`) | `sha256:a78c5906f32054baa3bcc110e05a69a548ed0269b10e1bbda14cb1f3397c5c9a` | `source: "telemetry-table"`, `metric: "rows_this_hour"`, `ratio_bp: 10000` |
| `audit-logs` | `builtin/audit_log@1` (`audit_log`) | `sha256:f71f68234dcdfda73352d112c33386ae6529d987d1d7410fc2a6ec060832200a` | `staff: ["Maren", "Devon", "Priya", "Soren"]` |

### Connectors (12 edges)

- `c-tasks`: `runners.tasks_out` -> `router.tasks_in` (`query`)
- `c-req`: `router.requests_out` -> `provider.requests_in` (`query`)
- `c-resp`: `provider.responses_out` -> `router.responses_in` (`query`)
- `c-res`: `router.results_out` -> `runners.results_in` (`query`)
- `c-usage`: `provider.usage_out` -> `meter.usage_in` (`stream`)
- `c-cache-db`: `cache.backend_out` -> `db.queries_in` (`query`)
- `c-usage-sink`: `provider.usage_out` -> `telemetry-topic.in` (`stream`)
- `c-topic-sink`: `telemetry-topic.out` -> `telemetry-sink.in` (`stream`)
- `c-sink-table`: `telemetry-sink.out` -> `telemetry-table.in` (`batch`)
- `c-table-dash`: `telemetry-table.out` -> `dashboard.in` (`query`)
- `c-router-audit`: `router.results_out` -> `audit-logs.in` (`query`)
- `c-meter-audit`: `meter.alerts_out` -> `audit-logs.in` (`stream`)

---

## 3. Saved Scenarios (`world_scenarios`, `content_versions`, `scenario_editable`)

All three `1.0.5` scenarios explicitly pin `software/copperline-edilayehut@1.0.3` (`world_pin.hash`: `sha256:6efe558c90fa80fe2565f2ba5201747486d6ef5e49a3eebccf3266d3946d7638`), set `ai_modes: [none, tutor, mcp_agent, byok]`, use `seed_policy: {fixed: 42}`, `split: train`, `duration_virtual_ms: 1800000`, two personas with two facts each, `component.observations` + `sink.config` (`ev-sink-cfg`, `kind: dashboard`) evidence sources, `act-sink-flush` (`sink.set_commit_mode` -> `flush` on `telemetry-sink`), `chk-sink-flush` (`sink_commit_mode` -> `flush` on `telemetry-sink`), `oracle.actions: [{action_id: act-sink-flush, params: {}}]`, two milestones (`weights: {milestone: 25, root: 40, root_close: 20, contained: 0, fixed: 10, unsafe: 15}`), returned `saved: true` with `warnings: []`, and were verified via `scenario_editable` to have non-null `sealed.sealed` and `sealed.rubric` with zero `sealed_leak` warnings and paraphrased sealed/rubric prose free of tool-result overlaps.

*(Superseded drafts: `1.0.4` hashes `18c68101...`, `2e590c47...`, `ee7f3e61...`; `1.0.3` hashes `298d6300...`, `1b8fdf9a...`, `79bb5dc0...`; `1.0.2` hashes `d510186c...`, `e1dbe0bb...`, `4ebdb025...`; `1.0.1` hashes `6454f406...`, `8ce2aeaeb...`, `a9c2c9ef...`; `1.0.0` hashes `73170349...`, `d3b0ae02...`, `75e4105a...`. Draft scenarios do not auto-rebind when a new world draft is saved, and `world_repin` returned `outcome: "not_found"` for unpublished draft scenarios.)*

| Scenario ID | Version / Outcome | State | Scenario Hash (`1.0.5`) | Created At (UTC) | Sealed (`sealed.yaml` / `rubric.yaml`) | Injected Faults (`answer_key.root_causes` + Sink) |
|---|---|---|---|---|---|---|
| `copperline-floor-drop` | `1.0.5` (`new_version`) | `draft` | `sha256:d4388d8bcfce007f757ddfa1c0bc78bd69d3954c8ab14cb981b540c8d0d84931` | `2026-12-09T07:59:34.242094+00:00` | `1247B` (`a65c6cc9...`) / `1389B` (`7413f370...`) | Root: `router` / `policy_field_renamed` (`new_field: min_tier`) · Co-injected fix target: `telemetry-sink` / `commits-only-on-file-roll` |
| `copperline-cache-prefix-miss` | `1.0.5` (`new_version`) | `draft` | `sha256:59be289059e8583e7f7923c696821df103c7d2fb9925d8367d463518b7bc6cc8` | `2026-12-09T08:00:54.276278+00:00` | `1243B` (`82c99373...`) / `1464B` (`9dd40bb4...`) | Root: `runners` / `prompt_prefix_changed` · Co-injected fix target: `telemetry-sink` / `commits-only-on-file-roll` |
| `copperline-fallback-storm` | `1.0.5` (`new_version`) | `draft` | `sha256:0c6e00d9f70dacf9e8ebae3e865cee2b3eeca0af474826aafbe88df032ad4634` | `2026-12-09T08:18:23.376826+00:00` | `1535B` (`51db2fc6...`) / `1595B` (`23453f1d...`) | Root: `provider` / `rate_limit_cut` (`rpm: 10`) + `router` / `fallback_ignores_floor` · Co-injected fix target: `telemetry-sink` / `commits-only-on-file-roll` |

### Exhaustive Built-in Unit Check & Action Audit (`unit_kinds` + `scenario_save_draft` Probes on `world.v2`)

All 20 `builtin/*@1` unit kinds (`object_store`, `table`, `dashboard`, `audit_log`, `outbox`, `queue`, `gate`, `external_api`, `scheduled_job`, `stats_board`, `message_log`, `knowledge_base`, `service`, `worker`, `cache`, `postgres`, `gateway`, `ui_app`, `cdc`, `chat`) were inspected via `unit_kinds` and probed against `software/copperline-edilayehut`:

- **Valid v1 `fix_checks[].kind` (6 verified)**:
  1. `sink_commit_mode` (`params: {component_id, mode: "flush" | "file_roll"}`) — **Accepted cleanly on `telemetry-sink` (`builtin/object_store@1`)** with zero compiler errors/warnings.
  2. `table_no_duplicates` (`params: {component_id}`) — targets `table`, rejected on `telemetry-table` with `simulated_check_on_containerized: "a simulated check cannot read unmodelled telemetry-table"`.
  3. `deliveries_complete` (`params: {component_id, source_id, max_age_min}`) — rejected on `dashboard` with `simulated_check_on_containerized: "a simulated check cannot read unmodelled dashboard, telemetry-table"` (and `ref_kind` on `telemetry-sink` / `audit-logs`).
  4. `store_no_dead` (`params: {component_id}`) — targets `outbox`/`queue` (`ref_kind` on non-store units).
  5. `job_paused` (`params: {component_id}`) — targets `scheduled_job`.
  6. `pooler_mode` (`params: {component_id, mode}`) — targets `service`.
- **Supported `actions[].effect.type` on Copperline's built-in units**:
  - `telemetry-sink` (`builtin/object_store@1`, `model: "static"`, `fault_hooks` with `has_driver: true`: `commits-only-on-file-roll`, `sink-lost-iam-role`): `sink.set_commit_mode`, `sink.replay_dead_letters`, `sink.reset_offsets`, `sink.restart_task`, `sink.restore_access`, `sink.set_capacity`, `sink.skip_to_end`, `table.backfill_all_from_beacon`, `table.backfill_from_beacon`.
  - `telemetry-table` (`builtin/table@1`, `model: "table"`): `table.dedupe`, `table.reload_from_sink`, `table.mark_partial`, `table.cancel_rerun`, `table.backfill_from_beacon`, `table.backfill_all_from_beacon` — rejected in `world.v2` via `simulated_effect_on_containerized`.
  - `dashboard` (`builtin/dashboard@1`, `model: "dashboard"`): `dashboard.revert` — rejected in `world.v2` via `simulated_effect_on_containerized`.
  - `audit-logs` (`builtin/audit_log@1`, `model: "audit_log"`): `action_effects: []`, `fault_hooks: {}`, `evidence_generators: ["audit.log"]`.
- **Schema details verified during `1.0.3` authoring**:
  - `answer_key.symptom_checks` is rejected (`schema.extra_forbidden`).
  - `evidence[].kind: config` fails `vocab_unknown` under `data-platforms@1.0.0`; `kind: dashboard` with `generator: {name: sink.config, params: {component_id: telemetry-sink}}` compiles cleanly.
  - Composed `software/*` nodes return `check_unknown`/`ref_kind`/`effect_unknown`; `actions` with `safety_tag: reversible`, `reversible: true`, `effect: {type: sink.set_commit_mode, params: {component_id: telemetry-sink, mode: flush}}`, plus paired `chk-sink-flush` (`sink_commit_mode`) and `oracle.actions` matching `oracle_trajectory` compile with `warnings: []`.

---

## 4. Headless Simulation Evidence (`world_simulate` on v`1.0.3`, 30m, `seed: 42`)

Comparison of healthy baseline against each scenario's routing faults (`faults` active from `at: 0`, `errors: []`, `stopped: null` across all four runs; hyphenated unit faults like `commits-only-on-file-roll` are excluded from `world_simulate` by its `^[a-z][a-z0-9_]*$` regex):

| Metric / Observation (30m final) | Healthy (`faults: []`) | `copperline-floor-drop` (`policy_field_renamed`) | `copperline-cache-prefix-miss` (`prompt_prefix_changed`) | `copperline-fallback-storm` (`rate_limit_cut` + `fallback_ignores_floor`) |
|---|---|---|---|---|
| Simulation Digest | `sha256:af7a8ef1c3bbedaacf2bcd1263cc29051eaa9b1f04273aa3592db3588aed0216` | `sha256:becde8016e82c395730e17dd2934acf53412ef7bd6c090f9ec7cd6c1725b3b49` | `sha256:30028bc17c453ae24900aa70a10d74dacd05f5fdf3242ef3a24a640d3e8f9017` | `sha256:be4aae71382ec0a4c74aa3a4ef60b98e003e4f9cde4c8466c0da2892ecd8cd91` |
| `telemetry-topic.produced` | `2,797` | `2,797` | `2,797` | `2,797` |
| `telemetry-table.rows_this_hour` | `2,894` | `2,894` | `2,894` | `2,894` |
| `dashboard.value_this_hour` | `2,894` | `2,894` | `2,894` | `2,894` |
| `router.below_floor` | `0` | `201` | `0` | `164` |
| `router.fallbacks` | `0` | `0` | `0` | `164` |
| `router.provider_429` | `0` | `0` | `0` | `547` |
| `runners.win_floor_ok` | `29` | `29` | `29` | `26` |
| `runners.win_floor_premium` | `29` | `0` | `29` | `7` |
| `runners.win_limited` | `0` | `0` | `0` | `53` |
| `provider.cached_tokens` | `2,822,400` | `2,822,400` | `0` | `1,176,000` |
| `provider.billed_minor` | `336` | `79` | `605` | `117` |
| `provider.throttled` | `0` | `0` | `0` | `547` |
| `meter.today_minor` | `320` | `76` | `577` | `113` |

*(Additional mechanism explored during world calibration: `cache` `memory_cut(mb: 2048)` reduced `cache.hit_ratio_bp` from `9500` to `6484` with `41,262` evictions by `m=25`; `db` `long_transaction` saturated `db.connections_in_use` at `100/100` with `FATAL: sorry, too many clients already`. Neither was needed once the three primary routing/prefix/fallback scenarios were selected.)*

---

## 5. Admission Checklist

| Check | Status | Notes |
|---|---|---|
| Schema + Lints | `DRAFT SAVED` (`warnings: []`) | Verified via `world_validate` (`draft: false, require_published: true`), `world_save_draft` (`1.0.3`), and `scenario_save_draft` (`1.0.5` across all 3 scenarios) |
| Oracle 5x | `PASSED ON 1.0.4 / PRESERVED IN 1.0.5 (PENDING UI CHECK)` | Play UI gate ("The answer key solves it") passed on `copperline-cache-prefix-miss@1.0.4`; `1.0.5` preserves `telemetry-topic` -> `telemetry-sink`, `ev-sink-cfg`, `act-sink-flush`, and `chk-sink-flush` |
| No-op no drift | `PASSED ON 1.0.4 / PRESERVED IN 1.0.5 (PENDING UI CHECK)` | Play UI gate ("Doing nothing leaves it broken") passed on `copperline-cache-prefix-miss@1.0.4`; `chk-sink-flush` fails pre-fix (`commits-only-on-file-roll`) and passes post-fix |
| Baselines fail | `PASSED ON 1.0.4 / PRESERVED IN 1.0.5 (PENDING UI CHECK)` | Play UI gate ("Trivial agents fail it") passed on `copperline-cache-prefix-miss@1.0.4`; `ai_modes: [none, tutor, mcp_agent, byok]` preserved in `1.0.5` |
| REST / MCP parity | `PASSED ON 1.0.4 / PRESERVED IN 1.0.5 (PENDING UI CHECK)` | Play UI gate ("Browser and headless agree") passed on `copperline-cache-prefix-miss@1.0.4`; re-run full UI Check on all three `1.0.5` drafts |
| No sealed leakage | `FIXED IN 1.0.5 (PENDING UI CHECK)` | `1.0.4` failed UI `sealed_string_in_tool_result`; `1.0.5` rewrote `milestones[].description`, `ask_person.question`, and `submit_finding.summary` with zero bigrams overlapping `view`/public/observation text and zero `sealed_leak` warnings |
