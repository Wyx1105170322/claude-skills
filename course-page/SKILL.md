---
name: course-page
description: Use when the user wants to generate an interactive web tutorial page from structured course content. Triggers on requests like "generate the web page", "create interactive tutorial", or after course-content skill produces content.json.
---

# Interactive Course Page Generator

Generate a self-contained, interactive single-page tutorial from structured course content. Reads `content.json` and produces `page.html`.

## Input

`content.json` in the current working directory (produced by course-content skill).

Before starting, verify `content.json` exists and is valid JSON. If not, tell the user to run course-content first.

## Workflow

1. **Read content**: Parse `content.json` and extract all modules, sections, and exercises.
2. **Generate HTML**: Build a complete HTML page using the template in [page-template.md](page-template.md).
3. **Populate content**: For each section, render content as paragraphs, key points as a styled list, exercises as interactive components.
4. **Build sidebar**: Generate navigation links for all modules and sections.
5. **Write output**: Save to `page.html` in the current working directory.
6. **Auto-validate**: Check against validation rules below.
7. **Present summary**: Show page stats (module count, section count, exercise count) and remind user to open `page.html` in a browser to preview.
8. **Wait for approval**: Ask the user to review the page in their browser and confirm.

## Template

Read [page-template.md](page-template.md) for the complete HTML/CSS/JS template to use. Follow it exactly — the template defines:
- Page layout (fixed sidebar + scrolling main content)
- CSS styles for all components
- JavaScript for exercise interaction and scroll-based navigation
- Responsive mobile support

## Content Rendering Rules

- `section.content`: Split by newlines, wrap each paragraph in `<p>` tags
- `section.key_points`: Render as `<ul><li>` inside the `.key-points` container
- Choice exercises: Render options as clickable labels with radio-style interaction
- Fill exercises: Render as text input + check button
- Section IDs: `s[module]-[section]` format (e.g., `s1-1`, `s2-3`)
- Module IDs: `m[module]` format (e.g., `m1`, `m2`)
- Exercise names: `ex-[sectionId]-[exerciseIndex]` (must be unique)

## Validation Rules

After generating, check ALL of these:

| Rule | Check |
|------|-------|
| Valid HTML | Document has proper DOCTYPE, html, head, body structure |
| Coverage | Every section in content.json has a corresponding `<div class="section">` |
| Sidebar | Every section has a sidebar link, and href matches the section ID |
| Exercises | Every exercise in content.json is rendered as an interactive component |
| Answers | Every exercise has correct answer data in `data-answer` attribute |
| Self-contained | All CSS and JS are inline, no broken external references |
| Responsive | Mobile menu toggle button exists |

If any rule fails, fix the issue and re-validate.

## After Approval

Tell the user: "交互式课件已生成并保存到 `page.html`。可以直接在浏览器中打开预览，也可以嵌入到个人网站中使用。"
