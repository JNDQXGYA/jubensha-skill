# 小组分工方案 v2（工作指引）

> 本文档是组内执行手册，配套 `DECISIONS.md`（接口与决策的唯一事实源，v2）。改动本文档需同步 DECISIONS 并走变更流程。
> 作业交付物一律英文；本指引为中文。三条铁律 + 结局铁律见 DECISIONS D-2，此处不再重复。

## 0. 作业一句话与三个交付物

设计一个纯 Markdown 的 LLM Skill：输入结构化参数 → 生成 4–6 人剧本杀完整可玩包（含 DM 指引、角色册、线索、解答、多结局），并在 unseen 输入下泛化出新游戏。

| 交付物 | 位置 | 内容 |
|---|---|---|
| Submission 1 报告 | `report/main.md`（R8 汇编） | Q1–Q7，英文，2,500–4,000 词（不含生成游戏） |
| Submission 2 Skill | `skill/` | 仅 `SKILL.md` + `references/` + `assets/`，零可执行内容 |
| Submission 3 最终产物 | `final/input.md` + `final/generated-game/` | v1.0 Skill 实跑原样输出，禁止手改内容 |

评分：A 35 / B 30 / C 30 / D 5。C 部分死线：Skill 内**不得有任何预设故事**（模板只用占位符）。

## 1. 八人分工总表（文件所有权制：只写自己名下文件）

| 人 | 角色 | 名下文件 | 交付物与验收标准 |
|---|---|---|---|
| R1 | 架构师 | `DECISIONS.md`、`docs/glossary.md`、`docs/compliance-checklist.md`、`docs/WORKPLAN.md` | 决策寄存器、≥40 词条术语表、合规清单、本指引；裁决接口变更 |
| P1 | Skill 主控 | `skill/SKILL.md`、`report/q1-design-philosophy.md`、`report/q4-workflow.md` | ① SKILL.md：Q1 设计哲学 + Q4 分阶段工作流，**含"设计结局树"阶段**与**末阶段 QA（按名引用 P2 清单，输出 PASS/FIX 表）**；可指导 ≤70B 模型分步生成 ② q1/q4 报告稿各 450–600 词 |
| P2 | 一致性内核 | `skill/references/consistency-checklist.md`、`skill/references/canonical-facts-schema.md`、`report/q5-consistency.md` | ① schema：16 项**填空空表**（见 §3），**必含 F13 结局、F14 目标判定** ② checklist：15 条**可执行检查**（检查项｜比对证据 F#｜通过标准｜修复目标与重跑范围） ③ 给 P1 的可粘贴 QA stage 文本 ④ q5 报告稿 450–600 词 |
| P3 | 模板工程师 | `skill/assets/character-booklet-template.md`、`host-guide-template.md`、`clue-card-template.md` | 三模板仅用占位符；**host guide 含 Endings 节**（DM 三判定规则：哪个结局/哪些目标达成/谁成功）；字段名与 schema、glossary 一致 |
| P4 | 概念设计师 | `docs/concept.md`、`final/input.md`、`report/q3-concept.md` | Q3 全要素（标题/设定/类型/前提/基调/体验/三主题角色与映射/卖点）；最终输入遵循 D-3；q3 报告稿 450–600 词 |
| P5 | 评估设计师 | `docs/evaluation-plan.md`、`docs/rubric.md`、`tests/input-{1,2,3}.md` | rubric 将 B1–B6 逐条量化；3 个输入遵契约且有实质变化，**每个支持字段至少变一次，≥1 组非校园**；含 1 个困难组合 |
| P6 | 测试与失败分析 | `runs/log-*.md`、`docs/failure-analysis.md` | 实跑 ≥3 轮（日志记模型名，≤70B，主 Llama-3.3-70B）；五段式失败分析含**改后同输入复跑对比**；**D5 最终实跑由 P6 执行** |
| P7 | 报告写作 | `report/q2-fun.md`、`report/q7-usage.md` | Q2：≥6 个乐趣机制且说明 Skill 如何**反复**制造它们；Q7：教学团队不看别处即可跑 Skill（字段表/默认值/完整示例/限制/不支持输入）；各 450–600 词 |
| R8 | 装配与合规 | `report/q6-evaluation.md`、`report/main.md`、`final/` 验收、`submission/` 打包 | q6 成稿（基于 P6 素材，700–900 词）；按锚点汇编 main.md 并裁到 2,500–4,000 词；D5 验收实跑产物、跑合规清单；**不执笔内容、不执行实跑** |

## 2. 关键依赖与接口（违反即返工）

1. **D-10 QA 接口（P1↔P2 联合 DoD）**：A2 看的是 Skill *执行* 检查而非"有清单文件"。P2 交付可粘贴 QA 文本 → P1 嵌入 SKILL.md 末阶段并按名引用 `consistency-checklist.md` → QA 输出强制 PASS/FIX 表 + 证据。
2. **结局链（P2→P3→P1）**：schema F13/F14 → host guide Endings 节 → SKILL.md 结局树阶段。三处字段名逐字一致。
3. **字段名唯一事实源**：`canonical-facts-schema.md`；glossary 管散文术语。改名 = 接口变更，走 issue → R1。
4. **强依赖（不可消除，已排入节奏）**：测试与最终生成必须先有可跑 Skill——D1–D2 只写文件，D3 合并 v0.1 才开跑。

## 3. P2 的 schema 16 项（填空空表，非说明文）

F1 设定/年代/基调；F2 一句话真相；F3 责任人/隐藏成因；F4 动机；F5 手法；F6 案发时间地点；F7 各幕人物位置；F8 时间线 E1..En（时间/事件/见证者/知情来源）；F9 角色（身份/秘密/目标/关系边）；F10 知情矩阵（知道/不知道/可推出+来源）；F11 线索 C1..Cn（内容/首现幕/持有者/支撑哪条事实/可靠性/是否红鲱鱼）；F12 谎言 L1..Ln（谁/声称/真相/为何/是否标注）；**F13 结局 EN1..k（触发条件/谁赢/目标判定）**；**F14 每人目标判定规则**；F15 主题映射；F16 红鲱鱼登记（误导方向/与真相是否兼容）。

整表压到 1 页内——这是 70B 模型的工作记忆；每个 stage 生成时原样重贴整表，禁止让模型"凭记忆回忆"。

## 4. 时间节奏（任意时刻 ≥4 人无阻塞）

- **D0 半天（共同）**：走查 DECISIONS v2 与本指引；确认 Set 9；确认课程 AI 披露政策；切分支对号入座；张贴配对表（P1↔P2、P3↔P4、P5↔P6、R1↔R8）。
- **D1–D2（全员并行写文件）**：各自名下文件 + 各自 report/q*.md 初稿；P2 尽早把 schema v0.1 发出来（接口先行）。
- **D3（v0.1）**：R8 装配打 tag `v0.1-skill`；P6 起 runs（先跑 input-1 验证阶段能推进）；P5 定稿 rubric。
- **D4（迭代）**：P6 跑完 ≥3 轮、锁定 1 个失败案例；问题以 issue 下达，**只改自己名下文件** → v1.0；**用 v1.0 复跑原失败输入，记录前后对比**；P7/P4 交齐报告稿。
- **D5（提交）**：**P6+P1 执行 v1.0 最终实跑**（R8 只验收）；R8 汇编报告、跑合规清单、打包 `submission/`；全员 30 分钟终审；打 `final-submission`。

## 5. 协作规约（简版，详见 CONTRIBUTING.md）

- `main` 受保护；`feat/<角色>-<文件名>` 分支；PR 须配对方 review；禁 force push。
- 合并唯一负责人 R8（装配 = 整体拷贝，不缝补）；阶段 1 末接口冻结。
- 站会三句：改了哪个名下文件 / 有无接口变更请求 / 是否被阻塞。
- 合规红线：`skill/` 零可执行内容；脚本只进 `tools/` 且不进提交包；报告与 Skill 全英文、无图片。

## 6. 每人开工 checklist（对号入座后自查）

- [ ] 我名下每个文件都有占位/初稿了吗？
- [ ] 我的字段名与 schema/glossary 一致吗？
- [ ] 我的交付物达到表中 DoD 了吗？词数达标吗（仅 report）？
- [ ] 我引用了别人的文件吗？引用的路径和锚点还对吗？
- [ ] 我触发接口变更了吗？触发则已开 issue 等 R1 裁决。
