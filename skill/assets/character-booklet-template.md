---
asset: character-booklet-template
owner: P3
version: 0.2
aligned_with: skill/references/canonical-facts-schema.md v0.1 (§6, §7, §8, §9, §13, §20)
---

## 用途

为每位玩家生成一份角色册。`players` 为 4/5/6，本模板复制 N 份，`character_id` 依次为 `C1…CN`，与 `player_seat` 一一对应。

一份角色册只服务一个玩家：它必须让该玩家知道自己是谁、想干什么、能说什么、绝不能说什么，但**不能让他知道真相**。

## 填写前必读：三条禁令

1. **不得写入 `F-01`（`central_truth`）原文**。角色册里只能出现 `F-id` 引用，以及该角色对事实的局部理解（可以是错的、不完整的）。写进真相等于毁掉整局的信息不对称，且直接违反检查 K8。
2. **每条 `known` 必须写明来源**。来源只能是 `K:EV-nn`、`K:CL-nn`、`K:C#@ST-nn`、`K:L-nn`、`K:public` 之一。写不出来源的"我知道"，就是违反 K7。
3. **不得引入 CFT 之外的新事实**。需要新事实时回 CFT 登记（新增 `F-nn`），再回来写本册。禁止在册子里就地发明时间、地点、关系。

## 填写顺序

先填 **0 → 3 → 5 → 6 → 7 → 8 → 9** 的结构位，再回头润色 **1、2、11** 的叙述文字。

理由：结构位全部对应 CFT 的某一列，先填能把矛盾暴露在动笔之前；反过来先写散文，模型会为了迁就已有措辞去改结构位，这就是矛盾源头。

---

## 0. 角色标识　**必填**

- `character_id`：C{{n}}
- `player_seat`：{{1–6}}（与 `character_id` 顺序一致，不得重排）
- `public_title`：{{其他玩家对他的称呼}}
- `one_line_role`：{{一句话功能定位}}

`public_title` 不得超过 12 字，且不得暗示真相（不能叫"真凶"）。

`one_line_role` 写他在局里的作用（持有唯一副本 / 在保护某人 / 被所有人怀疑），不是剧情介绍。对应 CFT §6.1 的 `one_line_role`。

## 1. 公开身份 `public_identity`　**必填｜≤80 字**

- 其他玩家开局就能知道的那一层：身份、职务、与事件场所的关系。
- 不得包含任何秘密或只有自己知道的信息（K8 检查此项）。

## 2. 背景 `background`　**必填｜≤150 字**

- 只写与本次事件直接相关的经历。
- 不写身世散文。每句话都要能在某个 `EV-nn` 里找到对应事件。

## 3. 关系 `relationships[]`　**必填｜恰好 n−1 条**

| `target_id` | `public_relation` | `true_relation` | `knows_true_nature` | `tension` |
|---|---|---|---|---|
| C{{x}} | {{别人以为的关系}} | {{实际的关系}} | {{yes / no}} | {{具体的摩擦点}} |

填写要求：

- 覆盖其他每一位角色，一条不漏。CFT 的 `REL` 是全向的（共 n×(n−1) 条），本册取其中 n−1 条；反向那条必须存在于对方册中（K6）。
- `knows_true_nature` 只能填 `yes` 或 `no`。填 `no` 表示该角色对这段关系的认知停留在 `public_relation`，后续的认知改变必须在某个 `CL-nn` 或 `EV-nn` 里排定，不能凭剧情需要临时改。
- `tension` 必须点名具体的东西：某物件、某笔债、某个承诺、某种恐惧。写"关系复杂"不合格。

## 4. 私密信息 `private_information[]`　**必填｜≥2 条**

| `fact_id` | `content` | `others_know` | `disclosure_value` |
|---|---|---|---|
| F-{{nn}} | {{我知道但尚未公开的事}} | {{谁也知道}} | {{favourable / harmful / neutral}} |

三个字段各管一件事，边界必须清楚，否则会重复填写：

- `known[]` 管"我知道"——供一致性检查，回答"他凭什么知道"。
- `private_information[]` 管"我要不要说出来"——供玩法，回答"这张牌什么时候打"。
- `secrets[]` 管"我在藏"——曝光有实际代价。

同一条 `F-id` 可同时出现在 `known` 与 `private_information`，这是设计意图，不是重复。

`disclosure_value` 使用英文枚举，中文释义可写在括号里供玩家阅读，例如 `harmful（说出去对我有害）`。

## 5. 秘密 `secrets[]`　**必填｜≥1 条，≤3 条**

| `secret_id` | `content` | `secret_type` | `kept_from` | `exposure_consequence` | `revealed_at` | `protects` |
|---|---|---|---|---|---|---|
| SEC-{{nn}} | {{藏的是什么}} | {{actively_hidden / unaware / revealed_later}} | {{对谁隐瞒}} | {{被戳破会失去什么}} | {{ST-nn / never}} | {{F-nn 或 L-nn}} |

- `actively_hidden`：我清楚在藏，且会主动掩饰。
- `unaware`：我还没意识到这是秘密，留给后段反转。
- `revealed_later`：我计划在某阶段自曝，`revealed_at` 必须是已存在的 `ST-nn`。
- `protects` 必须指向一条事实或一条谎言。保护不了任何东西的秘密是噪音，应删除（V6）。
- 秘密不等于谎言：隐瞒是 `SEC`，说假话是 `L`，两者不得混填。

## 6. 目标 `objectives[]`　**必填｜1 条 `primary` + 0–2 条 `secondary`**

| `objective_id` | `text` | `priority` | `success_criteria` | `judged_at` | `conflicts_with` |
|---|---|---|---|---|---|
| OBJ-{{nn}} | {{我要达成什么}} | {{primary / secondary}} | {{谁在何时观测什么}} | {{ST-nn / END-nn}} | {{OBJ-nn}} |

`success_criteria` 必须过三问，三条都答得上才算合格：

1. 能不能用"是/否"判定？
2. 由谁在哪个阶段观测得到？
3. 是否需要读到玩家的内心才能判定？（若需要，重写）

反例：`希望被大家理解`，不可判定。

正例：`在 accusation phase 结束时，至少两名其他玩家公开表示相信我的说法`，可判定。

`judged_at` 是必填项：没有判定时点，这个目标在结局结算时会悬空（K16）。

目标与真相无关：角色可以查不出案子，却达成了自己的目标。

## 7. 知识边界　**必填｜三列缺一不可，记法照抄知识矩阵**

### 7.1 `known[]` — 我确认知道

| `fact_id` | `how_learned` | `certainty` |
|---|---|---|
| F-{{nn}} 或 L-{{nn}} | {{K:EV-nn / K:CL-nn / K:C#@ST-nn / K:L-nn / K:public}} | {{confirmed / suspects}} |

`how_learned` 只能从下面五种里选一种，不得写自由文本：

- `K:EV-nn`：亲眼看到或听到该事件
- `K:CL-nn`：持有或见过该线索
- `K:C#@ST-nn`：某角色在某阶段告知（须已记录）
- `K:L-nn`：知道某条谎言的内容（可能相信，也可能只是听过）
- `K:public`：开局人人皆知的公共信息

这五种是并列关系，不是递进：角色可以处于 `K:L-01`（相信一个谎言）同时处于 `U`（不知道真相）。这正是谎言登记存在的意义。

### 7.2 `unknown[]` — 我确认不知道

| `fact_id` | `why_unknown` |
|---|---|
| F-{{nn}} | {{U:absent / U:concealed / U:no_access / U:not_told}} |

- `U:absent`：事发时不在场
- `U:concealed`：被他人主动隐瞒
- `U:no_access`：没有任何途径接触证据
- `U:not_told`：别人选择不告诉他

### 7.3 `knowable_by_inference[]` — 我能推出来但尚未确认

| `fact_id` | `inference_chain` | `needs_evidence` |
|---|---|---|
| F-{{nn}} | {{从已知的 A 和 B，可以推出 C}} | {{I:CL-nn}} |

这一列是可解性的保险：玩家不必拿到直白证据，也能靠推理逼近真相。写不出推理链的，说明该结论目前不可解。

## 8. 须隐瞒 `must_conceal[]`　**必填｜≥1 条**

| `fact_id` | `from_whom` | `if_exposed` |
|---|---|---|
| F-{{nn}} | {{对谁隐瞒}} | {{一旦被说破，我会失去什么}} |

若本角色是责任人（`F-02` 指向自己），`F-01` 必须出现在本表，且不得出现在 `public_identity`、`opening_line` 或 `background` 里（K8 明确检查这一点）。

## 9. 互动理由 `reasons_to_interact[]`　**必填｜n−1 条**

| `target_id` | `reason` | `urgency` |
|---|---|---|
| C{{x}} | {{我为什么必须主动找他谈}} | {{opening / midgame / forced}} |

- `opening`：开局就得谈，不谈会卡住
- `midgame`：中段才成为必要
- `forced`：只有被逼到墙角才会谈

每人一条，缺一条就有玩家可能被晾在一边（B5"是否有玩家形同虚设"）。

`reason` 要具体到"我知道他手里有某样东西"这个级别，不能写"我们有旧交"。

## 10. 行踪与不在场证明 `alibi`　**条件必填**

触发条件：该角色在 `F-07`（事件时间）前后 60 分钟内有争议行踪。不满足则整节省略，不留空表。

- `claimed_time`：{{我声称自己在何时}}
- `claimed_location`：{{我声称自己在何地}}
- `claimed_with`：{{我声称和谁在一起}}
- `is_true`：{{true / false}}
- `if_false_reason`：{{SEC-nn 或 L-nn}}

`is_true = false` 时，`if_false_reason` 必须指向两条路径之一：

- `SEC-nn`：这个假行踪本身就是一条被隐瞒的秘密，说法已在秘密表里登记；
- `L-nn`：这个假行踪是一条独立编造的谎言，谎言表里有独立行。

两条都指不出来，这就是一个意外矛盾，不是设计好的谎言，K10 会判 FIX。

## 11. 开场建议 `opening_line`　**选填｜≤60 字**

一句话，帮玩家在首轮开口。不得泄露 `must_conceal` 的任何内容（K8）。

---

## 交付前自检（逐条回答"是/否"，出现"否"必须回改；括号内为对应检查项）

1. 本册有没有出现 CFT 中不存在的 F 事实？（K1）
2. 每条 `known` 的 `how_learned` 都是五种 K 记法之一吗？（K7）
3. 本册有没有出现 `F-01` 原文？（K8）
4. 每条 `relationships` 在对方册里都有反向条目吗？（K6）
5. 每条 `objectives` 都有 `judged_at`，且 `success_criteria` 可判定吗？（K16）
6. 每条 `secrets` 的 `protects` 都指向真实存在的 `F-id` 或 `L-id` 吗？（V6）
7. `alibi.is_true = false` 时，`if_false_reason` 指向的是 `SEC` 或 `L` 吗？（K10）
8. 我对其他每一个角色都至少有一条 `reasons_to_interact` 吗？（B5）
9. 假如我是拿到这本册子的玩家，读完我知道下一步该去找谁谈吗？
