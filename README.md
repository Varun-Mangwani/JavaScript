<div align="center">

# 🧘 Monks Practice Arena

### Code with discipline. Grow with every question.

A focused coding practice website for strengthening programming fundamentals, one question at a time.

[![Live Site](https://img.shields.io/badge/Live_Site-Open_the_Arena-6d42c5?style=for-the-badge)](https://varun-mangwani.github.io/JavaScript/)
[![Questions](https://img.shields.io/badge/Questions-110-28164e?style=for-the-badge)](#-question-bank)
[![Topics](https://img.shields.io/badge/Topics-12-16845c?style=for-the-badge)](#-question-bank)
[![Stack](https://img.shields.io/badge/Stack-HTML_·_CSS_·_JS-f7df1e?style=for-the-badge)](#-tech-stack)

**By [Varun Mangwani](https://github.com/Varun-Mangwani)**

</div>

---

## ✨ Overview

**Monks Practice Arena** is a calm, distraction-free practice workspace. You read a question, think, type a short answer, and get instant feedback. Correct answers advance you to the next question, and your progress and accuracy update live.

The current question bank covers **C language fundamentals**, with one-word or short answers designed to build recall and precision.

> **Try it:** <https://varun-mangwani.github.io/JavaScript/>

## 🎯 Features

- **Structured practice:** 110 questions grouped into 12 core topics.
- **Instant checking:** answers are validated in the browser, with case-insensitive matching and whitespace cleanup.
- **Auto-advance:** a correct answer moves you on after a short pause.
- **Topic navigation:** jump to any topic from the sidebar.
- **Progress tracking:** attempted, solved and accuracy stats, plus a progress bar.
- **Keyboard friendly:** press `Enter` to submit.
- **Responsive design:** adapts from desktop to small phones, and respects reduced-motion preferences.
- **Zero dependencies:** one HTML file with no framework, build step or backend.

## 📚 Question Bank

| # | Topic | Questions |
|--:|---|--:|
| 1 | C Fundamentals | 10 |
| 2 | Data Types | 10 |
| 3 | Operators | 20 |
| 4 | Conditional Statements | 10 |
| 5 | Loops | 10 |
| 6 | Functions | 10 |
| 7 | Arrays and Strings | 10 |
| 8 | Pointers | 10 |
| 9 | Storage Classes | 5 |
| 10 | Structures and Unions | 5 |
| 11 | Memory Management | 5 |
| 12 | File Handling | 5 |
| | **Total** | **110** |

## 🕹️ How It Works

1. Pick a topic from the sidebar, or start from question 1.
2. Read the question and type your answer.
3. Press **Check answer** or hit `Enter`.
4. Correct answers are marked solved and you move ahead; incorrect ones let you try again.
5. Use **Previous** and **Next** to revisit any question.

Answer matching trims the input, lowercases it, and collapses repeated spaces before comparing, so `For`, `for` and `  for ` are all accepted.

> Progress lives in the current browser session. Refreshing the page starts a new session.

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom properties, grid, flexbox, responsive breakpoints) |
| Logic | Vanilla JavaScript |
| Fonts | DM Sans, Manrope (Google Fonts) |
| Hosting | GitHub Pages |

## 🚀 Run Locally

No installation is required.

```bash
git clone https://github.com/Varun-Mangwani/JavaScript.git
cd JavaScript
```

Open `index.html` in your browser, or serve the folder:

```bash
# Python
python -m http.server 8000

# or Node.js
npx serve .
```

Then visit `http://localhost:8000`.

## 🗂️ Project Structure

```text
JavaScript/
├── index.html                          # The complete app: markup, styles and logic
├── favicon.svg                         # Site icon
├── assets/
│   └── monks-practice-arena-logo.png   # Brand logo (falls back to "MPA" / "ॐ" if missing)
└── README.md
```

## 🛠️ Customising the Question Bank

The question data lives at the top of the `<script>` block in `index.html`.

1. Add your question to the `ques` array.
2. Add the matching answer at the **same index** in the `ans` array.
3. Update `topicGroups` so each topic's `start` index and `count` still line up.
4. Keep the arrays the same length. The app logs an error and shows a warning if they differ.

```js
const topicGroups = [
  { name: "C Fundamentals", start: 0, count: 10 },
  { name: "Data Types",     start: 10, count: 10 },
  // ...
];
```

Update the hero's topic count and the heading badges if you change the number of topics.

## 🔎 SEO and Branding

The page includes a canonical URL, Open Graph and Twitter card tags, JSON-LD `WebSite` structured data, and a Google Search Console verification tag, so the site can be indexed and shared cleanly.

## 🗺️ Roadmap Ideas

- Add more languages and topics (C++, Java, JavaScript, Python).
- Persist progress with `localStorage`.
- Add hints, explanations and a "reveal answer" option.
- Accept multiple valid answers per question (for example `strlen` and `strlen()`).
- Add timed practice and shuffled question sets.

These are possible improvements, not features currently included.

## 🤝 Contributing

Suggestions, corrections and new questions are welcome.

1. Fork the repository.
2. Create a branch for your change.
3. Test locally by opening `index.html`.
4. Open a pull request with a clear description.

## 👤 Author

**Varun Mangwani**
GitHub: [@Varun-Mangwani](https://github.com/Varun-Mangwani)

---

<div align="center">

**Monks Practice Arena** · Practice. Learn. Evolve.

</div>
