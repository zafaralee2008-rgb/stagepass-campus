# StagePass Campus

A multi-page front-end event schedule, seat selection, and digital pass generator built for **Campus Fest 2026** at **FAST NUCES Main Auditorium, Karachi** (ICT mini-website project)[cite: 1, 2, 3].

## Features

* **Event Schedule & Filtering (`index.html`)**
  * Displays the **Campus Fest 2026** banner (20 December 2026 at 6:00 PM) with a `#countdown` container[cite: 1].
  * Category filter buttons (`All`, `Music`, `Tech`, `Drama`) and six event cards (`Acoustic Night`, `Robotics Showcase`, `Stage Play: The Last Bus`, `Battle of the Bands`, `Hackathon Demo Day`, and `Stand-up Comedy`)[cite: 1].
* **Interactive Seat Selection (`seats.html`)**
  * Stage indicator, `#seat-grid`, and legend for Available, Selected, and Booked states[cite: 2].
  * Live booking summary priced at **Rs. 500 per seat** with seat list, count, total, validation error slot (`#seat-error`), and handoff to ticket generation[cite: 2].
* **Digital Ticket & Print Pass (`ticket.html`)**
  * Previews selected seats and total price alongside a student form (`Name`, `Roll Number`, `Department`) with validation messaging (`#form-error`)[cite: 3].
  * Generates a printable **StagePass Campus - Event Pass** containing attendee details, seats, total paid, Ticket ID, and `window.print()` support[cite: 3].

## Project Structure

* `index.html` — Schedule, category filters, countdown target, and booking CTA[cite: 1].
* `seats.html` — Auditorium seat grid, legend, and booking summary[cite: 2].
* `ticket.html` — Student registration form and printable digital pass[cite: 3].
* `style.css` — Shared styling and print rules (referenced by all three pages)[cite: 1, 2, 3].
* `script.js` — Client-side logic for countdown, filtering, seat state, and ticket generation (referenced by all three pages)[cite: 1, 2, 3].

## How to Run Locally

1. Place `index.html`, `seats.html`, `ticket.html`, `style.css`, and `script.js` in the same folder[cite: 1, 2, 3].
2. Open `index.html` in any web browser (or serve the folder with a local static server such as VS Code Live Server)[cite: 1].
3. Navigate across **Schedule**, **Seats**, and **Ticket** using the top navbar[cite: 1, 2, 3].

## Notes

* This repository contains the HTML markup for the three pages[cite: 1, 2, 3]; `style.css` and `script.js` are expected alongside them for styling and interactivity[cite: 1, 2, 3].
* Seat availability, persistence, and payment totals are front-end only (no backend database or payment gateway).
