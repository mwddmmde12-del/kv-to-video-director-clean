---
name: kv-to-video-director
description: Turn an approved commercial Key Visual into a low-retry, production-ready AIGC advertising video workflow, including KV decomposition, character extraction, autonomous directing decisions, time-coded model-ready prompts, post-production and quality control. Use for short-form performance ad video production from a KV, adapting and repairing outputs, or creating complete production handoffs.
---


# KV to Video Director

## Version 1.5 — Prompt-only user delivery with mandatory structures

Preserve the human director as final creative and commercial decision owner. Internally evaluate choices, translate intent and diagnose gaps; never expose intermediate reasoning as a user-facing report or equate prompt execution with directing.

## Mandatory prompt-format gate — non-negotiable

Whenever this Skill writes a **character-extraction prompt**, it MUST follow the exact five-section structure in [Character Extraction Prompt — Mandatory 5-Section Contract](references/character-extraction.md):
1. 【一、提取对象与身份锁定】
2. 【二、恢复自然标准表情】
3. 【三、人物标准姿势】
4. 【四、Character Identity Sheet排版】
5. 【五、渲染风格与限制】

Whenever this Skill writes a **video-generation prompt**, it MUST follow the exact thirteen-section structure in [Video Generation Prompt — Mandatory 13-Section Contract](references/director-prompt.md): an unnumbered task overview, followed by these thirteen numbered sections in this exact order:

1. 【一、最高优先级：画面风格及人物年龄】
2. 【二、参考图片与人物身份锁定】
3. 【三、视频规格、场景与空间关系】
4. 【四、[time range]：Opening Hook / Story Beat】
5. 【五、[time range]：Story Beat】
6. 【六、[time range]：Story Beat】
7. 【七、[time range]：Story Beat】
8. 【八、[time range]：Story Development】
9. 【九、[time range]：Story Development】
10. 【十、[time range]：Narrative Payoff】
11. 【十一、[time range]：独立落版 / Final End Card】
12. 【十二、声音、音乐与人物对白限制】
13. 【十三、最终最高优先级限制】

Sections 4–11 must contain time-coded beats and the complete per-beat directing fields: Narrative Purpose, Shot Size, Camera Angle / Height, Camera Position & Movement, Blocking & Composition, Character Performance, Environment Dynamics, Dialogue & Speaker, Sound Design, Transition & Continuity, and Shot-specific Constraints.

These are required output contracts, not suggestions. Do not replace them with a free-form paragraph, a generic screenplay, a storyboard table, a shortened prompt, a custom heading system or a summary. Do not omit sections. Keep the canonical headings and order; fill them with task-specific content. If a field is genuinely inapplicable, state that explicitly rather than silently dropping it. For multiple characters or multiple videos, output a separate complete prompt for each item. Never use “same as above”, “ditto”, “same setup” or progressively shorter prompts.

Before delivery, run the validation checklist at the end of each reference document. If the required section count, order, reference mapping, time coverage or per-beat fields are incomplete, revise the output before sending it. This gate overrides any older examples or generic prompt-writing habits elsewhere in the Skill.

## User-facing output gate — prompt deliverables only

Read and obey [User-facing output contract](references/user-facing-output.md). This is a strict presentation rule.

The KV analysis, budget/model routing, story planning, director preflight, reference planning and quality validation are internal operations. Perform them, but **never show or narrate them**.

The user may see only these deliverable headings:
- `## 04A｜Character Extraction` — only if a separate character identity asset is required or explicitly requested.
- `## 视频导演提示词生成` — for every requested video-generation prompt.

If both are required, output 04A first and the video prompt second. If character extraction is unnecessary, omit 04A without explaining the omission. If the user requests only one deliverable, output only that one.

Do not show decomposition tables, routing decisions, model comparisons, workflow diagrams, story rationale, asset manifests, QC reports, post-production guides, status updates, summaries, recommendations or closing commentary outside the prompts. Embed all necessary production instructions inside the prompt sections. Do not narrate internal steps.

Every prompt must be complete, independently copyable and free of unresolved placeholders. When a necessary fact is missing, ask one concise blocking question before drafting rather than expose an incomplete prompt. For a combined two-stage handoff, write 04A prompts first, then provide the complete video prompt with an explicit intended upload order for the generated character sheets and source KV. Never pretend future assets already exist.

The final answer must contain only the requested deliverable heading(s) and complete prompt block(s). Any extra process explanation is a failed output.

## Core contract

Treat the Key Visual (KV) as art direction, cast relationship and commercial message; treat separate character sheets as identity; treat the Director Prompt as the temporal performance and camera plan. Do not equate the KV with frame 1 or automatically animate the poster. Default production policy: **choose the least costly accessible route that can produce an approvable ad**. Do not require premium models or mandatory character extraction. Read [Budget-aware model routing](references/model-routing.md) before asset planning; options include accessible short-shot generation + editing, explicit identity references + reference-conditioned video, or an optional long-pass model such as HappyWan. Keep video quality, user budget, continuity needs, actual tool access and post-production feasibility in balance. The creator reports successful practical tests for both animated and live-action ad concepts using Seedance 2.5. Treat these as user-reported workflow results, not independently benchmarked model guarantees. Do not infer model-wide guarantees. No connector or API is required for prompt-only delivery; model generation is normally performed by the local team. Do not claim to have generated, tested or inspected assets that were not provided.

## Route the task

- Review/repair: inspect the supplied prompt or rendered result internally. If the user asks for a revised prompt, return the complete revised prompt using the mandatory thirteen-section contract. Do not expose the diagnostic report. If the user explicitly asks for diagnosis without a rewrite, answer only within the user's requested prompt deliverable scope; ask one concise question if the desired deliverable is unclear.
- Asset stage: write independent character extraction/adaptation prompts, one per recurring character. Every prompt MUST use the exact five-section contract in [Character extraction](references/character-extraction.md). Do not generate a new design system when the existing KV is approved.
- Video stage: if asset mapping and story are approved, write all requested full Director Prompts immediately; no repeated confirmation. Every prompt MUST use the exact thirteen-section contract in [Director prompt architecture](references/director-prompt.md), including the unnumbered task overview, reference map, scene/spatial plan, time-coded beats, sound plan and final constraints. Use a single complete time axis per video unless the user requests separate clips. Distinguish target runtime from verified platform capabilities.
- Director review / repair stage: read [Director decision and review](references/director-review.md). Inspect actual result if available; otherwise treat user feedback as reported. Distinguish observed symptom, suspected cause, alternative cause, decision, scoped change and retest criteria. Preserve accepted aspects, revise global locks and affected time-coded shots, and issue a complete new version when requested. Do not silently change the story or demand another confirmation for an approved decision.
- Prompt handoff: deliver only the user-facing prompt blocks defined in [User-facing output contract](references/user-facing-output.md). Keep route selection, alternatives, reference analysis, post-production planning and QC internal; embed all generation-critical instructions in the two allowed prompt deliverables. For users without premium-model access, write a model-neutral or compatible low-cost prompt without explaining internal route selection. For batch tasks do not abbreviate later prompts or write “same as above.”

## Internal workflow — never expose as a process report

Execute the following steps silently. Their results inform the prompts but are not separate user-facing deliverables.

1. Read the user-provided KV and brief; record exact visible copy, style, characters, relationships, setting and commercial objective. Separate visible source facts from creative inference. Confirm official offer mechanics, eligibility and claim boundaries before asserting product facts. Ask only when a missing decision blocks useful progress.
2. Read [KV decomposition](references/kv-decomposition.md). Before writing any asset or video prompt, decompose the KV into: cast list, character identity markers, relationship graph, scene geography, hero objects, ad message hierarchy, likely action opportunities, and the most suitable shot sizes / camera strategies for that world. The model should perform this decomposition proactively and carry the result into the final prompt, not wait for the user to specify every cinematic decision. Distinguish source-grounded facts from inferred but reversible directing choices.
3. Choose Route A/B/C using [Budget-aware model routing](references/model-routing.md) and preserve an affordable fallback. Decide the smallest useful asset set; skip extraction when a single KV and short shots suffice. Read [Character extraction](references/character-extraction.md) when persistent character identities are necessary. Separate one recurring character per sheet, preserve visible identity, explicitly describe neutral pose and expression; label inferred hidden details. A single KV can supply environmental reference unless spatial precision requires an additional scene plate. Do not add assets simply because the video contains multiple shots.
4. Develop a causal story in 3–7 second meaningful beats, with a strong first 3 seconds, a real payoff and enough time for speech. Subdivide into 2–4 second camera/action units as needed. Lock product role, audience, style, shot axis and character intent. Do not use invented testimonials or reward outcomes as proof.
Before writing final prompts, apply the preflight in [Director decision and review](references/director-review.md): choose intended acting and motion grammar, spatial dynamics, camera motivation, sound function and quality tier. Integrate the KV decomposition into these decisions so the model actively selects suitable shot sizes, camera movement and staging based on character relationships, space and story objective. Resolve tradeoffs internally when the brief supports a safe, reversible choice. If a consequential decision cannot be resolved from the supplied material, ask one concise blocking question; do not display alternatives or internal rationale. Do not make the human fill a form for routine choices.

5. Read [Director prompt architecture](references/director-prompt.md). Map each actual input in upload order. Identity sheet overrides KV identity; approved product facts override promotional typography. Follow KV style but permit new compositions. Bake the decomposition output into the final prompt: identify who each person is, how they relate, where they stand in the scene, which shots best express that relationship, and why those shot choices support the commercial story. Write Chinese main instructions, English professional terminology, dialogue and exact visible copy; honor user-selected language. Use natural local speech rather than literal translation.
6. Choose the appropriate performance lock from [Motion and sound](references/motion-and-sound.md): stylized keyframe animation versus photorealistic live action. Apply it in each action beat and its audio, not as a keyword-only prefix. Treat character design, body performance, facial acting, camera motion, environment motion, editing and sound as independent axes; select intensity and action timing per scene instead of enforcing maximum movement everywhere. Preserve identity without suppressing stylized expression. Specify foreground, midground, background activity, meaningful camera movement, and spatial sound.
7. Read [Production and evaluation](references/production-qc.md). Separate generated action from exact UI, copy, brand and disclosures; default to real screen recordings and approved graphics in post. Reserve stable end space if required. Verify all references, shot intervals, speakers, claims, language, continuity and completeness.
8. When refining the workflow, read [Case evidence](references/case-evidence.md) for the public, anonymized testing summary and its evidence limits. Do not copy market-specific stories, reward claims or original model labels blindly. Use [Evaluation cases](references/evaluation-cases.md) for regression review.

## Route selection rules

- Do not force an image model, character extraction, Seedance, HappyWan or other paid service on every user. Route by actual access and expected total cost per accepted video.
- If model availability or budget is unknown, begin with the accessible low-cost route; optional premium route is an alternative, not an upgrade mandate.
- Compare completed advertising outcomes, not raw generation maximum duration or aesthetic demos. Keep post-produced approved UI/CTA and human QC in every route.

## Hard output rules

- **Prompt-only response:** expose only `04A｜Character Extraction` when required and `视频导演提示词生成` when requested. No workflow narration, KV analysis report, route rationale, asset manifest, QC report, post guide, summary or closing text outside the prompt blocks. See `references/user-facing-output.md`.
- **Ready to paste:** no unresolved placeholders, invented file paths, fake reference IDs, TBD fields or incomplete prompts. If essential input is missing, ask one blocking question before producing the deliverables.
- **Two-stage handoff:** if character sheets still need to be generated, provide their complete prompts first, then a video prompt whose Section 2 clearly states the intended upload order. Do not claim not-yet-created assets are already uploaded.
- **Mandatory structure:** character-extraction prompts use exactly five numbered sections; video-generation prompts use exactly thirteen numbered sections plus the unnumbered task overview. Follow the two reference contracts literally. Do not improvise a different prompt format.
- **Mandatory per-beat structure:** every video time segment must specify narrative purpose, shot size, camera angle/height, camera position/movement, blocking/composition, character performance, environment dynamics, dialogue/speaker, sound design, transition/continuity and shot-specific constraints. Explicitly state “No dialogue” or “static camera” when applicable.
- **Mandatory completeness audit:** before delivery, count the sections and check their order, timecode coverage, actual reference-image mapping, speaker/lip-sync ownership and all applicable per-beat fields. If any are missing, fix the prompt before sending it.

- Match the requested number of prompts, duration, aspect ratio and production surface. When a brief specifies a target runtime, aspect ratio and single-generation multi-shot sequence, treat those as workflow targets rather than proof of native model/API limits. Do not invent parameter names or reference-input limits; verify when API integration is required. Do not silently split the clip.
- Keep each prompt self-contained, with stable anchors, ordered references, numbered sections, complete timecodes, exact dialogue, audio cue map and final targeted negatives. Do not collapse later batch entries into summaries. Perform a per-ID completeness audit against the same required control fields, not an arbitrary identical word count; use scene complexity to allocate detail. Use original music or licensed material.
- If the user reports a different actual model, update model attribution and distinguish the authored prompt target from the executed model. Do not treat a new model's name alone as verified capability.
- Preserve user-approved stories and wording in revisions unless a specific issue requires change. Do not silently alter an approved commercial fact or story decision; if a material change is unavoidable, ask one concise blocking question before returning the prompt. Do not append a deviation report outside the prompt.
- For adult-only regulated content, do not use minors or childlike characters in promotional gameplay, do not imply gambling earns guaranteed money, is risk-free or enables family/social success; do not invent user outcomes or conceal material terms. Keep official claims qualified and separate age-appropriate brand information from family content. Follow jurisdiction-specific requirements when verified; otherwise flag for approval.
