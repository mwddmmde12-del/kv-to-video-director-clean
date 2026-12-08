# Budget-aware video generation routing

## Principle

Never make an expensive frontier model the entry requirement. Route the **same commercial brief and KV** through an appropriate production path based on the creator's available tools, budget ceiling, creative complexity, need for identity fidelity, acceptable duration, and the real expected cost of accepted output. A model's advertised maximum duration or reference count is not a guaranteed first-pass acceptance rate. Do not claim that a specific model is always cheaper; compare actual prices and reroll rates available to the user.

## Routing inputs (infer when known; ask only for blockers)

- Available video/image generation models or platforms, and whether the user can actually access them.
- Budget: hard cap per approved video or batch; when missing assume **budget-sensitive**, not unlimited.
- Target ad length, aspect ratio, output resolution, number of variants.
- Identity requirements: count of recurring people, close-ups, repeated dialogue, apparel/logo specificity.
- Source KV role: visual direction and geography versus explicit identity reference versus exact final-frame layout.
- Whether story can survive shot splitting and conventional editing.
- Actual platform pricing, quotas/credits, rate limits, licensing and supported features, when verified.

## Route A — Minimal budget / accessible models (default when budget or access is unknown)

**KV → compact director plan → accessible image-to-video/T2V model in short controllable shots → edit with approved copy/UI → QC.**

- Prefer 1–3 simple beats and efficient shot types; use fewer camera changes, easy actions, small cast, existing KV or cropped assets.
- Generate short shots only where necessary; reuse actual graphics, overlays, screen recordings, and static KV with purposeful motion for cheap transitions.
- Do not force character sheets for a one-off character or a shot where identity never recurs. Add character extraction only after identifying a continuity need or observed drift.
- Provide specific edit order, audio/VO, CTA placement and a recovery plan if a generated shot fails. Never require a premium subscription to complete the production plan.

## Route B — Controlled reference workflow (existing reliable path)

**KV → minimal character identity sheets / optional scene plate → reference-conditioned multi-shot generation (e.g., Seedance 2.5, if available) → post → QC.**

- Use when recurring characters, appearance consistency, controlled dialogue or complex blocking make explicit references valuable.
- Keep identity, scene, product UI and timeline roles separate. Extract the **smallest useful asset set**, not a full cast library by default.
- Consider multiple short clips plus editing when it reduces total approved-video cost or enables local repair.

## Route C — Single-KV long-form single pass (optional HappyWan path)

**Approved KV → director prompt with a full continuous time axis → HappyWan image/reference-to-video, if accessible and within budget → post/QC.**

- Consider when the brief needs a sustained multi-shot sequence, coherent environmental geography, or transitions that would otherwise require costly shot stitching.
- HappyWan was announced on fal in December 2026 as supporting up to **45 seconds single-pass** with native audio and multi-reference conditioning; check the user's exact endpoint, available modes, current pricing, resolution, duration and input requirements before execution. Source: https://fal.ai/happy-wan and https://fal.ai/learn/devs/happywan .
- A user-shared demo reportedly used one wide scene image for roughly 40 seconds. The delivered file alone does **not** establish that one image was the only reference, that the model internally created persistent character assets, or that identity holds under repeated close-ups/dialogue. Treat it as a test hypothesis, not a general guarantee.
- If the supplied picture is known to be the **last-frame reference**, map it as the end image only when the selected endpoint explicitly supports that feature. Do not silently use it as first frame or assume it defines unseen characters.
- This route must not replace the accessible default for other users. If the price would exceed the cap, refuse the expensive route and present Route A or B. If identity drift occurs, fall back to explicit character assets or selective short-clip regeneration.

## Cheap-first decision policy

1. Draft a feasible inexpensive plan first. If a higher-cost route materially reduces asset creation, editing or retry count, compare **expected cost per accepted video**, not per raw generation, using available real numbers.
2. Do not pick a premium model solely because its maximum video length is longer.
3. Present the selected route and one budget-aware fallback; explain the actual cost/quality tradeoff in one or two sentences.
4. Preserve the same claims, brand assets, CTA, character relationships and human-approved story across route swaps.
5. For budget-conscious teams, first test a representative 5–15 second segment or simple commercial case before committing to a 30–45 second paid generation, if the available endpoint permits that test and it is economical.
6. Judge by accuracy, continuity, ad readability, post feasibility, retry count, total spend, editor labor, and first-pass acceptance. Never invent numeric cost savings.

## Example routing

| Real situation | Prefer | Why |
| --- | --- | --- |
| One Banner, minimal budget, 10–15s, no repeat identity | A | Skip character extraction and expensive long-pass model |
| Two recurring protagonists, dialogue, 20s, affordable reference model | B | Explicit identity helps cross-shot control |
| 40s cinematic multi-shot, accessible HappyWan and sufficient budget | C as a test | Possible single-pass savings; must verify performance |
| 40s idea, no access to premium tools | A or B in short scenes | Produce an editable ad without premium-model dependency |
| Strict exact UI / typography | Any route + post compositing | Do not expect generated readable UI to be fully reliable |

## Execution and evidence

The Skill can produce production prompts with no paid API. Actual generation requires user-provided tools and permissions. Keep three labels separate: **documented capability**, **creator-observed outcome**, **independently tested result**. Never misattribute a preview or anecdotal demo as a benchmark.
