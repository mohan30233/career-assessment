# Career Assessment Tool (React + Vite)

A lightweight web app where **students** take career, personality, and skills assessments and see recommended careers.
An **Admin** view lets you manage assessments and the career database (stored in the browser).

## Features
- Career Aptitude (interest/preferences, 1–5 scale)
- Personality Snapshot (mini Big Five: O, C, E, A, N)
- Skills Self‑Evaluation (slider matrix, 1–5)
- Results history with summaries
- Careers Explorer that ranks roles by **trait** or **skill** fit
- Admin Dashboard (password: `admin123`) to add tests, clear local data, or replace the careers JSON

## Tech
- React 18 + Vite 5
- react-router-dom
- No backend — data persists to `localStorage`

## Run locally
```bash
npm install
npm run dev
```
Then open the shown local URL in your browser.

## Deploy
You can build static files and host anywhere:
```bash
npm run build
```
The output will be in `dist/`.
