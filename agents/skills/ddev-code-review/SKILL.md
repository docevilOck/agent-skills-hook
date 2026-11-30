---
name: ddev-code-review
description: ddev-gate 合并代码评审中的代码质量维度，覆盖安全、性能、可维护性，按严重程度分级输出；也可独立触发。
---

# ddev-code-review — 代码质量审查

## 作用

`ddev-gate` 合并代码评审中的**代码质量维度**。覆盖安全、代码质量、性能、最佳实践和可维护性，按严重程度分级输出报告。

## 使用时机

由 `ddev-gate` 的代码评审 subagent 加载，与一致性审查**同一轮并行执行**（不再有“清理阶段之后、编码规范审查之前”的独立阶段）。同一个代码评审 subagent 还会合并执行编码规范、注释审查和清理项识别（只出清单），分别加载对应 skill。也可独立触发于以下场景：
- 用户请求 "review this code"
- 合并 PR 前
- 完成重要功能后

> **C 项目注意**：`ddev-gate` 中 C 项目的代码质量 + 编码规范由 `ddev-c-pro` 承担，注释由 `ddev-comment-gen` 承担，清理项识别由 `ddev-clean` 承担（只出清单，执行由主 agent 按需进行），三者由同一个代码评审 subagent 合并加载。本 skill 的 gate 职责用于非 C 项目，并可能与对应语言规范 / 注释 skill 合并为一份评审结论。独立触发（用户直接要求 review）时 C 项目可正常使用。

## 工作方式

将深度分析委派给 `code-reviewer` agent。独立触发时按下面的 4 阶段流水线执行；在 `ddev-gate` 代码评审 subagent 内加载时，由该 subagent 直接按同样阶段执行，并与编码规范 / 注释 / 清理维度合并输出。

### 阶段 1：识别变更
- 运行 `git diff`（或 `git diff --staged`）找出变更文件与符号
- 运行 `git log` 理解近期提交背景
- 确定范围：整份 diff、指定文件，或定向审查

### 阶段 2：用 grep/read 做结构影响分析（强制，且最先做）
在读取任何源码文件之前，先用 `grep` 追关键符号的调用方与引用点，确立影响面和需要审查的文件。

| 步骤 | 工具 | 用途 |
|------|------|------|
| 2.0 | `grep -rn <符号>` | 追关键符号的调用方与引用点，列出受影响文件 |
| 2.1 | `grep -rn <改动文件>` | 反向查谁引用它，判断波及半径——谁调它 / 谁引用它 |
| 2.2 | `read` | 读受影响文件的调用点与函数体，确认影响半径 + 审查文件清单 |
| 2.3 | `grep` | 兜底/细化：定位图中未覆盖的定义与调用点 |
| 2.4 | `Read` | 读包围函数/结构体和数据流路径 |

**规则**：未先用 `grep`/`read` 确立影响面之前，禁止开始逐文件代码审查。影响面决定审查范围，避免只看 diff 就下结论。

### 阶段 3：深度审查类别
- **安全（Security）** —— 硬编码凭据、注入风险、XSS、CSRF、权限绕过、路径遍历、敏感数据泄露
- **代码质量（Code Quality）** —— 函数规模、复杂度、嵌套深度、DRY 违规、死代码、命名
- **性能（Performance）** —— N+1 查询、缺少缓存、O(n²) 算法、不必要的分配、内存泄漏
- **最佳实践（Best Practices）** —— 错误处理、日志、API 契约、测试覆盖、文档
- **可维护性（Maintainability）** —— 耦合（用 grep 调用点搜索交叉核对）、内聚、可测试性、硬编码配置

### 阶段 4：报告
带严重程度分级的结构化输出，含 file:line 证据与具体修复建议；结论按 `references/report-format.md` 的 pass / blocked / need-info。

## 严重程度分级

finding 按 S0–S3 定级，机读头 `SEV` 按 `C=S0 H=S1 M=S2 L=S3` 映射。定级含义、证据等级与结论影响见 `references/report-format.md` 第 2 节。

| 定级 | 含义 | 映射 | 对结论的影响 |
|---|---|---|---|
| S0 | 安全漏洞、数据丢失、崩溃 | C | 阻断 |
| S1 | 功能错误、资源泄漏、竞态、掉电丢数据、可移植性破坏 | H | 阻断或需信息 |
| S2 | 可维护性/容错缺失、有风险的规范违反、测试缺口 | M | 评论，不阻断 |
| S3 | 风格、吹毛求疵 | L | 不阻断 |

## 委派给 code-reviewer agent

把覆盖全部 4 个阶段的提示词发给 `code-reviewer` agent：

```markdown
CODE REVIEW TASK

Scope: [files changed from git diff, or specific files/dirs]

PHASE 1 — Identify: Run git diff, list changed files and symbols.
PHASE 2 — Structural Impact Analysis (MANDATORY, FIRST): Before reading any source, use grep/read to map the change surface:
  - grep -rn <symbol> — find call sites and references to assess change radius
  - grep -rn <changed-file> — reverse lookup: who references it
  - read — open affected call sites and function bodies; list files needing review
PHASE 3 — Deep Review: Check security, quality, performance, best practices, maintainability.
PHASE 4 — Report: 按 `references/report-format.md` 第 6 节输出（机读头 + 六段正文）。
```

## 输出格式

报告按 `references/report-format.md` 输出：机读头 + 六段正文（审查结论 / Findings / 待确认问题 / 已抑制 / 范围外风险 / 已检查维度）。结论只允许 `pass`、`blocked`、`need-info` 三个单 token；S0/S1 的 finding 必配问题示意图。本 skill 不自带报告骨架，但**独立触发时负责把审查结果落成报告文件**（位置见格式源第 8 节）；gate 内由主 agent 汇总落盘，审查 subagent 一律只回传文本。

## 审查清单

### 安全
- [ ] 无硬编码凭据（API key、密码、token）
- [ ] 所有用户输入均已清洗
- [ ] SQL/NoSQL 注入防护
- [ ] XSS 防护（输出已转义）
- [ ] 状态变更操作已做 CSRF 防护
- [ ] 认证/授权已正确执行

### 代码质量
- [ ] 函数 < 50 行（参考值）
- [ ] 圈复杂度 < 10
- [ ] 无深度嵌套（> 4 层）
- [ ] 无重复逻辑（DRY 原则）
- [ ] 命名清晰、有描述性
- [ ] **无魔法数字** —— 所有非 0/1/-1 的字面量必须定义为命名常量（`#define`/`enum`/`static const`），并在注释中说明取值依据。超时毫秒数、缓冲区大小、重试次数、状态值、寄存器地址等一律不得裸写数字；缓冲区/容量等大数字（≥1024）必须写成 `128 * 1024` / `16 * 1024 * 1024` 这种可读乘法表达式 + 命名常量，禁止直接裸写 `16384`/`4194304` 等大数

### 性能
- [ ] 无 N+1 查询模式
- [ ] 适用处已加缓存
- [ ] 算法高效（能用 O(n) 时避免 O(n²)）
- [ ] 无多余重渲染（React/Vue）

### 最佳实践
- [ ] 错误处理存在且恰当
- [ ] 日志级别适当
- [ ] 公开 API 有文档
- [ ] 关键路径有测试
- [ ] 无注释掉的代码

## 结论判定

判定细节见 `references/report-format.md` 第 3 节。

- `blocked`：存在 S0，或 S1 且必须修
- S1 但缺输入无法判定修复范围时给 `need-info`
- `need-info`：缺输入、缺范围或缺验证证据，无法完成判定
- `pass`：仅 S2/S3；风格类不计入结论，`style_ratio` 上限 0.25

## 最佳实践

- **尽早审查** —— 在问题叠加前就抓住
- **经常审查** —— 小批量、高频的审查优于一次性大审查
- **先处理 S0/S1** —— 立即修复安全问题和 bug
- **考虑上下文** —— 有些"问题"可能是刻意的取舍
- **从审查中学习** —— 用反馈改进编码习惯
