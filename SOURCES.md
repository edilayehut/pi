# SOURCES

Distinguishes **verified primary sources** (directly inspected in this session from the Pi repository or `swan-author` MCP tool outputs) from **assumptions / external references** not directly verified in this workspace.

---

## 1. Verified Pi Repository Sources

Every path and symbol below was read directly from `/Users/ram/10/pi` (`origin`: `https://github.com/edilayehut/pi.git`, `HEAD`: `902cd683f234766a8c5e47266b5036de06d4898b`):

1. **Virtual Model Routing Interface**
   - [virtual-models.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/virtual-models.ts#L1-L238)
     - Verified exports: `VIRTUAL_MODEL_API` (`"pi-virtual"`), `VIRTUAL_MODEL_STATE_ENTRY` (`"pi.virtual-model-state"`), `VirtualModelStateData`, `ModelRouteReason` (`"user" | "continuation" | "retry" | "direct"`), `ModelRouteRequest`, `ModelRoute`, `VirtualModelDefinition`, `isVirtualModel`, `findLatestResponse`, `getBranchSelection`, `getVirtualModelState`, `createVirtualModel`, `withVirtualModels`.
     - Verified semantics: `state` returned by `route()` is persisted on the session branch (`pi.virtual-model-state`) and passed back on subsequent turns (`direct` requests omit/ignore state branching).
   - [model-runtime.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/model-runtime.ts#L1045-L1083)
     - Verified `resolveModel()` and `getPhysicalModel()`: resolves virtual models by calling `virtual.route(...)` with `previous` (`findLatestResponse`) and `failed`, rejects virtual-to-virtual chaining or missing credentials, and clamps thinking levels.
   - [virtual-models.md](file:///Users/ram/10/pi/packages/coding-agent/docs/virtual-models.md#L1-L100)
     - Verified design contract for `route(request, ctx)`, session persistence (`model_change`, `thinking_level_change`, physical assistant message attribution), context-window checks before dispatch, and prompt-cache/thinking-signature preservation across `continuation` and `retry`.

2. **Extension System Hooks & Subagent Tool Pattern**
   - [types.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/extensions/types.ts#L1965-L2035)
     - Verified `ExtensionAPI.registerVirtualModel<TState>` and `ExtensionVirtualModel<TState>`.
     - Verified lifecycle event types present in `types.ts`: `session_start` (line 783), `before_provider_request` (line 929), `before_agent_start` (line 963), `model_select` (line 1165).
   - [jev-router.ts](file:///Users/ram/10/pi/packages/coding-agent/examples/extensions/jev-router.ts#L1-L113)
     - Verified reference virtual-model router (`jev/auto`) routing across `gpt-5.6-sol`, `gpt-5.6-terra`, and `gpt-5.6-luna`, using `JevState` (`phase`, `model`), `editedThisTurn`, `request.reason === "direct"`, `request.previous`, and `ctx.modelRegistry.classify`.
   - [subagent/index.ts](file:///Users/ram/10/pi/packages/coding-agent/examples/extensions/subagent/index.ts#L1-L100)
     - Verified process-isolated subagent execution (`child_process.spawn` running `pi` in JSON mode) with Single / Parallel (`MAX_PARALLEL_TASKS = 8`, `MAX_CONCURRENCY = 4`) / Chain modes and per-subtask usage accounting (`input`, `output`, `cacheRead`, `cacheWrite`, `cost`, `contextTokens`, `turns`).

3. **Prompt Cache Accounting & Cache Warming**
   - [cache-stats.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/cache-stats.ts#L1-L174)
     - Verified `CACHE_TTL_MS` (`5 * 60 * 1000`), `NOISE_FLOOR_TOKENS` (`1024`), `CacheMiss` (`missedTokens`, `missedCost`, `idleMs`, `modelChanged`), `computeCacheWaste`, `collectCacheMisses`, `detectCacheMiss`.
     - Explicitly confirms at lines 113–117: compaction and branch summaries reset `prev = undefined`, whereas **model switches are not exempt** (`modelChanged: true`) and re-bill the full prompt.
   - [cache-warmer.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/cache-warmer.ts#L1-L90)
     - Verified `CacheWarmer`, `CacheWarmingDecisionEvent`, `CacheWarmingDecisionEventResult`, `CacheWarmRequest`, `CacheWarmingStatus`.
   - [index.ts](file:///Users/ram/10/pi/packages/ai/src/index.ts#L1-L50) & [package.json](file:///Users/ram/10/pi/packages/ai/package.json#L1-L60)
     - Verified `@earendil-works/pi-ai` (`1.8.0`) exports (`cache-warming.ts`, `models.ts`, `utils/retry.ts`, `utils/overflow.ts`, `api/*`).

4. **Session Runtime & Evaluation Harness**
   - [agent-session-services.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/agent-session-services.ts#L1-L60) & [agent-session-runtime.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/agent-session-runtime.ts#L1-L100)
   - [package.json](file:///Users/ram/10/pi/packages/coding-agent/package.json#L1-L60)
   - [package.json](file:///Users/ram/10/pi/package.json#L1-L77) & [README.md](file:///Users/ram/10/pi/packages/evals/README.md#L1-L90) (`@earendil-works/pi-evals`, `vitest-evals`, Docker-isolated A/B arm comparisons).

---

## 2. Verified Sim Hours / Swan Author Sources

Directly inspected via `swan-author` MCP tool calls in this session:

- `component_palette` (`domain: "software"`): 13 published composed `software/*@1.0.0` components + 20 `builtin/*@1` unit primitives.
- `component_get` & `component_interface` for the 6 composed components used in `software/copperline-edilayehut@1.0.3` (and `1.0.0`–`1.0.2`):
  - `software/model-router@1.0.0` (`sha256:b208f988...`)
  - `software/llm-provider@1.0.0` (`sha256:e9b233d6...`)
  - `software/task-runner@1.0.0` (`sha256:5b93802f...`)
  - `software/usage-meter@1.0.0` (`sha256:8f73fe6c...`)
  - `software/kv-cache@1.0.0` (`sha256:eba115f2...`)
  - `software/relational-db@1.0.0` (`sha256:24d3f5cc...`)
- `unit_kinds` (inspected across all 20 built-in units: `object_store`, `table`, `dashboard`, `audit_log`, `outbox`, `queue`, `gate`, `external_api`, `scheduled_job`, `stats_board`, `message_log`, `knowledge_base`, `service`, `worker`, `cache`, `postgres`, `gateway`, `ui_app`, `cdc`, `chat`): confirmed built-in unit action effects, fault hooks, and the `telemetry-topic` (`builtin/message_log@1`) -> `telemetry-sink` (`role: "sink"`, `files: "hourly_parquet"`, `source: "telemetry-topic"` in world `1.0.3`) -> `telemetry-table` -> `dashboard` + `audit-logs` observability pipeline.
- `scenario_sealed_template`: verified sealed grading schema (`weights`, `tiers`, `milestones`, `fix_checks`, `oracle.actions`, empty `containment_checks` when no catalog check distinguishes rollback).
- `ask_search` & `ask_get` (`docs/glossary.md`, `docs/agents/connect-mcp.md`, `docs/help/scenarios-to-write.md`, `docs/help/my-connect.md`): verified `world.v2` semantics, admission 6-check specification, project zip upload workflow, and MCP request caps / RBAC scope behavior.
- `world_validate`, `world_save_draft`, `world_graph`, `world_scenarios`, `content_versions`, `scenario_save_draft`, `scenario_editable`, `world_simulate`, `scenario_check`: empirical registry metadata and simulation outputs recorded in [ADMISSION.md](file:///Users/ram/10/pi/ADMISSION.md).

---

## 3. Explicit Assumptions & External / Unverified Items

- **Harbor & SWE-rebench A/B/Best harness**: Mentioned in the Week 1 challenge prompt (`Harbor and SWE-rebench A/B/Best evaluation`); Swan glossary (`docs/glossary.md#harbor--atif`) confirms ATIF v1.7 export (`swan export atif`), while no Harbor or SWE-rebench runner files exist in `/Users/ram/10/pi` yet.
- **UI-gated Admission & Submission**: Formal execution of the 6 Sim Hours admission checks (`admission_run`) and project submission (`assignment_submit`) was not completed over MCP (`scenario_check` only parses v1 `world.yaml` schema (`world_compile: 1 world issue(s)` on `world.v2` drafts), and `admission_run`/`content_publish`/`assignment_submit` are outside MCP scopes); see [ADMISSION.md](file:///Users/ram/10/pi/ADMISSION.md#L1-L21).
- **Production LLM Pricing / Provider Quotas**: Copperline simulation numbers (`economy_price: 25`, `standard_price: 80`, `premium_price: 300` minor units per 1M tokens; `120 rpm`, `6000` input tokens, `70%` cached prefix) are modeled simulation parameters chosen for controlled fault contrast, not measured production billing logs.
- **Composed-Component Checks/Actions vs. Built-in Sink Fix Check**: Based on `scenario_save_draft` compiler probes (`check_unknown` / `effect_unknown` on composed `software/*` nodes and `simulated_check_on_containerized` / `simulated_effect_on_containerized` on `dashboard` and `telemetry-table`), `world.v2` does not execute v1 checks or actions against composed `software/*` components or unmodelled UI/table units. In `1.0.5` (pinned to world `1.0.3`), `telemetry-topic` (`builtin/message_log@1`) feeds `telemetry-sink` (`builtin/object_store@1`, `role: "sink"`, `files: "hourly_parquet"`, `source: "telemetry-topic"`), which carries `commits-only-on-file-roll`, `sink.config`, `sink.set_commit_mode` -> `flush`, and `sink_commit_mode` -> `flush` alongside each routing fault.
