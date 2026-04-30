# CBT Exam Practice Platform

A simple online CBT practice platform with question upload, timer support, and auto-grading.

## Features

- Upload multiple-choice questions
- Practice exam mode with countdown timer
- Auto-grade answers after submission
- Static frontend with Express backend

## Run locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the server:
   ```bash
   npm start
   ```
3. Open `http://localhost:3000` in your browser.

## API Endpoints

- `GET /api/questions` - returns exam questions without answers
- `POST /api/questions` - upload a new question
- `POST /api/grade` - submit answers for grading

## Project files

- `server.js` - backend server
- `public/` - frontend UI
- `data/questions.json` - stored questions
