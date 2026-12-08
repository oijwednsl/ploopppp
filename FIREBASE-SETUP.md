# Ploop — Firebase setup

The prototype picks its storage automatically:

| Where it's opened | Accounts | Data |
|---|---|---|
| Your GitHub Pages site (Firebase loads) | Email + password (Firebase Authentication) | Firestore — works on any device, friends anywhere can share rooms |
| The Claude artifact link | Username only | The artifact's shared test space |
| Opened with Firebase blocked / offline | Username only | This browser only |

## Files

- `index.html` — the app
- `firebase-config.js` — your Firebase web config (public client settings, not a secret)
- `firestore.rules` — security rules to publish in the Firebase console
- `art.js` — sample zine pages; `stickers.js` — stickers built in as data (so canvases can always be saved)
- `img/` — sticker images (fallback only)

## One-time setup in the Firebase console (project `ploop-5076e`)

1. **Authentication → Sign-in method:** enable **Email/Password**.
2. **Authentication → Settings → Authorized domains:** add your Pages host, e.g. `oijwednsl.github.io`.
3. **Firestore Database → Rules:** paste the whole of `firestore.rules` and click **Publish**.
   These rules changed from the earlier version in three places:
   - room membership is checked with `myUsername() in members` (instead of `hasAny`), so the
     "rooms I'm in" list query is allowed;
   - a member may **leave** a room (remove only themself); otherwise members can only be added;
   - capsules, canvases and reactions are read per room (`where('room', '==', id)`), which these rules allow.
4. **GitHub → Settings → Pages:** deploy from the `main` branch, root folder.

## How accounts work

- **Create account:** email, password, username. The username is reserved by creating
  `accounts/{username}` (with your `uid`), then the private pointer `users/{uid} → username`.
  Then the usual onboarding (name, photo, friends) and a demo room with simulated friends.
- **Sign in:** email + password on any device. "Forgot password?" sends a Firebase reset email.
- If sign-up stopped half way, signing in again picks up where it left off (or asks for a username).
- Emails and passwords live only in Firebase Authentication — never in Firestore.

## Data (Firestore collections)

- `users/{uid}` → `{ username }` (private)
- `accounts/{username}` → `{ uid, username, name, photo, friends[], created }`
- `rooms/{id}` → name, colours, `members[]`, `owner`, current capsule, ready marks and date votes
- `capsules/{id}` → a closed capsule: `room`, pages, `openAt`, and per-person `slotBy` / `openedBy`
- `canvases/{id}` → one memory (the saved canvas image) for a room's capsule
- `reactions/{id}` → emoji / comment on a zine page

## Troubleshooting

- `auth/unauthorized-domain` → add the exact host from the address bar to Authorized domains.
- "Couldn't save that" / `permission-denied` in the console → the rules in the console are not the
  ones in `firestore.rules` yet; paste and publish them.
- `auth/operation-not-allowed` → enable Email/Password.
- Old username-only test accounts (from the Claude link or a browser) are separate and are not moved over.

## Before real users

These rules are fine for a prototype test. Before a public launch, consider: limiting who can add
members to a room, size limits on canvas images (they're stored as data in Firestore documents,
max 1 MiB each), and moving images to Cloud Storage.
