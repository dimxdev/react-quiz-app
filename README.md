**English** | [Bahasa Indonesia](README.id.md)

# React Quiz App

A web quiz built with React. After a simple login, the user answers 10 multiple-choice trivia questions fetched from the [Open Trivia Database](https://opentdb.com/) API, one question per screen, against a 5-minute countdown. At the end the app shows the score, a grade, and a review of every answer.

It was made as an assessment task for a Frontend Developer Intern position. The task checklist is kept in `task.md` (in Indonesian).

## Screenshots

<p align="center">
  <img src="docs/screenshots/react-quiz-app-1.webp" width="100%" alt="React Quiz App" />
</p>
<p align="center">
  <img src="docs/screenshots/react-quiz-app-2.webp" width="49%" alt="React Quiz App" />
  <img src="docs/screenshots/react-quiz-app-3.webp" width="49%" alt="React Quiz App" />
</p>

## Features

- Login page that accepts any non-empty username and password. There is no real authentication: the login state and the username are kept in `localStorage`, and the quiz and result pages are protected by a route guard.
- 10 multiple-choice questions fetched from the Open Trivia DB API. HTML entities in the API response are decoded, and the answer options are shuffled.
- One question per page. Choosing an answer moves to the next question automatically.
- Progress bar, question counter, answered counter, and a 5-minute countdown. When the time runs out, the quiz ends and the answers given so far are scored.
- Result page with correct, wrong, and unanswered counts, a percentage score, a grade (Excellent, Good, Fair, Try Again), and a review card for each question that shows the chosen answer and, for wrong answers, the correct one.
- Resume support: progress (questions, current index, answers, time left) is saved in `localStorage` on every change. When the quiz page is opened again, a dialog asks whether to resume or start fresh.
- Logout confirmation dialog, restart button, loading state, and an error state with a retry button.
- Responsive layout.

## Tech stack

- React 19 with Vite
- React Router DOM
- Axios
- Tailwind CSS 4
- Open Trivia DB API
- ESLint

## Project structure

```
src/
  components/ProtectedRoute.jsx   redirects to /login when not logged in
  pages/
    LoginPage.jsx
    QuizPage.jsx                  fetching, timer, progress, resume, logout
    ResultPage.jsx                score, grade, review
  services/triviaApi.js           Axios call to opentdb.com
  utils/                          decodeHtml, shuffle
  App.jsx, main.jsx, index.css
task.md                           assessment checklist (Indonesian)
```

## Getting started

Prerequisites: Node.js and npm.

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # production build
npm run preview   # preview the build
npm run lint      # ESLint
```

An internet connection is required to fetch questions from `https://opentdb.com/api.php?amount=10&type=multiple`.

## Context

Frontend Developer Intern assessment task. No automated tests are included.
