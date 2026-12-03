# The Scenture: publishing queue

Posts for @thescenture, published by a cloud routine via the official Instagram Graph API.

- `posts/YYYY-MM-DD/queue.json`: the day's items (carousel, image, reel, story) with files and captions.
- `posts/YYYY-MM-DD/POST-THIS.txt`: human instructions, including sticker stories to post by hand.
- `approvals/YYYY-MM-DD.txt`: **NEIN** by default. Change it to **JA** to allow that day to post. Nothing posts without JA.
- `plan/schedule.txt`: overview of all days (and the original planned date).

Status values: `ready` (auto-post after JA), `manual` (post by hand), `held` (never auto-posted), `posted`, `failed`.
