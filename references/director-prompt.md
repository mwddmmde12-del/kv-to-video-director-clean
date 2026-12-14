# Video Generation Prompt — Mandatory 13-Section Contract

This file defines the **required output structure** for every video-generation prompt produced by KV-to-Video Director. The structure is based on the project owner's production-tested prompt pattern. It is a hard output contract, not optional advice.

## 1. Preflight before writing

Before composing the final prompt, inspect the KV and brief and determine:
- What the KV contributes: visual style, environment, palette, composition cues and/or commercial message.
- What each character sheet contributes: one character's identity, face, body, wardrobe and accessories.
- The causal story: initial condition, trigger, reaction, change and payoff.
- The scene geography: entrances, exits, eyelines, screen direction, blocking zones, props and camera axis.
- The actual production route, model availability, target runtime, aspect ratio and whether single-generation multi-shot output is explicitly requested.
- The intended performance grammar: stylized keyframe animation, photorealistic live action or another explicitly requested style.

Do not automatically animate the poster or treat the KV as frame 1. A KV can be a style/environment reference while character sheets control identity. Do not invent missing reference images or platform capabilities.

## 2. Mandatory output contract

Whenever the user requests a video-generation prompt, produce a complete, directly copyable prompt with:
- One unnumbered opening task paragraph before the numbered sections.
- **Exactly thirteen numbered top-level sections**, in the exact order and with the canonical headings below.
- Eight time-coded story/shot slots in Sections 4–11. For a 30-second prompt, use the supplied example timing as the default: 0–3s, 3–7s, 7–11s, 11–15s, 15–19s, 19–23s, 23–27s, 27–30s. For other runtimes, adapt interval boundaries to the requested duration and story; do not force the 30-second timecodes. If a story genuinely needs fewer than eight distinct beats, keep all eight section headings and explicitly mark merged slots as merged into the named adjacent beat rather than inventing filler action.
- Complete information in every applicable section. Do not replace the format with a free-form prompt, a screenplay, a storyboard table, a summary or an alternate numbering system.
- For multiple videos, repeat the complete thirteen-section structure independently for every video. Never write “same as above”, “ditto” or progressively shorter prompts.

The exact top-level order is:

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

Do not change the section order. Time-range text and beat labels may adapt to the actual story, but the numbered section structure remains fixed.

## 3. Required contents by section

### Opening task paragraph (unnumbered)

State:
- Exact number and order of uploaded references.
- Target runtime and aspect ratio.
- Visual medium/style.
- Whether this is one generation with permitted multi-shot cuts, or a segmented workflow. Do not claim a model can perform a mode unless verified.
- One concise causal story synopsis.
- Audience/market and commercial purpose when relevant.

### 【一、最高优先级：画面风格及人物年龄】

Must lock:
- Visual style and medium (e.g. Blender Stylized 3D CGI or photorealistic live action).
- Character age requirements; for regulated/adult-only advertising, clearly state all featured/promotional people are adults.
- What must be preserved from the approved visual direction: materials, palette, lighting, design language and performance feel.
- What must not be inherited from the KV: poster layout, oversized phone, game UI, promotional text, victory pose, unapproved claims or unrelated props.
- Style-specific performance grammar. For stylized animation, specify stylized keyframe acting rather than live-action motion-capture behavior when appropriate.

### 【二、参考图片与人物身份锁定】

Map every actual uploaded image in exact upload order:
- @图片1, @图片2, etc. (or the model interface's actual reference labels).
- Give each image one clear responsibility: character identity, environment/style, prop/product, first frame, last frame or motion reference.
- State what each image controls and what it must not contribute.
- Character sheets control identity, face, body, wardrobe and accessories; KV controls only the assigned art direction/environment/message roles.
- State who is on-screen, off-screen, silent, speaking and which character owns each line.
- Prohibit face blending, wardrobe swaps, duplicated main characters and accidental copying of reference-sheet layouts.
- Never invent an upload, file path, image index or reference capability.

### 【三、视频规格、场景与空间关系】

Specify:
- Runtime, aspect ratio, resolution if requested, target model/route and single-pass or multi-shot requirement.
- Location, time of day, weather/lighting sources and persistent set dressing.
- Character starting positions, entrances/exits, movement paths, eyelines, prop ownership and final positions.
- Dialogue axis, screen direction, camera side and continuity rules.
- Foreground, midground and background layout.
- Lens/shot-language guidance where useful; camera movement must have a narrative reason.
- The physical and spatial rules that must remain continuous between cuts.

### 【四、[time range]】 through 【十一、[time range]】

Each time-coded slot must use the following **per-beat field structure**. Do not write only a paragraph describing what happens.

- **Narrative Purpose：** what changes in story, information, emotion or viewer understanding in this beat.
- **Shot Size：** e.g. Wide Shot, Medium-wide, Medium Shot, Medium Close-up, Close-up, Insert.
- **Camera Angle / Height：** eye-level, low angle, high angle, POV, over-the-shoulder, etc.
- **Camera Position & Movement：** starting position, direction, speed, motivated movement, stop/hold. If static, say so and explain its purpose.
- **Blocking & Composition：** exact character positions, eyelines, foreground/background relation, visible and off-screen people, prop placement.
- **Character Performance：** stimulus → facial reaction → body action → key pose/hold → recovery/settle. Distinguish each character; do not assign silent characters lip movement.
- **Environment Dynamics：** foreground, midground and background behavior, practical lights, crowd movement and environmental motion. Keep background activity subordinate to the story.
- **Dialogue & Speaker：** exact line, exact speaker, language/cadence, or explicitly “No dialogue”. Identify VO/O.S. and who must not lip-sync.
- **Sound Design：** synchronized Foley, ambience, music accent or intentional silence for this beat.
- **Transition & Continuity：** hard cut, motivated cut, match cut, occlusion transition, continuous move, etc.; preserve axis, eyeline, prop and action continuity.
- **Shot-specific Constraints：** only the constraints relevant to this beat (screen visibility, no extra character, no UI, no impossible simultaneous viewpoints, no unapproved copy, etc.).

For 30-second videos, use the default eight beat purposes as a starting point: opening hook; story establishment; reaction/complication; response; relationship or action development; information/action progression; payoff; end card. Adapt to the actual story. Do not force a comedy beat or extra character if the story does not need it.

### 【十一、[time range]：独立落版 / Final End Card】

If an end card is required, specify:
- Whether it is a hard cut or motivated transition.
- Background only or whether characters are allowed.
- Exact approved copy, logo, CTA and legal text, or explicitly state that all typography will be added in post.
- Safe areas, hierarchy, contrast, negative space and required reading time.
- Whether the final frame must remain completely stable.

If no end card is required, retain Section 11 and specify the actual final narrative shot and final state; do not invent a brand card.

### 【十二、声音、音乐与人物对白限制】

Must specify:
- Music genre, instrumentation, emotional function and time-coded changes.
- Dialogue, VO, O.S., ambience, Foley and designed SFX as distinct layers.
- Exact dialogue and exact speaker; natural local cadence, no improvised lines, lyrics or slogans.
- Who speaks, who stays silent, whose mouth may move and who must not lip-sync.
- Relative audio priority and any intentional music drop/hold.
- Original or properly licensed music/SFX only; do not request recognizable copyrighted songs or film scores without rights.

### 【十三、最终最高优先级限制】

Repeat the few global constraints most likely to fail:
- Exact runtime/aspect ratio and target generation mode.
- Character identity and age constraints.
- Reference-image responsibilities.
- Style/performance grammar.
- Spatial continuity, camera axis and prop logic.
- Exact dialogue/speaker/lip-sync.
- UI, copy, claims, logo and CTA restrictions.
- Required ending/final frame.
- Targeted negatives for anatomy, face drift, extra people, duplicated props, unwanted text or other known failure modes.

Do not paste a generic negative list unrelated to the actual task. Do not contradict allowed motion or story actions.

## 4. Canonical copy-ready skeleton

Use this skeleton. Replace every bracketed field with grounded, task-specific information. Never leave placeholders in the final prompt.

~~~text
请根据上传的【N】张参考图片，制作一条【时长】、【画幅】、【视觉风格】的【广告/剧情】短片。【说明单次生成与多镜头要求；若未验证模型能力，不要声称模型一定支持】。

【2—4句故事概述：人物关系、触发事件、行为变化、最终结果。】

━━━━━━━━━━━━━━━━━━
【一、最高优先级：画面风格及人物年龄】
━━━━━━━━━━━━━━━━━━
【视觉媒介、风格、材质、光线、表演语法、成年角色要求、KV中不可继承的海报元素。】

━━━━━━━━━━━━━━━━━━
【二、参考图片与人物身份锁定】
━━━━━━━━━━━━━━━━━━
@图片1：【准确资产ID】。只负责【身份/场景/风格/道具等】；不得带入【无关内容】。
@图片2：【准确资产ID】。只负责【身份/场景/风格/道具等】；不得带入【无关内容】。
【逐一列出实际上传的所有参考图，锁定人物、衣着、配饰、画面职责及禁止混用项。】

━━━━━━━━━━━━━━━━━━
【三、视频规格、场景与空间关系】
━━━━━━━━━━━━━━━━━━
【时长、画幅、分辨率、目标模型/链路、场景地理、人物初始站位、运动路径、道具归属、视线、轴线、前中后景及连续性。】

━━━━━━━━━━━━━━━━━━
【四、[时间范围]：Opening Hook】
━━━━━━━━━━━━━━━━━━
Narrative Purpose：【】
Shot Size：【】
Camera Angle / Height：【】
Camera Position & Movement：【】
Blocking & Composition：【】
Character Performance：【刺激 → 反应 → 动作 → 停顿/定格 → 收势】
Environment Dynamics：【前景 / 中景 / 背景】
Dialogue & Speaker：【准确台词、说话人；无台词则写 No dialogue】
Sound Design：【】
Transition & Continuity：【】
Shot-specific Constraints：【】

━━━━━━━━━━━━━━━━━━
【五、[时间范围]：Story Beat】
━━━━━━━━━━━━━━━━━━
【按以上相同字段完整填写，不得缩写。】

━━━━━━━━━━━━━━━━━━
【六、[时间范围]：Story Beat】
━━━━━━━━━━━━━━━━━━
【按以上相同字段完整填写，不得缩写。】

━━━━━━━━━━━━━━━━━━
【七、[时间范围]：Story Beat】
━━━━━━━━━━━━━━━━━━
【按以上相同字段完整填写，不得缩写。】

━━━━━━━━━━━━━━━━━━
【八、[时间范围]：Story Development】
━━━━━━━━━━━━━━━━━━
【按以上相同字段完整填写，不得缩写。】

━━━━━━━━━━━━━━━━━━
【九、[时间范围]：Story Development】
━━━━━━━━━━━━━━━━━━
【按以上相同字段完整填写，不得缩写。】

━━━━━━━━━━━━━━━━━━
【十、[时间范围]：Narrative Payoff】
━━━━━━━━━━━━━━━━━━
【按以上相同字段完整填写，不得缩写。】

━━━━━━━━━━━━━━━━━━
【十一、[时间范围]：独立落版 / Final End Card】
━━━━━━━━━━━━━━━━━━
【独立落版或最终叙事镜头；准确文案/后期文字、背景、留白、稳定时间。】

━━━━━━━━━━━━━━━━━━
【十二、声音、音乐与人物对白限制】
━━━━━━━━━━━━━━━━━━
【音乐风格及时间变化、对白、VO/O.S.、环境声、Foley、SFX、口型归属、版权与混音要求。】

━━━━━━━━━━━━━━━━━━
【十三、最终最高优先级限制】
━━━━━━━━━━━━━━━━━━
【全片最关键的身份、风格、时轴、空间、对白、商业事实、UI、落版及负面约束。】
~~~

## 5. Pre-delivery validation (mandatory)

For every video prompt, check:
- One unnumbered task overview is present.
- Exactly thirteen numbered top-level sections appear in order.
- Sections 1–3 define style/age, actual reference mapping and scene/spatial setup.
- Sections 4–11 cover the entire runtime with contiguous, non-overlapping time ranges; no gap or unexplained overlap.
- Every actual beat includes all applicable per-beat fields. No generic “camera moves dynamically” in place of a shot plan.
- Section 12 has the sound/dialogue/lip-sync plan.
- Section 13 has the global highest-priority constraints.
- Every @image reference exists in the upload order and has one defined role.
- No omitted beat, placeholder, “same as above”, conflicting instruction or unsupported model capability remains.

If any check fails, revise before delivery.
