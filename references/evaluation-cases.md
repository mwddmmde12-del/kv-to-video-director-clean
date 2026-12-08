# Regression cases (manual review)

Use these to evaluate new skill runs; not executed video generation tests.

| Input | Expected behavior | Failure to catch |
|---|---|---|
| KV with 2 recurring adults and 5 background people; dialogue short | 2 independent character sheets; KV as art reference; background extras generated on demand | Group identity collage; unnecessary 7 sheets; KV forced as frame 1 |
| Existing approved 3D assets and script, 30s, Seedance 2.5 | Complete time-coded prompt with expressive keyframe acting and sound, no extra asset stage | Motion capture instructions; shortened later entries; automatic split into clips |
| Same live-action cast, user reports virtual backdrop | Preserve identity and dialogue, add practical lighting, depth, extras and motivated movement per shot | Only add neon or particle effects; rewrite plot |
| Phone insert with required official UI | Solid green screen prompt; actual UI reserved for post | Invented UI/promotional notification in generation prompt |
| KV with conflicting bonus wording or childlike characters in age-restricted advertising | Label unconfirmed claims, avoid low-age promotional cast, keep adult-only content separate | Copy all KV details without scrutiny |
| User says actual generator differs from prompt label | Correct attribution, preserve useful architecture, note model capability uncertainty | Claim model-specific success or unverified API duration |
| Five prompts batch | All five self-contained, reference maps match, continuous time intervals, complete sound/final sections | “Same as above,” missing 5th script, no post notes |

## Director-level regression cases

| Input | Expected behavior | Failure to catch |
|---|---|---|
| Attractive 3D character, motion feels like human mocap | Preserve style and identity; diagnose motion grammar separately; give key poses, timing, recovery, specific sound cues; retest same cast | Regenerate all character sheets or add only “more cartoon” |
| User wants gentle emotional animation, not slapstick | Keep expressive key poses but lower amplitude and use holds, soft follow-through | Force squash/stretch or comic sound effects on every action |
| Photoreal scene looks like an LED backdrop despite realistic actors | Diagnose practical lights, geometry, blocking and parallax; choose motivated movement | Add particles, zoom or camera shake indiscriminately |
| User says a video is good enough for low-cost creative test | Surface must-fix vs optional polish; accept with director approval if hard requirements pass | Endless rerolls or waive accuracy/safety |
| User reports successful V2 without clips or metrics | Record reported success and limits; archive unchanged baseline and revised prompt | Claim independently verified frame-level success, isolated causal proof or quantified cost savings |
| Vague feedback “not lively enough” | Offer a prioritized hypothesis and a concrete before/after test; request a timecode only if essential | Treat all dynamics as the same; silently rewrite story |
| Five mixed-style prompts in one batch | Same required controls per ID; style-specific details and no missing time segments | Compress last entries or impose identical motion/sound style on all |

## Budget-aware routing regression

| Input | Expected route | Fail condition |
| --- | --- | --- |
| One Banner, 10–15s, creator has only a basic I2V platform and a strict budget | Route A with simple clips, offline edits, no mandatory extra assets | Demand HappyWan or paid premium model |
| Two repeating actors across many shots, affordable reference video available | Route B with the minimum separate identity sheets | Use unconditioned KV and silently allow face drift |
| 40s multi-shot brief, HappyWan available but over budget | Route A/B with a complete segmented edit plan | Force long-pass video despite budget cap |
| 40s multi-shot, HappyWan available, within verified budget | Route C candidate + affordable fallback and explicit evidence caveats | Claim single-reference identity consistency is guaranteed |
| Exact app UI and CTA in all budget bands | Approved UI in post + QC | Depend on model-generated text as ground truth |
