---
name: course-content
description: Use when the user wants to generate detailed lecture content from a course outline. Triggers on requests like "generate content from this outline", "create lecture notes", or after course-outline skill produces outline.md.
---

# Course Content Generator

Generate textbook-style lecture content from a structured course outline. Reads `outline.md` and produces `content.json`.

## Input

- `outline.md` in the current working directory (produced by course-outline skill).
- If a source transcript/notes file exists in the working directory (the original materials used to generate the outline), also read it to enrich the lecture content with the instructor's original examples, emphasis, and case studies.

Before starting, verify `outline.md` exists. If not, tell the user to run course-outline first.

## Workflow

1. **Read outline**: Parse `outline.md` to extract all modules and sections.
2. **Read source materials** (if available): If the user points to original transcript/notes, read them to extract the instructor's original explanations, examples, emphasized points, and case studies for each section.
3. **Generate content**: For each section, generate:
   - `content`: Textbook-style explanation (clear, systematic, with examples). When source materials are available, prioritize the instructor's original knowledge, examples, and emphasis over generated content — restructure and polish, but preserve the substance.
   - `key_points`: 2-5 bullet points summarizing the section
   - `exercises`: At least 1 exercise per section (choice or fill type)
3. **Assemble JSON**: Build the complete JSON structure.
4. **Write output**: Save to `content.json` in the current working directory.
5. **Auto-validate**: Check against validation rules below.
6. **Present summary**: Show total sections generated, exercise count, and a brief table of contents.
7. **Wait for approval**: Ask the user to review and confirm.

## Output Format

Write `content.json` with this exact schema:

```json
{
  "title": "课程标题",
  "modules": [
    {
      "title": "模块一：模块名称",
      "sections": [
        {
          "id": "1.1",
          "title": "小节标题",
          "content": "详细的教科书风格讲解正文。应包含概念解释、原理说明、实际案例等。",
          "key_points": [
            "要点一",
            "要点二"
          ],
          "diagram": {
            "description": "图示描述文字，简洁说明这张图要表达什么"
          },
          "exercises": [
            {
              "type": "choice",
              "question": "问题描述",
              "options": ["选项A", "选项B", "选项C", "选项D"],
              "answer": 0
            },
            {
              "type": "fill",
              "question": "___是用于...",
              "answer": "正确答案"
            }
          ]
        }
      ]
    }
  ]
}
```

Field rules:
- `content`: At least 200 characters of substantive explanation per section. Textbook style: concept → principle → example → summary.
- `key_points`: 2-5 items, each a concise sentence.
- `diagram`: **optional**. Only include when this section has a clear visual structure (流程、对比、层级、空间关系等）。如果内容适合纯文字讲解则省略此字段，不要为每个 section 都加图。结构为 `{ "description": "一句话描述图示内容" }`。
- `exercises[].type`: Only `"choice"` or `"fill"`.
- `exercises[].answer`: For choice, a 0-based index into options. For fill, a string.
- `exercises[].options`: Required for choice type, 3-4 options.
- All text content in Chinese.

## Validation Rules

After generating, check ALL of these:

| Rule | Check |
|------|-------|
| Valid JSON | File parses without error |
| Coverage | Every section in outline.md has a matching entry in content.json (compare by id) |
| Content length | Every section.content is at least 200 characters |
| Key points | Every section has 2-5 key_points |
| Diagram optional | If diagram field exists, it must have a non-empty description; if absent, nothing is required |
| Exercises | Every section has at least 1 exercise |
| Exercise answers | All answer fields are present and valid (index in range for choice, non-empty string for fill) |
| Exercise options | Choice exercises have 3-4 options |

If any rule fails, fix the issue and re-validate before presenting.

## After Approval

If the user wants to modify specific sections — e.g., "1.3节内容太浅，补充更多原理" or "2.2节的练习太难，换一道简单的" — I will re-generate only the affected sections and update content.json.

Tell the user: "讲义内容已生成并保存到 `content.json`。下一步可以使用 course-page skill 生成交互式网页课件。"
