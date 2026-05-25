# RIP Dashboard — Angular Application

A clean Angular 17 application for the Revenue Intelligence Platform featuring a Login page and User Dashboard.

---

## Features

- **Login Page** (`/login`) — Reactive form with Name, Email, Password validation
- **Dashboard Page** (`/dashboard`) — Fetches users from JSONPlaceholder API via a service/Observable
- **Search** — Filter users by username or ID in real time
- **Routing** — `/login` and `/dashboard` routes configured
- **Design** — Clean, modern UI with sidebar, stats cards, and a polished data table

---

## Project Structure

```
src/
├── app/
│   ├── pages/
│   │   ├── login/
│   │   │   ├── login.component.ts       # Reactive form logic
│   │   │   ├── login.component.html     # Login template
│   │   │   └── login.component.css      # Login styles
│   │   └── dashboard/
│   │       ├── dashboard.component.ts   # Data fetching + search logic
│   │       ├── dashboard.component.html # Dashboard template
│   │       └── dashboard.component.css  # Dashboard styles
│   ├── services/
│   │   └── user.service.ts              # HttpClient + Observable for API calls
│   ├── app.component.ts                 # Root component (router-outlet)
│   ├── app.config.ts                    # provideRouter + provideHttpClient
│   └── app.routes.ts                    # Route definitions
├── index.html
├── main.ts                              # bootstrapApplication
└── styles.css                           # Global CSS variables & reset
```

---

## Setup & Run

### Prerequisites
- Node.js 18+
- npm 9+

### Steps

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm start
# or
ng serve

# 3. Open in browser
# http://localhost:4200
```

The app will redirect to `/login`. Fill in the form and click **Sign In** to navigate to the dashboard.

---

## API

Users are fetched from:
```
GET https://jsonplaceholder.typicode.com/users
```

The `UserService` returns an `Observable<User[]>` which the dashboard subscribes to via `.subscribe()`.

---

## Search

The search box filters the user list by:
- **Username** (e.g. `Bret`, `Samantha`)
- **ID** (numeric, e.g. `1`, `5`)

Searching is case-insensitive and updates the table in real time.

---

## Routes

| Path | Component |
|------|-----------|
| `/` | Redirects to `/login` |
| `/login` | LoginComponent |
| `/dashboard` | DashboardComponent |
| `/**` | Redirects to `/login` |
