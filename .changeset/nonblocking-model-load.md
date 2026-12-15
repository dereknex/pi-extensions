---
"pi-sub2api-provider": patch
---

Stop blocking pi startup on `/models`: register providers from `models.json` or the cached model list first, and fetch uncached remote models in the background instead of awaiting them.
