# note-thing

## Goal

note-thing is a private notes app with end-to-end encryption. People write notes on the web or mobile app, sort them into notebooks and tags, and sync them through a Go API. Note titles and bodies are encrypted on the device with a key derived from the user's master password, so the server only stores ciphertext.

## Existing Features

- Google sign-in and email/password authentication with JWT sessions.

- End-to-end encryption on web and mobile: Argon2id key derivation from the master password, per-note AES-GCM keys wrapped by the user key, and a verify token to check the password.

- Unlock screen and auto-lock after inactivity, plus APIs to set up encryption and rotate the key.

- Notes create, edit, and delete with notebook and tag filters, soft delete to trash, restore, and permanent delete.

- Notebooks CRUD with a default notebook, and tags CRUD with assignment to notes.

- Search with PostgreSQL full-text search for unencrypted notes; encrypted notes are left out of server search.

- Local web search index (MiniSearch) and a Flutter mobile app with login, unlock, notes, notebooks, tags, search, trash, and encryption support.

- Free tier limits: 50 active notes, 1 notebook, and 1 MB per note.

- Stripe billing with checkout, customer portal, cancel, reactivate, and webhook handling, plus admin endpoints to change price and show migration status.

- User settings (default notebook), profile update, account deletion, and both Jenkins and systemd deploy files.

## Next Steps

Proposed features to build next that would increase the project's value and drive adoption:

1. **Biometric unlock on mobile**
   Keep the derived key in secure storage behind Face ID, Touch ID, or fingerprint. This cuts password typing and makes daily phone use easier.

2. **Encrypted export and recovery kit**
   Add encrypted backup export and import, plus a printable recovery kit. Users gain control of their data and trust the app more.

3. **Offline-first sync**
   Cache notes locally on web and mobile, queue edits while offline, and resolve conflicts on reconnect. This makes the app reliable on planes and weak networks.

4. **Version history**
   Store note revisions and let users view and restore old versions. This protects against mistakes and makes a paid plan more useful.

5. **Rich text and encrypted attachments**
   Add checklists, Markdown, and encrypted image or file attachments. This covers more note-taking jobs and widens the audience.

6. **Usage meters and upgrade prompts**
   Show current notes, notebooks, and note size against plan limits, with clear upgrade buttons. This improves conversion from the free plan.

7. **Installable web app**
   Add an offline app shell, manifest, and install prompt for the web app. This raises repeat visits without a store listing.

8. **Encrypted sharing**
   Let users share a notebook with family or teammates by re-wrapping note keys for them. This opens shared use without giving up encryption.
