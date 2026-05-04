---
name: course-outline
description: Use when the user wants to generate a structured course outline. Triggers on "create a course on X", "generate an outline for X", "plan a course about X", or when the user provides existing lecture notes/materials to organize into a course outline.
---

# Course Outline Generator

Generate a structured technical course outline from a short topic description or existing lecture notes/materials.

## Input

Two input modes, auto-detected:

**Mode A — Topic description**: A brief course topic, e.g., "Python 爬虫入门". Generate outline from scratch.

**Mode B — Existing materials**: User provides lecture transcript, notes, or course materials (as text or file path). Typically this is an oral lecture transcript (口语转写文稿) containing raw spoken content. Extract knowledge, clean up, and reorganize into a structured outline.

How to detect: If the user provides more than 2-3 sentences of content, a file path, or mentions "笔记/讲义/材料/转写/文稿/notes/transcript", use Mode B. Otherwise use Mode A.

## Workflow

### Mode A (from topic)

1. **Parse the topic**: Identify the technical domain, scope, and target audience level. If the user does not provide a level, infer it from topic keywords:
   - 含"入门"、"基础"、"初学者"、"从零开始" → 初级
   - 含"进阶"、"深入"、"原理"、"高级"、"架构" → 中级/高级
   - 含"实战"、"项目"、"面试"、"就业" → 有基础但需补充实战经验
   If the topic is ambiguous with no clear keywords and the level matters significantly for depth, ask the user.
2. **Plan modules**: Design 3-6 knowledge modules with logical progression (fundamentals → core → advanced/practical).
3. **Break down sections**: Each module gets 2-5 sections. Each section has a number (e.g., 1.1) and a one-line description.
4. **Write outline**: Output to `outline.md` in the current working directory.
5. **Auto-validate**: Check the output against validation rules below.
6. **Present summary**: Show module count, section count, and the full outline to the user.
7. **Wait for approval**: Ask the user to review and confirm before considering the task complete.

### Mode B (from existing materials / oral transcript)

1. **Read materials**: Read the provided text or file in full.
2. **Clean the content**: If the input is an oral transcript, apply these rules precisely — do not rely on intuition:

   **必须删除（Strip out）：**
   - 语气词和口头禅：嗯、啊、这个、那个、就是说、对吧、其实吧、怎么说呢
   - 同一观点解释三遍以上的重复内容（只保留一次）
   - 闲聊、寒暄、与课程无关的题外话
   - 离题段落：讲师主动说"这个我们不展开"、"这个先不管"的段落
   - 自我纠正：讲师说到一半改口的内容，以纠正后的版本为准
   - 诱导性互动：自问自答式的"对不对？对的"、"大家懂了吗？懂了"（保留实质回答内容）

   **必须保留（Preserve precisely）：**
   - 核心知识点：每个专业术语、概念、定义的首次完整阐述
   - 讲师强调语："记住"、"重点是"、"这个点非常容易错"、"面试常问"
   - 公式和原理：完整写出或提及的名称，不能只说"那个公式"
   - 常见错误/坑：讲师说"很多人会犯的错"、"第一次学都搞不清楚"
   - 实操步骤：讲师带步骤演示的部分，按顺序保留
   - 典型案例：讲师用于说明概念的完整例子（不要简化）
   - 结论性句子：讲师给出的判断、结论、原则

   **处理原则**：零信息损失，零冗余。每个实质性知识点必须在 outline 中出现；每个被删除的 filler 不影响知识完整性。
3. **Extract structure**: Group the cleaned knowledge points into logical modules. Determine a teaching order.
4. **Reorganize**: If the original flow is non-linear or jumps between topics, reorganize into a clear progression. If already well-structured, preserve the original organization.
5. **Break down sections**: Each module gets 2-5 sections with one-line descriptions summarizing the core content.
6. **Write outline**: Output to `outline.md` in the current working directory.
7. **Auto-validate**: Check the output against validation rules below.
8. **Present summary**: Show what was extracted, what was stripped, how content was reorganized, module/section counts.
9. **Wait for approval**: Ask the user to review and confirm.

## Output Format

Write `outline.md` using this exact structure:

```
# [Course Title]

## 模块一：[Module Name]
### 1.1 [Section Title]
[One-line description of what this section covers.]
### 1.2 [Section Title]
[One-line description.]

## 模块二：[Module Name]
### 2.1 [Section Title]
[One-line description.]
```

Rules:
- Title uses `#`, modules use `##`, sections use `###`
- Section numbers follow `[module].[section]` format (1.1, 1.2, 2.1, etc.)
- Each section description is exactly one sentence
- All content in Chinese

## Validation Rules

After generating, check ALL of these before presenting to user:

| Rule | Check |
|------|-------|
| Module count | At least 3 modules |
| Section count | Each module has at least 2 sections |
| Descriptions | Every section has a non-empty description |
| Progression | Modules follow logical order: basics → core → advanced/practical |
| Format | Markdown heading levels are correct (# > ## > ###) |
| Numbering | Section numbers are sequential and consistent |

If any rule fails, fix the issue and re-validate before presenting.

## After Approval

If the user wants to modify the outline, specify which module or section needs changes — e.g., "第3模块太长了，压缩成2节" or "增加一节关于分布式训练的内容"。I will re-generate only the affected parts.

Tell the user: "大纲已生成并保存到 `outline.md`。下一步可以使用 course-content skill 生成讲义内容。"
