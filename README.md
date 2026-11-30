<div align="center">

# UniSpace

**Room and Lab Booking Portal for Premier University, CSE Department**

Find a free classroom or computer lab, request it for an extra class, and get it approved in one click.

[![Open Live Site](https://img.shields.io/badge/OPEN%20LIVE%20SITE-d4af37?style=for-the-badge&labelColor=0a0a0a)](https://serene-snickerdoodle-4fb1ba.netlify.app)

![HTML5](https://img.shields.io/badge/HTML5-0a0a0a?style=flat-square&logo=html5&logoColor=e34f26)
![CSS3](https://img.shields.io/badge/CSS3-0a0a0a?style=flat-square&logo=css3&logoColor=1572b6)
![JavaScript](https://img.shields.io/badge/Vanilla%20JS-0a0a0a?style=flat-square&logo=javascript&logoColor=f7df1e)
![Netlify](https://img.shields.io/badge/Netlify-0a0a0a?style=flat-square&logo=netlify&logoColor=00c7b7)

`https://serene-snickerdoodle-4fb1ba.netlify.app`

</div>

---

## The Problem

Extra classes at the CSE department were arranged through messages, phone calls and walking between floors to see which room was empty. That caused double bookings, missed slots and a lot of back and forth between Class Representatives and teachers.

## The Solution

UniSpace puts the whole process on one page. A Class Representative (CR) picks a date and slot, sees only the rooms that are really free, and submits a request. A teacher or admin approves or rejects it from a dashboard. Once approved, the room is locked for that slot so nobody else can take it.

## At a Glance

| | |
|---|---|
| **Bookable rooms** | 59 (39 theory classrooms, 20 computer labs) |
| **Floors covered** | 4th, 6th, 9th and 10th |
| **Daily time slots** | 9 one-hour slots, 8:00 AM to 5:00 PM |
| **Users** | Class Representatives and Teacher / Admin |
| **Backend** | None. Runs fully in the browser |

## How a Booking Moves

```
CR submits request  ->  PENDING (blue)  ->  Admin approves  ->  BOOKED (red, slot locked)
                                        ->  Admin rejects   ->  AVAILABLE (green, again)
```

| Status | Colour | Meaning |
|---|---|---|
| Available | Green | Free for the chosen date and slot |
| Pending | Blue | Request sent, waiting for approval |
| Booked | Red | Approved, locked for that slot |

## Features

**For Class Representatives**

- Register and log in with batch, semester and section details
- Dynamic room finder: filter by room number, date, time slot, floor and room type
- Interactive floor map: tap a green room to start a booking directly
- "My Bookings" tracker showing the live status of every request
- Booking form with course name, teacher, date and time slot

**For Teachers and Admin**

- Passcode-protected full-screen dashboard
- Pending requests queue with search by CR name, room or course
- One-click Approve or Reject, effective immediately
- Approved bookings list and an overview of all rooms with capacity and equipment
- Summary cards: total rooms, pending requests, approved bookings, registered CRs

**For Everyone**

- Live snapshot of today's available, pending and booked counts
- Conflict-free scheduling: a booked slot cannot be requested again
- Responsive dark theme with a compact navbar and account menu
- FAQ, testimonials, contact and developer sections

## Room Layout

| Floor | Theory Rooms | Computer Labs |
|---|---|---|
| 4th | 401 - 415 | none |
| 6th | 621 - 628 | 601 - 610 |
| 9th | 901 - 908 | 911 - 915 |
| 10th | 1001 - 1008 | 1011 - 1015 |

Theory rooms seat 42 with a projector. Labs have 45 PCs, AC and a projector. Teacher rooms and the library appear on the floor map for reference but cannot be booked.

## Getting Started

**Use it online:** open [serene-snickerdoodle-4fb1ba.netlify.app](https://serene-snickerdoodle-4fb1ba.netlify.app)

**Run it locally** (no build step, no dependencies):

```bash
git clone https://github.com/<your-username>/unispace-pu-cse.git
cd unispace-pu-cse
python3 -m http.server 8000
```

Then open `http://localhost:8000`. You can also double-click `index.html`.

**Try the full flow in two minutes:**

1. Open the account menu (three dots) and register a CR account, then log in
2. In Room Finder, choose a date and time slot, then click Apply Filters
3. Book an available room and submit the request
4. Open the Teacher / Admin Portal from the same menu and approve it
5. Go back to the floor map and watch the room turn red

## Project Structure

```
unispace-pu-cse/
├── index.html      # page markup, modals and admin dashboard
├── style.css       # dark luxury theme and responsive layout
├── script.js       # rooms data, booking workflow, auth, rendering
└── assets/
    ├── logo.png    # university logo
    └── dev1-3.jpg  # developer photos
```

## How It Works Under the Hood

- Room data is generated in `script.js`, so adding a room is a one-line change
- Each booking is stored under a unique key made of room, date and time slot, which is what prevents double booking
- Accounts, sessions and bookings are saved in the browser's `localStorage`
- Room status is calculated from the booking records and never stored separately

## Current Limitations

This version is a front-end prototype, so keep these in mind:

- Data lives in each browser's `localStorage`. A booking made on one device is not visible on another.
- Passwords and the admin passcode are handled in client-side code. This is fine for a demo, not for production.
- There is no email or SMS notification yet.

## Roadmap

- [x] CR registration, login and booking requests
- [x] Admin approval dashboard
- [x] Clickable floor map
- [x] Live deployment on Netlify
- [ ] Shared database and real authentication
- [ ] Email notification on approval or rejection
- [ ] Cancel and reschedule a booking
- [ ] Weekly timetable view per room

## Team

Built by students of the Department of Computer Science and Engineering, Premier University, Chattogram.

| Name | Role |
|---|---|
| Priyota Joyonti | Lead Developer |
| Sumaiya Chowdhury Shemu | Backend and Logic Developer |
| Arpita Roy | UI/UX Designer |

---

<div align="center">

Premier University, CSE Department &middot; 2026

</div>
