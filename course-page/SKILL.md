---
name: course-page
description: Use when the user wants to generate an interactive web tutorial page from structured course content. Triggers on requests like "generate the web page", "create interactive tutorial", or after course-content skill produces content.json.
---

# Interactive Course Page Generator

Generate a self-contained, interactive single-page tutorial from structured course content. Reads `content.json` and produces `page.html`.

## Design Language

Dark glassmorphism style with cosmic aesthetic:
- Deep navy background (#0c1021) with amber gold (#f59e0b) + purple (#8b5cf6) accents
- Multi-color accent system: --ac (amber), --pp (purple), --bl (blue), --or (orange), --rd (red), --gn (green), --pk (pink)
- Four-font system: Noto Serif SC (serif titles), Inter + Noto Sans SC (body text), JetBrains Mono (numbers/code)
- Glassmorphism: semi-transparent cards with backdrop-filter blur, subtle borders (rgba white)
- Canvas neural constellation animation in hero, floating glass elements
- Scroll-reveal animations with IntersectionObserver
- Left sidebar with dark glass background, progress tracker
- All UI text in Chinese

## Input

`content.json` in the current working directory (produced by course-content skill).

Before starting, verify `content.json` exists and is valid JSON. If not, tell the user to run course-content first.

## Workflow

1. **Read content**: Parse `content.json` and extract all modules, sections, and exercises.
2. **Generate HTML**: Build a complete HTML page using the template in [page-template.md](page-template.md). Follow the template exactly — it defines the complete CSS design system, HTML structure, and JavaScript interactions.
3. **Populate content**: For each section:
   - Render content as `<p>` paragraphs inside `.content-body`
   - Wrap key terms/concepts in `<strong>` tags (CSS applies amber underline highlight)
   - Render key_points as styled list with purple-dotted items in `.key-points` container
   - Render tables with `.tbl` class, flows with `.flow` + `.flow-n` + `.flow-a`, cards in `.g2`/`.g3` grids
   - Render quotes with `.quote`, warnings with `.warn` + `.warn-title`
   - Render exercises as interactive components (choice with ABCD circular marks, fill with text input)
   - Render diagram if `section.diagram` exists: include `<div class="diagram"><div class="diagram-label">图示 — {{diagram_description}}</div><!-- SVG here --></div>` with a relevant SVG diagram; if no diagram field, render nothing for that section
   - Wrap each section and module header intro in `<div class="rv">` for scroll-reveal
4. **Generate visual elements**: Use `.flow` for process diagrams, `.g2`/`.g3` card grids for comparisons, `.tbl` tables for data, `.quote` for insights, `.warn` for cautionary notes. For sections with clear visual structures, create inline SVG diagrams following the SVG Guidelines in the template. Not every section needs a diagram.
5. **Build sidebar**: Generate navigation with clickable module labels (`<a class="sb-mod">`) and section links (`<a class="sb-link">`). Include progress tracker in footer.
6. **Add section dividers**: Place `<div class="section-divider"></div>` between sections within the same module.
7. **Write output**: Save to `page.html` in the current working directory.
8. **Auto-validate**: Check against validation rules below.
9. **Present summary**: Show page stats and remind user to open `page.html` in a browser to preview.
10. **Wait for approval**: Ask the user to review the page in their browser and confirm.

## Content Rendering Rules

- `section.content`: Split by newlines, wrap each non-empty line in `<p>` tags
- Key terms and concepts: Wrap in `<strong>` tags for the highlight effect
- `section.key_points`: Render as `<ul><li>` inside `.key-points` container with `.kp-title` "核心要点"
- Choice exercises: Render with circular ABCD marks (`.opt-mark`), radio-style interaction
- Fill exercises: Render as text input + "提交" button in `.fill-row`
- Section IDs: `s[module]-[section]` format (e.g., `s1-1`, `s2-3`)
- Module IDs: `m[module]` format (e.g., `m1`, `m2`)
- Exercise radio names: `ex-[moduleIdx]-[sectionIdx]-[exerciseIdx]` (must be unique)
- Section dividers between sections within same module (not before module headers)

## Validation Rules

After generating, check ALL of these:

| Rule | Check |
|------|-------|
| Valid HTML | Document has proper DOCTYPE, html, head, body structure |
| Coverage | Every section in content.json has a corresponding `<div class="rv">` with proper ID |
| Sidebar | Every section has a `.sb-link`, module labels are `.sb-mod`, hrefs match IDs |
| Exercises | Every exercise in content.json is rendered as an interactive component |
| Answers | Every exercise has correct answer data in `data-answer` attribute |
| Diagram | If `section.diagram` exists in content.json, a corresponding `.diagram` div with `.diagram-label` and SVG is rendered; if absent, nothing is required |
| Self-contained | All CSS and JS are inline, only external dependency is Google Fonts import |
| Responsive | Mobile menu toggle button exists, mobile styles defined |
| Chinese UI | All UI labels in Chinese (练习, 核心要点, 提交, 交互式课程, etc.) |
| Progress | Sidebar footer has progress bar and section counter |
| Animations | Sections have scroll-reveal via `.rv` class + IntersectionObserver |
| Canvas | Hero section has neural constellation canvas animation |
| Glass floats | Hero has 4 floating glass elements with course-relevant labels |

If any rule fails, fix the issue and re-validate.

## After Approval

If the user wants visual or structural changes to the page — e.g., "换一个配色方案"、"增加一个模块的导航"、"图示风格调整" — I will re-generate page.html with the requested changes.

Tell the user: "交互式课件已生成并保存到 `page.html`。可以直接在浏览器中打开预览，也可以嵌入到个人网站中使用。"
