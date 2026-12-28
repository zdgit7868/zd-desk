# ZD-DESK

This repository is created and kept by the **ZD-DESK** Android app.

It holds one workflow file, inside the workflows folder, which the app uploads automatically the
first time you paste a token. The app then starts a desktop session, reads the tunnel link that
session publishes, and counts down the remaining time.

- Sessions: up to 3 at the same time, each capped at 3 hours.
- The workflow writes `desk.txt` (`URL=`, `PASS=`, `LINK=`) into the `desk17` artifact.
- Runs are per-run concurrency groups, so several sessions never cancel each other.
- The repository is public on purpose: sessions on a public repository do not spend the account's
  monthly session allowance.

Nothing here is needed to use the app; the app manages this repository by itself.
