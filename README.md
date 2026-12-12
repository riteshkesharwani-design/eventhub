# EventHub — Full Event Management System

A responsive event management web application built for the AWS Build Sprint challenge. It includes a participant experience and an organizer/admin dashboard.

## Features

### Participant side
- Browse upcoming events and read event details.
- Search by keyword and filter by category.
- Register with name and email.
- Prevent duplicate registrations for the same event/email and prevent registrations after capacity is reached.
- View registrations made with the current browser's saved email.

### Organizer / Admin side
- Create, publish, edit, and delete events.
- View event capacity and registration counts.
- View all participant registrations.
- Export registrations as CSV.

## Tech stack
- HTML5
- CSS3 (responsive layout)
- Vanilla JavaScript
- Browser `localStorage` for sprint-demo data persistence

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a browser.
3. For a local web server, run `python -m http.server 8000` in the project folder and visit `http://localhost:8000`.

No package installation or build step is required.

## Demo walkthrough
1. Open **Explore events** and search/filter the sample events.
2. Open an event and register with a name and email.
3. Open **My registrations** to see the confirmed registration.
4. Open **Organizer panel** to view event counts and participant registrations.
5. Create or edit an event, then return to Explore events to see it.
6. Export registrations to CSV.

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. Sign in to Vercel and choose **Add New → Project**.
3. Import the GitHub repository.
4. Keep Framework Preset as **Other**. No build command is required; set the output directory to `.` if requested.
5. Click **Deploy**. Vercel will provide a public URL.

## Important limitations
This is a functional sprint prototype, not a production multi-user system. Event and registration data are stored in the browser's local storage, so they are not shared between different devices or browsers. The organizer panel is a demo interface and has no secure server-side authentication. Before real-world use, connect a backend/database (for example, Supabase or Firebase), add server-side organizer authentication and authorization, validate all inputs on the server, and add privacy/consent controls.

## Project structure
```
full-event-management-system/
├── index.html
├── style.css
├── app.js
└── README.md
```
