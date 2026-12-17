# 小组工作指引 v3（当前进度版）

> 配套 `DECISIONS.md` v2.1（含 D-13 语言策略与两条 R1 裁决）。作业交付物一律英文（生成游戏正文依 D-13 同样为英文），本指引为中文。
> 仓库状态基线：`main @ v0.1-skill`，已并入 R1 全部文件 + P2/P3/P4 首批交付 + `LHL-P2`（P2 第二轮修订）。

## 0. 进度快照（截至 v3）

| 交付块 | 状态 | 说明 |
|---|---|---|
| R1 三件套 + DECISIONS v2.1 | ✅ 完成 | 待推送 WORKPLAN/裁决的最新 patch |
| P2 schema v0.2 + checklist + q5 压缩稿（529 词） | ✅ 已合并（LHL-P2） | 字段 ID 体系经 R1 追认为正式接口 |
| P3 三模板（对齐 schema v0.1） | ✅ 已合并 | 需在 P2 v0.2 上复核对齐状态 |
| P4 concept + final/input + q3 稿 | ✅ 已合并 | **q3 稿 1184 词仍超标（预算 450–600），必须压缩** |
| P1 `skill/SKILL.md` | ❌ **未开始（关键路径）** | Q1+Q4+结局树阶段+QA 终检，须引用 schema v0.2 与 checklist |
| P5 评估方案 + rubric + 3 个测试输入 | ❌ 未开始 | 字段全覆盖矩阵（D-11） |
| P6 runs 日志 + 失败分析 | ❌ 未开始 | 依赖 SKILL.md v0.1 可跑 |
| P7 q2/q7 报告稿 | ❌ 未开始 | 各 450–600 词 |
| R8 q6 成稿 + main 汇编 + final 验收 | ❌ 未开始 | 依赖 P6 素材 |

## 1. 关键路径（D3 之前必须解决）

**P1 的 SKILL.md 是全局瓶颈**：P6 的测试、R8 的装配、Q6 的实证全部依赖它能跑。P1 写作时必须遵守：

1. **事实先行**：Stage 0 解析 input → Stage 1 填 CFT（schema v0.2 全表原样重贴，§16 digest 每阶段重注入）→ 校验门（schema §17）→ 之后才允许生成任何成文段落。
2. **结局树阶段**：END 节（结局 EN1..k + 触发条件 + 目标判定）必须在角色册之前冻结。
3. **QA 终检**：末阶段按名调用 `references/consistency-checklist.md`，跑 K1–K17 四遍，输出 PASS/FIX 证据表；FIX 项按修复类别回改后重跑，直至全 PASS 才允许输出。
4. **D-13 语言声明**：SKILL.md 显式写明——Skill 全英文（含模板），输入任意语言均可解析，输出游戏为英文，字段名与 CFT ID 不翻译。
5. **零故事预设**：SKILL.md 与所有模板不得出现具体人名/地名/情节。

## 2. 各人下一步任务与验收标准

### P1（Skill 主控）— 最高优先级
- **产物**：`skill/SKILL.md` 完整稿 + `report/q1-design-philosophy.md`（450–600 词）+ `report/q4-workflow.md`（450–600 词，含流程图）。
- **DoD**：含 D-2 四条铁律的操作化；每 stage 写明输入/输出/携带信息；QA 阶段原文引用 checklist；一个从未见过本组故事的人拿 SKILL.md 就能驱动 ≤70B 模型分步生成。

### P2（一致性内核）— 本轮已交付，余两件事
- ① 把 schema v0.2 的改动点同步给 P3（模板对齐状态复核：v0.2 对 K/U/I 语法、enum、END 节的修改是否要求模板跟着动）；
- ② 给 P1 的 QA 接入文本做最终确认（checklist §1 的 "How to run the pass" 是否可直接粘贴进 SKILL.md 末阶段）。
- **DoD**：P1 的 SKILL.md 合并后，K1–K17 每条都能在流程中找到对应调用点。

### P3（模板工程师）— 一件待办
- 复核三模板与 schema v0.2 的字段对齐（v0.1→v0.2 差异见 LHL-P2 提交）；确认 host guide 的 `endings[]` 表与 END 节字段逐字一致。
- **DoD**：模板 front matter 的 `aligned_with` 声明更新为 v0.2；无字段名漂移。

### P4（概念设计师）— 一件硬待办
- **把 `report/q3-concept.md` 从 1184 词压到 450–600 词**（保留八要素，砍修辞和重复论证；映射表只留结论列）。
- `docs/concept.md` 与 `final/input.md` 内容保持不动（质量已达标）。
- **DoD**：词数达标且八要素齐全。

### P5（评估设计师）— 从零启动
- **产物**：`docs/evaluation-plan.md` + `docs/rubric.md`（B1–B6 逐条量化，每条给出 0/半/满三档判据）+ `tests/input-1/2/3.md`。
- **字段覆盖矩阵（D-11 硬要求）**：3 个输入合起来让每个可选字段（setting/genre/tone/difficulty/supernatural/playtime/forbidden/special）至少变一次；≥1 组非校园设定（参考 brief unseen 示例的 overnight ferry 思路）；含 1 个困难组合（如 4 人+hard+多 forbidden）。主模型 Llama-3.3-70B-Instruct，另加 1 个 ≤70B 模型做 portability。

### P6（测试与失败分析）— 等 SKILL.md，先做准备
- 现在就能做：建 `runs/` 运行 SOP（环境、模型端点、记录模板：input 哈希/模型/输出路径/初评分）。
- SKILL.md v0.1 一合并立即：跑 3 个输入 → 按 rubric 初评 → 锁定 1 个失败案例 → 五段式分析；v1.0 修订后**复跑同一失败输入记 before/after**。

### P7（报告写作）— 可并行启动
- **产物**：`report/q2-fun.md`（≥6 个乐趣机制，每个都落到工作流/模板的具体设计点，写"Skill 如何反复制造"）+ `report/q7-usage.md`（目录结构/字段表/默认值/完整示例输入/限制/不支持输入——教学团队不看别处就能跑）。

### R8（装配与合规）— D3 后进入活跃期
- 合并 LHL-P2 后复核文件完整性；P6 素材齐后写 `report/q6-evaluation.md`（700–900 词）；D5 验收 P6+P1 的 v1.0 实跑、汇编 main.md、跑 compliance 清单、打包。

### R1（架构师，即你）— 本轮待办
- ① 推送 DECISIONS v2.1 增补 patch（本文件 + 两条裁决）；② 合并 LHL-P2；③ 删除三个已合并远程分支；④ 盯 P4 压词、P1 开工。

## 3. 节奏（修订版）

- **D3a（现在）**：R1 推 patch + 合 LHL-P2；P1 动笔 SKILL.md；P4 压词；P5 起评估稿；P7 起 q2/q7。
- **D3b（SKILL.md 初稿后）**：R8 合入 → tag `v0.1-skill` 前进；P3 复核模板对齐；P6 起 runs。
- **D4**：≥3 轮测试 + 失败分析 → issue 驱动修订（只改自己文件）→ v1.0 → 同输入复跑对比。
- **D5**：P6+P1 执行最终实跑；R8 验收、汇编、合规、打包 `submission/`；终审；`final-submission` tag。

## 4. 规约重申（防返工）

- 只写自己名下文件；接口（路径/schema 字段/锚点）已冻结，改动走 issue → R1。
- `skill/` 零可执行内容；脚本只进 `tools/` 且不进提交包。
- 合并唯一负责人 R8；日常合并命令一律带 `--no-edit`。
- 站会三句：改了哪个名下文件 / 有无接口变更 / 是否被阻塞。

## 5. 每人开工自查（照抄执行）

- [ ] 我名下文件与 DECISIONS v2.1（尤其 D-9 词数、D-10 接口、D-13 语言）一致吗？
- [ ] 我引用的 schema 版本是 v0.2 吗？（P1/P3 重点）
- [ ] 我的交付物达到 §2 的 DoD 了吗？
- [ ] 我要改接口吗？是→先开 issue，否→继续。
