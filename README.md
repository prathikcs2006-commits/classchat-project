# Undercover — Class Chat

Anonymous class chat: group chat + click-to-DM, random IDs, moderator
tools (mute/kick/broadcast), no real names or DM contents ever visible
to the admin. Backed by Firebase Firestore.

## Project structure

```
classchat-project/
├── Dockerfile
├── docker-compose.yml
└── public/
    └── index.html      <- the whole app (HTML/CSS/JS in one file)
```

## Before running

Open `public/index.html` and check near the top of the `<script>` tag:

```js
const firebaseConfig = { ... };   // should already have your real project's keys
const CLASS_CODE = "CSE2026";     // change to your real invite code
const ADMIN_CODE = "ADMIN2026";   // change this, keep it private
```

Also make sure you've published the Firestore security rules from the
comment block at the bottom of `index.html` in your Firebase console
(Firestore Database > Rules).

## Run it with Docker

From inside this folder:

```bash
docker compose up --build
```

Then open **http://localhost:8080** in your browser. This also fixes
the `handleJoin is not defined` error you'd get from double-clicking
the HTML file directly — that happens because browsers block ES
module scripts on `file://` pages, but serving it over `http://`
(which Docker/nginx does) works fine.

To stop it:

```bash
docker compose down
```

## Testing

Open `http://localhost:8080` in two separate browser tabs and join
with the same class code in both — you should see the online count
update and messages sync between them in real time.

## Deploying for your class

Once it works locally, you have two paths to a real public link:

- **Firebase Hosting** — keeps everything (database + hosting) in one
  Firebase project. Run `firebase init hosting`, point the public
  directory at `public/`, then `firebase deploy --only hosting`.
- **Any Docker host** — since this is already containerized, you can
  push it to something like Railway, Render, or a VPS running Docker,
  and it'll run exactly like it does locally.
