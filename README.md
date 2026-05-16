# Project Tracker

A full-stack project tracking application built with Node.js, Express, and SQLite.

## Features

- **User Authentication:** Secure signup and login using JSON Web Tokens (JWT) and bcrypt.
- **Project Management:** Create, view, and manage projects.
- **Task Tracking:** Add tasks to your projects and track their progress.
- **Responsive UI:** Clean and simple web interface built with vanilla HTML, CSS, and JavaScript.

## Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** SQLite (using `better-sqlite3`)
- **Security:** `jsonwebtoken`, `bcryptjs`
- **Frontend:** HTML, CSS, JavaScript (Vanilla)

## Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

## Installation and Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Namrata25singh/Project-tracker.git
   cd Project-tracker
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the application**
   ```bash
   npm start
   ```
   *For development with auto-restart, use `npm run dev`.*

4. **Access the application**
   Open your browser and navigate to `http://localhost:3000` (or the port specified in your environment).

## Project Structure

- `/public`: Frontend static files (HTML, CSS)
- `/routes`: Express route handlers for authentication, projects, and tasks
- `/middleware`: Custom middleware for route protection and authentication
- `server.js`: Main application entry point
- `db.js`: Database configuration and connection setup

## License

This project is licensed under the ISC License.
