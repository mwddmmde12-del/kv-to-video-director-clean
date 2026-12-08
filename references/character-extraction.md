# Character extraction — GPT Image 2 family

## Decision

Identify the recurring speaking/acting characters and their role in the story. Extract only those who need visual continuity. A crowd may be generated as independent background adults; an offscreen voice does not need a character sheet. A single-character clip with little angle change can test KV-only first. Prefer single-person reference sheets, not a mixed cast lineup. If the KV depicts ambiguous low-age characters in adult-only advertising, adapt to clearly adult design or omit rather than reproducing a child; label adaptation rather than strict extraction.

## Asset manifest

For each asset give a stable ID, source KV name, target position/unique clothing, strict extraction vs adaptation, observable details, hidden details to reconstruct, file name, and associated video IDs. If a user already has assets, use their IDs and inspect images if supplied; do not force regeneration. A four-view sheet depicts one person in four angles, not four separate people.

## Complete image prompt structure (repeat per asset)

1. Task: use uploaded named KV as sole identity or design reference. Specify exact target (e.g., right of central phone, purple hoodie, not the left figure), output 16:9, high resolution, neutral studio Character Identity Sheet.
2. Identity: face silhouette, skin, age, eyes, nose, lips, jaw, hair, beard, body proportions. Lock actual visible clothing fabric/pattern, hat, jewelry and wrist side. Keep body age and identity; describe any intentional adult adaptation or other authorized change explicitly. Avoid claiming unseen details are factual; reconstruct obscured lower body or back once and keep consistent.
3. Reset expression: eyes open, eyelids relaxed, lips closed, subtle smile if appropriate, natural facial proportions; remove original celebration or surprise. This neutral asset is not an instruction to restrict subsequent animation expressiveness.
4. Reset pose: full-body standing, shoulders relaxed, hands down and empty, no phone, no props, no cheering; feet stable.
5. Four-view layout: front, left-front 45°, 90° side, back, same scale, height and ground plane, enough spacing, all body visible. Neutral light-gray seamless studio, even soft light, no label or typography. Do not let views turn into different people or swap accessories.
6. Style: inherit exact KV medium, with stylized Blender CGI material and proportions when appropriate, or photorealistic studio photography with natural skin, fabric, neutral white balance. For live action remove dramatic color spill and VFX from the identity asset. Avoid cross-style conversion.
7. Exclusions: other people, backgrounds, advertising, text, logos, phones, rewards, UI, unrelated props. Final result is identity reference, not a poster or celebration frame.

### Example excerpt

请以我上传的活动主视觉作为唯一人物身份参考，提取画面右侧身穿紫色Hoodie的成年男性，不要提取其他人物。生成16:9横版Character Identity Sheet。严格保留原图可辨识的短卷发、胡须、脸型、肤色、体型、紫色Hoodie、白色内搭与黄色腕表；腕表始终保持原佩戴手腕。原图未展示的下半身可合理补全为深灰色休闲长裤与简洁白色运动鞋，并在四个视图保持一致。

将闭眼欢呼恢复为自然睁眼、嘴唇闭合、肩膀放松的标准状态。双手自然下垂且不持物。浅灰色无缝影棚，从左到右排列同一角色的Front View、Three-quarter View、Side View、Back View，完整展示头顶至鞋底。保持原KV高级Blender Stylized 3D CGI造型、材质与比例。无手机、背景人物、广告文字、CTA或场景道具。

## QC

Check consistency across angles, adulthood when required, original visible identity, stable wardrobe/accessory side, neutral expression, hands/feet anatomy, coherent inferred details, no extraneous props, no text, correct medium. Mark as unverified if no image output supplied. If face is too small in sheet for later use, derive a face crop from the accepted sheet rather than generating a different face. Do not ask for every angle of every scene by default.
