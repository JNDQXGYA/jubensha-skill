# DECISIONS — 中央决策记录（唯一事实源）

> 本文档在 D0 由 R1 主持收敛定稿，阶段 1 结束后冻结。任何变更须 issue → R1 批准 → 追加到文末"变更记录"。

## D-1 主题套装
- **选定：Set 9 — Running Track / Star Chart / Forgiveness**
- 备选（仅全组多数否决时启用）：Set 12 — Transfer Student / Pendulum / An Apology Owed
- 理由（D0 宣读）：三词分别天然映射 timeline（跑道/圈次）、clue system（星图=坐标/密码）、motive（宽恕=核心冲突），结构性作用 ≥2 自动满足；无超自然、公平性高、对 ≤70B 模型友好。

## D-2 设计哲学三条铁律
1. **事实先行**：先冻结 canonical facts（真相/动机/手法/时间线/地点/知情边界/线索归属），后写任何成文段落。
2. **知情边界矩阵驱动角色册**：每角色强制填写"知道 / 不知道 / 可推理出"三列。
3. **可解性内建**：每条关键线索标注"何时可得、谁可得、支撑哪个结论、可靠/误导/故意虚假"；最终解答不得依赖玩家不可得信息。

## D-3 Input Contract
教学团队只测文档声称支持的字段，且可改其中任意字段 → 必填从简、可选带稳健默认。

| 字段 | 必填 | 取值 | 缺省行为 |
|---|---|---|---|
| theme_items | 是 | 固定三词（Set 9） | 恒定 |
| players | 是 | 4 / 5 / 6 | 无（必填） |
| setting | 否 | 自由文本 | 当代中国寄宿制高中 |
| genre | 否 | 自由文本 | 校园悬疑 |
| tone | 否 | 自由文本 | 克制、偏情感悬疑 |
| difficulty | 否 | easy / medium / hard | medium |
| supernatural | 否 | true / false | false |
| playtime_minutes | 否 | 整数 | 150 |
| forbidden_elements | 否 | 自由文本列表 | 无 |
| special_requirements | 否 | 自由文本 | 无 |

## D-4 技术栈
- 交付物为纯 Markdown（GFM 方言）；无编程语言/运行时依赖。
- 内部辅助脚本仅放 `tools/`，禁止进入提交包。
- 如需转 docx：统一 `pandoc ≥ 3`。
- 图片：Skill 与报告内一律禁用图片，改用文字描述（合规 + 纯文本 LLM 可用）。

## D-5 命名与锚点
- 文件名：kebab-case；Markdown 标题从 `##` 起（`#` 预留给 R8 汇编）。
- 报告锚点：`q1…q7`、`a1…a4`、`b1…b6`；R8 只按锚点汇编。
- Git tag：`v0.1-skill`（D3 起点）、`v1.0-skill`（最终生成所用）、`final-submission`（D5）。

## D-6 待确认项（D0 必须落定）
- [ ] 课程关于 AI 辅助写作与披露的政策（确认后在此记录）
- [ ] 报告最终格式（md / docx）与字数口径
- [ ] 运行 Skill 所用的具体通用 LLM（记录型号，便于复现；须为 ≤70B 指令模型）

## 变更记录
（接口冻结后在此追加，格式：日期 / 提出人 / 变更 / 批准人 / 受影响文件）
