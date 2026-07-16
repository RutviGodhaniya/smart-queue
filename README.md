# smart-queue
A Smart Appointment &amp; Queue  System with a FastAPI + MongoDB backend and an HTML/CSS/JS frontend. Users can register, log in, book a service token, and see live queue status (now serving / next token) with estimated wait times — plus an admin panel to manage tokens.
# Smart Queue — Appointment & Queue Management System

A lightweight web app for managing service queues (e.g. clinics, offices, counters). 
Users register/login, book a token for a service, and track their estimated wait time. 
Staff can update token status, and a public display screen shows who's "now serving" in real time.

## Features
- User registration & login
- Token booking with estimated wait time (based on queue position)
- Live "Now Serving" / "Next Token" display
- Admin dashboard to update token status (waiting → served)
- Separate frontend pages: login, register, dashboard, admin, display

## Tech Stack
- **Backend:** Python, FastAPI, MongoDB (via PyMongo)
- **Frontend:** HTML, CSS, JavaScript

## Getting Started
1. Install Python 3.10+ and MongoDB, and start the MongoDB service.
2. In the `backend` folder:
```bash
   pip install -r requirements.txt
   uvicorn main:app --reload
```
3. Visit `http://127.0.0.1:8000/docs` for the API docs.
4. Open the files in `frontend/` in your browser to use the UI.
