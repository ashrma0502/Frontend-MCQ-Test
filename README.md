# Frontend MCQ Test

A browser-based multiple-choice quiz application covering core frontend web development topics. Built with vanilla HTML, CSS, JavaScript, and Bootstrap 5.

---

## Overview

This project is a self-assessment quiz application that presents 15 randomly selected questions from a pool of 50, spanning HTML, CSS, JavaScript, Bootstrap, and React. It supports navigation between questions, tracks answers, shows a scored result page with correct-answer review, and persists a light/dark theme preference across pages.

---

## Project Structure

```
project/
├── Index.html        # Landing / home page
├── Test.html         # Quiz interface
├── Result.html       # Score and review page
├── JavaScript.js     # All application logic
└── Project.json      # Question bank (50 questions)
```

---

## Features

- **Random Question Selection** — 15 unique questions are randomly picked from a 50-question bank on every test attempt.
- **Multi-topic Coverage** — Questions span five frontend topics: HTML, CSS, JavaScript, Bootstrap, and React.
- **Answer Navigation** — Users can move forward and backward between questions without losing their selected answers.
- **Answer Persistence** — Selections are preserved when revisiting previous questions within the same session.
- **Scored Result Page** — After submission, the user's score is displayed out of 15, along with a per-question review.
- **Answer Review** — Each question on the result page is color-coded (green for correct, red for incorrect) and shows the correct answer where the user was wrong or skipped.
- **Light / Dark Theme** — A theme toggle is available on all pages; the chosen theme is saved to `localStorage` and applied consistently across pages.
- **No Backend Required** — Runs entirely in the browser using the Fetch API and `localStorage`.

---

## Pages

### `Index.html` — Home Page
The entry point of the application. Displays a welcome card describing the test and a **Start Test** button that navigates to `Test.html`.

### `Test.html` — Quiz Page
Loads on page start by calling `questions()` to fetch and randomly select 15 questions from `Project.json`. Renders one question at a time with four radio-button options. Shows:
- **Next** button (questions 1–14)
- **Previous** button (questions 2–15)
- **Submit** button (question 15 only)

### `Result.html` — Result Page
Displays the user's total score and a card-based review of all 15 questions. Each card is bordered green (correct) or red (incorrect/skipped) and shows what the user selected alongside the correct answer.

---

## Question Bank (`Project.json`)

The JSON file contains 50 question objects. Each object follows this schema:

```json
{
  "id": 1,
  "question": "Which HTML tag is used to define the largest heading?",
  "options": ["<h1>", "<heading>", "<h6>", "<head>"],
  "answer": 0,
  "tags": ["html"]
}
```

| Field      | Type       | Description                                      |
|------------|------------|--------------------------------------------------|
| `id`       | `number`   | Unique identifier for the question               |
| `question` | `string`   | The question text                                |
| `options`  | `string[]` | Array of exactly 4 answer choices                |
| `answer`   | `number`   | Zero-based index of the correct option           |
| `tags`     | `string[]` | Topic tags: `html`, `css`, `javascript`, `bootstrap`, `react` |

**Topic distribution across 50 questions:**

| Topic       | Count |
|-------------|-------|
| HTML        | 12    |
| CSS         | 12    |
| JavaScript  | 11    |
| Bootstrap   | 9     |
| React       | 6     |

---

## Application Logic (`JavaScript.js`)

| Function    | Description |
|-------------|-------------|
| `questions()` | Fetches `Project.json` and randomly selects 15 unique questions; calls `display()` when ready |
| `display()`   | Renders the current question and its options; conditionally shows Prev/Next/Submit buttons |
| `next()`      | Saves the current selection, increments the question index, and calls `display()` |
| `previous()`  | Saves the current selection, decrements the question index, and calls `display()` |
| `submit()`    | Calculates the total score, stores results in `localStorage`, and redirects to `Result.html` |
| `result()`    | Reads stored data from `localStorage` and renders the scored review on `Result.html` |
| `theme()`     | Applies dark or light Bootstrap classes to `<body>` and cards; saves preference to `localStorage` |
| `init()`      | Reads saved theme from `localStorage` on page load and syncs the dropdown and styles |

### `localStorage` Keys

| Key         | Value                                         |
|-------------|-----------------------------------------------|
| `score`     | Integer — number of correct answers (0–15)    |
| `answers`   | JSON string — array of user's selected option indices |
| `questions` | JSON string — array of the 15 question objects used in the session |
| `theme`     | String — `"light"` or `"dark"`               |

---

## How to Run

1. Clone or download the project files into a single folder.
2. Serve the folder through any local HTTP server (required for `fetch()` to load `Project.json`).

   Using Python:
   ```bash
   python -m http.server 8000
   ```
   Using Node.js (via `npx`):
   ```bash
   npx serve .
   ```

3. Open `http://localhost:8000/Index.html` in your browser.

> **Note:** Opening `Index.html` directly as a `file://` URL will cause the `fetch("Project.json")` call to fail in most browsers due to CORS restrictions on local file access. Always use a local server.

---

## Dependencies

All dependencies are loaded from CDN — no package installation required.

| Library      | Version | Purpose                    |
|--------------|---------|----------------------------|
| Bootstrap 5  | 5.0.2   | Layout, components, theming |

---

## Browser Compatibility

Works in all modern browsers that support:
- `fetch` API
- `localStorage`
- ES6+ (`let`, `const`, `async/await`, `for...of`)

---

## Author

**Ayush Sharma**  
B.Tech CSE-AIML  
GLA University  
Roll No: 22515500020
