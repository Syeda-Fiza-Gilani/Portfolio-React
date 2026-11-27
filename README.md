# ✨ Syeda Fiza Gilani: Portfolio

My personal portfolio site, built with React and Vite. It has a chat assistant that answers questions about my projects and background, and reads its replies out loud.

[![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge)](https://your-portfolio-url.vercel.app)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)

<img width="1607" height="882" alt="Portfolio screenshot" src="https://github.com/user-attachments/assets/65cf0987-aab7-45dd-8668-4c20645bacde" />

## Features
- Responsive layout with sections for about, projects, and contact
- A CSS-only pulse animation behind my photo, using `transform` and `opacity` so it stays smooth
- AI chat assistant powered by the Groq API, called through a Vercel serverless function so the API key stays off the browser
- Spoken replies using the browser's built-in `speechSynthesis` API
- The chat button animates for exactly as long as a reply is being spoken
- The assistant's prompt is limited to real facts about me, so it says "I don't know" instead of guessing

## Built With
React, Vite, JavaScript, CSS, Node.js (Vercel serverless function), Groq API

## What I Learned
- Keeping API keys safe by proxying requests through a serverless function
- Using the Web Speech API and syncing UI animation with its `onstart` and `onend` events
- Writing a system prompt that keeps an AI assistant on topic
- Animating with CSS in a way that doesn't hurt performance

## Run It
```bash
git clone https://github.com/Syeda-Fiza-Gilani/Portfolio-React.git
cd Portfolio-React
npm install
npm run dev
```
Then open `http://localhost:5173`.

The chat assistant needs the serverless function, so to test it locally run `vercel dev` instead, with a `.env` file containing `GROQ_API_KEY` (free key from [console.groq.com](https://console.groq.com)).

## Deploy
Import the repo on Vercel, add `GROQ_API_KEY` under Environment Variables, and deploy.

## Next Up
- Detailed case studies for each project
- Contribute to Google Summer of Code 2027

[GitHub](https://github.com/Syeda-Fiza-Gilani) · [LinkedIn](https://www.linkedin.com/in/syeda-fiza-gilani-9081aa41b) · MIT License
