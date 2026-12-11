# SOURCES

Distinguishes **verified primary sources** (directly inspected in this session from the Pi repository or `swan-author` MCP tool outputs, plus external specification URLs embedded in `software/copperline-edilayehut@1.0.4`) from **assumptions / unverified runtime data**.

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
   - [package.json](file:///Users/ram/10/pi/packages/evals/package.json#L1-L77) & [README.md](file:///Users/ram/10/pi/packages/evals/README.md#L1-L90) (`@earendil-works/pi-evals`, `vitest-evals`, Docker-isolated A/B arm comparisons).

---

## 2. Verified Sim Hours / Swan Author Sources & Grounded KB/Web Links

Directly inspected via `swan-author` MCP tool calls (`world_validate`, `world_save_draft`, `world_graph`, `world_scenarios`, `content_versions`, `scenario_save_draft`, `scenario_editable`, `world_simulate`, `component_get`, `unit_kinds`, `read_resource` on `swan://reference/world-constraints-v2` and `swan://reference/scenario-constraints`):

- `component_palette` (`domain: "software"`): 13 published composed `software/*@1.0.0` components + 20 `builtin/*@1` unit primitives.
- Six published `software/*@1.0.0` components in `software/copperline-edilayehut@1.0.4`:
  - `software/model-router@1.0.0` (`sha256:b208f988...`, SwanScript action `set_plugin_field(field)`)
  - `software/llm-provider@1.0.0` (`sha256:e9b233d6...`, SwanScript action `pin_api_version(version)`)
  - `software/task-runner@1.0.0` (`sha256:5b93802f...`)
  - `software/usage-meter@1.0.0` (`sha256:8f73fe6c...`)
  - `software/kv-cache@1.0.0` (`sha256:eba115f2...`)
  - `software/relational-db@1.0.0` (`sha256:24d3f5cc...`)
- Six built-in `builtin/*@1` units in `software/copperline-edilayehut@1.0.4`:
  - `telemetry-topic` (`builtin/message_log@1`), `telemetry-sink` (`builtin/object_store@1`, `role: sink`, `files: hourly_parquet`, `source: telemetry-topic`, supporting `sink.config`, `sink.connector_log`, `sink.restore_access`, `sink.set_commit_mode`, `sink.skip_to_end`, `sink_writing`, `sink_commit_mode`), `telemetry-table` (`builtin/table@1`), `dashboard` (`builtin/dashboard@1`), `audit-logs` (`builtin/audit_log@1`), and `knowledge-base` (`builtin/knowledge_base@1` with `5` `KbDoc` docs grounded via `kb.doc`).
- Six external documentation URLs anchored in `software/copperline-edilayehut@1.0.4` (`description` + `context.references` + `knowledge-base` docs):
  - `https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching` — Anthropic prompt-prefix caching & cache-read discount behavior.
  - `https://platform.openai.com/docs/guides/prompt-caching` — OpenAI static leading-block caching (`>= 1024` tokens, `cached_tokens` billing field).
  - `https://platform.openai.com/docs/guides/rate-limits` — RPM/TPM shared-key throttling and HTTP `429` backoff semantics.
  - `https://docs.litellm.ai/docs/routing` — LiteLLM fallback chains and tier/capability floor enforcement.
  - `https://docs.confluent.io/kafka-connect-s3-sink/current/overview.html` — Confluent Kafka Connect S3 Sink flush/rotate offset-commit semantics.
  - `https://github.com/earendil-works/pi-coding-agent` — Pi repository reference (`virtual-models.ts`, `cache-stats.ts`).
- `swan://reference/scenario-constraints` & `scenario_save_draft` compiler verification: confirmed `component.act`, `component_state` (`^(state|derive)\.[A-Za-z_][A-Za-z0-9_]{0,63}$`), `sink.restore_access`, `sink.set_commit_mode`, `sink.skip_to_end`, `kb.doc`, `sink.config`, `sink.connector_log`, and deterministic `instruction_md` rendering from `brief.fields`.

---

## 3. Explicit Assumptions & External / Unverified Items

- **Harbor & SWE-rebench A/B/Best harness**: Mentioned in the Week 1 challenge prompt (`Harbor and SWE-rebench A/B/Best evaluation`); Swan glossary confirms ATIF v1.7 export (`swan export atif`), while no Harbor or SWE-rebench runner files exist in `/Users/ram/10/pi` yet.
- **External URL live fetch**: The six external documentation URLs in `world@1.0.4` represent standard vendor/upstream documentation specs included for Sim Hours Realism grounding; they were not live-fetched via a headless browser during this session.
- **Attempt 2 Play UI Check & Resubmit**: All three `1.0.7` drafts (`copperline-floor-drop`, `copperline-cache-prefix-miss`, `copperline-fallback-storm`) pinned to `world@1.0.4` saved with zero compiler warnings and are awaiting Play UI **Check** and Attempt 2 **Resubmit** (`admission_run` and `assignment_submit` are UI-only outside `swan-author` MCP scopes); see [ADMISSION.md](file:///Users/ram/10/pi/ADMISSION.md).
- **Production LLM Pricing / Provider Quotas**: Copperline simulation parameters (`economy_price: 25`, `standard_price: 80`, `premium_price: 300` minor units per 1M tokens; `120 rpm`, `6000` input tokens, `70%` cached prefix) are modeled world calibration parameters rather than live invoice exports.
