# 更新日志 / Changelog

## [1.4.0] - 2026-12-14

### 修正 / Fixed

- **修正提示词结构未被强制执行的问题。** 角色提取与视频生成不再允许自由格式输出；主 Skill 增加不可绕过的 Prompt Format Gate。
- 角色提取提示词固定为五段：提取对象与身份锁定、恢复自然标准表情、人物标准姿势、Character Identity Sheet 排版、渲染风格与限制。
- 视频生成提示词固定为十三段：任务总述 + 风格/人物年龄 + 参考图身份映射 + 视频规格/空间关系 + 八个时间轴段落 + 声音/对白限制 + 最终最高优先级限制。
- 每个视频时间段强制包含 Narrative Purpose、Shot Size、Camera Angle/Height、Camera Position & Movement、Blocking & Composition、Character Performance、Environment Dynamics、Dialogue & Speaker、Sound Design、Transition & Continuity、Shot-specific Constraints。
- 多角色提取必须逐人输出完整五段式提示词；多视频批量任务必须逐条输出完整十三段式提示词，不得使用“同上”或逐条缩写。
- 新增提示词结构回归检查，覆盖段落数量、顺序、时间轴连续性、参考图映射及逐镜字段完整性。

### 文档 / Documentation

- 重写 `references/character-extraction.md`，加入可直接复制的五段式角色提取模板及交付前检查。
- 重写 `references/director-prompt.md`，加入十三段式视频生成模板及逐镜字段规范。
- 更新 `SKILL.md`，将两套结构设为所有对应任务的强制输出门槛。
- 更新 README，公开说明两套提示词结构并提供模板入口。
- 更新 `references/evaluation-cases.md`，新增 v1.4.0 格式回归测试。

> 本次修订是提示词输出结构与质量门槛的修复，不代表视频模型生成成功率或生成能力发生变化。


本项目采用面向使用者的版本记录方式。更新日志记录**工作流和使用方式发生了什么变化**，不把未经验证的模型演示写成已实现功能。

## [1.3.0] - 2026-12-08

### 新增 / Added

- **按预算选链路（Budget-aware model routing）**：增加 [`references/model-routing.md`](references/model-routing.md)，根据用户实际可用工具、预算、成片时长、角色一致性和后期成本，在三个制作路线之间选择：
  - **A：低成本基础链路** — KV → 简单导演规划 → 普通视频模型短片段 → 剪辑 / 合成 → QC。
  - **B：角色一致性链路** — KV → 最小必要角色参考 → 参考条件视频生成 → 后期 / QC。
  - **C：HappyWan 可选长视频链路** — KV → 完整导演时间轴 → 可用的 HappyWan 长视频生成 → 后期 / QC。
- 为预算不足或无法访问高级模型的使用者提供**可执行的低成本备选方案**。
- 在 [`references/evaluation-cases.md`](references/evaluation-cases.md) 增加预算选路回归测试，包括预算不足、身份一致性、多镜头长视频、精确 UI 等情况。

### 调整 / Changed

- **取消默认强制角色提取**：仅在重复出镜、对白或外观一致性等需求确有必要时生成独立角色参考。
- **取消固定模型依赖**：不再把 GPT Image 2 → Seedance 2.5 当作每个用户都必须具备的唯一默认流程。
- `SKILL.md` 升级为 **v1.3**，增加模型路由决策与成本优先规则。
- 中文 `README.md` 补充三条生产链路及 HappyWan 的可选地位。
- `examples/quickstart.md` 更新为按需求决定是否提取角色资产，而不是一律生成。
- 路由时优先比较**每条合格广告的总成本**，而非单次生成价格、模型最长时长或演示效果。

### 验证边界 / Evidence limits

- HappyWan 作为**可选路线**纳入工作流，并不意味着已证实单张 KV 能在所有广告任务中稳定保持人物身份。
- 用户分享的约 40 秒演示仅是探索依据，尚未形成标准化的成本、重试率、跨镜头身份一致性实测结论。
- 模型能力、价格、输入数量与时长限制以实际使用平台当时的官方说明和账户权限为准。
- 本次更新属于 Skill 文档与工作流路由增强，**不是**新增一个可无人值守调用 HappyWan API 的执行程序。

## [1.2.0] - 2026-12-08

### 基础公开版本 / Baseline

- KV 拆解：角色、关系、场景空间、道具、视觉风格与广告信息优先级。
- 导演决策：叙事节拍、人物表演、机位、景别、镜头与声音。
- 角色身份提取与参考映射。
- 完整时间轴的多镜头视频提示词。
- 动画与真人写实的不同动作 / 声音控制原则。
- 后期制作、商业信息校验与质量检查。
- 中文项目说明、匿名化案例记录、快速上手示例与开源贡献指南。

> 说明：v1.2.0 是以现有基础 Skill 整理的公开版本基线，并非宣称此前已正式发布同名 GitHub Release。
