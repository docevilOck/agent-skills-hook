# 审查报告格式

审查产物的唯一格式定义。C 与非 C 项目、gate 内派发与独立触发共用同一骨架；各审查模板只引用本文件，不自带格式。

## 1. 机读头

报告第一块必须是机读头，字段名、顺序、取值集合固定：

```text
VERDICT: pass | blocked | need-info
SEV: C=<n> H=<n> M=<n> L=<n>
IMPACT: checked=<n> delta=<n>
ESCALATE: none | full
ROUND: <n>/3
EVIDENCE: repro | static
```

- `VERDICT` 只允许单一 token，禁止 `pass（附建议）` 这类写法
- `SEV` 由 finding 定级映射而来：`C=S0`、`H=S1`、`M=S2`、`L=S3`
- `IMPACT` 缺行视为报告不完整，不得据此给 `pass`
- `need-info` 必须写明缺什么；`blocked` 必须写明改什么
- `ESCALATE` 只在发现问题超出本次范围且需升级时置 `full`
- 机读头的 `VERDICT` 必须与正文第 1 段的「结论」行一致；两者缺一视为报告不完整
- 本节 6 个字段用于**审查 subagent 回传**；主 agent 的终局机读头以 `ddev-gate/SKILL.md` 的契约为准（含 `SCOPE`、`DRIFT`，无 `ESCALATE`）；compact 路线模板头部以 `SCOPE` 替代 `ESCALATE`，属该路线例外

## 2. 定级与映射

| 定级 | 含义 | 映射 | 对结论的影响 | 证据等级下限 |
|---|---|---|---|---|
| S0 | 内存破坏、死锁、中断挂死、变砖、可复现崩溃、安全漏洞 | C | 阻断 | E1 或 E2 |
| S1 | 功能错误、资源泄漏、竞态、掉电丢数据、可移植性破坏 | H | 阻断或需信息 | E1 或 E2 |
| S2 | 可维护性/容错缺失、有风险的规范违反、测试缺口 | M | 评论，不阻断 | 不限 |
| S3 | 命名、格式、注释 | L | 不阻断 | 不限 |

证据等级：`E1` 可复现（构建/仿真/真机）、`E2` 代码事实可自证（分支结构、缺失校验）、`E3` 需要外部信息才能确认。

## 3. 结论规则

| 条件 | VERDICT |
|---|---|
| 存在 S0 | `blocked` |
| 无 S0、存在 S1 | `blocked`，或 `need-info` 并写明缺哪个输入 |
| 仅 S2 / S3 | `pass`（S2/S3 进 backlog） |
| 仅有风格类且 `style_ratio ≤ 0.25` | 不影响结论 |

- 风格类 finding 一律不参与 verdict
- `confidence = low` 不进 findings，挪到「待确认问题」
- 禁止用「基本符合」「大体没问题」放行

## 4. Finding 字段

每条 finding 一个块，标题 + 八个必填字段：

```markdown
### [S1] STO-002 参数写入未做掉电保护
- 规则：STO-002
- 位置：`src/param/prt_param_store.c:210`
- 证据：单备份直写，擦除与写入之间无原子切换
- 触发路径：擦除期间掉电 → 参数区全 0xFF → 开机校验失败回默认值
- 影响：用户标定数据丢失
- 建议：双备份 + CRC，完成标志位最后落
- 置信度：high（E2）
- 关联：STO-001、STO-008
```

- `规则`：只写规范条目 ID，不带级别；级别由第 2 节按影响判定，规则文件本身不携带 MUST/SHOULD 与定级
- `规则`：无对应条目时写 `规则：无（超出规范）`，并在「审查结论」单列 `beyond_rules` 清单（与「未检查」项分开写）
- `触发路径`：写具体输入/时序/配置，不写「可能」「也许」
- `建议`：可执行的最小修改方向，不给大重构
- `置信度`：high / medium；low 不允许出现在 findings

## 5. 问题示意图

S0 / S1 必配一张图，说明问题怎么发生；S2 / S3 不强制。

| 要表达的东西 | 图型 |
|---|---|
| 触发链、数据流、越界路径 | Mermaid `flowchart TD` |
| 时序、竞态、中断与任务交错 | Mermaid `sequenceDiagram` |
| 状态机错乱、非法迁移 | Mermaid `stateDiagram-v2` |
| 内存/寄存器/协议帧的字节与位布局 | Unicode 框图（`text` 块，标签英文） |

硬约束：

- 一图一事，节点 ≤15；超了拆图或退回文字 + 一行结论
- 一个 code block 只用一种语法；不使用 `style` / `classDef` / 颜色
- 节点 id 只用字母数字下划线；标签含 `()` `[]` `:` `,` `|` 时用双引号包住
- 图下最多补一行中文说明，写「为什么会这样」，不写术语翻译对照表
- 落盘前实渲染校验：SVG 产物数必须等于报告内 `mermaid` 块数

触发链示例（放在 `触发路径` 之后）：

```mermaid
flowchart TD
  a["对端下发名称"] --> b["prt_bt_set_name 未校验长度"]
  b --> c["strcpy 写入 name[32]"]
  c -->|"名字超过 32 字节"| d["覆盖 conn_handle"]
  d --> e["配对状态机错乱 / 偶发断连"]
```

字节布局示例（Unicode 框图，标签用英文）：

```text
┌───────────────┬───────────────┬──────────────┐
│ name[32]      │ conn_handle   │ state        │
└───────────────┴───────────────┴──────────────┘
      33rd byte spills into conn_handle
```

## 6. 六段正文

```markdown
## 1. 审查结论
- 范围：<PR/分支/文件集>，<N> 个文件，变更 <M> 行
- Profile：<芯片/RTOS/构建目标/大核或小核>
- 规则集：<规则文件路径> @ <git ref>（规则文件无版本号，用仓库引用定位）
- 结论：pass / blocked / need-info（与机读头 VERDICT 一致，必须原文写出）
- 正确性结论：<发现或未发现哪类可复现问题>
- 未检查：<文件/维度/缺失配置>

## 2. Findings
<按 S0 → S1 → S2 → S3 排序，每条一个块>

## 3. 待确认问题（不计入 findings）
- <file:line> <缺什么信息，导致什么判断无法完成>

## 4. 已抑制
- <规则 ID>：<N> 处，依据 <豁免依据，如存量代码不重排>

## 5. 范围外风险（不阻断）
- <file:line> <同类缺陷，不在本次 diff>

## 6. 已检查维度
| 维度 | 状态 | 说明 |
|---|---|---|
| 功能正确性 | done | |
| 内存安全 | done | |
| 并发与 ISR | done | |
| 资源与性能 | done | |
| 通信协议 | done | |
| 存储与升级 | done | |
| 错误处理 | done | |
| 设计可维护性 | done | |
| 可测试性 | done | |
| 安全性 | done | |
| 打印机安全 | done | |
| 规范与风格 | done | |
```

- 六段顺序固定，不增删段；空段写「无」
- gate 子代理模板里的「审查轮次 / 审查范围 / 问题分级汇总 / 复审对账 / 终轮 backlog」等任务块作为**附录**接在六段之后，不改变六段顺序，也不与六段合并
- 12 个维度必须全部出现，状态取 `done` / `partial` / `not_applicable`；`partial` 必须写说明
- 维度不适用的写 `not_applicable`，不得直接删行

## 7. 排序、配额与去重

- 按 S0 → S1 → S2 → S3 排序；同级按文件路径升序
- 同一位置同一规则只报一次，合并证据
- `style_ratio = 风格类 findings / findings 总数`，硬上限 0.25；超了就压掉最低价值的风格项
- 只挑风格问题不构成审查结论：S0/S1 为 0 时，报告必须写清「未发现行为缺陷」，不能只给风格清单

## 8. 产出与落盘

格式对所有审查链生效。落盘按**角色**分，不按 skill 分：审查 subagent 只读、只回传文本；报告文件由 `ddev-code-review`（独立触发）或主 agent（gate 内汇总）产出；编码规范类 skill 在编码角色下只约束代码，不涉及审查产物。

| 场景 | 谁产出 | 产物 |
|---|---|---|
| 独立触发 `ddev-code-review` | 该 skill | `docs/report/<YY-MM-DD>_code-review.md`；已有同名文件则覆盖 |
| 独立触发 `ddev-c-pro`（主 agent 自查 C 规范） | 主 agent | `docs/report/<YY-MM-DD>_code-review.md` |
| ddev-gate 内（C 与非 C 项目） | 主 agent 汇总 | `docs/plans/<工作项>/implementation-notes.md` 的 `## 审查记录` 章节，按轮次分小节 |
| 审查 subagent（任何 skill） | 不落盘 | 只回传文本：首块机读头 + 六段正文 |
| 归档 | 随 notes 迁移 | `archive/<YYYY>/<MM>/<name>/implementation-notes.md` |

- 同一范围重审覆盖同名文件，不建 `-2`/日期/分支后缀
- 落盘前跑 `mmdc` 校验示意图可渲染
