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
<svg viewBox="0 0 760 366" role="img" aria-label="Simplified system architecture. The client, a PWA, talks HTTPS to the Rails backend. The Rails backend, Solid Queue and the background jobs all run in one Puma process on Railway. The Rails backend reads and writes PostgreSQL and enqueues jobs into Solid Queue, which polls PostgreSQL, where its queue tables live. Solid Queue runs background jobs, which call external APIs (Gmail, the utility gas site, Google Drive) and send Web Push notifications to the client.">
  <defs><marker id="ah-hs" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-arrow" d="M0,0 L8,4 L0,8 z"/></marker></defs>
  <text class="d-label" x="172" y="16">RAILWAY · ONE PUMA PROCESS</text>
  <rect class="d-boundary" x="168" y="24" width="212" height="262" rx="10"/>
  <rect class="d-box" x="10" y="40" width="112" height="56" rx="8"/><text x="22" y="62">Client</text><text class="d-muted" x="22" y="78">PWA · Hotwire</text>
  <rect class="d-core" x="184" y="40" width="180" height="56" rx="8"/><text x="196" y="62">Rails backend</text><text class="d-muted" x="196" y="78">auth · bill matching</text>
  <rect class="d-box" x="184" y="130" width="180" height="46" rx="8"/><text x="196" y="150">Solid Queue</text><text class="d-muted" x="196" y="166">recurring schedule</text>
  <rect class="d-box" x="184" y="210" width="180" height="62" rx="8"/><text x="196" y="230">Background jobs</text><text class="d-muted" x="196" y="246">gas sync · mail poll</text><text class="d-muted" x="196" y="260">digests · backups</text>
  <rect class="d-box" x="560" y="40" width="190" height="56" rx="8"/><text x="572" y="62">PostgreSQL</text><text class="d-muted" x="572" y="78">app data + queue tables</text>
  <rect class="d-box" x="560" y="210" width="190" height="62" rx="8"/><text x="572" y="230">External APIs</text><text class="d-muted" x="572" y="246">Gmail · gas site</text><text class="d-muted" x="572" y="260">Google Drive</text>
  <rect class="d-box" x="184" y="310" width="180" height="46" rx="8"/><text x="196" y="330">Web Push</text><text class="d-muted" x="196" y="346">digest · alerts (+ email)</text>
  <path class="d-edge" d="M124 68 H182" marker-start="url(#ah-hs)" marker-end="url(#ah-hs)"/><text class="d-edge-label" x="128" y="62">HTTPS</text>
  <path class="d-edge" d="M364 68 H558" marker-start="url(#ah-hs)" marker-end="url(#ah-hs)"/><text class="d-edge-label" x="396" y="62">read / write</text>
  <path class="d-edge" d="M274 96 V128" marker-end="url(#ah-hs)"/><text class="d-edge-label" x="282" y="116">enqueue</text>
  <path class="d-edge" d="M364 153 H655 V98" marker-end="url(#ah-hs)"/><text class="d-edge-label" x="396" y="147">polls for jobs</text>
  <path class="d-edge" d="M274 176 V208" marker-end="url(#ah-hs)"/><text class="d-edge-label" x="282" y="196">runs</text>
  <path class="d-edge" d="M364 241 H558" marker-start="url(#ah-hs)" marker-end="url(#ah-hs)"/><text class="d-edge-label" x="396" y="235">fetch · upload</text>
  <path class="d-edge" d="M274 272 V308" marker-end="url(#ah-hs)"/><text class="d-edge-label" x="282" y="300">send</text>
  <path class="d-edge" d="M184 333 H66 V98" marker-end="url(#ah-hs)"/><text class="d-edge-label" x="76" y="326">notify phone</text>
</svg>
</div>
<p class="diagram-note">The dashed box is one Puma process; PostgreSQL runs as its own service.</p>

One Rails 8.1 monolith on Railway with one PostgreSQL database. Solid Queue runs inside Puma, and its
tables live in the same database, so there is no Redis and no separate worker service to run.

<details class="diagram-details">
<summary>Full data flow: inputs → app → outputs</summary>
<div class="diagram">
<svg viewBox="0 0 760 286" role="img" aria-label="System architecture and data flow. Input sources: the utility gas site, pulled by a daily job; the Gmail API, polled for signed e-bills; and manual barcode, QR, PDF or CSV entry. All feed one Rails 8.1 app running in a single Puma process on Railway, which holds the business logic, validation, bill matching and authentication, uses Hotwire, Web Push and API integrations, and runs Solid Queue inside Puma for background jobs and the recurring schedule. The app reads and writes one PostgreSQL database that also holds the Solid Queue tables. Outputs and operations: Web Push digests and owner alerts, email digests and restock alerts, and backups as an encrypted dump plus Google Drive.">
  <defs><marker id="ah-ht" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-arrow" d="M0,0 L8,4 L0,8 z"/></marker></defs>
  <text class="d-label" x="10" y="14">INPUT SOURCES</text>
  <text class="d-label" x="580" y="14">OUTPUTS &amp; OPERATIONS</text>
  <rect class="d-box" x="10" y="30" width="170" height="46" rx="8"/><text x="22" y="50">Utility gas site</text><text class="d-muted" x="22" y="66">pulled by a daily job</text>
  <rect class="d-box" x="10" y="96" width="170" height="46" rx="8"/><text x="22" y="116">Gmail API</text><text class="d-muted" x="22" y="132">signed e-bills, polled</text>
  <rect class="d-box" x="10" y="162" width="170" height="46" rx="8"/><text x="22" y="182">Manual entry</text><text class="d-muted" x="22" y="198">barcode · QR · PDF · CSV</text>
  <rect class="d-core" x="226" y="24" width="308" height="184" rx="10"/>
  <text x="242" y="46">Rails 8.1 · one Puma process</text>
  <text class="d-muted" x="242" y="62">bill matching · validation · auth</text>
  <rect class="d-box" x="242" y="74" width="68" height="26" rx="5"/><text x="251" y="91">Hotwire</text>
  <rect class="d-box" x="316" y="74" width="76" height="26" rx="5"/><text x="325" y="91">Web Push</text>
  <rect class="d-box" x="398" y="74" width="120" height="26" rx="5"/><text x="404" y="91">API integrations</text>
  <rect class="d-box" x="242" y="114" width="276" height="80" rx="6"/>
  <text x="254" y="136">Solid Queue (inside Puma)</text>
  <text class="d-muted" x="254" y="153">background jobs · recurring schedule</text>
  <text class="d-muted" x="254" y="169">gas sync · mail poll · digests</text>
  <text class="d-muted" x="254" y="185">backups · restock alerts</text>
  <rect class="d-box" x="226" y="232" width="308" height="46" rx="8"/><text x="242" y="252">PostgreSQL · one database</text><text class="d-muted" x="242" y="268">app data + Solid Queue tables</text>
  <rect class="d-box" x="580" y="30" width="170" height="46" rx="8"/><text x="592" y="50">Web Push</text><text class="d-muted" x="592" y="66">digest · owner alerts</text>
  <rect class="d-box" x="580" y="96" width="170" height="46" rx="8"/><text x="592" y="116">Email</text><text class="d-muted" x="592" y="132">digest · restock alerts</text>
  <rect class="d-box" x="580" y="162" width="170" height="46" rx="8"/><text x="592" y="182">Backups</text><text class="d-muted" x="592" y="198">encrypted dump · Drive</text>
  <path class="d-edge" d="M180 53 H224" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M180 119 H224" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M180 185 H224" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M380 210 V230" marker-start="url(#ah-ht)" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M534 53 H578" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M534 119 H578" marker-end="url(#ah-ht)"/>
  <path class="d-edge" d="M534 185 H578" marker-end="url(#ah-ht)"/>
</svg>
</div>
<p class="diagram-note">Arrows show data flow. Solid Queue runs inside the Puma process; it is not a separate service.</p>
</details>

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
- **Phones that could never turn push on.** Newer Android Chrome subscribes through a new Google push
  address, and my own allowlist of push services refused it, so those members only saw "try again" and
  their reminders failed as "no device". The allowlist now takes the new address, and a refusal is
  reported to me, explained to the member as not their settings, and shown to the ledger's owner.
- **Usage numbers without storing who.** To see which features get used, nightly SQL builds a small
  star schema in the same PostgreSQL database. It stores no IP addresses and holds people and
  households only by a hashed key. Bots, including ones posing as desktop Chrome, are counted apart,
  and raw visits are deleted after 90 days.
- **Backups that actually restore.** A pre-launch check found the image's `pg_dump` (15) couldn't
  dump Railway's PostgreSQL 18, so the backup job would have failed. The Dockerfile now pins the
  client to the server's major version.
- **A public login on a live app.** The demo account's password is published, so anyone could change
  it or delete the household and lock the next visitor out. A guard refuses those actions for the
  demo account only, and each one stays on screen, greyed with a lock and "Not in the demo", so
  visitors still see every feature. Its address takes no mail, so email and push are off for it.
- **Fuel economy from partial data.** km/L only means something between two full tanks, so a
  top-up's litres are carried into the next full tank, and a fill-up marked as following a missed one
  starts a new run instead of inventing a number. A scanned gas-station e-invoice gives litres and
  price, but the parser drops negative lines, so the discount is recovered as the item amounts minus
  the invoice total.
- **Importing another app's backup.** Years of old fill-ups come from a Scooter Helper backup, a
  SQLite file from someone's phone. It is opened read-only with its schema untrusted and only two
  tables read. Before anything is saved, a check lists repeats, fill-ups that look like one already
  logged, odometers going backwards and likely top-ups, and the whole import can be undone until one
  of its fill-ups is edited. Tests build a made-up backup at run time.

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
- About 1,240 tests, 97 of them browser tests, with Brakeman, RuboCop and dependency audits in CI.
- Encrypted weekly database backups plus scheduled Google Drive backups, and security-scan findings fixed as
  they come in.
