# Doc 2 — Tech Stack & Architecture

---

## 1. Backend

| Item | Choice |
|------|--------|
| Framework | Django (Python) |
| Admin Panel | Django built-in admin |
| API Layer | Django REST Framework (DRF) |
| Database | PostgreSQL (prod) / SQLite (dev) |
| File Storage | Local filesystem |

---

## 2. Frontend

| Item | Choice |
|------|--------|
| Framework | React with Vite |
| Canvas / Photo Editor | `react-konva` (Konva.js wrapper) |
| Styling | Tailwind CSS (mobile-first) |
| HTTP Client | Axios or fetch API |

### Why react-konva?
Konva.js is a canvas manipulation library that handles:
- Placing the user's photo onto an HTML canvas
- Drag, pinch-to-zoom, and reposition on touch screens
- Layering the frame PNG on top of the user photo
- Exporting the final flattened image at high resolution for printing

`react-konva` is the official React wrapper and integrates cleanly with React component state.

---

## 3. Deployment Architecture

```
[React + Vite SPA]  →  [Django REST API]  →  [PostgreSQL DB]
     (Frontend)              (Backend)         (File Storage)
                       [Django Admin Panel]
                        (Order & Frame Mgmt)
```

Django serves the API and admin. React is a separate app that calls the API. Frontend and backend live in separate folders at the repo root: `/frontend` and `/backend`.

---

## 4. Repository Structure

```
project-root/
├── backend/          # Django project
│   ├── manage.py
│   ├── config/       # Django settings
│   └── apps/
│       └── core/     # Frame and Order models
└── frontend/         # React + Vite app
    ├── src/
    │   ├── components/
    │   │   ├── UploadStep.jsx
    │   │   ├── FramePicker.jsx
    │   │   ├── PhotoEditor.jsx
    │   │   ├── PreviewStep.jsx
    │   │   └── ConfirmationStep.jsx
    │   ├── api/
    │   │   └── index.js
    │   ├── App.jsx
    │   └── main.jsx
    ├── public/
    └── vite.config.js
```
