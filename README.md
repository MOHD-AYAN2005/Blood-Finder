# Blood Finder

A simple website to find blood donors and blood banks by blood group, city and distance.

## Features
- Search by blood group, city and radius, nearest first
- Compatible blood groups option (for example O- can give to everyone)
- List view plus radar-style map
- Donor registration with 90 day rest rule
- Emergency request board
- Admin tab to verify or remove donors
- Light and dark theme

## Run locally
Open `index.html` in a browser. No build step or install needed.

## Notes
All donors and blood banks are example data kept in memory. Entries reset on reload.
To make it real, add a backend (Node/Express or Django) and a database (PostgreSQL or MongoDB)
and replace the `donors`, `banks` and `requests` arrays in `index.html` with API calls.
