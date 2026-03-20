---
name: rag-question-generator
description: RAG问题生成器 - 从文本或图片文档中提取内容，自动生成RAG系统演示问题（简单/中等/复杂三类）
---

# RAG Question Generator

智能RAG问题生成工具，从文档（文本或图片）中提取关键内容，自动生成用于RAG系统测试和演示的问题集。

## 功能特性

- **多模态输入**: 支持文本文件和图片文档
- **智能问题分类**: 自动生成简单、中等、复杂三个难度的问题
- **双语对照输出**: 文档语言 + 英语对照格式
- **可配置数量**: 每类问题默认5条，可自定义数量
- **上下文感知**: 基于文档内容智能生成相关问题

---

## 使用方法

### 用户触发方式

当用户说以下类似表达时，自动激活此skill：

- "从文档 帮我设计RAG问题"
- "从文档 帮我提取RAG问题"
- "为这个文档生成RAG测试问题"
- "从这张图片 帮我设计RAG问题"
- "提取文档内容生成RAG演示问题"

### 工作流程

1. **读取文档**: 用户提供文件路径或直接粘贴文本
2. **内容分析**: 提取关键信息、主题、实体、关系
3. **问题生成**: 基于内容生成三类问题
4. **格式化输出**: 按照固定的双语对照Markdown格式输出

---

## 输出格式（固定模板）

```markdown
# RAG Questions for [Document Title/Topic]

## 文档摘要 / Document Summary

[Brief summary in document language]

[Brief summary in English]

---

## 简单问题 / Simple Questions

> 直接从文档中查找即可回答的基础问题 / Basic questions answerable by direct lookup

| # | 文档语言 / Document Language | English |
|---|------------------------------|---------|
| 1 | [Question in doc language] | [Question in English] |
| 2 | [Question in doc language] | [Question in English] |
| 3 | [Question in doc language] | [Question in English] |
| 4 | [Question in doc language] | [Question in English] |
| 5 | [Question in doc language] | [Question in English] |

---

## 中等问题 / Medium Questions

> 需要理解文档内容并进行简单推理的问题 / Questions requiring understanding and simple inference

| # | 文档语言 / Document Language | English |
|---|------------------------------|---------|
| 1 | [Question in doc language] | [Question in English] |
| 2 | [Question in doc language] | [Question in English] |
| 3 | [Question in doc language] | [Question in English] |
| 4 | [Question in doc language] | [Question in English] |
| 5 | [Question in doc language] | [Question in English] |

---

## 复杂问题 / Complex Questions

> 需要深度理解、跨段落整合或推理的挑战性问题 / Questions requiring deep understanding, cross-paragraph synthesis, or challenging reasoning

| # | 文档语言 / Document Language | English |
|---|------------------------------|---------|
| 1 | [Question in doc language] | [Question in English] |
| 2 | [Question in doc language] | [Question in English] |
| 3 | [Question in doc language] | [Question in English] |
| 4 | [Question in doc language] | [Question in English] |
| 5 | [Question in doc language] | [Question in English] |

---

## 预期答案来源 / Expected Answer Sources

### 简单问题答案位置 / Simple Questions Answer Locations

| 问题# | 答案来源段落/位置 |
|-------|------------------|
| 1 | [段落引用或位置描述] |
| 2 | [段落引用或位置描述] |
| ... | ... |

### 中等问题推理路径 / Medium Questions Reasoning Paths

| 问题# | 推理步骤 |
|-------|---------|
| 1 | 步骤1 → 步骤2 → 结论 |
| 2 | 步骤1 → 步骤2 → 结论 |
| ... | ... |

### 复杂问题整合要点 / Complex Questions Synthesis Points

| 问题# | 需要整合的信息片段 |
|-------|-------------------|
| 1 | [片段A] + [片段B] → [综合结论] |
| 2 | [片段A] + [片段B] → [综合结论] |
| ... | ... |
```

---

## 问题难度定义

### 简单问题 / Simple Questions

**特征:**
- 答案直接出现在文档中，无需推理
- 通常涉及单一事实、数据、名称、定义
- 可通过关键词匹配直接定位

**示例类型:**
- "文档中提到的X是什么？"
- "X的定义是什么？"
- "X发生在什么时候？"
- "谁做了X？"

### 中等问题 / Medium Questions

**特征:**
- 需要理解内容后进行简单推理
- 可能需要结合2-3个信息点
- 答案不直接呈现，但可从上下文推导

**示例类型:**
- "为什么X会导致Y？"
- "X和Y之间有什么关系？"
- "根据文档，X的主要优势是什么？"
- "X在什么情况下适用？"

### 复杂问题 / Complex Questions

**特征:**
- 需要深度理解文档整体结构
- 跨多个段落整合信息
- 可能需要多步推理或分析
- 测试系统的综合能力

**示例类型:**
- "比较X和Y的异同点"
- "如果条件A改变，结果会如何变化？"
- "总结文档对X的完整论证逻辑"
- "基于文档内容，评估X的可行性"

---

## 执行步骤

### Step 1: 文档读取

根据用户提供的输入类型：

**文本文件:**
```
使用 Read 工具读取文件内容
```

**图片文档:**
```
使用 look_at 工具提取图片中的文字内容
```

**直接粘贴文本:**
```
直接使用用户提供的文本内容
```

### Step 2: 内容分析

分析文档并识别：
- 主题和核心概念
- 关键实体（人名、地名、组织、产品等）
- 事实和数据
- 逻辑关系和因果链
- 段落结构和信息分布

### Step 3: 问题生成

基于分析结果，按照以下规则生成问题：

| 难度 | 数量 | 生成策略 |
|------|------|----------|
| 简单 | 5条（默认） | 选择文档中明确陈述的事实，转换为直接问题 |
| 中等 | 5条（默认） | 选择需要理解后回答的点，设计推理型问题 |
| 复杂 | 5条（默认） | 设计跨段落整合、对比分析、深度推理的问题 |

### Step 4: 双语翻译

将每个问题翻译为英语，确保语义准确。

### Step 5: 格式化输出

按照固定模板输出完整的Markdown文档。

---

## 参数配置

用户可以自定义：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--simple-count` | 5 | 简单问题数量 |
| `--medium-count` | 5 | 中等问题数量 |
| `--complex-count` | 5 | 复杂问题数量 |
| `--no-sources` | false | 是否省略答案来源分析 |

---

## 示例对话

**用户:** 从这个文档帮我设计RAG问题

**助手:** 
1. 读取文档内容
2. 分析文档结构和关键信息
3. 按照模板生成三类问题
4. 输出双语对照的Markdown格式

---

## 注意事项

1. **语言检测**: 自动检测文档语言，确保双语输出准确
2. **上下文关联**: 问题应覆盖文档的主要内容和关键点
3. **难度平衡**: 确保三类问题数量和质量均衡
4. **答案可追溯**: 简单问题需标注答案在文档中的具体位置
5. **推理透明**: 中等和复杂问题需说明推理路径

---

## 支持的文档类型

| 类型 | 支持方式 |
|------|----------|
| 纯文本文件 (.txt, .md) | Read 工具直接读取 |
| 代码文件 (.py, .js, etc.) | Read 工具读取 |
| PDF 文档 | look_at 工具提取 |
| 图片 (.png, .jpg, etc.) | look_at 工具提取 |
| 直接粘贴文本 | 直接使用 |

---

## 快速参考

```
触发词: "从文档", "帮我设计/提取", "RAG问题"

输入: 文件路径 / 图片路径 / 直接文本

输出: 
  - 文档摘要
  - 简单问题 5条（双语）
  - 中等问题 5条（双语）
  - 复杂问题 5条（双语）
  - 答案来源分析
```