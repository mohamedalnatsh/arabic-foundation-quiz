# اختبار الإعراب | Arabic Grammar Quiz

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

🌐 [العربية](README.ar.md)

A single-page Arabic grammar (إعراب) quiz: 103 questions from the first eight lessons of the التأسيس والتمكين course, with an answer reveal for every question and progress saved on the device.

**[Open the live demo](https://mohamedalnatsh.github.io/arabic-foundation-quiz/)**

---

## Overview

The whole quiz lives in one self-contained `index.html` file: no build step, no dependencies, no server. Questions are grouped by lesson, each one has a button that reveals the model answer in place, and a counter plus progress bar track how many questions the student has solved. Solved questions are kept in `localStorage` under the key `arabic-foundation-quiz.solved.v1`, so closing the page does not lose progress.

## Features

- **103 questions** covering أقسام الكلمة، المبتدأ والخبر، كان وإنّ وأخواتهما، الفاعل ونائب الفاعل، الاسم المنصوب، الحال والمنادى، التمييز، التوابع (النعت والعطف)، إعراب ما تحته خط، plus mixed sets from the first four and all eight lessons.
- **Answer reveal per question**, an accessible toggle (`aria-expanded`, `aria-label`) that shows and hides the model answer without leaving the page.
- **Saved progress**, a solved counter and progress bar, persisted on the device; if the browser blocks storage the page says so and keeps working for the current visit.
- **Section filters**, buttons keyed on `data-section` to practise one topic at a time.
- **Arabic-first UI**, RTL layout and Arabic-Indic numerals via `Intl.NumberFormat('ar-PS-u-nu-arab')`.
- **Works offline** after the first load, on desktop and mobile.

## Branding & Icons

The repository ships its own icon set at the root: `favicon.svg`, `icon-32.png`, `icon-64.png`, `icon-128.png` and `apple-touch-icon.png`, all linked from `index.html`. A browser tab, a bookmark or a home-screen shortcut now shows the quiz mark instead of a blank default glyph.

## Tech Stack

| Area | Stack |
| :--- | :--- |
| Markup | HTML5 |
| Styling | CSS3 |
| Logic | Vanilla JavaScript (inline, no dependencies) |
| Storage | Web Storage API (`localStorage`) |
| Hosting | GitHub Pages |

## Getting Started

### Run locally

The quiz is one file, so there is nothing to install:

```bash
git clone https://github.com/mohamedalnatsh/arabic-foundation-quiz.git
cd arabic-foundation-quiz
```

Open `index.html` in any modern browser. To serve it instead:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>. Progress is stored per browser, so each device keeps its own record.

## Usage

1. Pick a lesson with the section buttons at the top, or leave it on the mixed set.
2. Read the question, then press **أظهر الإجابة** to check your answer; press **إخفاء الإجابة** to hide it again.
3. Tick a question as solved to move the counter and the progress bar; the state is saved automatically.

## Project Structure

```text
arabic-foundation-quiz/
├── index.html            # the whole quiz: markup, styles, questions, logic
├── favicon.svg           # vector tab icon
├── icon-32.png           # 32x32 icon
├── icon-64.png           # 64x64 icon
├── icon-128.png          # 128x128 icon
├── apple-touch-icon.png  # iOS home-screen icon
├── README.md
└── README.ar.md
```

## Author

**Mohamed Abdalnabi (AL-Natsha)**, front-end and software developer.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- Portfolio: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- Email: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## License

No license file is included in this repository. Ask the author before reusing the code.

