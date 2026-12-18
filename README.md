# server-guard app releases

Signed builds of the server-guard desktop app, and the files it checks to stay safe:

- **Releases**: the installers for macOS and Windows, and `latest.json`, which the app's updater reads.
  Every update is signed; the app refuses one whose signature does not match its built-in key.
- **`policy.json`** (+ `policy.json.sig`): the oldest app version still allowed to run, and versions
  blocked for a security problem. The app checks it at start and every few hours, and locks itself
  (showing only "update now") when it is too old, blocked, or has not been able to check for 3 days.

Nothing here is written by hand: both come from the app's release and policy workflows.
