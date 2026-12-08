# SafeCircle — Stay Together. Stay Safe.

SafeCircle is a responsive web application for real-time group safety at festivals, treks, family outings, and crowded events. Users can create or join private safety circles with a 6-digit code, view member locations on an interactive map, get separation alerts, coordinate meetup points with walking routes, chat, and trigger an emergency SOS.

---

## Features

- **Safety Circles & 6-Digit Join Codes**: Create a circle with a custom safety radius (in meters) or join an existing one with a 6-digit code (`000000` loads an instant sample circle in demo mode).
- **Interactive Live Map (Leaflet + OpenStreetMap)**:
  - Real street map tiles with zoom, pan, recenter, and dark-mode styling (no API key required).
  - Visual **Safe Zone** (`<= radius`) and **Warning Zone** (`<= 1.6 × radius`) rings around the event center.
  - Color-coded member pins (Safe, Warning, Separated, SOS, Offline) with click-to-inspect detail sheets (distance, ETA, battery, coordinates, last update).
  - **Live Browser GPS (`📍`)**: Shares your real device location via `navigator.geolocation` and computes real Haversine distances.
  - **Place Geocoding**: Automatically resolves event place names via OpenStreetMap Nominatim when creating a circle.
- **Meetup Voting & Walking Routes**:
  - Add meetup options (`Main Gate`, `Medical Camp`, `Food Court`, `Information Center`, `Police Help Desk`, `Custom Location`), vote as a group, and lock the final meetup point.
  - Renders a live walking route on the map using the **OSRM** routing API (with straight-line Haversine fallback) plus one-tap handoff to Google Maps turn-by-turn navigation.
- **Group Chat & Alerts**: Real-time group messaging and automatic alerts when members leave the safety radius, arrive at the meetup point, or trigger an SOS.
- **Emergency SOS Lifecycle**: 2.6-second press-and-hold SOS trigger capturing current coordinates, alerting the group, providing one-tap `tel:112` calling, and supporting `ACTIVE → ACKNOWLEDGED → RESOLVED` states.
- **Profile, Privacy & Settings**: Dark mode toggle, location-sharing switch, notification preferences, and ad preferences.

---

## Tech Stack

- **Frontend**: Single-file HTML5, CSS3, and vanilla JavaScript ([`index.html`](index.html)) — no build step required.
- **Maps & Location**:
  - [Leaflet 1.9.4](https://leafletjs.com/) + [OpenStreetMap](https://www.openstreetmap.org/) tiles
  - [Nominatim](https://nominatim.openstreetmap.org/) geocoding
  - [OSRM](https://project-osrm.org/) walking directions API
  - Browser Geolocation API (`navigator.geolocation`)
- **Backend Hooks**: Currently runs in **Demo Mode** with an in-memory `Store` and simulated group members. Production integration points for Firebase Auth, Realtime Database, and Cloud Functions are marked with `// REAL BACKEND` and documented in [`SETUP.md`](SETUP.md).

---

## Running Locally

No build tools or package installs are required. Start a local static server from the project root so browser geolocation works (`localhost` is treated as a secure context):

```bash
python -m http.server 8080
```

Then open:

```text
http://localhost:8080/
```

---

## Project Structure

| File | Description |
| --- | --- |
| `index.html` | Complete SafeCircle web application (UI, routing, Leaflet maps, geolocation, SOS, chat, meetup voting) |
| `README.md` | Project overview and quick-start guide |
| `SETUP.md` | Guide for wiring in Firebase (Auth, Realtime DB, Cloud Functions) and production security rules |
| `DEPLOYMENT.md` | Static hosting and HTTPS production deployment notes |
| `.env.example` | Template for Firebase and optional Mapbox environment variables |

---

## Quick Demo Walkthrough

1. Click **Get Started** and register with any name/email/password.
2. **Create Circle** (enter an event/place name like a city or landmark to geocode it) or **Join Circle** with code `000000`.
3. Open **Map** to watch simulated members move around the safety radius, or tap **`📍`** to center on your real browser GPS location.
4. Go to **Meetup**, add options, vote, and **Lock Meetup Point**, then switch to **Route** to see the walking route on OpenStreetMap.
5. Open **SOS** and press and hold **HOLD FOR SOS** to test the emergency alert flow.
6. Switch to **Settings** to toggle **Dark mode** (including dark map tiles).

---

## Moving to Production

See [`SETUP.md`](SETUP.md) for Firebase Auth, Realtime Database, Cloud Functions, and Security Rules setup, and [`DEPLOYMENT.md`](DEPLOYMENT.md) for HTTPS hosting requirements.
