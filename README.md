# Selah Notes — Web App

A full web version of the Selah Notes Flutter app, rebuilt as a single static
`index.html` (no build step, no framework). It connects to the **same
Firebase project** (`selah-notes-ebc6a`) as your Android app, so folders and
notes created on one stay in sync with the other — same account, same data.

## What's included

- Email/password sign in & sign up (Firebase Auth)
- Folders: create, rename, pin, archive, search, sort, list/grid/details view, multi-select
- Notes: rich text editor (bold/italic/underline, size, color) matching the same
  Quill Delta JSON format your Flutter app uses, pin, move between folders, search
- Archive with an 8-digit numeric password lock (matches the Android app's lock screen)
- Recycle Bin with 30-day auto-expiry, restore, permanent delete, empty bin
- Export a note as `.txt`, `.pdf`, or `.png`
- The exact dark/gold glassmorphic theme from `app_theme.dart`
- Offline fallback: if the cloud backend can't be reached, the app offers a
  "Continue offline" mode that stores notes in the browser only (localStorage)

## Before you deploy: two Firebase Console steps

The app reuses the API key from your Android app's `google-services.json`,
which works for web too — but two things need to be set in **Firebase Console**
(console.firebase.google.com → project `selah-notes-ebc6a`) for sign-in to work
once this is live on a real domain:

1. **Add a Web app** (gear icon → Project settings → General → "Add app" → Web `</>`).
   You don't have to change anything in `index.html` for this — the existing
   API key already works — but registering a web app is the officially
   supported way to use Firebase on web and gives you a real `appId`.
2. **Authorize your domain**: Authentication → Settings → Authorized domains
   → Add domain. Add whatever domain you deploy to, e.g.
   `yourname.github.io` or `selah-notes.netlify.app`. Without this, sign-in
   and sign-up will fail on that domain (localhost works automatically).

Firestore security rules are already correct — they're the same per-user
rules from `firestore.rules` in your Flutter project (each user can only
read/write their own `users/{uid}/...` data).

## Deploy it

Same pattern as your other sites (Joyful Turn, EFMI):

**GitHub Pages**
1. Push this folder to a GitHub repo.
2. Repo → Settings → Pages → Deploy from branch → `main` / root.
3. Add the resulting `https://<username>.github.io/<repo>` domain to
   Firebase's authorized domains (step 2 above).

**Netlify**
1. Drag the folder into Netlify's "Deploys" drop zone, or connect the repo.
2. Add the generated `*.netlify.app` domain (or your custom domain) to
   Firebase's authorized domains.

No build step, no `npm install` — it's one HTML file plus CDN scripts
(Quill for the editor, jsPDF + html2canvas for exports, Firebase JS SDK).

## Notes on parity with the Flutter app

- Data model, Firestore collection paths (`users/{uid}/folders`,
  `users/{uid}/notes`), and field names match `note.dart` / `folder.dart`
  exactly, including the Quill Delta JSON content format — so a note edited
  on web looks correct when opened in the Android app and vice versa.
- The archive password is stored on the user's Firestore doc
  (`archivePassword` field), same as `notes_database.dart`.
- View-mode preferences (list/grid/details) are saved per-browser via
  `localStorage`, mirroring the app's `shared_preferences` behavior.

## If you'd rather not use Firebase at all

Open the app and if the cloud backend is unreachable it automatically offers
an offline mode. You can also just always use offline mode by skipping
sign-in — but note this keeps notes on that one browser/device only, with no
sync to your phone.
