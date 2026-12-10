---
asset: clue-card-template
owner: P3
version: 0.2
aligned_with: skill/references/canonical-facts-schema.md v0.1 (§8, §10, §20)
---

## 用途

把线索系统落成两类产物：

1. **单卡模板**（第 1 节）：一条线索一张卡，可直接打印发给玩家；
2. **系统清单**（第 2 节）：全部线索的汇总表，供 DM 与一致性检查使用。

## 填写前必读：三条禁令

1. **`observable_layer` 只写眼睛能看到的**。"桌上有一张被撕开的星图残片，边缘有折痕"合格；"这说明有人想掩盖坐标"不合格。后者是解读，属于玩家该做的推理。
2. **每条 `essential = yes` 的线索必须登记 `fallback_clue_id`**。这类线索一旦玩家搜不到，整局不可解（K12）。兜底不是多余的，是保险丝。
3. **红鲱鱼必须写 `herring_compatibility`**。与真实时间线不兼容的红鲱鱼不是"误导"，是"矛盾"（K11）。

## 填写顺序

**标识 → 观察层 → 发放条件 → 功能 → 真伪 → 校验 → 卡片文本**。

先定"这条线索证明什么"，再定"它长什么样"。反过来写容易写出很好看的物件，却在全剧里找不到任何结论可支撑。

---

## 1. 单卡模板（一条线索一张，编号 `CL-{{nn}}`）

### 1.1 标识区　**必填**

- `clue_id`：CL-{{nn}}
- `clue_name`：{{线索名称，≤15 字}}
- `carrier_type`：{{object / testimony / scene / record}}

`carrier_type` 决定玩家的获取方式：`object` 靠搜证，`testimony` 靠对话，`scene` 靠观察，`record` 靠查阅。四类各至少一条，否则玩法会退化成单一搜证（V10）。

### 1.2 观察层 `observable_layer`　**必填｜≤40 词**

{{玩家直接看到、听到、读到或摸到的东西。不含因果、不含判断、不含情绪评价。}}

### 1.3 发放条件　**必填**

- `available_at_stage`：ST-{{nn}}
- `trigger_condition`：{{搜证点 / 事件触发 / NPC 转述 / 他人交出}}
- `accessible_to`：{{public / C{{x}},C{{y}} / 需与某人交换}}

若 `accessible_to` 指定了角色，该角色册子的 `known[]` 里必须有对应条目，且 `how_learned` 指向 `K:CL-{{nn}}`（K9）。

### 1.4 功能　**必填**

- `supports_fact`：{{F-{{nn}} 或 OBJ-{{nn}}}}
- `essential`：{{yes / no}}

`essential = yes` 的判定标准：该线索支撑 `F-01`、`F-02`、`F-04`、`F-05`、`F-06`、`F-07` 或 `F-08` 中的任意一条。

一条线索可以支撑多个结论，但不能不支撑任何结论。写不出 `supports_fact` 的线索是装饰，应删除（V10）。

### 1.5 真伪与可靠性　**必填**

- `reliability`：{{reliable / incomplete / misleading / deliberately_false}}
- `if_false`：{{若为不实：谁编的、为什么编、对应哪条 L-nn}}

| 取值 | 含义 | 玩家能察觉吗 |
|---|---|---|
| `reliable` | 内容属实且完整 | 无需察觉 |
| `incomplete` | 内容属实但缺关键部分 | 交叉比对时可发现缺口 |
| `misleading` | 内容属实，但指向错误结论 | 拿到互补线索后可推翻 |
| `deliberately_false` | 有人刻意编造 | 应有破绽可查 |

`deliberately_false` 必须同时满足三个条件，缺一不可：

1. 有具名的编造者（指向某个 `character_id`）；
2. 有对应的 `L-nn` 行，且该行的 `claim` 与本卡内容一致；
3. `cross_check_with` 里至少有一条线索能拆穿它。

三条缺任一条，它就是一个无法被识破的谎言，等于剥夺玩家的推理权（K10）。

### 1.6 红鲱鱼　**条件必填**

- `is_red_herring`：{{yes / no}}
- `herring_compatibility`：{{它与真实时间线如何兼容}}

`is_red_herring = yes` 时必填 `herring_compatibility`，必须说明它为什么看起来指向错误方向，同时又完全不违背真相。

合格写法：该记录显示某角色在某一时刻出现在某处，与"责任人当时在场"的直觉冲突；但 CFT 里该角色确实在该时刻到过该处，且未久留，他只是目击者。

不合格写法："这条线索是误导性的。" 没有说明兼容性，等于埋了一个矛盾。

### 1.7 校验区　**条件必填**

- `cross_check_with`：{{需要与哪条 CL-{{nn}} 交叉才能成立}}
- `fallback_clue_id`：{{玩家没发现本条时，替代线索是哪条 CL-{{nn}}}}

填写规则：

- `reliability` 为 `incomplete` 或 `misleading` 时，`cross_check_with` 必填。
- `essential = yes` 时，`fallback_clue_id` 必填，且兜底线索的 `observable_layer` 要比本条更直白，并走另一条获取路径。

### 1.8 卡片正文 `card_text`　**必填**

{{可直接读给玩家或印在卡上的文本，≤60 字。只能是 1.2 的复述，不得夹带 1.4 至 1.7 的任何信息。}}

这是最容易出错的一处：模型常把"这条线索证明 X"顺手写进卡片正文，玩家一读就知道答案（K8）。`card_text` 只能是 `observable_layer` 的改写，不是它的解释。

---

## 2. 系统清单（全部线索汇总，**必填**）

| `clue_id` | `clue_name` | `carrier_type` | 发放阶段 | 可得者 | `supports_fact` | `reliability` | 红鲱鱼 | `essential` | 兜底 |
|---|---|---|---|---|---|---|---|---|---|
| CL-01 | … | … | ST-01 | … | F-{{nn}} | reliable | no | yes | CL-{{nn}} |
| CL-02 | … | … | ST-02 | … | … | incomplete | no | no | — |
| … | … | … | … | … | … | … | … | … | … |

线索总量按 CFT §3 的规模上限控制：4 人 10–12 条，5 人 12–14 条，6 人 14–16 条。超了模型会中途漂移，宁可减线索数量，也不要减检查项。

### 2.1 系统级自检（在清单上横着扫一遍）

四条全部通过才算合格：

1. **覆盖性**：`F-01` 至 `F-08` 每个关键事实，是否都有至少一条 `reliable` 或 `incomplete` 的线索支撑，且至少一名玩家拿得到？（K12）
2. **冗余性**：`essential = yes` 的线索，是否都有两条独立获取路径（不同 `carrier_type` 或不同 `accessible_to`）？（K12）
3. **分布性**：是否每个阶段都至少放出 1 条线索？每条线索是否只在一个阶段出现？（V12）
4. **区分度**：`deliberately_false` 与 `misleading` 的线索合计是否不超过总数的三分之一？超过这个比例，玩家会觉得"什么都不能信"，公平感崩塌（K11）。同时至少保留一条完全 `reliable` 的线索。

---

## 交付前自检（逐条回答"是/否"，出现"否"必须回改；括号内为对应检查项）

1. 每张卡的 `card_text` 是否只复述了 `observable_layer`，没有夹带结论？（K8）
2. 每条线索都能说出它支撑哪个 `F-id` 或 `OBJ-id` 吗？（V10）
3. 每条 `essential = yes` 的线索，都有 `fallback_clue_id` 和两条独立获取路径吗？（K12）
4. 每条 `deliberately_false` 的线索，都能指出具名编造者、对应的 `L-nn` 行，以及拆穿它的交叉线索吗？（K10）
5. 每条红鲱鱼，都写清了与真实时间线的兼容性吗？（K11）
6. 四种 `carrier_type` 是否各有至少一条？（V10）
7. 至少有一条线索必须靠玩家之间交换才能拼出吗？（B5）
8. 2.1 的四条系统级自检，全部通过了吗？
