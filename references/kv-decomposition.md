# KV decomposition

## Purpose

Use this layer immediately after reading a Key Visual and before writing any character-extraction prompt or video prompt. The goal is to make the model proactively interpret the KV like a director: extract the dramatic and commercial structure hidden inside a single image, then convert that structure into useful decisions about cast, blocking, shot size, camera movement and story emphasis. This is a planning layer, not final user-facing prose by default. Include the parts that matter in the final output when they help the production team understand the logic.

## Mandatory decomposition fields

For each KV, identify:
1. **Character roster** — every visible recurring person, probable age/gender presentation, role and whether they need a separate identity sheet.
2. **Identity markers** — face, hair, skin tone, wardrobe, accessories, body type, pose bias and any visible traits that must survive extraction.
3. **Relationship graph** — who relates to whom and in what way: family, friends, rivals, seller/buyer, host/guest, flirtation, crowd member, leader/follower, etc.
4. **Scene geography** — foreground, midground, background; entrances/exits; important object locations; potential playing zones; whether the environment feels intimate, public, crowded, premium, festive, etc.
5. **Hero objects and information carriers** — phone, reward cube, game board, poster, CTA, table, trophy, signage, UI, etc.
6. **Message hierarchy** — what the audience should notice first, second and third. Separate emotional message from commercial message.
7. **Action opportunities** — natural verbs suggested by the KV: celebrate, tease, compare, discover, hand over, reveal, gather, point, dance, glance, react.
8. **Coverage strategy** — the most suitable shot sizes and camera approaches based on the above.

## Coverage strategy heuristics

Choose coverage according to relationship and message, not habit.

- **Wide / establishing**: use when group relationship, environment scale or festive density matters.
- **Two-shot / group medium**: use when chemistry between characters matters more than individual isolation.
- **Shot-reverse-shot / over-shoulder**: use when dialogue tension, banter or directed exchange matters.
- **Medium close-up / close-up**: use for reaction, emotional shift, persuasive address or comic timing.
- **Insert / detail shot**: use for the triggering action, hero prop, button press, game move or reveal mechanism.
- **Reveal move / widen / crane / pull-back**: use when the commercial payoff depends on scale or broader participation.

Every selected shot type should answer a purpose: relationship, clarity, emotion, scale, cause, or payoff.

## Output behavior

When the user asks for planning only, present a concise KV Decomposition table before story proposals. When the user asks for full prompts, do the decomposition internally first and then carry its conclusions into:
- asset list decisions
- story beat design
- shot-size and camera instructions
- environment motion choices
- sound emphasis

Do not make the user manually specify all shot sizes if the KV already implies them. Propose the most fitting coverage and state the purpose when it materially improves execution. Mark uncertain inferences as flexible, not factual.

## Compact template

Use this compact structure when helpful:

- **Cast**: [character A], [character B]...
- **Identity locks**: [key visible markers]
- **Relationship**: [how they relate]
- **Space**: [scene geography and energy]
- **Hero elements**: [object/UI/message]
- **Message order**: [1] emotion/theme [2] offer [3] CTA
- **Likely actions**: [verbs]
- **Coverage recommendation**: [wide / two-shot / MCU / insert / reveal] + purpose

## Common failure to avoid

- Treating the KV as a poster to animate literally instead of a world to interpret.
- Extracting character identity without extracting relationship.
- Defaulting to random close-ups and push-ins without coverage logic.
- Letting the phone/UI dominate when the real story is between people.
- Choosing shot size before deciding what the audience should feel or learn.
- Ignoring scene geography, causing impossible continuity later.
