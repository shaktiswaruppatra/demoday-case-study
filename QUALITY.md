# Quality: how "done" is proven

Demo Day for Builders ([demoday.solutions](https://demoday.solutions)) was built with an AI coding agent. That makes proof more important, not less: the agent writes code fast and sounds confident whether it's right or wrong.

## The loop

1. **Requirements** with numbered acceptance criteria, approved before any code. Example: *AC-9.4.3: a public demo page with a transcript shall show it under the video, closed by default and open on tap.*
2. **Design** (data, flows, risks), approved.
3. **Build**, one milestone at a time.
4. **Verify:** every criterion gets a test **named after it**, or a dated manual check (e.g. Google's Rich Results Test on the live site). A Verification table in each spec shows which test proves what.
5. **Full check before anything ships:** typecheck, lint, production build, logic tests, database tests, end-to-end tests on two browsers.

## The test setup

| Level | Tool | Count | Example |
|---|---|---|---|
| Logic | Vitest | 94 | Brand text on the site matches the approved wording exactly |
| Database rules | pgTAP | 156 | A browser can't write a demo's status, counts or transcript; a banned user can't upvote |
| End-to-end flows | Playwright | 76 × 2 browsers | Sign up, upload, approve, watch, upvote, give feedback, report, on desktop Chrome and iPhone Safari |
| Accessibility | axe | every page, light + dark | Contrast and labels (this led to deeper text colours to pass WCAG AA) |
| Visual | Screenshot comparison | key screens, desktop + phone | Catches accidental layout breaks |

## Six real problems caught before users

| Bug | How it was found | Fix | Lesson |
|---|---|---|---|
| **"Saved." but not saved.** A tick on the profile form made before the page finished loading was wiped when the page's scripts loaded. The page said "Saved."; the database kept the old value. | End-to-end test failed every time. Replaying the same database request by hand worked, which ruled out the database; logging what the server received showed the box wasn't in the form. | Lock the form until the page is ready. | A success message can lie: test the stored result, not the screen. |
| **One character broke the sitemap.** An `&` in a video thumbnail URL made the whole sitemap invalid XML, so Google would reject all of it. | Reading the actual output, then the framework's source: it doesn't escape those fields. | Escape them, plus a test that fails on any bare `&`. | Check the bytes you ship, not what the framework promises. |
| **"My demos" showed other people's demos.** Security rules make approved demos public, so a list relying only on them showed everyone's. | Caught during development, once approved demos became public. | Always filter "my" lists by owner too. | Access rules aren't product rules. |
| **A faked header could skip the sign-in limit.** | Found while designing the rate limits, before launch. | Trust only the header our own proxy sets. | Never trust what the client can write. |
| **Upload race.** A slower, older upload could finish after the user picked a new file and attach the wrong video. | Caught during development of the upload screen. | An attempt counter: only the latest upload wins. | Async means: think about order. |
| **The first restore test failed three times** (permissions, newer tables in the cloud, duplicate reference rows). | Actually restoring the backup, not just making it. | Fixed each in the restore script; now every table's row count matches. | A backup you haven't restored isn't a backup. |

## Working with an AI coding agent

- **Written rules for the agent** (security patterns, naming, "verify before done"), kept in the repo and read every session.
- **Read the framework's own docs first:** the agent's training data lags new framework versions.
- **Distrust green tests that pass for the wrong reason:** when something looks fine, check the database directly.
- **Log every decision** with its trade-off, so the next session (human or agent) doesn't re-argue it.
