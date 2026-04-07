---
name: course-outline
description: Use when the user wants to generate a structured course outline from a short topic description. Triggers on requests like "create a course on X", "generate an outline for X", or "plan a course about X".
---

# Course Outline Generator

Generate a structured technical course outline from a short topic description.

## Input

A brief course topic description from the user, e.g., "Python 爬虫入门" or "React Hooks 深入理解".

## Workflow

1. **Parse the topic**: Identify the technical domain, scope, and target audience level (beginner/intermediate/advanced). If unclear, ask the user.
2. **Plan modules**: Design 3-6 knowledge modules with logical progression (fundamentals → core → advanced/practical).
3. **Break down sections**: Each module gets 2-5 sections. Each section has a number (e.g., 1.1) and a one-line description.
4. **Write outline**: Output to `outline.md` in the current working directory.
5. **Auto-validate**: Check the output against validation rules below.
6. **Present summary**: Show module count, section count, and the full outline to the user.
7. **Wait for approval**: Ask the user to review and confirm before considering the task complete.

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

Tell the user: "大纲已生成并保存到 `outline.md`。下一步可以使用 course-content skill 生成讲义内容。"
