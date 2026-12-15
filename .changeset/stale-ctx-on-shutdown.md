---
"pi-sub2api-provider": patch
---

Fix stale `ctx` errors on session shutdown (notably `pi -p` exiting with code 1): background quota refreshes now stop touching the old extension context once the session has shut down, and refresh failures are caught instead of becoming unhandled rejections.
