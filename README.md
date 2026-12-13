# 🧠 Quiz App

A modern quiz application built with **React**, **Vite**, and **Tailwind CSS**. The application fetches trivia questions from the Open Trivia Database API and provides an interactive quiz experience with authentication, timer, progress tracking, and quiz resume functionality.

## Screenshots

<p align="center">
  <img src="docs/screenshots/react-quiz-app-1.webp" width="100%" alt="React Quiz App" />
</p>
<p align="center">
  <img src="docs/screenshots/react-quiz-app-2.webp" width="49%" alt="React Quiz App" />
  <img src="docs/screenshots/react-quiz-app-3.webp" width="49%" alt="React Quiz App" />
</p>

## ✨ Features

* 🔐 Simple Login Authentication
* 🌐 Fetch Questions from Open Trivia DB API
* 📝 One Question Per Page
* ⚡ Automatic Next Question After Answer Selection
* 📊 Quiz Progress Tracking
* ⏱️ Countdown Timer
* 🏆 Quiz Result Summary
* 💾 Resume Quiz Using LocalStorage
* 📱 Responsive Design
* 🎨 Modern UI with Tailwind CSS

---

## 🛠️ Tech Stack

* React
* Vite
* React Router DOM
* Axios
* Tailwind CSS
* LocalStorage API
* Open Trivia DB API

---

## 📂 Project Structure

```text
src
├── assets
├── pages
│   ├── LoginPage.jsx
│   ├── QuizPage.jsx
│   └── ResultPage.jsx
│
├── components
│   ├── Timer.jsx
│   ├── ProgressBar.jsx
│   └── QuestionCard.jsx
│
├── services
│   └── triviaApi.js
│
├── hooks
├── utils
├── context
│
├── App.jsx
└── main.jsx
```

---

## 🚀 Installation

Clone repository:

```bash
git clone https://github.com/your-username/quiz-app.git
```

Move into project directory:

```bash
cd quiz-app
```

Install dependencies:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

---

## 📖 Usage

1. Login using any valid username and password.
2. Start the quiz.
3. Answer questions one by one.
4. Monitor your progress and remaining time.
5. View your final score after completing the quiz or when the timer expires.
6. Resume your quiz if the browser is accidentally closed.

---

## 🌐 API Reference

Open Trivia Database

Endpoint:

```http
https://opentdb.com/api.php?amount=10&type=multiple
```

Documentation:

https://opentdb.com/

---

## 📸 Screenshots

### Login Page

Add screenshot here

### Quiz Page

Add screenshot here

### Result Page

Add screenshot here

---

## 🎥 Demo Video

Loom Recording:

Add your Loom link here

---

## 👨‍💻 Author

Dimas Brotowali

GitHub:
https://github.com/your-github-username

---

## 📄 License

This project was created for Frontend Developer Internship Assessment purposes.
# react-quiz-app
