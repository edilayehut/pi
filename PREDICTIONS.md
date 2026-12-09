# PREDICTIONS

Falsifiable, measurable predictions linking the Week 1 Copperline failure scenarios in [ADMISSION.md](file:///Users/ram/10/pi/ADMISSION.md) to the planned Phase B Pi Model-Routing Extension. All baseline figures below come directly from verified `world_simulate` (`minutes: 30`, `seed: 42`) runs or verified source inspections in [SOURCES.md](file:///Users/ram/10/pi/SOURCES.md); predicted Phase B outcomes are hypotheses to be tested once Phase B is implemented and evaluated.

---

## P1. Policy Schema Drift & Complexity-Floor Drop (`copperline-floor-drop`)

- **Problem Observed in Simulation**:
  - When `router` suffers `policy_field_renamed` (`floor` -> `min_tier`) while reading `policy.floor`, missing keys silently default to tier `0`.
  - In `world_simulate`, `router.below_floor` rises from `0` to `175` by minute 25 (`runners` `review/plan answered by the premium model` drops from `30 of 30` to `0 of 30`), while `meter.spend_today` drops deceptively from `275` to `65`.
- **Target Mechanism in Pi Phase B**:
  - Explicit typed `RoutingPolicy` validation at extension load and strict fail-closed tier-floor enforcement inside `pi.registerVirtualModel().route(request, ctx)` (instead of silent fallback to tier 0 / economy model).
- **Falsifiable Predictions**:
  1. **Zero Silent Floor Violations**: Given a malformed, missing, or unrecognized policy config field, the routing engine must throw/surface a configuration error at policy load rather than silently dispatching a floor-protected task (e.g., `review`, `plan`) to a below-floor model (`below_floor === 0` across unit & integration tests).
  2. **Deterministic Floor Preservation Under Load**: On coding benchmarks tagged `complex` or `planning`/`review` phase, >= 99% of floor-tagged requests will dispatch to tier-3 / strong physical models when credentials exist, compared to `0%` (`0/30`) under unguarded silent default-to-minimum failure.
  3. **Disconfirming Outcome**: Any test case where a typo or missing schema key causes a `review`/`plan` turn to silently dispatch an economy model without raising a policy diagnostic falsifies P1.

---

## P2. Prompt-Prefix Churn & Unnecessary Model Switching (`copperline-cache-prefix-miss`)

- **Problem Observed in Simulation & Pi Source**:
  - In `world_simulate`, `prompt_prefix_changed` reduces `runners.derive.cached_tokens` from `4,200` to `0` (`provider.state.cached_tokens`: `2,822,400 -> 0`) and raises `provider.derive.billed_minor` by `+80.1%` (`336 -> 605`; `meter.spend_today`: `275 -> 495` at minute 25) on identical task volume (`552` records).
  - In Pi ([cache-stats.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/cache-stats.ts#L113-L117) and [virtual-models.md](file:///Users/ram/10/pi/packages/coding-agent/docs/virtual-models.md#L84)), `modelChanged: true` triggers a full prompt re-bill (`missedTokens` > `NOISE_FLOOR_TOKENS = 1024`), and variable leading system prompt text invalidates prefix KV reuse across turns.
- **Target Mechanism in Pi Phase B**:
  - Cache-aware stickiness in `route(request, ctx)` (`request.reason === "continuation"` and mid-turn `retry` preserve `request.previous.model` unless context-overflow or error-based escalation is mandatory), plus deterministic system-prefix ordering and marginal switch-cost accounting (`missedCost` via `computeCacheWaste` semantics vs cheaper downstream token rate).
- **Falsifiable Predictions**:
  1. **Cache-Miss Reduction via Turn Stickiness**: Holding `continuation` turns sticky to `request.previous.model` (and gating cross-model switches on expected net savings > estimated cache-miss penalty) will reduce `computeCacheWaste().missCount` with `modelChanged === true` by **>= 70%** relative to naive per-request stateless complexity routing on multi-tool coding sessions (>= 5 turns).
  2. **Spend Reduction**: Preventing unnecessary prefix busts / mid-turn model flips will avoid the ~`+80%` uncached-input inflation observed in Copperline, keeping effective cached-input billing share within 10% of single-model sticky baselines when a single physical model handles a multi-step tool loop.
  3. **Disconfirming Outcome**: If stateless per-step routing matches or beats cache-aware sticky routing on total session cost (including `cacheWrite` + re-read input tokens) and cache hit rate over multi-turn tool trajectories, P2 is falsified.

---

## P3. Rate-Limit Throttling & Floor-Breaking Fallback Cascades (`copperline-fallback-storm`)

- **Problem Observed in Simulation**:
  - When `provider` hits `rate_limit_cut` (`rpm: 10`) and `router` runs `fallback_ignores_floor`, `provider.rate_limited` reaches `472` (`547` final), `router.fallbacks` = `router.below_floor` = `142` (`164` final), `runners.tasks_rate_limited` reaches `330` (`383` final), and `review/plan` premium completion collapses from `30 of 30` (`100%`) to `6 of 31` (`19.4%`).
- **Target Mechanism in Pi Phase B**:
  - Guardrailed fallback chains (`fallback_respects_floor`), explicit `request.failed` inspection on `reason === "retry"` (matching [virtual-models.ts](file:///Users/ram/10/pi/packages/coding-agent/src/core/virtual-models.ts#L60-L65)), backoff / cross-provider peer-tier fallback within the same capability floor, and structured trace logging (`pi.virtual-model-state` + JSONL trace entries recording `{reason, selectedModel, physicalModel, fallbackFrom, errorMessage, decisionReason}`).
- **Falsifiable Predictions**:
  1. **Zero Floor-Violating Retries**: When simulated `failed.message` carries HTTP `429` / rate-limit errors, a floor-enforcing router must either select a peer-tier fallback meeting `floor_tier` or return an explicit quota/backoff failure—producing **0** silent downgrades of floor-protected turns to economy-tier models.
  2. **Trace Completeness (`100%` Observability)**: Every routed request (`user`, `continuation`, `retry`, `direct`) will emit a structured trace record capturing capability constraints, estimated cost/latency inputs, cache-miss penalty estimate, chosen `(provider, model, thinkingLevel)`, and fallback/floor rejection reasons, verifiable offline by unit tests against `SessionEntry` / trace logs without live provider calls.
  3. **Pass@1 / Quality Preservation Under Simulated Provider 429s**: Using cross-provider equivalent-tier fallback (or bounded backoff before same-tier retry) will retain higher task pass rates on complex multi-step evals (`packages/evals` / faux provider tests) than blind downgrade to economy models, which drops floor quality compliance to `~19%` (`6/31`) in Copperline.
  4. **Disconfirming Outcome**: If cross-provider peer-tier fallback fails to outperform blind downgrade in task correctness or triggers infinite retry amplification (`request.reason === "retry"` loops without termination), P3's mitigation design must be revised.
