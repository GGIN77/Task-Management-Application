# Task Management Application

A simple full-stack task management application built for a college assignment. The frontend uses React with Vite, and the backend uses Node.js with Express.

## Features

- Add new tasks
- Display all tasks
- Mark tasks as complete or pending
- Delete tasks
- Search tasks
- Filter tasks by All, Completed, and Pending
- Task counter for total, completed, and pending tasks
- Loading state
- Empty state
- Responsive dark UI with blue accent color

## Technologies

- React
- Vite
- Plain CSS
- Node.js
- Express
- CORS
- Fetch API

## Folder Structure

```text
Task-Management-Application/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Footer.jsx
│   │   │   ├── Header.jsx
│   │   │   ├── TaskForm.jsx
│   │   │   ├── TaskItem.jsx
│   │   │   └── TaskList.jsx
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── style.css
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── routes/
│   │   └── tasks.js
│   ├── package.json
│   └── server.js
│
└── README.md
```

## Installation

Install backend dependencies:

```bash
cd backend
npm install
```

Install frontend dependencies:

```bash
cd frontend
npm install
```

## How to Run

Start the backend:

```bash
cd backend
npm start
```

The backend runs on:

```text
http://localhost:5000
```

Start the frontend in a new terminal:

```bash
cd frontend
npm run dev
```

The frontend runs on:

```text
http://localhost:5173
```

API endpoint:

```text
http://localhost:5000/tasks
```

## Notes

Tasks are stored in an in-memory array on the backend. They will reset when the backend server restarts.
