# Demo Day for Builders: how I built it

**Demo Day for Builders: builders post a 2-minute demo in their own voice; others watch, upvote and give honest feedback.**

Live at **[demoday.solutions](https://demoday.solutions)** · Show, don't pitch.

> The product's source code is private because it's a live product. This repo is the engineering write-up: what I built, how, why, and how I proved it works.

---

## The problem

Most builders are great at building and shy about explaining. Launch sites reward polished marketing; long videos don't get watched. Demo Day for Builders asks for one thing: **a 2-minute demo of a real product, in your own voice**. Other builders watch, upvote and say whether the problem is clear and whether they'd use it.

**The 4 rules:** 2 minutes max · your own voice (no AI voiceover) · a real product on screen · camera optional.

## What I did

I built and run it solo, working with an AI coding agent (Claude Code) for the code. I owned everything around it:

- **Product:** spec, scope, the 4 rules, moderation policy, every screen's purpose.
- **Engineering decisions:** 89 decisions logged with the reason and the trade-off.
- **Quality:** every feature starts as acceptance criteria; every criterion has a test named after it.
- **Production:** hosting, HTTPS, deploys and rollbacks, backups with a tested restore, analytics, email.
- **Growth:** positioning, technical SEO (structured data, video sitemap, transcripts), search consoles, distribution plan.

## In numbers

| | |
|---|---|
| Idea → live | 2026-11-15 → 2026-12-09 |
| Milestones | 9, each with a written spec |
| Acceptance criteria | 184, each proven by a test or a dated manual check |
| Automated tests | 326: 94 logic · 156 database rules · 76 end-to-end flows (each on desktop Chrome **and** iPhone Safari) |
| Logged technical decisions | 89 |
| Fixed cost before traffic | about $25/month (a shared VPS) + the domain; everything else on free or pay-per-use plans |

## Stack

Next.js 16 (TypeScript) · Supabase (Postgres, auth, row-level security) · Mux (video upload, streaming, captions) · Resend (email) · PostHog (analytics + errors) · Caddy on a VPS · Playwright, Vitest, pgTAP for tests.

## Read more

- **[ARCHITECTURE.md](ARCHITECTURE.md):** the picture, the five main flows, the security model, key decisions and their trade-offs, what breaks first at scale.
- **[QUALITY.md](QUALITY.md):** how "done" is proven, the test setup, and six real bugs caught before users saw them.

## Three highlights

1. **The database is the guard.** Every table has row-level security and column-level grants. Status, counts and video fields can't be changed from a browser, even with a hand-crafted request. Admin actions are database functions that check admin rights themselves.
2. **Video never touches my server.** The browser uploads straight to Mux in resumable chunks; a signed webhook tells the app when the video is ready, and the app re-reads the truth from Mux instead of trusting the message.
3. **"Done" means proven.** A failing end-to-end test found that a profile form showed "Saved." without saving anything. Another check found one unescaped `&` that would have made Google reject the whole sitemap. Both were fixed before launch.

## About me

**Shakti Swarup Patra**: quality engineer turned product builder. 15 years making software reliable; now I ship whole products with AI and prove them with tests.

- LinkedIn: [linkedin.com/in/shakti-swarup-patra](https://www.linkedin.com/in/shakti-swarup-patra)
- X: [@ShaktiSPatra](https://x.com/ShaktiSPatra)
- Email: hello@demoday.solutions
