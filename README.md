# server-guard app releases

Signed builds of the server-guard desktop app, and the file it checks to stay safe. No code lives here.

- **Releases**: the installers for macOS and Windows, and `latest.json`, which the app's updater reads.
  Every update is signed twice, Ed25519 and ML-DSA-65 (post-quantum, `<file>.mldsa65`), both bound to
  its version; the app installs it only when both match its built-in keys.
- **`policy.bundle.json`**: the oldest app version still allowed to run and versions blocked for a
  security problem, with both signatures, in one file. It is valid for 7 days and signed again every
  other day. The app checks it at start and every 6 hours, and locks itself (showing only "update
  now") when it is too old, blocked, or has not been able to check for 3 days.

Nothing here is written by hand: everything comes from the app's release and policy workflows.
