# Space Explorers

A full-stack gamified wellness platform that combines real-world wellness challenges with virtual space exploration. Users earn points by completing challenges, discover planets, unlock achievements and upgrade their spacecraft.

**Technologies:** HTML, CSS, JavaScript, Bootstrap, Node.js, Express, Supabase (PostgreSQL), JWT, bcrypt  
**Academic module:** Back-End Development — Singapore Polytechnic  
**Hosted site:** [space-explorers-i360.onrender.com](https://space-explorers-i360.onrender.com/)

## Features

- Account registration, login and password reset using JWT, bcrypt and email.
- Wellness challenge creation, completion tracking and a points leaderboard.
- Planet discovery, spacecraft upgrades, inventory and achievement progression.
- Responsive JavaScript frontend communicating with an Express REST API.
- Persistent data storage using Supabase and PostgreSQL.

## Architecture

The frontend in `public/` uses Bootstrap and vanilla JavaScript. Express routes requests under `/api/users`, `/api/challenges` and `/api/space` through controllers, middleware and services that interact with Supabase.

```text
public/                   Pages, styles, assets and client scripts
src/app.js                Express app and API mounting
src/routes/               API routes
src/controllers/         Request handlers
src/services/             Data access and email logic
src/middleware/           Authentication and validation
src/configs/              Supabase client and database schema
src/legacy/               Earlier MySQL implementation
index.js                  Application entry point
```

## Getting started

1. Install Node.js and clone the repository.
2. Install dependencies with `npm install`.
3. Use a new, disposable Supabase project and run `src/configs/initSupabase.sql` in its SQL editor. **This script drops existing project tables**, so do not run it against a database containing important data.
4. Configure the following server-side environment variables in an untracked `.env` file:

```dotenv
SUPABASE_URL=
SUPABASE_ANON_KEY=
JWT_SECRET=
RECAPTCHA_SECRET_KEY=
EMAIL_USER=
EMAIL_PASSWORD=
PORT=3000
```

5. Start with `npm start` or `npm run dev` and open [http://localhost:3000](http://localhost:3000).

CAPTCHA and email configuration are needed for their respective flows. Password-reset emails currently point to the local development URL.

The active backend uses Supabase; the MySQL files in `src/legacy/` are retained for reference. The legacy `init_tables` NPM script is not the recommended setup for the current Supabase schema.
