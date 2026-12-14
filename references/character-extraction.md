# Character Extraction Prompt — Mandatory 5-Section Contract

This file defines the **required output structure** for every character-extraction prompt produced by KV-to-Video Director. The structure is based on the production prompt pattern supplied and validated by the project owner. It is not optional guidance.

## 1. Decision before writing

Extract only characters whose identity must remain consistent across shots, or when the user explicitly requests a character asset. Do not create character sheets merely because a video contains multiple people. Background extras and one-off people do not automatically need identity sheets.

If an approved character asset already exists, reuse it unless the user asks for a new extraction or the existing asset has a diagnosed defect.

## 2. Mandatory output contract

Whenever the user requests a character-extraction prompt, output **one complete, independently copyable prompt per character**. Every prompt must use the following exact five top-level sections, in this order:

1. **【一、提取对象与身份锁定】**
2. **【二、恢复自然标准表情】**
3. **【三、人物标准姿势】**
4. **【四、Character Identity Sheet排版】**
5. **【五、渲染风格与限制】**

Start each prompt with a direct task sentence naming the uploaded KV, exact target character, output format, aspect ratio and resolution. The opening task sentence is outside the five numbered sections.

Do not replace these headings with free-form prose, a short summary, a table, or a different numbering system. Do not omit a section. If a detail genuinely does not apply, retain the section and state the applicable choice explicitly. Do not write “same as above” for another character; repeat the complete prompt with that character's own details.

## 3. What each section must contain

### Opening task sentence (before Section 1)

Must identify:
- Exact uploaded KV by its supplied filename/title or unambiguous description.
- Exact character target and location in the KV.
- Output: a standalone Character Identity Sheet.
- Canvas aspect ratio and resolution. If the user has not specified them, default to 16:9 and 2K.
- Intended downstream use when known (e.g. recurring identity reference for video generation).

### 【一、提取对象与身份锁定】

Must include:
- **Single target:** one character only, identified by position, clothing, accessories and other visible markers.
- **Explicit exclusions:** name other prominent people who must not be extracted or blended when ambiguity exists.
- **Identity locks:** adult age presentation where required, skin tone, face silhouette, eyes, brows, nose, lips, jaw, hair, facial hair, body proportions and distinctive features actually visible.
- **Wardrobe and accessories:** exact color, shape, material, pattern, placement and left/right orientation when visible.
- **Observed vs inferred:** distinguish details visible in the KV from details hidden or cropped. Only reconstruct hidden details when needed; choose restrained, coherent additions and label them as inferred. Never invent a new logo, jewelry, pattern or accessory.
- Keep the same person recognizable; do not redesign the face or merge features from other characters.

### 【二、恢复自然标准表情】

Must describe the neutral/base expression needed for a reusable identity asset:
- Eyes open naturally; eyelids and gaze relaxed.
- Mouth closed unless the requested asset explicitly requires another base expression.
- Calm, natural facial state; preserve the character's actual facial identity and facial hair.
- Explicitly remove the source KV's temporary action expression (e.g. cheering, shouting, laughing with mouth open, surprise) when it would contaminate the neutral identity asset.
- Name the expressions to avoid when relevant: open-mouth laughter, shouting, closed eyes, extreme surprise, bulging eyes or distorted facial proportions.

This section neutralizes the **base identity sheet**, not the performance of the character in later video prompts. Do not use the neutral-expression requirement to suppress acting in the video.

### 【三、人物标准姿势】

Must define:
- Full-body neutral standing pose by default, unless the downstream shot only requires a clearly specified partial-body/POV asset.
- Shoulder, torso, arm, hand, leg and foot positions.
- Hands empty and visible where possible; no source-poster action pose, cheering, waving, high-five, pointing or prop-holding unless specifically required by the asset's intended function.
- Natural anatomy, stable balance, no body-part cropping.
- The pose is a reusable neutral reference, not a final advertising pose.

### 【四、Character Identity Sheet排版】

Must specify:
- Output canvas, background and layout.
- Default four views, left to right: Front View; Three-quarter View (45°); Side View (90°); Back View.
- All four views are **the same single character**, not four similar people.
- Same scale, body height, ground line, camera height, lighting, wardrobe and accessories across views.
- Full head-to-toe visibility, including hat/headwear and shoes; no cropping of head, hands or feet.
- Sufficient spacing so views do not overlap or merge.
- No contact sheet of multiple different characters.

If the user requests another layout (e.g. face close-up plus full-body views), adapt the view arrangement while preserving the single-identity and consistency rules, and explicitly state the new layout.

### 【五、渲染风格与限制】

Must include:
- Match the source KV's actual visual medium and style (e.g. Blender Stylized 3D CGI or photorealistic live-action reference photography). Do not automatically convert between styles.
- Describe material, lighting and rendering characteristics appropriate to the source style.
- A negative list excluding other people, source-poster composition, unrelated props, phones/UI/rewards, advertising copy, logos, CTA, watermarks and typography unless specifically needed.
- No labels, view names, measurement lines, color swatches or design annotations on the sheet unless explicitly requested.
- No anatomy defects, duplicated accessories, changing wardrobe, face drift, mismatched scale or view-to-view redesign.

## 4. Canonical copy-ready template

Use this exact skeleton and fill every field from the actual KV. Do not leave bracketed placeholders in the final user-facing prompt.

~~~text
请以我上传的【KV文件名/标题】作为唯一人物身份参考，提取【画面位置 + 可识别服装/配饰特征】的【成年男性/成年女性/其他明确身份】。

生成一张【画幅】、【分辨率】、专业【视觉风格】的独立角色标准设定板（Character Identity Sheet），用于后续【视频生成/其他明确用途】。

━━━━━━━━━━━━━━━━━━
【一、提取对象与身份锁定】
━━━━━━━━━━━━━━━━━━
仅提取【唯一目标人物】。
不要提取或混合【需要排除的人物】。
严格保留原图可辨识的【脸型、肤色、年龄感、五官、发型、胡须/妆容、体型】。
严格保留【服装、颜色、纹理、图案、帽子、首饰及左右佩戴位置】。
原图未展示的部分：【不补全 / 按以下低设计度方案合理补全】。所有推断细节必须与已知身份一致，不新增无依据的装饰。

━━━━━━━━━━━━━━━━━━
【二、恢复自然标准表情】
━━━━━━━━━━━━━━━━━━
将原图中的【原始表情/动作表情】恢复为可复用的自然标准表情。
眼睛【状态】，眼睑【状态】，视线【方向】，嘴唇【状态】，嘴角【状态】。
保留原图人物的面部辨识度、年龄感及【胡须/妆容等特征】。
禁止【与本角色相关的夸张表情及身份漂移】。

━━━━━━━━━━━━━━━━━━
【三、人物标准姿势】
━━━━━━━━━━━━━━━━━━
采用【完整全身/明确指定的半身或局部】标准姿势。
头部、肩膀、躯干、双臂、双手、双腿和双脚保持【具体姿势】。
双手【自然位置及是否持物】；身体重心【具体要求】。
不要保留原海报中的【庆祝/击掌/挥手/跳跃/举物等动作】，除非该动作是本资产的明确用途。

━━━━━━━━━━━━━━━━━━
【四、Character Identity Sheet排版】
━━━━━━━━━━━━━━━━━━
输出【画幅】画面，使用【背景】。
从左到右排列：
1. Front View：【要求】
2. Three-quarter View（45°）：【要求】
3. Side View（90°）：【要求】
4. Back View：【要求】
四个视图必须是同一个角色，保持相同的面部、体型、服装、配饰、比例、身高、光线及地面水平线。
完整展示【头部最高点/帽子】至【鞋底/身体边界】，禁止裁切；视图之间留有清晰间距，不重叠、不融合。

━━━━━━━━━━━━━━━━━━
【五、渲染风格与限制】
━━━━━━━━━━━━━━━━━━
严格继承原始 KV 的【具体视觉风格】，保持【材质、光照、渲染和比例要求】。
不要转换为【不允许的其他媒介或风格】。
不要加入【其他人物、背景场景、道具、手机、游戏UI、奖励、广告文字、Logo、CTA、水印及其他无关元素】。
不要添加任何未明确要求的标签、编号、尺寸标注、色卡或排版注释。
禁止面部漂移、服装变化、配饰换边、肢体畸形、多余手指、重复身体部位及视图间比例不一致。
最终输出必须是一张可直接用于后续视频生成的人物身份参考资产，而不是广告海报。
~~~

## 5. Pre-delivery validation (mandatory)

Before returning the prompt, verify:
- Exactly five numbered sections, in the required order.
- One character per prompt; exclusions are explicit where needed.
- Source-visible facts are separated from inferred details.
- Neutral expression and neutral pose are specified.
- Four-view identity-sheet layout is explicit unless the user requested another layout.
- Source visual style is preserved.
- No placeholders, “same as above”, missing sections or contradictory instructions remain.

If any check fails, revise before delivery.
