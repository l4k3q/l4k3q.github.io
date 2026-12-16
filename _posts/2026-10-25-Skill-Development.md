---
title: "Skill 开发基本流程"
tags:
  - ai
date: 2026-10-25 16:36:00 +0800 # 可选：覆盖文件名里的日期
---

在 AI Agent 开发中（例如 Codex、Claude Code），Skill 是一种可复用的能力模块，用于告诉 Agent 在什么情况下执行某项任务、具体怎么执行、需要使用哪些脚本和资源，以及如何检查结果。

目前主流的 Agent Skills 采用以 `SKILL.md` 为核心的目录结构，并逐渐形成了跨平台的开放规范。

**SKILL.md is all you need.**

这意味着，一个最小化的 Skill 只需要一个 `SKILL.md` 文件，其他资源均为可选内容。

## 一、Skill 的标准目录结构

一个典型的 Skill 目录如下：

```
my-skill/
├── SKILL.md                 # 必需：核心指令
├── scripts/                 # 可选：可执行脚本
│   ├── process.py
│   └── validate.py
├── references/              # 可选：参考文档
│   ├── guidelines.md
│   └── examples.md
├── assets/                  # 可选：静态资源
│   └── template.md
└── agents/                  # 可选：平台特定元数据
    └── openai.yaml
```

各部分的作用如下：

| 文件或目录    | 作用                                                   | 是否必需 |
| ------------- | ------------------------------------------------------ | -------- |
| `SKILL.md`    | 定义 Skill 的触发条件与执行流程                        | 必需     |
| `scripts/`    | 存放 Python、Shell 等可执行脚本                        | 可选     |
| `references/` | 存放规则、规范、示例和领域知识                         | 可选     |
| `assets/`     | 存放模板、图片、数据等输出资源                         | 可选     |
| `agents/`     | 存放特定 Agent 平台的配置，例如 Codex 的 `openai.yaml` | 可选     |

这里需要区分 `references/` 和 `assets/`：

- `references/` 主要供 **Agent 阅读和理解**，例如写作规范、评分标准、API 文档。
- `assets/` 主要供 **Agent 在执行任务时使用**，例如 Word 模板、PPT 模板、配置文件和示例素材。
- `scripts/` 用于处理适合通过确定性代码完成的任务，例如格式检查、数据转换和自动验证。

开发时不必创建全部目录，而是根据实际需要逐步增加。

## 二、SKILL.md

`SKILL.md` 是整个 Skill 的核心，由两部分组成：

1. **YAML Frontmatter**：描述 Skill 是什么、什么时候应该使用。
2. **Markdown Body**：描述具体的执行步骤、约束条件和输出要求。

### 1. YAML Frontmatter

Frontmatter 位于文件开头，由两个 `---` 包围。

```
---
name: cv-review
description: Review and improve English academic CVs for internship and research applications. Use when a user requests CV evaluation, revision, or improvement.
---
```

其中，最重要的两个字段是：

```
**name**
```

Skill 的唯一名称，应当简洁、明确。

按照开放 Agent Skills 规范：

- 只使用小写英文字母、数字和连字符。
- 最长 64 个字符。
- 不以连字符开头或结尾。
- 建议与 Skill 目录名保持一致。

例如：

- `cv-review`
- `code-review`
- `pdf-processing`
- `academic-writing`

```
**description**
```

这是 Skill 最重要的字段之一，因为 Agent 会根据它判断是否需要调用该 Skill。

好的 description 应该回答两个问题：

- What：这个 Skill 能做什么？
- When：什么情况下应该使用它？

例如：

```
description: Review academic CVs and provide structured feedback on content, language, and formatting. Use when the user asks to evaluate or improve an academic CV.
```

避免使用过于模糊的描述：

```
description: Helps users write better.
```

后一种写法不能准确界定 Skill 的能力范围，可能导致该调用时不调用、不该调用时却调用。

此外，规范还定义了 `license`、`compatibility`、`metadata` 等可选字段，但各平台的支持程度可能不同。对于初学者，通常只需要 `name` 和 `description`。

### 2. Markdown Body

Body 负责回答以下问题：

1. 任务目标是什么？
2. 需要什么输入？
3. 应当按照什么流程执行？
4. 遇到异常情况时怎么办？
5. 输出结果应满足什么要求？
6. 如何验证执行结果？

建议使用以下结构：

```
# Purpose
说明 Skill 的目标。

# Inputs
说明任务所需的输入。

# Workflow
定义具体执行步骤。

# Rules
规定必须遵守的约束。

# Output
定义输出格式与内容。

# Validation
说明如何检查执行结果。
```

这并非强制的章节格式，可以根据任务复杂度调整。

一个 Skill 最重要的不是写了多少规则，而是能否让 Agent **稳定地执行预期流程，产生符合要求的结果**。

## 三、Skill 的运行机制

Agent Skills 的重要设计思想是：

**Progressive Disclosure（渐进式披露）**

即只在需要时加载相应的信息，以减少上下文占用。

整个过程大致分为三个层级：

**Level 1：Metadata**

Agent 首先获取 Skill 的 `name` 和 `description`，判断 Skill 是否与当前任务相关。

**Level 2：Instructions**

当 Agent 决定使用某个 Skill 时，读取其完整的 `SKILL.md`，获取执行步骤与限制条件。

**Level 3：Resources**

执行过程中，Agent 根据需要进一步读取 `references/`、使用 `assets/` 或运行 `scripts/` 中的文件。

因此：

- 不应该把所有资料都塞进 `SKILL.md`。
- 不需要在每次执行时读取所有参考文件。
- 应当在 `SKILL.md` 中明确说明什么时候使用某个资源。

例如：

```
Before reviewing a CV, read:
references/rubric.md

If the user requests a new CV structure, use:
assets/cv-template.md

After generating the output, run:
scripts/validate.py
```

注意，以上脚本路径仅为示例；实际开发时必须提供对应文件。

官方建议将 `SKILL.md` 保持在 500 行以内，较长的内容应拆分到参考文件中。

## 四、Skill 开发流程

完整的 Skill 开发可以分为以下六个阶段：

### Step 1：确定目标与边界

开发之前，首先回答：

- 这个 Skill 解决什么问题？
- 预期由哪些用户请求触发？
- 哪些任务不属于它的职责？
- 需要什么输入？
- 怎样判断任务成功？

例如，要开发一个英文 CV 辅助 Skill，可以定义：

**目标：** 帮助用户评估、修改和优化英文 CV。

**适用场景：**

- 评价已有 CV。
- 修改英文表达。
- 根据申请方向调整经历描述。
- 检查结构与格式。

**非目标：**

- 编造不存在的学术或工作经历。
- 在缺少证据时捏造量化成果。
- 保证用户获得录取或工作机会。

这一阶段非常重要，因为 Skill 的边界越清晰，Agent 越容易准确调用。

### Step 2：设计执行流程

确定目标后，拆解任务。

以 CV 审查为例：

```
接收用户 CV
     ↓
确认申请目标
     ↓
读取评价标准
     ↓
检查内容完整性
     ↓
检查经历描述
     ↓
检查语言与格式
     ↓
生成评分及修改建议
     ↓
验证建议与原始信息一致
     ↓
输出最终结果
```

每一步都应该有明确的输入和输出。

同时需要考虑异常情况，例如：

- 用户没有提供完整 CV。
- 用户缺少申请目标。
- CV 中存在信息矛盾。
- 用户要求添加未经证实的经历。

设计流程时，应尽量把这类情况提前考虑进去。

### Step 3：创建 Skill 目录

先从最小结构开始：

```
cv-review/
└── SKILL.md
```

在需求增加后，再扩展为：

```
cv-review/
├── SKILL.md
├── references/
│   ├── rubric.md
│   └── writing-guidelines.md
└── assets/
    └── cv-template.md
```

其中：

- `rubric.md`：定义评分维度和评分标准。
- `writing-guidelines.md`：定义英文表达与格式规范。
- `cv-template.md`：提供标准化 CV 模板。

**不建议为了追求完整目录结构而创建没有实际用途的文件。**

### Step 4：编写 SKILL.md

下面是一个简化但可以实际使用的 Skill 示例：

```
---
name: cv-review
description: Review and improve English academic CVs for internships and research applications. Use when a user requests CV feedback, evaluation, or revision.
---

# Purpose

Evaluate and improve an English academic CV while
preserving factual accuracy.

# Inputs

- User's CV
- Target position or program, if available
- Specific revision requirements, if provided

# Workflow

1. Read the user's CV.
2. Identify the application target.
3. Read `references/rubric.md`.
4. Evaluate content, structure, language, and relevance.
5. Identify specific weaknesses with supporting examples.
6. Provide actionable revision suggestions.
7. Rewrite relevant sections when requested.
8. Verify that all rewritten claims are supported by
   the original information.

# Rules

- Never fabricate achievements or experience.
- Never invent numerical results.
- Preserve the user's factual information.
- Distinguish factual errors from stylistic preferences.
- Explain the reasons behind major revisions.

# Output

Provide:

1. Overall assessment
2. Dimension-level evaluation
3. Main weaknesses
4. Specific revision suggestions
5. Revised text when requested

# Validation

Before completion, verify that:

- The output follows the required structure.
- Every major criticism has a clear justification.
- Suggested revisions are actionable.
- No unsupported facts have been introduced.
```

对于大多数以文本处理为核心的任务，这样的 Skill 已经能够正常工作。

### Step 5：测试与验证

完成 Skill 编写之后，不能仅仅检查 Markdown 语法，还必须检验 Agent 是否按照预期行为执行。

可以将测试分为三个层次。

**① 结构验证（Structural Validation）**

检查：

- 是否存在 `SKILL.md`。
- Frontmatter 是否为合法 YAML。
- 是否包含 `name` 与 `description`。
- Skill 名称是否符合规范。
- 所引用的资源文件是否存在。

对于符合开放 Agent Skills 规范的 Skill，可以使用已安装的 `skills-ref` 工具：

```
skills-ref validate ./cv-review
```

结构验证只能说明文件符合基本规范，不能证明 Skill 的行为正确。

**② 触发测试（Trigger Testing）**

检查 Agent 能否在适当场景下调用 Skill。

例如：

| 用户请求               | 预期行为 |
| ---------------------- | -------- |
| 帮我评价这份英文 CV    | 应触发   |
| 修改我的科研经历描述   | 应触发   |
| 优化实习申请简历       | 应触发   |
| 帮我讲解 Python 装饰器 | 不应触发 |

如果出现误触发或漏触发，应当首先检查 `description`，而不只是增加 Body 中的说明。

因为 Agent 在决定是否调用 Skill 时，主要依赖 Frontmatter 提供的信息。

**③ 输出质量测试（Output Evaluation）**

验证 Skill 是否真正改善了任务结果。

对于 CV 审查，可以设计五个评分维度：

| 评价维度   | 主要内容                     |
| ---------- | ---------------------------- |
| 完整性     | 是否覆盖必要的信息           |
| 相关性     | 是否突出与目标岗位相关的能力 |
| 逻辑性     | 内容组织与经历描述是否合理   |
| 语言质量   | 表达是否准确、专业和简洁     |
| 事实准确性 | 是否保留原始事实、避免编造   |

每项可按 1–5 分评价。

需要注意的是，这些分数是自定义的质量评估指标，并不是 Agent Skills 的标准要求。

更进一步，可以准备一组固定的测试用例，让同一个 Agent 分别在启用 Skill 和未启用 Skill 的情况下完成任务，对比：

- Skill 触发准确率。
- 输出格式合规率。
- 关键要求满足率。
- 事实错误数量。
- 任务完成质量。

这种方式比仅凭主观感觉判断 Skill 是否有效更加可靠。

### Step 6：迭代优化

Skill 开发不是一次性工作，而是不断测试、分析和修改的过程。

基本循环如下：

```
编写 Skill
    ↓
执行测试
    ↓
分析失败案例
    ↓
定位问题
    ↓
修改指令或资源
    ↓
重新测试
```

常见问题及解决方式：

| 问题               | 优先检查                           |
| ------------------ | ---------------------------------- |
| Agent 不调用 Skill | `description` 是否准确             |
| Skill 被频繁误调用 | 触发条件是否过于宽泛               |
| Agent 跳过某些步骤 | Workflow 是否明确                  |
| 输出格式不稳定     | Output 是否提供清晰结构            |
| 结果质量不佳       | 参考资料及评价标准是否充分         |
| Agent 编造信息     | Rules 和 Validation 是否有效       |
| Token 消耗过高     | 是否存在冗余说明、过度加载参考资料 |

修改时应当尽量针对具体失败案例，而不是无限增加限制性指令。

## 五、Skill 的部署与调用

Skill 编写完成后，需要放置到 Agent 能识别的位置。

不同 Agent 的目录约定可能不同。

### 1. Codex

常见目录：

```
# 用户级
~/.agents/skills/cv-review/SKILL.md

# 项目级
<project>/.agents/skills/cv-review/SKILL.md
```

在 Codex 中，可以通过 `$skill-creator` 辅助创建 Skill。

也可以在任务中显式指定 Skill，例如：

```
Use the $cv-review skill to evaluate my CV.
```

### 2. Claude Code

常见目录：

```
# 用户级
~/.claude/skills/cv-review/SKILL.md

# 项目级
<project>/.claude/skills/cv-review/SKILL.md
```

安装后，可以通过与 Skill 匹配的自然语言任务触发，也可以根据平台支持的调用方式显式使用。

需要注意：**Skill 的文件格式可以跨平台复用，但安装位置、元数据扩展字段和工具权限不一定完全相同。**

## 六、Skill 开发最佳实践

### 1. 一个 Skill 尽量解决一类明确的问题

不要把多个无关功能放入一个 Skill。

例如，不建议开发一个同时包含 CV 写作、Python 调试、PPT 制作和数据分析的通用 Skill。

更合理的方式是分别创建：

- `cv-review`
- `python-debug`
- `ppt-generation`
- `data-analysis`

### 2. 保持 SKILL.md 简洁

不要把 Agent 已经具备的通用知识重新写一遍。

例如，Python 基本语法通常不必放入 Skill。

应当重点编写：

- 特定任务的执行步骤。
- 专门的领域规范。
- 不能违反的约束。
- 特定的输出格式。
- 结果验证方法。

### 3. 区分确定性任务与开放性任务

对于确定性任务，优先使用脚本。

例如：

- 检查文件结构。
- 验证 JSON Schema。
- 转换文件格式。
- 统计指定指标。

对于开放性任务，使用自然语言指令指导 Agent。

例如：

- 评价文章逻辑。
- 修改英文表达。
- 分析项目设计。
- 提出架构改进建议。

两者结合，通常比仅依靠复杂 Prompt 更稳定。

### 4. 将质量标准写进 Skill

不能只描述要做什么，还应明确什么样的结果才算合格。

例如，不要只写：

```
Improve the quality of the document.
```

而应该进一步定义：

```
Check logical consistency, factual accuracy,
terminology, structural completeness, and clarity.

Explain each major revision and verify that no
unsupported claims have been added.
```

只有建立明确的验收标准，Agent 才能对结果进行有效的自检。

### 5. 注意安全性与可移植性

Skill 中的脚本、外部资源和参考文档应当被视为可能存在风险的输入。

特别是在涉及：

- 文件删除或覆盖。
- 执行外部脚本。
- 调用网络 API。
- 使用密钥和其他敏感信息。

这些操作时，应设置适当的权限边界，避免未经授权的执行。

不要在 Skill 中硬编码 API Key、密码等敏感数据。

## 七、Skill、Prompt 与 MCP 的区别

这三个概念存在关联，但并不相同。

| 概念   | 核心作用                                 |
| ------ | ---------------------------------------- |
| Prompt | 向模型描述当前任务及要求                 |
| Skill  | 封装可复用的任务流程、规则和资源         |
| MCP    | 为模型提供连接外部工具和数据的标准化接口 |

可以用一个简单的类比来理解：

- **Prompt：** 告诉 Agent 现在要做什么。
- **Skill：** 告诉 Agent 这类任务应该怎样完成。
- **MCP：** 为 Agent 提供完成任务所需要的外部工具和数据访问能力。

三者可以相互配合。

例如，用户要求 Agent 分析某个 GitHub 仓库：

1. Prompt 定义当前分析目标。
2. Skill 规定仓库分析的步骤和报告格式。
3. MCP 或其他可用工具提供实际读取仓库内容的能力。

需要注意，Skill 并不一定依赖 MCP。如果现有工具已经足够，单独的 Skill 就可以完成任务。

## 八、总结

Skill 开发的关键并不是编写大量 Markdown，而是将某一类任务中有效的工作方法转化为 **可复用、可执行、可验证的流程**。

完整的开发过程可以归纳为：

**定义目标 → 设计流程 → 创建目录 → 编写指令 → 测试验证 → 迭代优化**

一个优秀的 Skill 应当具备以下特点：

1. **触发准确**：Agent 知道什么时候应该使用它。
2. **职责明确**：Skill 的能力边界清晰。
3. **流程可靠**：操作步骤具体且可执行。
4. **资源精简**：按需加载参考资料和脚本。
5. **结果可验证**：能够判断任务是否达到预期标准。
6. **方便维护**：能够根据实际失败案例持续改进。

最终，Skill 的价值不在于文件结构有多复杂，而在于它能否让 Agent **以更少的人工干预，更稳定地完成特定任务**。