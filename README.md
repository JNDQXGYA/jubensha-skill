# Jubensha Skill Generator（剧本杀生成 Skill）

自然语言处理小组作业：设计一个**可复用的 LLM Skill**（纯 Markdown 指令 + 静态资源，禁止任何代码/API/插件），输入结构化参数后生成一份 **4–6 人剧本杀完整可玩包**，并能在 unseen 输入下泛化生成新游戏。

## 锁定决策（详见 docs/DECISIONS.md）

- **主题套装：Set 9 — Running Track / Star Chart / Forgiveness**（备选 Set 12）
- 交付物：小组报告（Q1–Q7，英文，2500–4000 词）、Skill 目录（仅 `SKILL.md` + `references/` + `assets/`）、最终输入 + 由 Skill 实跑的完整游戏
- 评分：A 设计报告 35 / B 提交游戏 30 / C unseen 30 / D 合规 5
- **合规红线：Skill 目录内严禁可执行代码、脚本、API、插件；辅助脚本只能放 `tools/`，绝不进入提交包。**

## 目录结构

```text
jubensha-skill/
├── README.md                  # 本文件
├── CONTRIBUTING.md            # 分支 / PR / 变更流程
├── .gitignore
├── DECISIONS.md               # 中央决策与接口冻结记录（唯一事实源）
├── docs/
│   ├── glossary.md            # 术语表（≥40 词条，持续扩充）
│   ├── compliance-checklist.md# D 部分技术合规自查表
│   ├── concept.md             # Q3 概念与主题设计（P4）
│   ├── evaluation-plan.md     # Q6 评估方案（P5）
│   └── failure-analysis.md    # 失败案例分析（P6）
├── skill/                     # ===== 提交物 2：Skill 目录 =====
│   ├── SKILL.md               # 主控流程 Q1/Q4（P1）
│   ├── references/
│   │   ├── consistency-checklist.md   # Q5 检查清单（P2）
│   │   └── canonical-facts-schema.md  # 事实表 schema（P2）
│   └── assets/
│       ├── character-booklet-template.md
│       ├── host-guide-template.md
│       └── clue-card-template.md
├── report/                    # ===== 提交物 1：报告（英文）=====
│   └── main.md                # R8 按 q1…q7 / a1…a4 / b1…b6 锚点汇编
├── tests/                     # Q6 测试输入（P5）
│   ├── input-1.md
│   ├── input-2.md
│   └── input-3.md
├── runs/                      # 运行日志（P6），不进提交包也可，留档用
├── final/                     # ===== 提交物 3：最终输入 + 生成游戏 =====
│   ├── input.md
│   └── generated-game/
└── tools/                     # 内部辅助脚本（禁止进入提交包）
```

## 八人分工（文件所有权制：只写自己名下文件）

| 人 | 角色 | 名下文件 | 交付物 |
|---|---|---|---|
| R1 | 架构师/主持人 | `DECISIONS.md`、`docs/glossary.md`、`docs/compliance-checklist.md` | 接口冻结、术语表、合规清单 |
| P1 | Skill 主控 | `skill/SKILL.md` | Q1 设计哲学 + Q4 分阶段工作流 |
| P2 | 一致性内核 | `skill/references/consistency-checklist.md`、`canonical-facts-schema.md` | Q5 实体：检查清单 + 事实表 schema |
| P3 | 模板工程师 | `skill/assets/` 三个模板 | 角色册 / 主持指南 / 线索卡模板 |
| P4 | 概念设计师 | `docs/concept.md`、`final/input.md` | Q3 概念 + 最终输入 |
| P5 | 评估设计师 | `docs/evaluation-plan.md`、`tests/input-{1,2,3}.md` | 评估方案 + ≥3 测试输入 |
| P6 | 测试与失败分析 | `runs/log-*.md`、`docs/failure-analysis.md` | 实跑日志 + 五段式失败分析 |
| P7 | 报告写作 | `report/q2-fun.md`、`report/q7-usage.md` | Q2 乐趣机制 + Q7 使用指南 |
| R8 | 装配与合规 | `report/q6-evaluation.md`、`report/main.md`、`final/` 总装 | v1.0 实跑、汇编、合规全绿 |

> P7 的 q1/q3/q4/q5 章节由对应角色（P1/P4/P1/P2）在 `report/` 下以同名锚点提供素材稿，R8 统一汇编。

## 协作规约速览（详见 CONTRIBUTING.md 与 DECISIONS.md）

- 分支：`main` 受保护；每人 `feat/<角色>-<文件名>`；PR 合并；禁止 force push。
- 版本（tag）：`v0.1-skill` → `v1.0-skill` → `final-submission`。
- 接口三层：文件路径 / `canonical-facts-schema.md` 字段名 / 章节锚点 `q1…q7`。阶段 1 结束后冻结，改动须 issue → R1 批准。
- 合并唯一负责人：R8；其余人只在自己分支改自己名下文件。
- 结对复核：P1↔P2、P3↔P4、P5↔P6、R1↔R8。
- 站会三句：改了哪个名下文件 / 是否有接口变更请求 / 是否被阻塞。

## 快速开始

```bash
git clone <repo-url>
cd jubensha-skill
git checkout -b feat/<你的角色>-<文件名>
# 只写你名下的文件，完成一个逻辑单元就提 PR，配对方 review
```

## D0 启动 Checklist

1. 全组确认 Set 9 与 input contract（见 DECISIONS.md，可多数否决换 Set 12）
2. 确认课程对 AI 辅助写作与披露的政策，写入 DECISIONS.md
3. 八人各切 `feat` 分支对号入座
4. 配对表张贴；约定每日 15 分钟站会
