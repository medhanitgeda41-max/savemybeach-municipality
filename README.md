# Save My Beach – Municipality dashboard

The web dashboard for municipality staff. One tab per beach (Al Mamzar Beach for now).

- High-level alerts (urgent and high) analysed by Groq AI, with their location on a map and a Google Maps link.
- Visitor-assisted clean-ups and pieces of trash collected, as totals and per day (no names, no clean-up locations).
- Estimated collection volume (litres, kg, 30 L bags) and the number of geotagged bins.

## Install
1. Open `index.html` and set `const API_URL = "https://<your-worker>.workers.dev";` (line ~44).
2. Put all files in a new GitHub repository (keep `lib` and `fonts`).
3. Render.com → New → Static Site → pick the repository → Build command: empty → Publish directory: `.` → Create.

Login: each officer creates an account with the municipality code (`MUNI_CODE` on the server).
Demo login: `municipality-demo` / `mamzar2026` (turn off with `MUNI_DEMO = off`).
To add beaches, edit `MUNI_BEACHES` in the server file (name, centre point, radius).
