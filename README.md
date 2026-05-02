# React User Form

A simple user form app built to practice `useState` with objects and dynamic input handling in React.

## Preview

The app displays live updated user information as the user types into the form fields. All fields are managed through a single state object.

## Features

- Live preview of username, email, and age as user types
- Single `handleChange` function handles all input fields dynamically
- Reset button clears all fields back to empty
- State managed as a single object using `useState`

## Tech Stack

- React
- useState Hook
- CSS Modules

## What I Learned

- How to manage multiple form fields with a single `useState` object
- How to use the spread operator to update only one field without losing others
- How object destructuring works with `event.target`
- How computed property keys `[id]: value` dynamically target the correct field
- Why arrow functions returning objects need parentheses `() => ({ })`
- Difference between object destructuring `{}` and array destructuring `[]`

## Run Locally

```bash
git clone https://github.com/neel1209/react-user-form.git
cd react-user-form
npm install
npm start
```

## Project Structure

```
src/
├── assets/
│   └── UserForm.module.css
├── UserForm.jsx
└── App.jsx
```
