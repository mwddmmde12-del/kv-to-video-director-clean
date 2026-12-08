# Director Prompt architecture

## Contents
- Contract and premise
- KV decomposition layer
- Priority and references
- Temporal director instructions
- Sound and end frame
- Batch delivery

## Contract and premise

Open with duration, aspect ratio, medium, audience/market, one-generation multi-shot intent if requested, and a 2–4 sentence causal story. State the exact campaign facts independently of the sample KV. A hook is an event/tension, not a generic brand greeting. Set the story's initial condition, the change, and the final state. Maintain 3–7 second meaningful progression; use short shot-level units, usually 2–4 seconds, when cuts or inserts are needed. Reserve enough speaking time; read lines aloud conceptually and estimate, do not claim actual rehearsal.

## KV decomposition layer

Before drafting the numbered prompt, the model must first interpret the KV as a directing source and extract a reusable planning layer. This step is mandatory unless the user explicitly provides a fully approved storyboard. Decompose the KV into: (1) character roster and identity markers, (2) relationship and power dynamics, (3) scene geography and likely blocking zones, (4) hero props / UI / offer carriers, (5) ad message hierarchy, (6) plausible action verbs per character, and (7) the most suitable shot-size and camera options for revealing those relationships and actions.

Write this decomposition into the working logic of the prompt rather than as a hidden thought only: the final prompt should clearly reflect who the people are, how they relate, what part of the environment matters, and why a given shot size or movement is chosen. The model should not wait for the user to prescribe every close-up, two-shot or wide shot. It should propose the most suitable cinematic coverage from the KV and story goal. Distinguish source-grounded facts from inferred but flexible directing choices. When a KV strongly implies a relationship, such as family warmth, rivalry, seller/buyer, flirtation or group celebration, convert that into blocking and coverage strategy.

Typical mapping examples:
- Family warmth / togetherness → establish with wide or medium-wide group composition, then use intimate two-shots and selective close-ups.
- Banter or confrontation between two people → use shot-reverse-shot, over-shoulder or centered two-shots depending tone and space.
- Crowd reward reveal → start on individuals or small groups, then widen or crane up to reveal scale.
- Product discovery or reward trigger → use cause-first coverage: reaction lead-in, clean insert of the trigger, then payoff reveal.

## Canonical numbered sections

Use a full, independently copyable block per video; adapt time intervals to the story without losing the structure. For a 30s example:

【任务总述与核心故事】

【一、最高优先级：视觉、事实、金额及文字限制】

State medium, audience boundaries, exact verified claims, allowed text, and contradictions to avoid. When models confuse currencies or numerical offers, use approved localized notation only and never import any offer amount from an example. Explicitly distinguish registration, deposit and participation requirements, bonus versus winnings. If using post-compositing, instruct the model not to generate readable copy or fake UI. For exact generated text experiments, whitelist all strings and state post QC.

【二、参考图片与人物身份锁定】

Map @图片1, @图片2, ... to actual uploaded assets in order, not imaginary paths. Each character sheet controls one identity, wardrobe, anatomy and age; KV controls palette, lighting, environment and art direction. KV is not frame 1 unless explicitly requested. Exclude irrelevant poster props and expressions. If references conflict, character identity and verified product assets win; four views are one person. Identify offscreen voices and any extras. Carry forward the KV decomposition: explicitly state who each recurring person is, which relationships matter on screen, which environmental zones matter, and which shot sizes should be favored for those relationships. Do not claim exact platform reference limits without verification.

【三、视频规格、场景与摄影】

Describe location geography, practical sources, foreground/midground/background actions, staging and axis, lens feel, motivated camera movement, performance mode and continuity. Select shot sizes and camera language from the KV decomposition instead of defaulting to generic coverage: decide when the story needs a wide, a two-shot, an over-shoulder, a medium close-up, a clean insert or a reveal shot. Briefly encode the purpose of each key coverage choice. A 30s multi-shot video is not a one-take; permit deliberate cuts while preserving spatial logic. Avoid camera motions with no dramatic function.

【四、0—3秒：Opening Hook】

【五、3—7秒：Story Beat】

【六、7—11秒：Story Beat】

【七、11—15秒：Story Beat】

【八、15—19秒：Story Development】

【九、19—23秒：Story Development】

【十、23—27秒：Narrative Payoff】

For each beat specify shot size/angle/height, camera position and movement, what is visible and what is offscreen, prior action continuity, actor's stimulus → reaction → next action, exact line and speaker, background behavior, specific synchronized sound. One shot cannot show a front-facing reaction and a phone it faces unless physically possible; split into clean single and separate insert. Maintain dialogue axis and eyelines. Keep object action physically coherent; identify visible trigger before a stylized effect. Do not show an effect before its cause. For VO or O.S. no other person's mouth should lip-sync. Include the absence of dialogue where intentional. Treat each beat as a new decision/information/emotion rather than a camera move alone.

【十一、27—30秒：最终落版】

If required, specify stable final frame, vertical safe areas and clean negative space. If KV is the target layout, recompose horizontal to vertical without cropping; distinguish end composition from first frame. For exact artwork, use approved post asset; do not invent logo or legal copy. In regulated stories separate adult-only commercial information from inappropriate family/minor scenes. Allow sufficient reading time, even if disclosures must appear earlier.

【十二、声音、音乐及人物对白限制】

Write a time-coded music/ambience/Foley/dialogue map. Exact English lines, native local cadence, no improvised slogans or lyrics, no simultaneous speech unless explicitly scripted; nonverbal reactions permitted when appropriate. Maintain separate audio space for each shot. Read motion-and-sound.md for detailed cues.

【十三、最终最高优先级限制】

Repeat only the critical non-negotiables likely to fail: duration target, style, identity, consistent spatial geography, correct claim, no extra text, screen requirements, synchronized speech, anatomy, end frame. Do not contradict permitted motion or emotional exaggeration. Do not ban intentional cuts in multi-shot narrative.

## Batch delivery

Each ID gets title, upload order, full video prompt, exact post-production instructions. Store global naming/QC once outside prompt blocks but repeat any generation-critical constraint inside each prompt. Markdown is the default for handoff. Use Chinese instructions, English technical terms and visible copy/dialogue unless the user requests another language. No progressively shorter scripts. Check every script has complete, adjacent intervals ending at requested duration, no omitted scene, no references not on its upload list. Output complete revisions rather than scattered addenda.

## Director preflight and batch integrity

Before drafting, lock the director's intended viewer experience, performance grammar, environment activity, motivated camera/editing choices, sound functions and acceptance level. Read director-review.md via the core workflow. Start from the KV decomposition: cast, relationships, scene geography, hero props and message hierarchy should directly inform coverage strategy. When revising, explicitly preserve accepted creative elements; apply changed decisions both at the global control layer and in the affected time-coded action/audio units. Do not solve a motion defect with identity redesign unless identity is the defect.

Before handoff, audit each ID for all applicable canonical sections, actual reference IDs, contiguous timing, visible/offscreen logic, unique acting and motion beats, exact speech ownership, background behavior, synchronized sound, final state, restrictions and post notes. Ensure late-batch entries are equally executable; do not enforce identical wording or length. Avoid conflicting directives such as “natural human movement” combined with “elastic keyframe animation” or “no camera movement” across a scene requiring tracking. If a contradiction is intentional (stable phone insert within dynamic film), state its time scope.
