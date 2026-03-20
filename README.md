# RAG Question Generator

[![Skill](https://img.shields.io/badge/OpenCode-Skill-blue.svg)]()
[![Language](https://img.shields.io/badge/Language-Markdown-green.svg)]()

> Intelligent RAG question generation tool for OpenCode agents. Extract content from text or image documents and automatically generate RAG system demonstration questions in three difficulty levels.

## Features

- **Multi-modal Input**: Support text files and image documents
- **Smart Classification**: Auto-generate Simple, Medium, and Complex questions
- **Bilingual Output**: Document language + English parallel format
- **Configurable**: Default 5 questions per category, customizable
- **Context-Aware**: Generate relevant questions based on document content

## Installation

Copy the skill folder to your OpenCode skills directory:

```bash
# Clone the repository
git clone https://github.com/lysong9907/rag-question-generator.git

# Copy to your skills directory
cp -r rag-question-generator ~/.agents/skills/
```

## Usage

### Trigger Phrases

When you say something like:

- "从文档 帮我设计RAG问题"
- "从文档 帮我提取RAG问题"
- "为这个文档生成RAG测试问题"
- "从这张图片 帮我设计RAG问题"
- "Extract RAG questions from this document"

### Workflow

1. **Read Document**: User provides file path or pastes text directly
2. **Content Analysis**: Extract key information, themes, entities, relationships
3. **Question Generation**: Generate three categories of questions
4. **Formatted Output**: Output in fixed bilingual Markdown format

## Output Format

```markdown
# RAG Questions for [Document Title/Topic]

## Document Summary / 文档摘要

[Brief summary in document language]
[Brief summary in English]

---

## Simple Questions / 简单问题

| # | Document Language | English |
|---|-------------------|---------|
| 1 | [Question] | [Question in English] |
...

---

## Medium Questions / 中等问题

| # | Document Language | English |
|---|-------------------|---------|
| 1 | [Question] | [Question in English] |
...

---

## Complex Questions / 复杂问题

| # | Document Language | English |
|---|-------------------|---------|
| 1 | [Question] | [Question in English] |
...
```

## Question Difficulty Definitions

### Simple Questions
- Answers directly appear in the document, no reasoning required
- Usually involve single facts, data, names, definitions
- Can be located via keyword matching

### Medium Questions
- Require understanding and simple inference
- May need to combine 2-3 pieces of information
- Answers not directly presented but can be inferred from context

### Complex Questions
- Require deep understanding of document structure
- Cross-paragraph information synthesis
- May require multi-step reasoning or analysis
- Test system's comprehensive capabilities

## Supported Document Types

| Type | Support Method |
|------|----------------|
| Text files (.txt, .md) | Read tool directly |
| Code files (.py, .js, etc.) | Read tool directly |
| PDF documents | look_at tool extraction |
| Images (.png, .jpg, etc.) | look_at tool extraction |
| Pasted text | Direct use |

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--simple-count` | 5 | Number of simple questions |
| `--medium-count` | 5 | Number of medium questions |
| `--complex-count` | 5 | Number of complex questions |
| `--no-sources` | false | Skip answer source analysis |

## Example

**User:** "从文档 帮我设计RAG问题" + provide file path

**Output:** 
- Document summary
- 5 Simple questions (bilingual)
- 5 Medium questions (bilingual)
- 5 Complex questions (bilingual)
- Answer source analysis

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Support

If you encounter any issues, please [open an issue](https://github.com/lysong9907/rag-question-generator/issues).