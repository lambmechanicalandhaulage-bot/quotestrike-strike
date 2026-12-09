# Strike — QuoteStrike's daily autonomous operator

Strike is a Mistral Agents SDK agent that runs every morning (Adelaide time)
as QuoteStrike's operator. It works on its own within hard limits, and every
outgoing email waits for Michael's one click.

## What Strike does autonomously (every morning)

1. **Scans** the connected inbox for QuoteStrike activity: replies, bounces,
   autoreplies, opt-outs, signup notifications.
2. **Triage** — labels every thread `QS/Hot Lead`, `QS/Awaiting Reply`,
   `QS/Bounced`, `QS/Opt-out`, `QS/Review` or `QS/Done`.
3. **Chases** — prepares polite follow-up **drafts** for threads silent 7+
   days (max 5/day, never to bounced or opted-out threads).
4. **Responds to interest** — prepares reply drafts for every hot lead with
   the 15-minute intake questions (same rules as the launch kit).
5. **Tracks** — maintains the `QuoteStrike | Strike Ops Tracker` Google Doc
   as an append-only daily ledger (numbers, replies, drafts, escalations).
6. **Briefs** — ends with a short morning briefing: send-now items, drafts
   ready, chasers queued, watchlist, numbers.

## What Strike is built to never do

- **Send email.** The send tools are denied twice: by a permission policy
  (platform-level deny) and by instruction. Drafts only; Michael sends.
- **Touch money.** No bank/card/payment details are ever requested,
  received or stored. Payment topics escalate to Michael (QS/Review).
- **Promise prices or results.** The pilot is free; no fee terms exist.
- **Expose customer data.** Original quotes, prices and identities stay
  private, matching the second-quote service rules.
- **Chase opt-outs.** Once labelled `QS/Opt-out`, a thread is never
  contacted again. ACMA consent rules stay intact.

## Why drafting-only for now

Unattended commercial email in Australia must satisfy ACMA consent rules,
and QuoteStrike's own outreach ledger follows a consent-first, no-automated-
campaign discipline. Once a thread is two-way (the business or homeowner
replied first), you can revisit allowing replies to be sent automatically —
cold outreach should stay human-sent.

## Setup (one-time, ~20 minutes)

1. **Create a GitHub repository** for this project (private is fine), e.g.
   `quotestrike-strike`, and push these files. Vibe Code can push it for
   you if you create the empty repo and give its name.
2. **Mistral Studio → Connectors**: connect **Gmail** and **Google Drive**
   *on the workspace identity that will own the deployment*, signing in to
   Google as **quotestrike.au@gmail.com** for Gmail (the dedicated inbox —
   not the personal LM&H account) and to the Drive that holds the
   QuoteStrike folder. Because the agent's connectors use
   `run_as="deployment"`, this connection is what scheduled runs use.
3. **Mistral API key**: you need a key whose user has a workspace role with
   Workflows access (Developer or Workspace Contributor — an admin assigns
   it in the admin console). Set it yourself in your terminal:
   `mistral login --api-key`, or a `MISTRAL_API_KEY=` line in `.env`.
   Never paste the key into a chat.
4. **Deploy** from the project directory:
   ```
   mistral agents deploy
   ```
   Accept the generated Dockerfile, commit and push it, then deploy again.
   The agent registers as workflow `quotestrike-strike`.
5. **Schedule**: ask Vibe Code (or use Studio) to create the daily schedule:
   workflow `quotestrike-strike`, 08:30 Australia/Adelaide, every day,
   overlap policy `skip` so runs never stack.

## Day-to-day after go-live

- Each morning: open Gmail drafts, send the ones you approve (one click).
- Check `QuoteStrike | Strike Ops Tracker` for the ledger and escalations.
- To change Strike's behaviour, edit `main.py` instructions and redeploy.

## Files

- `main.py` — the agent: instructions (the operating procedure), connectors
  (Gmail + Google Drive, `run_as="deployment"`), permission policy.
- `pyproject.toml` — project metadata; entrypoint `main:agent`.
