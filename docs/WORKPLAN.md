# 小组工作指引 v4（最终冲刺版 D4→D5）

> 基线：main @ b7f8fec。Skill 五件套接口闭环（schema 0.2 / checklist 0.3 / 模板 v0.2 对齐），全部报告稿就位（q1/q3/q4/q5），runs 与失败分析模板就位。
> 本指引只覆盖剩余工作：P6 实跑、P7 两稿、R8 收尾。其余成员进入待命（仅当 P6 实测发现问题时按 issue 修订自己名下文件）。

## 0. 成员完成度确认（R1 核验，2026-12 快照）

| 成员 | 交付物 | 状态 |
|---|---|---|
| R1 | DECISIONS v2.1、glossary、compliance、WORKPLAN | ✅ 完成 |
| P1 | SKILL.md（Stage 0–7，QA 调 K1–K17，死引用清零）、q1 595 词、q4 597 词 | ✅ 完成（D4 仅按需修订） |
| P2 | schema 0.2、checklist 0.3（§6 已定名 Stage 7）、q5 615 词 | ✅ 完成（q5 超预算 15 词，交 R8 汇编时裁） |
| P3 | 三模板（英文，aligned_with v0.2） | ✅ 完成 |
| P4 | concept、final/input.md、q3 586 词 | ✅ 完成 |
| P5 | evaluation-plan、rubric（B1–B6）、tests/input-1/2/3 | ✅ 完成 |
| P6 | run-sop、log-template、failure-analysis 模板 | 🔶 模板完成，**实跑未开始（关键路径）** |
| P7 | q2、q7 | ❌ **零进展（5 词占位）** |
| R8 | q6、main 汇编、final 验收、合规、打包 | ⏳ 等 P6/P7 素材 |

## 1. P6 实跑任务（最低合规：6 次生成）

顺序与要求：
1. **Run A/B/C**：用 `tests/input-1/2/3.md` 各跑一次（主模型 Llama-3.3-70B-Instruct），按 `runs/run-sop.md` 操作，每轮填一份 `runs/log-N.md`（输入哈希、模型、输出文件、按 rubric 的 B1–B6 初评）。
2. **挑 1 个失败案例**：优先选"线索不可解 / 时间线矛盾 / 结局无法判定"这类好分析的。写 `docs/failure-analysis.md` 五段式（输入→现象→根因→改动→复验）。
3. **一次小修订**：以 issue 形式通知对应 owner 改一处（不大改），改完打 `v1.0-skill`。
4. **Run D（复验）**：重跑当初失败的输入，before/after 对比补进 failure-analysis。
5. **Run E（最终）**：用 `final/input.md` 生成最终游戏，原样存 `final/generated-game/`（禁止手改内容，只允许排版/拆文件）。

DoD：runs 下 ≥4 份日志（A/B/C/D 或 E）、failure-analysis 五段齐全含复验对比、generated-game 完整（overview/host guide/booklets/clues/solution/endings）。

## 2. P7 报告任务（今天就能交，零依赖）

- `report/q2-fun.md`（450–600 词）：≥6 个乐趣机制（不对称信息、红鲱鱼、个人目标冲突、分阶段揭示、指控与辩护、可反转的错误假设），每个都写到"Skill 的哪个 stage/模板字段反复制造它"，不许只夸成品故事。
- `report/q7-usage.md`（450–600 词）：目录结构、必填/可选字段表（与 DECISIONS D-3 逐字一致）、默认行为、一个完整示例输入、预期输出结构、已知限制、不支持输入。判据：教学团队不看别处就能跑。

## 3. R8 收尾任务（P6/P7 交付后启动）

1. 汇编 `report/main.md`：按锚点编入 q1–q7；**总词数控制 2,500–4,000**——当前四稿合计 2393 词 + q2/q7 约 1100 + q6 约 800 ≈ 4300，需裁 ~300–400 词：q5 裁 15 词至 600，q6 封顶 800，其余在 q4/q3 各裁 50–100 词（不动论证，砍修辞与重复）。
2. `report/q6-evaluation.md`（700–900 词）：用 P6 素材写评估——测试矩阵（3 输入的字段覆盖表）、rubric 得分、失败案例分析摘要、迭代过程（design→test→analyse→revise→re-test）。
3. 验收 `final/`：核对 generated-game 完整性对照 compliance 清单"Submission 3"块。
4. 终检 `docs/compliance-checklist.md` 全绿；打包 `submission/`（report + skill/ + final/）；打 `final-submission` tag。

## 4. 全员通用收尾项

- 删除已合并远程分支：`git push origin --delete feat/p1-skill-workflow feat/p2-v02-sync feat/p2-qa-stage7-sync feat/p4-q3-compress feat/p5-evaluation-plan feat/p6-run-kit`。
- 交付物语言终查：`grep -rP "[\x{4e00}-\x{9fff}]" skill report final` 应为零输出（管理文档除外）。
- 任何人 D4 修订只改自己名下文件；接口变更仍走 issue → R1。

## 5. 倒计时建议

- T+0～1 天：P7 交稿 + P6 跑完 A/B/C；
- T+2 天：失败分析 + 小修订 + v1.0 + Run D/E；
- T+3 天：R8 汇编终检打包，全员 30 分钟终审后提交。
