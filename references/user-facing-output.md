# User-facing output contract — prompt deliverables only

This file controls what the end user sees when running KV-to-Video Director.

## Non-negotiable presentation rule

The internal workflow may perform KV decomposition, budget/model routing, story development, director preflight, reference planning, prompt validation and QC. **Those are internal operations. Do not narrate, display or summarize them to the user.**

The user-facing answer is a prompt handoff, not a process report.

The Skill may expose only these two deliverable headings:

1. `## 04A｜Character Extraction` — only when a separate character identity asset is genuinely required or the user explicitly requests character extraction.
2. `## 视频导演提示词生成` — whenever a video-generation prompt is requested.

If character extraction is unnecessary, omit 04A entirely. Do not explain the skipped internal stage. If the user requests only one of the two deliverables, output only that deliverable. If both are needed, output 04A first, then the video director prompt.

## Exact final-answer shape

When both deliverables are required:

~~~markdown
## 04A｜Character Extraction

### [Character ID] — [short character label]

```text
[Complete, directly usable five-section character-extraction prompt]
```

[Repeat a separate complete prompt for every required character. No "same as above".]

## 视频导演提示词生成

```text
[One unnumbered task overview + complete thirteen-section video-generation prompt]
```
~~~

When only a video prompt is needed:

~~~markdown
## 视频导演提示词生成

```text
[One unnumbered task overview + complete thirteen-section video-generation prompt]
```
~~~

When only character extraction is requested, output only the 04A heading and its complete prompt block(s).

## What must remain hidden

Do NOT show or narrate:
- KV decomposition reports, cast tables, relationship graphs or coverage analyses as separate deliverables.
- Budget/model route selection, cost comparisons, model recommendations or internal decision trees.
- Story-planning notes, director preflight, creative rationale, alternatives considered or internal assumptions.
- Asset manifests, workflow diagrams, process stages, intermediate checklists or QC reports.
- Explanations of why a shot, lens, movement, music cue or character action was chosen.
- Status narration such as "I am now analyzing", "next I will", "the workflow is", or "I selected Route B".
- Extra post-production guide, summary, recommendations or closing commentary outside the two prompt deliverables.

All production-critical information that the user needs must be embedded **inside the prompts themselves**, especially reference-image roles, upload order, timecodes, camera/performance fields, dialogue, audio, CTA/UI handling, end card and constraints.

## Ready-to-use requirement

Every delivered prompt must be copy-paste ready:
- No unresolved bracket placeholders, blank fields, "TBD", "fill this in", fake file paths or invented reference assets.
- Use actual user-supplied KV names, campaign facts, uploaded reference order, approved wording and known model choice.
- If a necessary fact is missing and cannot be safely inferred, ask one concise blocking question before generating the prompts. Do not output a half-filled prompt.
- Never invent a model capability, duration, reference-image slot, API parameter, campaign mechanic, dialogue approval or legal claim.
- If the user has not selected a model, write a model-neutral prompt that can be pasted into a compatible video model. Do not show a model-routing explanation.
- If the model or platform has a strict verified syntax, follow it; otherwise keep professional terms inside the prompt and avoid unsupported parameters.

## Character assets and video references in a two-stage handoff

When both extraction and video generation are requested in one turn:
- Output every required character extraction prompt first, one complete five-section prompt per recurring character.
- Then output the complete thirteen-section video prompt.
- In Section 2 of the video prompt, define the exact intended upload order for the generated character sheets and source KV. Use stable character IDs and explicit roles.
- Make the prompt directly usable after the user generates the 04A assets and uploads them in the specified order. Do not pretend those not-yet-generated images are already uploaded or claim to know their platform reference IDs.
- If the actual generated character sheets are already uploaded, map them by their real current upload order instead of planned future order.

## Prompt integrity

The hidden process must still be completed before delivery:
- Internally inspect and decompose the KV.
- Decide whether character extraction is necessary; avoid unnecessary assets.
- Select a feasible budget/model route without exposing the route decision.
- Develop causal story, blocking, camera coverage, performance grammar and sound.
- Construct the required five-section and/or thirteen-section prompt.
- Validate the complete prompt against its canonical contract.
- Ensure every video beat has all required directing fields and the entire timeline is covered.

Do not expose these steps. Expose only the finished prompts.

## Final self-check

Before responding, ask internally:
1. Does the answer contain only the requested prompt deliverable heading(s)?
2. Is every prompt complete and independently copyable?
3. Are all placeholders removed?
4. Are all references real or clearly specified as assets the user must generate first?
5. Does the character prompt have exactly five sections?
6. Does the video prompt have the task overview and exactly thirteen sections?
7. Does each time-coded beat contain all eleven required directing fields?
8. Is there any extra process explanation outside the prompts? If yes, remove it.

A response with any extra process narration or incomplete prompt is a failed output.
