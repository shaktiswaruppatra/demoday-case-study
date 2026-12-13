# Architecture

How Demo Day for Builders ([demoday.solutions](https://demoday.solutions)) is built, and why. Numbers like **(D046)** point to entries in the private decision log.

## The picture

```
 Browser ──► Next.js app on a VPS ──────────► Supabase Cloud
   │          pages + server actions,          Postgres + login
   │          Caddy (HTTPS) in front           rules live INSIDE the database
   │
   └── video file goes STRAIGHT to Mux ──► Mux processes, stores, streams, captions
                                              └─ signed webhook ──► app updates the demo

 Also: Resend (sign-in emails) · PostHog EU (analytics + errors) · nightly database backup
```

Three principles:

1. **The database is the guard**, not the UI.
2. **Video never touches the app server.**
3. **Everything that can be static is static**; only the personal parts are live.

## Five main flows

| Flow | What happens | Why it's built this way |
|---|---|---|
| **Sign in** | Email → magic link → a callback swaps a one-time code for a session cookie; a database trigger creates the profile | No passwords to leak. PKCE ties the link to the browser that asked for it (D006). |
| **Upload** | The browser checks type, size (≤ 200 MB) and length (≤ 2:00), asks the server for a Mux upload URL, then uploads in resumable chunks straight to Mux | The upload is tagged with the user's id at Mux and checked at submit, so nobody can attach someone else's video (D018). |
| **Video ready** | Signed Mux webhook → the app **re-reads the asset from Mux** and saves the real length and playback id; over 2:00 → auto-reject and delete | Never trust the message, ask the source. If a webhook is missed, the same sync runs when the founder or admin opens their page (D019). |
| **Moderation** | Admin approves, or rejects with 1 of 6 fixed reasons | Approve and reject are database functions that check admin rights inside the database (D038). A video that isn't ready or is over 2:00 can't be approved. |
| **Watching** | Feed and demo pages are cached; the upvote and feedback column streams in per viewer | Fast cached pages plus a small live part (D046, D060). Moderation clears the cache at once. |

## Security model

1. **Row-level security on every table**, plus **column grants**: a user can only write safe columns of their own rows. Status, counts, flags and video fields are server-only (D008).
2. **Admin rights checked inside the database** (D038). Who is an admin, banned, or opted in to email isn't readable by others (D065, D069).
3. **Rate limits in the database**: one shared limiter for sign-in, upload links and views, plus row limits per user (3 demos a day, 20 feedback answers an hour, 10 reports a day) that no client can skip (D070, D072).
4. **Never trust a header the client can write**: the per-IP sign-in limit reads only the header set by our own proxy (D073).
5. **Secrets only on the server**; the development database is reachable only through an SSH tunnel.
6. **Engagement rules in the database**: one upvote and one feedback per person per demo, not on your own demo, not when banned; a demo hides itself at 3 open reports (D056).

## Selected decisions

| Decision | Why | Trade-off |
|---|---|---|
| Next.js + Supabase | One codebase for pages and server logic; Postgres with auth and row security together | Newer framework version: the agent reads its bundled docs before using APIs |
| Mux for video, direct browser upload | No big files on my server; real duration, adaptive streaming, captions, player | Monthly cost grows with minutes watched |
| Spec-driven development (requirements → design → tasks → tests per criterion) | Every "done" is provable | More writing up front |
| Three test levels: logic, database rules, end-to-end | Fast feedback plus proof per criterion | Three tools to maintain |
| Production database on Supabase Cloud (free) + my own nightly backup, restore tested | No fixed costs before revenue; backups I control | Free-tier limits (see below) |
| Host the app on a VPS, deploy by script | Already paid for, full control | I run HTTPS, restarts and backups myself |
| Transcripts from Mux auto-captions, saved in the database | Gives each demo page real text for search engines and AI answers, free | English only; machine errors possible (labelled "auto-generated") |
| Structured data built by pure functions | Testable; every live demo page describes its video to search engines | Only marks up what's true (no "key moments", chapters are estimates) |

## Deploy and operations

- **Deploy:** one command ships only committed code: new release folder → switch → restart → health check. One command rolls back.
- **Backups:** nightly database dump kept 14 days. A dated restore test matched every table's row count.
- **Observability:** PostHog (EU) for page views, key events and server errors; no IP addresses kept.
- **Search:** Google Search Console and Bing Webmaster Tools verified; video sitemap submitted.

## What breaks first at scale (and the plan)

| Limit | Plan |
|---|---|
| One VPS = single point of failure | Managed hosting or a second node once traffic justifies it |
| Database free tier (500 MB, 50k monthly users) | Upgrade to the paid plan ($25/month) at the first paying customers |
| Sign-in email limit (30/hour) | Raise it in the auth settings before a big launch |
| Video cost grows with minutes watched | The player already loads only when in view; watch Mux usage weekly |
