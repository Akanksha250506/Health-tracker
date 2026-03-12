# Health Tracker

# Health-tracker

This is a full-stack Health Tracker web application built with AngularJS 1.x (frontend), Node.js + Express (backend), and MongoDB (database). Chart.js is used for charts and JWT for authentication.

Quick structure:

- client/: AngularJS frontend (views, controllers, services)
- server/: Node/Express backend (routes, models, auth)
- package.json: project manifest

Installation

1. Ensure MongoDB is running locally or set `MONGO_URI` env var.
2. In the project root run:

```bash
npm install
```

3. Optionally set env vars:

```bash
export MONGO_URI='mongodb://localhost:27017/health-tracker'
export JWT_SECRET='yoursecret'
export MAIL_SERVICE='gmail'
export MAIL_USER='yourgmail@gmail.com'
export MAIL_PASS='your-gmail-app-password'
export MAIL_FROM='yourgmail@gmail.com'
```

Run

```bash
npm run dev    # uses nodemon
# or
npm start
```

This serves the AngularJS client statically from `client/` and starts the API on port 3000 by default.

API Endpoints

- POST /api/auth/register -> register (returns token)
- POST /api/auth/login -> login (returns token)
- GET /api/auth/me -> get user (auth required)
- POST /api/logs -> add health log
- GET /api/logs -> get logs
- POST /api/workouts -> add workout
- GET /api/workouts -> get workouts
- POST /api/meals -> add meal
- GET /api/meals -> get meals
- GET /api/summary/today -> today's summary
- GET /api/weight/history -> weight history for charts

Frontend

Open http://localhost:3000/#/signup to create an account, then explore the dashboard, logs, workouts and meals.

Notes

- This project is a scaffold covering all steps requested. It follows good practices and includes comments in server files. You can extend features: reminders, analytics exports, badges, dark mode, and more.
- Forgot password email delivery requires valid mail credentials. For Gmail, use a Gmail App Password instead of your normal password. Without mail credentials, the app falls back to Nodemailer's JSON transport for local development, which generates a preview payload but does not deliver a real email.
