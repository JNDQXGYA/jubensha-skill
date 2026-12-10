# Jubensha Skill Generator（剧本杀生成 Skill）

自然语言处理小组作业：设计一个**可复用的 LLM Skill**（纯 Markdown 指令 + 静态资源，禁止任何代码/API/插件），输入结构化参数后生成一份 **4–6 人剧本杀完整可玩包**，并能在 unseen 输入下泛化生成新游戏。

## 锁定决策（详见 docs/DECISIONS.md，v2 已对齐评分条目）

- **主题套装：Set 9 — Running Track / Star Chart / Forgiveness**（备选 Set 12）
- 交付物：小组报告（Q1–Q7，英文，2,500–4,000 词）、Skill 目录（仅 `SKILL.md` + `references/` + `assets/`）、最终输入 + 由 Skill 实跑的完整游戏
- 评分：A 设计报告 35 / B 提交游戏 30 / C unseen 30 / D 合规 5
- **合规红线：Skill 目录内严禁可执行代码、脚本、API、插件；辅助脚本只能放 `tools/`，绝不进入提交包。**

## 目录结构

```text
jubensha-skill/
├── README.md / CONTRIBUTING.md / .gitignore
├── DECISIONS.md               # 中央决策寄存器 v2（R1，唯一事实源）
├── docs/                      # glossary(R1) / compliance(R1) / concept(P4) / evaluation(P5) / failure(P6)
├── skill/                     # 提交物2：SKILL.md(P1) + references(P2) + assets(P3)
├── report/                    # 提交物1：q1(P1) q2(P7) q3(P4) q4(P1) q5(P2) q6(R8) q7(P7) + main(R8)
├── tests/  runs/  final/  tools/
```

## 八人分工（文件所有权制：只写自己名下文件）

| 人 | 角色 | 名下文件 | 交付物 |
|---|---|---|---|
| R1 | 架构师 | `DECISIONS.md`、`docs/glossary.md`、`docs/compliance-checklist.md` | 接口冻结、术语表、合规清单（v2 已补多结局/QA 调用点/字段覆盖） |
| P1 | Skill 主控 | `skill/SKILL.md`、`report/q1-design-philosophy.md`、`report/q4-workflow.md` | Q1+Q4（含"设计结局树"阶段、调用 checklist 的 QA 阶段）；q1/q4 报告稿各 450–600 词 |
| P2 | 一致性内核 | `skill/references/*.md`、`report/q5-consistency.md` | Q5 实体：可执行检查清单（15 面 A2 全覆盖）+ schema（**F13 结局 / F14 目标判定**）+ 给 P1 的可粘贴 QA 文本；q5 报告稿 450–600 词 |
| P3 | 模板工程师 | `skill/assets/` 三个模板 | 角色册 / **host guide（含 Endings 节，DM 三判定规则）** / 线索卡模板 |
| P4 | 概念设计师 | `docs/concept.md`、`final/input.md`、`report/q3-concept.md` | Q3 概念 + 最终输入 + q3 报告稿 |
| P5 | 评估设计师 | `docs/evaluation-plan.md`、`docs/rubric.md`、`tests/input-{1,2,3}.md` | 评估方案 + B1–B6 rubric + 3 个测试输入（**每个支持字段至少变一次，≥1 组非校园**） |
| P6 | 测试与失败分析 | `runs/log-*.md`、`docs/failure-analysis.md` | 实跑日志（记模型名，≤70B）+ 五段式失败分析（**含改后同输入复跑对比**） |
| P7 | 报告写作 | `report/q2-fun.md`、`report/q7-usage.md` | Q2/Q7 报告稿各 450–600 词 |
| R8 | 装配与合规 | `report/q6-evaluation.md`、`report/main.md`、`final/` 验收归档 | 只统稿与验收；**最终实跑由 P6+P1 执行**（DECISIONS D-12） |

## 协作规约速览（详见 CONTRIBUTING.md 与 DECISIONS.md）

- 分支：`main` 受保护；`feat/<角色>-<文件名>`；PR 合并；配对方 review（P1↔P2、P3↔P4、P5↔P6、R1↔R8）。
- tag：`v0.1-skill` → `v1.0-skill` → `final-submission`。
- 接口三层：文件路径 / schema 字段名（P2 唯一事实源）/ 锚点 `q1…q7`。D2 末冻结，改动须 issue → R1 批准。
- 站会三句：改了哪个名下文件 / 是否有接口变更请求 / 是否被阻塞。

## 节奏

- **D0（半天，共同）**：走查 DECISIONS v2；确认课程 AI 披露政策；切分支对号入座。
- **D1–D2（并行写文件）**：八人各写名下文件（含各自 report/q*.md 初稿）。
- **D3（合并 v0.1）**：R8 装配；P6 起 runs；P5 定稿 rubric。
- **D4（迭代）**：P6 跑完 ≥3 轮、锁定 1 个失败案例；按 issue 只改自己文件 → v1.0；**用 v1.0 复跑该失败输入，记录前后对比**。
- **D5（提交）**：**P6+P1 执行 v1.0 最终实跑**，R8 验收归档、汇编报告、跑合规清单，打 `final-submission`。

## D0 Checklist

1. 全组确认 DECISIONS v2（主题 Set 9、D-3 input contract、D-10 QA 接口）
2. 确认课程 AI 披露政策，写入 DECISIONS
3. 八人切分支对号入座；张贴配对表
