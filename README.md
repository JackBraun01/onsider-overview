# Onsider: a job-search web app I founded and run

> **At a glance**
> - A live web app I founded and run, in private beta in the UK
> - Runs on Linux (Ubuntu), Docker, PostgreSQL, nginx and Cloudflare Tunnel
> - Per-user encryption, encrypted backups with tested restores, and scripted releases with a rehearsed rollback

## What it is

Onsider is a job-search assistant for people looking for work. It is in private beta in the UK.

- **One CV, ready for any job.** Bring in an old CV (PDF, Word or pasted text). Onsider reads it, shows you everything it found and asks you to check it before anything is kept. It flags dates that have passed and never changes your words without asking.
- **Tailor to a job, honestly.** Paste an advert and Onsider shows which requirements your CV already covers, with the evidence from your CV, and which are missing. Suggestions start unticked, and it never adds a skill you did not write.
- **Your own career email address.** Job alerts and replies from employers arrive in one inbox, sorted, and update your tracker.
- **A shareable profile and tracker.** A profile page you choose to share, plus a simple board for every application.

## Screenshots

*Taken from the v0.9.4 test build with a made-up person, "Sam Taylor". No real user data is shown.*

**1. Choosing your career email address**
![Choosing a career address](screenshots/1-career-address.png)

**2. Checking what Onsider read from your CV**
![Checking the imported CV](screenshots/2-cv-check.png)

**3. Before anything is kept: what was found and what changed, and why**
![Finish step: what Onsider changed](screenshots/3-what-changed.png)

**4. The CV editor with suggested fixes, most important first**
![CV editor and Fix panel](screenshots/4-cv-editor.png)

**5. The shareable profile, as an employer would see it**
![Public profile view](screenshots/5-profile.png)

## My role

I came up with the idea, designed the product and run it day to day. The code is written by AI coding agents that I direct and supervise: I set the brief, review every change, test each release by hand, approve it and deploy it. I also handle the server, security, backups and costs myself.

## How it runs

| Part | What I use |
|---|---|
| Server | Ubuntu Linux VPS in the UK |
| Containers | Docker and Docker Compose |
| Web server | nginx with a strict content security policy |
| Application | Node.js API |
| Database | PostgreSQL with row-level security |
| Network | Cloudflare Tunnel, so the server has no open inbound ports |
| Email | Cloudflare Email Routing and an Email Worker |
| AI | Anthropic Claude, behind a proxy with monthly and per-person spending caps |

## How user data is protected

- Each user's sensitive data is encrypted with their own key (AES-256-GCM); deleting an account destroys the key, so the data can't be read again.
- The data disk is encrypted (LUKS).
- Sign-in uses one-time email codes plus passkeys or an authenticator app for two-step verification.
- Nightly backups are encrypted and copied off the server, and I rehearse restoring them, so I know they work.
- Admin access to the server goes through its own separate protected tunnel, not the open internet.

## How releases work

Every release follows a written plan: a read-only check of the live server, a fresh backup and restore drill, a dry run, then the real deploy with health checks and a rehearsed rollback. Automated test suites run before anything is approved.

## Things I have had to fix

- **A false "success" message.** Testing showed a setup step could be marked done without the person doing it. I logged it with the other findings from a full walkthrough, and it is being fixed with an automated test so it cannot come back.
- **Runaway AI costs.** I measured the cost of each AI action, chose a cheaper model where the quality held, and added spending caps and alerts.
- **Browser caching.** Old files were staying in people's browsers after an update. Every file now gets a new name when it changes, so updates always show.

## Contact

Jack Braun, Dundee. [LinkedIn](https://linkedin.com/in/jackbraun-805724316) · [GitHub](https://github.com/JackBraun01)

*The application code is kept private for security. This page describes how it works without exposing anything sensitive.*
