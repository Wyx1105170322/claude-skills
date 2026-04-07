# Interactive Course Page — HTML Template Reference

This document is a complete reference for generating a self-contained interactive tutorial page. Follow this template exactly when building `page.html` from `content.json`.

---

## Complete HTML Structure

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{course_title}}</title>
    <style>
        /* ========== Reset & Base ========== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans SC", sans-serif;
            line-height: 1.8;
            color: #1a1a2e;
            background: #f8f9fa;
        }

        /* ========== Sidebar ========== */
        .sidebar {
            position: fixed;
            top: 0;
            left: 0;
            width: 280px;
            height: 100vh;
            background: #fff;
            border-right: 1px solid #e2e8f0;
            overflow-y: auto;
            z-index: 100;
            padding: 24px 0;
        }

        .sidebar h2 {
            font-size: 16px;
            padding: 0 24px 16px;
            border-bottom: 1px solid #e2e8f0;
            margin-bottom: 12px;
        }

        .sidebar .module-title {
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: #64748b;
            padding: 16px 24px 4px;
            font-weight: 600;
        }

        .sidebar a {
            display: block;
            padding: 6px 24px 6px 32px;
            color: #475569;
            text-decoration: none;
            font-size: 14px;
            border-left: 3px solid transparent;
            transition: all 0.2s;
        }

        .sidebar a:hover {
            color: #3b82f6;
            background: #f1f5f9;
            border-left-color: #3b82f6;
        }

        .sidebar a.active {
            color: #3b82f6;
            background: #eff6ff;
            border-left-color: #3b82f6;
            font-weight: 500;
        }

        /* ========== Main Content ========== */
        .main {
            margin-left: 280px;
            padding: 40px 60px;
            max-width: 900px;
        }

        .main h1 {
            font-size: 32px;
            margin-bottom: 32px;
        }

        .module-header {
            font-size: 24px;
            padding-bottom: 12px;
            border-bottom: 2px solid #e2e8f0;
            margin-top: 48px;
            margin-bottom: 24px;
        }

        .section {
            margin-bottom: 48px;
        }

        .section h3 {
            font-size: 20px;
            margin-bottom: 16px;
        }

        .content p {
            margin-bottom: 12px;
        }

        /* ========== Key Points ========== */
        .key-points {
            border-left: 4px solid #3b82f6;
            background: #eff6ff;
            padding: 16px 20px;
            border-radius: 0 8px 8px 0;
            margin: 20px 0;
        }

        .key-points ul {
            list-style: disc;
            padding-left: 20px;
        }

        .key-points li {
            margin-bottom: 4px;
        }

        /* ========== Exercises ========== */
        .exercise {
            background: #fff;
            border: 1px solid #e2e8f0;
            border-radius: 12px;
            padding: 24px;
            margin: 20px 0;
        }

        .exercise-label {
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: #8b5cf6;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .exercise p {
            margin-bottom: 12px;
        }

        /* Choice options */
        .exercise label {
            display: block;
            padding: 10px 16px;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            margin-bottom: 8px;
            cursor: pointer;
            transition: all 0.2s;
        }

        .exercise label:hover {
            background: #f8fafc;
            border-color: #cbd5e1;
        }

        .exercise label input[type="radio"] {
            display: none;
        }

        .exercise label.correct {
            background: #f0fdf4;
            border-color: #22c55e;
            color: #166534;
        }

        .exercise label.incorrect {
            background: #fef2f2;
            border-color: #ef4444;
            color: #991b1b;
        }

        /* Fill input */
        .exercise input[type="text"] {
            padding: 8px 12px;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            font-size: 14px;
            width: 240px;
            margin-right: 8px;
        }

        .exercise button {
            padding: 8px 20px;
            background: #3b82f6;
            color: #fff;
            border: none;
            border-radius: 8px;
            font-size: 14px;
            cursor: pointer;
            transition: background 0.2s;
        }

        .exercise button:hover {
            background: #2563eb;
        }

        /* Feedback */
        .feedback {
            display: none;
            margin-top: 12px;
            padding: 10px 16px;
            border-radius: 8px;
            font-size: 14px;
        }

        .feedback.correct {
            display: block;
            background: #f0fdf4;
            color: #166534;
        }

        .feedback.incorrect {
            display: block;
            background: #fef2f2;
            color: #991b1b;
        }

        /* ========== Mobile ========== */
        .menu-toggle {
            display: none;
            position: fixed;
            top: 16px;
            left: 16px;
            z-index: 200;
            background: #fff;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 20px;
            cursor: pointer;
        }

        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            .sidebar {
                transform: translateX(-100%);
                transition: transform 0.3s;
            }

            .sidebar.open {
                transform: translateX(0);
            }

            .main {
                margin-left: 0;
                padding: 60px 20px 40px;
            }
        }
    </style>
</head>
<body>

    <!-- Mobile menu toggle -->
    <button class="menu-toggle" onclick="document.querySelector('.sidebar').classList.toggle('open')">&#9776;</button>

    <!-- Sidebar Navigation -->
    <nav class="sidebar">
        <h2>{{course_title}}</h2>

        <!-- Module 1 -->
        <div class="module-title">Module 1: Module Name</div>
        <a href="#s1-1">1.1 Section Title</a>
        <a href="#s1-2">1.2 Section Title</a>

        <!-- Module 2 -->
        <div class="module-title">Module 2: Module Name</div>
        <a href="#s2-1">2.1 Section Title</a>
        <a href="#s2-2">2.2 Section Title</a>
    </nav>

    <!-- Main Content -->
    <main class="main">
        <h1>{{course_title}}</h1>

        <!-- Module 1 -->
        <h2 class="module-header" id="m1">Module 1: Module Name</h2>

        <div class="section" id="s1-1">
            <h3>1.1 Section Title</h3>

            <div class="content">
                <p>First paragraph of section content.</p>
                <p>Second paragraph of section content.</p>
            </div>

            <div class="key-points">
                <ul>
                    <li>Key point one</li>
                    <li>Key point two</li>
                    <li>Key point three</li>
                </ul>
            </div>

            <!-- Choice Exercise -->
            <div class="exercise" data-type="choice" data-answer="0">
                <div class="exercise-label">Practice</div>
                <p>Question text goes here?</p>
                <label onclick="checkChoice(this, 0)">
                    <input type="radio" name="ex-1-1-0"> A. First option (correct)
                </label>
                <label onclick="checkChoice(this, 1)">
                    <input type="radio" name="ex-1-1-0"> B. Second option
                </label>
                <label onclick="checkChoice(this, 2)">
                    <input type="radio" name="ex-1-1-0"> C. Third option
                </label>
                <div class="feedback"></div>
            </div>

            <!-- Fill Exercise -->
            <div class="exercise" data-type="fill" data-answer="正确答案">
                <div class="exercise-label">Practice</div>
                <p>Fill in the blank: ____</p>
                <input type="text" placeholder="Enter your answer">
                <button onclick="checkFill(this)">Check</button>
                <div class="feedback"></div>
            </div>
        </div>

        <div class="section" id="s1-2">
            <h3>1.2 Section Title</h3>
            <div class="content">
                <p>Section content here.</p>
            </div>
            <div class="key-points">
                <ul>
                    <li>Key point</li>
                </ul>
            </div>
        </div>

        <!-- Module 2 -->
        <h2 class="module-header" id="m2">Module 2: Module Name</h2>

        <div class="section" id="s2-1">
            <h3>2.1 Section Title</h3>
            <div class="content">
                <p>Section content here.</p>
            </div>
            <div class="key-points">
                <ul>
                    <li>Key point</li>
                </ul>
            </div>
        </div>
    </main>

    <script>
        // ========== Scroll-based active section tracking ==========
        window.addEventListener('scroll', function () {
            var sections = document.querySelectorAll('.section');
            var links = document.querySelectorAll('.sidebar a');
            var current = '';

            sections.forEach(function (section) {
                var rect = section.getBoundingClientRect();
                if (rect.top <= 120) {
                    current = section.getAttribute('id');
                }
            });

            links.forEach(function (link) {
                link.classList.remove('active');
                if (link.getAttribute('href') === '#' + current) {
                    link.classList.add('active');
                }
            });
        });

        // ========== Choice exercise check ==========
        function checkChoice(label, selectedIdx) {
            var exercise = label.closest('.exercise');
            var correctIdx = parseInt(exercise.getAttribute('data-answer'));
            var labels = exercise.querySelectorAll('label');
            var feedback = exercise.querySelector('.feedback');

            // Reset all labels
            labels.forEach(function (l) {
                l.classList.remove('correct', 'incorrect');
                l.style.pointerEvents = 'none';
            });

            if (selectedIdx === correctIdx) {
                label.classList.add('correct');
                feedback.textContent = 'Correct!';
                feedback.className = 'feedback correct';
            } else {
                label.classList.add('incorrect');
                labels[correctIdx].classList.add('correct');
                feedback.textContent = 'Incorrect. The correct answer is highlighted.';
                feedback.className = 'feedback incorrect';
            }
        }

        // ========== Fill exercise check ==========
        function checkFill(btn) {
            var exercise = btn.closest('.exercise');
            var input = exercise.querySelector('input[type="text"]');
            var correctAnswer = exercise.getAttribute('data-answer');
            var feedback = exercise.querySelector('.feedback');

            if (input.value.trim() === correctAnswer.trim()) {
                feedback.textContent = 'Correct!';
                feedback.className = 'feedback correct';
            } else {
                feedback.textContent = 'Incorrect. The correct answer is: ' + correctAnswer;
                feedback.className = 'feedback incorrect';
            }
        }

        // ========== Mobile: close sidebar on link click ==========
        document.querySelectorAll('.sidebar a').forEach(function (link) {
            link.addEventListener('click', function () {
                document.querySelector('.sidebar').classList.remove('open');
            });
        });
    </script>

</body>
</html>
```

---

## Customization Notes

- **Replace `{{course_title}}`** with the `title` field from `content.json`. It appears in three places: the `<title>` tag, the sidebar `<h2>`, and the main `<h1>`.
- **Generate sidebar links** from all modules and sections in `content.json`. Each module gets a `.module-title` div, each section gets an `<a>` linking to its ID.
- **Render section content** as `<p>` paragraphs. Split `section.content` by newlines and wrap each non-empty line in `<p>` tags.
- **Unique IDs**: Modules use `m1`, `m2`, etc. Sections use `s1-1`, `s1-2`, `s2-1`, etc. (format: `s[moduleIndex]-[sectionIndex]`, both 1-based).
- **Exercise names**: Each exercise's radio group uses the name `ex-[sectionId]-[exerciseIndex]` (e.g., `ex-1-1-0`, `ex-1-1-1`). The exercise index is 0-based within each section.
- **CSS and JS are fully self-contained** — no external stylesheets, scripts, or CDN dependencies. The page works offline.
