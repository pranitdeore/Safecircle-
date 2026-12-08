# SafeCircle — Path to Production

This demo build implements every screen and interaction in the spec. To
turn it into the real, production application, replace the `Store` data
layer and the radar renderer as follows. Nothing about the UI needs to
change — the seams below are exactly where the demo logic lives now.

## 1. Firebase project

1. Create a Firebase project → enable **Authentication (Email/Password)**,
   **Realtime Database**, and **Cloud Functions**.
2. Replace `Store.createDemoUser` with real calls:
   - `firebase.auth().createUserWithEmailAndPassword(email, password)`
   - `firebase.auth().signInWithEmailAndPassword(email, password)`
   - `firebase.auth().onAuthStateChanged(...)` to restore sessions on load
     and protect routes (redirect to `/login` if no user).
   - Write the profile document to `/users/{uid}` on registration:
     `{ uid, name, email, avatar, phone, emergencyContact, createdAt, updatedAt, notificationPreferences, privacyPreferences }`.

## 2. Group creation & join codes (Cloud Function)

Generate the 6-digit code **server-side** in a Cloud Function, not the
client (the demo does it client-side only because there's no server here):

```
functions/src/groups/createGroup.ts
  - generate a random 6-digit code
  - check /groupCodes/{code} for a collision, retry if taken
  - write /groups/{groupId} and /groupCodes/{code} -> groupId atomically
  - set creator as owner/admin in /groups/{groupId}/members/{uid}
```

Join should call a Function that validates the code server-side and
rate-limits to ~5 failed attempts per 15 minutes per user/IP.

## 3. Real-time location

Replace the simulation in `Store.startSimulation` with:

```js
navigator.geolocation.watchPosition(position => {
  // validate accuracy, throttle to ~10s (or ~3s during SOS)
  // write to /liveLocations/{groupId}/{uid}
}, onError, { enableHighAccuracy: true, maximumAge: 5000, timeout: 10000 });
```

Listen for other members with
`firebase.database().ref('/liveLocations/'+groupId).on('value', ...)`
and update only the changed marker (avoid full re-render).

Keep the existing separation logic pattern used in the demo
(`3 consecutive readings outside radius before flagging SEPARATED`,
ignore readings with accuracy worse than ~50m) — it's already written to
match the spec, just fed by real coordinates instead of the random walk.

## 4. Mapbox

Replace `TabMap`'s SVG radar with Mapbox GL JS:

```html
<script src="https://api.mapbox.com/mapbox-gl-js/v3.x.x/mapbox-gl.js"></script>
<link href="https://api.mapbox.com/mapbox-gl-js/v3.x.x/mapbox-gl.css" rel="stylesheet">
```

```js
mapboxgl.accessToken = 'YOUR_TOKEN';
const map = new mapboxgl.Map({ container: 'map', style: 'mapbox://styles/mapbox/light-v11' });
// one Marker per member, updated in place on each location update
// draw the safety radius as a GeoJSON circle layer
```

Use Mapbox Directions API for the Route tab instead of the demo's
straight-line distance.

## 5. Chat & SOS

- Chat: `/chat/{groupId}/{messageId}`, secured so only group members can
  read/write (see rules below).
- SOS: write `/sos/{groupId}` with `{ state, uid, lat, lng, timestamp }`,
  trigger a Cloud Function on create to fan out FCM notifications to all
  group members.

## 6. Firebase Security Rules (starting point)

```json
{
  "rules": {
    "groups": {
      "$groupId": {
        ".read": "data.child('members').child(auth.uid).exists()",
        ".write": "data.child('members').child(auth.uid).child('role').val() === 'owner'"
      }
    },
    "liveLocations": {
      "$groupId": {
        "$uid": {
          ".read": "root.child('groups/'+$groupId+'/members/'+auth.uid).exists()",
          ".write": "auth.uid === $uid && root.child('groups/'+$groupId+'/members/'+auth.uid).exists()"
        }
      }
    },
    "chat": {
      "$groupId": {
        ".read": "root.child('groups/'+$groupId+'/members/'+auth.uid).exists()",
        ".write": "root.child('groups/'+$groupId+'/members/'+auth.uid).exists()"
      }
    },
    "sos": {
      "$groupId": {
        ".read": "root.child('groups/'+$groupId+'/members/'+auth.uid).exists()",
        ".write": "root.child('groups/'+$groupId+'/members/'+auth.uid).exists()"
      }
    }
  }
}
```

Test against the **Security Testing** checklist in the original brief
(unauthenticated access, cross-group access, unauthorized writes, brute
force, expired codes, privilege escalation) before going live.

## 7. Environment variables

See `.env.example`. Never commit real keys; Mapbox tokens should be
scoped/restricted by URL, and Firebase web config is not a secret but
should still come from environment variables per environment
(dev/staging/prod).

## 8. Testing & deployment

Once real services are wired in, run the full checklist from the original
brief: `npm run typecheck`, lint, unit/component/integration tests,
production build, then the two-device manual test (create → join → move
→ separation → SOS → chat → meetup → route → arrival) on real phones over
HTTPS. See `DEPLOYMENT.md`.
