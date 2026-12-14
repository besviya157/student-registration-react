# Student Registration & Management App (React)

A responsive Student Registration and Management application built with React.js as part of the Codomax Digital Solutions internship (Module 02, Week 2).

## Features

- Registration form (name, email, phone, course, year)
- Form validation with clear error messages (required fields, email format, 10-digit phone, duplicate email check)
- Display of all registered students
- Live search by name, email, phone or course
- Edit and delete student records
- Data saved in the browser (localStorage), so it stays after refresh
- Responsive layout for mobile and desktop

## React Concepts Used

- Components: `App`, `StudentForm`, `Field`, `StudentCard`
- Props: data and functions passed from `App` to child components
- State: `useState` for students, form, errors, search and editing
- Effects: `useEffect` for saving to localStorage and the toast message

## How to Run

1. Download `index.html`
2. Open it in any browser (internet needed to load React from CDN)

## Tech Stack

React 18, HTML, CSS, JavaScript

## Author

Besviya Agnes P
