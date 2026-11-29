---
layout: case_study
project: Household Tracker
title: "Household Tracker: bills that fill themselves in"
description: >-
  A Rails 8.1 app that pulls bills in from a utility site and signed e-bill emails, adds each one
  exactly once, and reminds every family member once a day.
permalink: /projects/household-tracker/
---

## Problem

My family tracked bills and household supplies in a shared Google Sheet. Bills were entered late or
twice, nobody knew what was due this week, and supplies ran out without warning. I wanted the bills to
arrive on their own and a reminder that each person actually sees.

## Architecture

<div class="diagram">
<svg viewBox="0 0 760 250" role="img" aria-label="Architecture: a utility gas site, the Gmail API, and barcodes, PDFs and CSV files feed a Rails 8.1 app on Railway with Solid Queue jobs and PostgreSQL. The app sends daily digests by Web Push, email and in-app inbox, sends restock alerts, and makes encrypted and Google Drive backups.">
  <defs><marker id="ah-ht" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path class="d-arrow" d="M0,0 L8,4 L0,8 z"/></marker></defs>
  <rect class="d-box" x="10" y="30" width="150" height="46" rx="8"/><text x="22" y="50">Utility gas site</text><text class="d-muted" x="22" y="66">daily sync job</text>
  <rect class="d-box" x="10" y="98" width="150" height="46" rx="8"/><text x="22" y="118">Gmail API</text><text class="d-muted" x="22" y="134">signed e-bills only</text>
  <rect class="d-box" x="10" y="166" width="150" height="46" rx="8"/><text x="22" y="186">Barcodes · PDFs</text><text class="d-muted" x="22" y="202">e-invoice QR, CSV</text>
  <rect class="d-core" x="230" y="44" width="250" height="154" rx="10"/>
  <text x="246" y="68">Rails 8.1 on Railway</text>
  <text class="d-muted" x="246" y="88">Hotwire UI · PWA</text>
  <rect class="d-box" x="246" y="102" width="218" height="38" rx="6"/><text x="258" y="125">Solid Queue (inside Puma)</text>
  <rect class="d-box" x="246" y="148" width="218" height="38" rx="6"/><text x="258" y="171">PostgreSQL · unique-index locks</text>
  <rect class="d-box" x="560" y="30" width="190" height="46" rx="8"/><text x="572" y="50">Daily digest</text><text class="d-muted" x="572" y="66">Web Push · email · inbox</text>
  <rect class="d-box" x="560" y="98" width="190" height="46" rx="8"/><text x="572" y="118">Restock alerts</text><text class="d-muted" x="572" y="134">run-out forecasts</text>
  <rect class="d-box" x="560" y="166" width="190" height="46" rx="8"/><text x="572" y="186">Backups</text><text class="d-muted" x="572" y="202">encrypted + Google Drive</text>
  <path class="d-edge" d="M160 53 H228" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M160 121 H228" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M160 189 H228" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M480 80 L558 53" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M480 121 H558" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M480 167 L558 189" marker-end="url(#ah-ht)"/>
</svg>
</div>

One Rails 8.1 monolith on Railway with one PostgreSQL database. Solid Queue runs inside Puma, and its
tables live in the same database, so there is no Redis and no separate worker service to run.

## Engineering challenges

- **The same bill from three sources.** A bill can arrive from the daily gas sync, a forwarded e-bill
  email, or a manual barcode scan. It has to land once, in the right billing period, and be marked
  paid when the company says so.
- **A job that runs twice.** Each member must still get exactly one digest a day, in their own time
  zone. Unique indexes act as locks, and a push only counts as delivered once the phone confirms it.
  I wrote this up in [One reminder a day, even when the job runs twice](/notes/one-reminder-a-day/).
- **Push on a closed Android app, overnight.** Before building on Web Push, I measured it on a real
  phone with the app closed, the screen off and battery saver on. Receipts ranged from half a second
  to 112 minutes; an overnight retest in deep Doze arrived in 4.4 minutes, which is fine for a daily
  digest.
- **Backups that actually restore.** A pre-launch check found the image's `pg_dump` (15) couldn't
  dump Railway's PostgreSQL 18, so the backup job would have failed. The Dockerfile now pins the
  client to the server's major version.

## Technical decisions

Each decision is written up as an ADR in the repo.

<div class="table-wrap" markdown="1">

| ADR | Decision | Why |
|---|---|---|
| 0001 | Rails 8.1 + one PostgreSQL on Railway, Solid Queue inside Puma | One deployable for one maintainer, no Redis. Expo + Supabase and an Expo app + Rails API were considered. |
| 0002 | PWA with Web Push instead of native apps | A native shell carried the largest security surface (PKCE handoff, App Links, cookie injection) for only the Android members. |
| 0003 | Measure Web Push before relying on it | A spike page records when the push service accepted each push and when the phone confirmed it. |
| 0004 | Photos on a Railway volume, served through a membership check | Sanitized before attach; no public storage routes. An S3 mirror is the migration path if needed. |
| 0005 | Verify ten outside-service assumptions before building | Caught the `pg_dump` mismatch; Google re-auth didn't behave as documented, so it became an emailed 6-digit code. |
| 0006 | Add-only Google Drive backup with the narrowest scope | `drive.file` only, its own OAuth client, an encrypted refresh token, and nothing ever deleted from Drive. |

</div>

## Results

- Replaced the family sheet and is in daily use.
- About 740 tests, with Brakeman, RuboCop and dependency audits in CI.
- Encrypted weekly database backups plus a Google Drive backup, and security-scan findings fixed as
  they come in.
