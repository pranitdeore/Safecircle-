# Deployment

## This demo build
`index.html` is fully static and self-contained — deploy it anywhere that
serves static files (GitHub Pages, Netlify, Vercel, Firebase Hosting, S3 +
CloudFront). No build step required.

## Production build (after wiring in Firebase + Mapbox per SETUP.md)
1. HTTPS is mandatory — the Geolocation API refuses to run on insecure
   origins (except `localhost` during development).
2. Recommended host: **Firebase Hosting**, since it pairs naturally with
   Firebase Auth/Realtime Database/Cloud Functions and gives you HTTPS by
   default:
   ```bash
   npm run build
   firebase deploy --only hosting,functions,database
   ```
3. Set environment variables (Firebase config, Mapbox token) at build
   time via your CI provider's secret store — never hardcode them in the
   repo.
4. After deploying, re-run the **two-device test** and **security
   testing** checklists from the master prompt on the live HTTPS URL
   before treating any feature as done.

## Known web limitations to document for users
- Background GPS updates are throttled or paused by the browser/OS when
  a tab is backgrounded or the screen locks — this is a browser/OS
  restriction, not something JavaScript can override. Document this
  clearly in the app's location-permission explainer.
- Continuous high-accuracy GPS increases battery drain; the app should
  fall back to a lower update frequency when the tab is hidden
  (`document.visibilityState`).
