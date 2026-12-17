# GMFB XMAS

The GMFB XMAS party site: one `index.html`, hosted on GitHub Pages, saving live to Firebase (project `gmfb-xmas`, free plan).

- Guests are signed in anonymously in the background, so they need no account.
- The host signs in with Google in the Host tab. The first Google account to do so becomes the host.
- `firestore.rules` holds the database security rules. Deploy changes with `firebase deploy --only firestore:rules`.
