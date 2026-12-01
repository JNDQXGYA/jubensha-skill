# 协作流程

## 分支与合并
- `main` 受保护，仅经 PR 合入；禁止 force push、禁止直推 main。
- 分支命名：`feat/<角色>-<文件名>`，例如 `feat/p2-consistency-checklist`。
- 每个 PR 只做一件事；标题格式 `[<角色>] <动作>: <文件名>`。
- Review 规则：配对方必审（P1↔P2、P3↔P4、P5↔P6、R1↔R8）；涉及接口文件时 R1 必审。

## 变更控制（接口冻结）
- 冻结范围：文件路径、`canonical-facts-schema.md` 字段名、章节锚点 `q1…q7 / a1…a4 / b1…b6`、input contract 字段。
- 冻结后修改须先开 issue，说明动机与受影响文件，经 R1 批准后方可改；批准后在 DECISIONS.md 追加变更记录。

## 文件所有权
- 只能修改自己名下的文件（见 README 分工表）；跨文件修改以 issue 形式提出，由文件所有者执行。
- 唯一例外：R8 在阶段 D3/D5 拥有装配所需的**拷贝与移动**权，但不得改写文件内容。

## 提交信息
- 格式：`[<角色>] <动词> <文件名>: <一句话说明>`，例如 `[p1] draft skill/SKILL.md: stage 0-3 workflow skeleton`。

## 合规红线
- `skill/` 目录内禁止任何可执行内容、脚本、API、插件、外部依赖。
- 辅助脚本一律放 `tools/`，且不得进入提交包；CI 不做网络调用。
