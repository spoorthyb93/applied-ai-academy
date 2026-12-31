# Fieldnotes: Applied AI Academy

A self-paced introduction to applied AI, with nine lessons, practical examples, knowledge checks, and a guided capstone.

**[Visit the website](https://spoorthyb93.github.io/applied-ai-academy/)**

The course is designed for beginners through early-intermediate learners, including software engineers moving into AI and technical product managers. The lessons do not require coding; building the capstone requires programming and API skills. This is a starting point, not a complete job-ready curriculum.

## Run locally

Clone the repository and open `index.html` in a modern browser. No build step, package installation, backend, or API key is required.

```powershell
git clone https://github.com/spoorthyb93/applied-ai-academy.git
cd applied-ai-academy
Start-Process index.html
```

The site uses Google Fonts when available and falls back to local fonts otherwise.

## Project structure

- `index.html` provides the page shell and navigation.
- `styles.css` contains the responsive layout and visual styling.
- `app.js` contains lesson content, hash-based navigation, quizzes, and progress tracking.

Edit the `lessons` array in `app.js` to update lesson content or quiz questions. The home, curriculum, lesson, and capstone views are rendered in the browser. The capstone is a project guide, not an included working AI assistant.

## Progress and deployment

Completed lessons are stored in the browser's local storage when available. Progress is specific to the browser and site origin, is not synchronized between devices, and may be lost if site data is cleared.

The site is hosted with GitHub Pages from the `main` branch. Changes pushed to `main` are published after the Pages deployment completes.
