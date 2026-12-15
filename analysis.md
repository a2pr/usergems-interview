# UserGems morning-email task: analysis

2026-12-15

## Core of the task

The task is a caching and incremental-sync problem under cost constraints, wrapped in an email. Three constraints drive the design:

1. **Don't re-fetch the calendar.** The API is sorted by last-changed, so sync incrementally from a per-user watermark.
2. **Don't re-pay for person data.** Cache enrichment for 30 days, shared across all reps, including "not found" results.
3. **Send once at 8am.** That needs idempotency, per-user failure isolation and a timezone answer.

The interviewers are looking for the ambiguities you spot, the trade-offs you name and a scope that fits 2 hours.

## Clarifying questions

Five questions change the design; the rest refine it.

**Ask first**

1. Is the calendar sorted ascending or descending by `changed`, and is there a `changed_since` filter? Early-stop pagination depends on it.
2. What does "12th Meeting" count? My read: all past meetings with that person across every UserGems rep, plus today's. That needs every rep's calendar, not just the recipient's.
3. 8am in which timezone? Event times carry none.
4. How are cancelled or deleted events signalled? They may never reappear in a "changed" feed.
5. What scale: 4 reps or thousands? It decides cron loop versus queue.

**Calendar API**

- Tentative or no-response attendees: only `accepted` and `rejected` exist.
- Are times UTC or local? Are recurring events expanded?
- Rate limits and error shapes (401 for an expired token, 429).

**Person API**

- Unknown email: 404 or empty body? I would cache the miss so it isn't billed again.
- Is data keyed globally by email? If so the cache is shared across reps.
- Bulk endpoint or rate limits? The samples have typos (`Al golia`, `stephan@usergems. com`): trim and lowercase defensively?

**Product semantics**

- Does a rejected invite count toward the meeting number?
- Is "Joining from UserGems" simply the rep's own email domain?
- Several external companies in one event: group by company?
- Skip internal-only meetings and all-day events? Send anything on a day with no meetings?

## Architecture and flow

A scheduler picks reps whose local time is 8:00, each job syncs only new calendar changes, reuses fresh person data, and writes one email row per rep per day.

```mermaid
flowchart LR
  S[Scheduler<br/>every 15 min] --> J[Per-user job<br/>local time is 8:00]
  J --> SY[Sync calendar<br/>stop at watermark]
  SY <--> CAL[/Calendar API<br/>10 events per page/]
  SY --> EV[(Events table<br/>upsert by event id)]
  EV --> D{Fresh 30d?}
  D -- no --> PA[/Person API<br/>paid per request/]
  PA --> PT[(Persons table<br/>incl. not found)]
  PT --> CC[Compute counts<br/>meeting history]
  D -- yes --> CC
  CC --> B[Build email<br/>JSON, then HTML]
  B --> EM[(Emails table<br/>unique user + day)]
```

Parallelograms are external APIs. The emails table is the idempotency guard.

## Database schema

Six Postgres tables; the unique constraints carry the sync and idempotency guarantees.

| Table | Key columns | Purpose |
| --- | --- | --- |
| users | id, email (unique), api_token, timezone, calendar_watermark | One row per rep; the watermark is the max `changed` seen |
| events | id, user_id, external_id, title, starts_at, ends_at, changed_at; unique (user_id, external_id) | Upsert target for the calendar sync |
| event_attendees | event_id, email, status (accepted or rejected); PK (event_id, email); index on email | Powers the Nth-meeting count |
| persons | email (PK), first_name, last_name, avatar, title, linkedin_url, company_id, not_found, fetched_at | Shared 30-day enrichment cache |
| companies | id, name (unique), linkedin_url, employees, fetched_at | Company header in the email |
| emails | id, user_id, send_date, payload (jsonb), html, status, sent_at (nullable); unique (user_id, send_date) | One email per rep per day |

## Key design decisions

- **Incremental sync.** Store `calendar_watermark` per user (max `changed` seen). Fetch pages until one holds an event with `changed <= watermark`. Upsert by `(user_id, external_id)`, so overlap and shifting pages are harmless. The first run is a full backfill, which the meeting counts need anyway.
- **Person cache.** A row is fresh when `fetched_at` is under 30 days old. Dedupe emails before calling, cache `not_found`, and share the cache across all reps.
- **Meeting count.** One query over `event_attendees` joined to `events`, grouped by the other internal rep, using the `email` index.
- **Idempotency.** `UNIQUE(user_id, send_date)` on `emails`: insert first, send second, set `sent_at` last. A retry or double scheduler tick cannot send twice.
- **Failure isolation.** One job per user. If a person lookup fails, render that attendee from the email address instead of skipping the email.
- **Pre-warm.** Sync and enrich around 7:30am so 8:00 is only render and send.
- **Secrets.** The PDF contains API keys; they go in env vars, never the repo.
- **Output.** The JSON payload is the contract (meetings, company, attendees with status, title, nth meeting, met-with). HTML is a small template over it.

## Scope cuts and risks

- **Cut for 2 hours:** real email sending, token refresh, any UI, multi-timezone logic if unanswered.
- **Defer:** a queue system. Cron plus a loop is enough at this scale; pg-boss or SQS is the upgrade path.
- **Test where bugs hide:** watermark early-stop, the 30-day TTL boundary, the Nth-meeting count.
- **Biggest risk:** the "Nth meeting" semantics. A wrong guess changes the data model, since it needs every rep's calendar.
- **Second risk:** polishing HTML at the expense of sync and caching, which is what they will probe.
- **AI agent output** is a draft: read the sync and idempotency logic yourself, as the follow-up interview will ask about it.
