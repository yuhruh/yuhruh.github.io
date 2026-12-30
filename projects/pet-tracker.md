---
layout: case_study
project: Pet Tracker
title: "Pet Tracker: one household, many caregivers"
description: >-
  A Rails 8.1 app on web, PWA and Android where owners, caregivers and viewers share one household,
  with live updates, reminders across channels, AI-read health records and a monthly price scraper.
permalink: /projects/pet-tracker/
---

## Problem

My cats' feeding log started as a spreadsheet: what they were served, how much was left, how eager
they were, and their weight. Once other people started helping with their care, a sheet couldn't say
who may record what, remind the right person at the right local time, or warn us before a food bag
ran out.

## Architecture

<div class="diagram">
<svg viewBox="0 0 760 366" role="img" aria-label="Simplified system architecture. Clients, a web browser or PWA and an Android app built on Hotwire Native, talk to the Rails backend over HTTPS and a WebSocket for live Turbo Streams updates. The Rails backend, Solid Queue and background jobs run in one Rails 8.1 app. The Rails backend reads and writes PostgreSQL, which serves the primary, cache, queue and cable roles, calls Gemini vision during the upload request, and enqueues jobs into Solid Queue, which polls PostgreSQL. Solid Queue runs background jobs, which call external APIs (BigGo, PChome, Google Drive) and send notifications through FCM, then LINE, then email.">
  <defs><marker id="ah-ps" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-arrow" d="M0,0 L8,4 L0,8 z"/></marker></defs>
  <text class="d-label" x="172" y="16">RAILS 8.1 APP</text>
  <rect class="d-boundary" x="168" y="24" width="212" height="262" rx="10"/>
  <rect class="d-box" x="10" y="40" width="112" height="62" rx="8"/><text x="22" y="60">Client</text><text class="d-muted" x="22" y="76">Web · PWA</text><text class="d-muted" x="22" y="90">Android app</text>
  <rect class="d-core" x="184" y="40" width="180" height="56" rx="8"/><text x="196" y="62">Rails backend</text><text class="d-muted" x="196" y="78">roles · Turbo Streams</text>
  <rect class="d-box" x="184" y="130" width="180" height="46" rx="8"/><text x="196" y="150">Solid Queue</text><text class="d-muted" x="196" y="166">local-time schedule</text>
  <rect class="d-box" x="184" y="210" width="180" height="62" rx="8"/><text x="196" y="230">Background jobs</text><text class="d-muted" x="196" y="246">reminders · price check</text><text class="d-muted" x="196" y="260">Drive backups</text>
  <rect class="d-box" x="560" y="40" width="190" height="62" rx="8"/><text x="572" y="60">PostgreSQL</text><text class="d-muted" x="572" y="76">primary · cache</text><text class="d-muted" x="572" y="90">queue · cable</text>
  <rect class="d-box" x="560" y="210" width="190" height="62" rx="8"/><text x="572" y="230">External APIs</text><text class="d-muted" x="572" y="246">Gemini vision · Drive</text><text class="d-muted" x="572" y="260">BigGo · PChome</text>
  <rect class="d-box" x="184" y="310" width="180" height="46" rx="8"/><text x="196" y="330">Notifications</text><text class="d-muted" x="196" y="346">FCM → LINE → email</text>
  <path class="d-edge" d="M124 68 H182" marker-start="url(#ah-ps)" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="128" y="62">HTTPS</text><text class="d-edge-label" x="128" y="84">+ WS</text>
  <path class="d-edge" d="M364 62 H558" marker-start="url(#ah-ps)" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="396" y="56">read / write</text>
  <path class="d-edge" d="M364 86 H520 V224 H558" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="528" y="190">Gemini, in request</text>
  <path class="d-edge" d="M274 96 V128" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="282" y="116">enqueue</text>
  <path class="d-edge" d="M364 153 H655 V104" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="396" y="147">polls for jobs</text>
  <path class="d-edge" d="M274 176 V208" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="282" y="196">runs</text>
  <path class="d-edge" d="M364 252 H558" marker-start="url(#ah-ps)" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="396" y="246">scrape · upload</text>
  <path class="d-edge" d="M274 272 V308" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="282" y="300">send</text>
  <path class="d-edge" d="M184 333 H66 V104" marker-end="url(#ah-ps)"/><text class="d-edge-label" x="76" y="326">notify</text>
</svg>
</div>
<p class="diagram-note">Gemini is called during the photo upload request; reminders, the price check and backups run as Solid Queue jobs.</p>

A server-rendered Rails monolith with Hotwire. The same HTML serves desktop browsers, the installable
PWA and an Android app built on Hotwire Native, which gets a `:native` view variant. Background jobs,
caching and WebSocket pub/sub all run on PostgreSQL through Solid Queue, Solid Cache and Solid Cable.

<details class="diagram-details">
<summary>Full data flow: clients → app → outside services</summary>
<div class="diagram">
<svg viewBox="0 0 760 300" role="img" aria-label="System architecture and data flow. Clients: web browsers and the PWA, and an Android app built on Hotwire Native, exchange HTML with one Rails 8.1 app on Puma, which uses Hotwire, one household role policy and Turbo Streams for live updates. Solid Queue runs reminders at each household's local time, the monthly price check and daily Drive backups. Everything is stored in one PostgreSQL instance that serves the primary, cache, queue and cable roles. Outside services: Gemini vision, called during the upload request; reminders through Firebase, then LINE, then email; BigGo and PChome for the monthly price check; and Google Drive for daily backups.">
  <defs><marker id="ah-pt" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="d-arrow" d="M0,0 L8,4 L0,8 z"/></marker></defs>
  <text class="d-label" x="10" y="14">CLIENTS</text>
  <text class="d-label" x="580" y="14">OUTSIDE SERVICES</text>
  <rect class="d-box" x="10" y="50" width="170" height="46" rx="8"/><text x="22" y="70">Browser · PWA</text><text class="d-muted" x="22" y="86">desktop and mobile</text>
  <rect class="d-box" x="10" y="146" width="170" height="46" rx="8"/><text x="22" y="166">Android app</text><text class="d-muted" x="22" y="182">Hotwire Native (Kotlin)</text>
  <rect class="d-core" x="226" y="24" width="308" height="194" rx="10"/>
  <text x="242" y="46">Rails 8.1 · Puma</text>
  <text class="d-muted" x="242" y="62">same HTML for web, PWA, Android</text>
  <rect class="d-box" x="242" y="74" width="68" height="26" rx="5"/><text x="251" y="91">Hotwire</text>
  <rect class="d-box" x="316" y="74" width="94" height="26" rx="5"/><text x="325" y="91">Role policy</text>
  <rect class="d-box" x="416" y="74" width="102" height="26" rx="5"/><text x="424" y="91">Turbo Streams</text>
  <rect class="d-box" x="242" y="114" width="276" height="90" rx="6"/>
  <text x="254" y="136">Solid Queue</text>
  <text class="d-muted" x="254" y="154">reminders at local time</text>
  <text class="d-muted" x="254" y="170">monthly price check</text>
  <text class="d-muted" x="254" y="186">daily Drive backups</text>
  <rect class="d-box" x="226" y="242" width="308" height="50" rx="8"/><text x="242" y="263">PostgreSQL · one instance</text><text class="d-muted" x="242" y="280">primary · cache · queue · cable</text>
  <rect class="d-box" x="580" y="24" width="170" height="44" rx="8"/><text x="592" y="43">Gemini vision</text><text class="d-muted" x="592" y="59">called in the request</text>
  <rect class="d-box" x="580" y="80" width="170" height="44" rx="8"/><text x="592" y="99">Reminders</text><text class="d-muted" x="592" y="115">FCM → LINE → email</text>
  <rect class="d-box" x="580" y="136" width="170" height="44" rx="8"/><text x="592" y="155">BigGo · PChome</text><text class="d-muted" x="592" y="171">monthly price check</text>
  <rect class="d-box" x="580" y="192" width="170" height="44" rx="8"/><text x="592" y="211">Google Drive</text><text class="d-muted" x="592" y="227">daily backups</text>
  <path class="d-edge" d="M182 73 H224" marker-start="url(#ah-pt)" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M182 169 H224" marker-start="url(#ah-pt)" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M380 220 V240" marker-start="url(#ah-pt)" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M536 46 H578" marker-start="url(#ah-pt)" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M534 102 H578" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M536 158 H578" marker-start="url(#ah-pt)" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M534 214 H578" marker-end="url(#ah-pt)"/>
</svg>
</div>
<p class="diagram-note">Arrows show data flow. Gemini is called during the photo upload request; reminders, the price check and backups run as Solid Queue jobs.</p>
</details>

## Engineering challenges

- **Who may do what.** Owners invite caregivers, who record care, and viewers, who only look, through
  an account or a personal read-only link. One household policy sits behind every permission check.
- **Everyone sees the same page.** A one-tap care log shows up live on everyone else's page through
  Turbo Streams, so everyone works from the same up-to-date page.
- **The right reminder at the right local time.** Care and weight reminders fire at each household's
  local time, by the channel each person picked, falling back from Android push to LINE to email.
- **A household that travels.** Meal times are stored in UTC, so moving the household's clock would
  change how every past meal reads. When the owner's device is on another clock, the app asks whether
  the pet is there too. Yes moves the time zone and city together and shifts the saved meals in one
  transaction, so each still reads the time that was typed, and Undo lasts 24 hours.
- **Live updates that don't interrupt.** A meal saved on one device appears on the others' open pages,
  which also catch up after a dropped connection or time in the background. An update waits while a
  field is half filled in or a menu is open.
- **Shopping sites that change without notice.** The scraper's selectors survive hashed class names
  that change on every redeploy. A changed layout is told apart from "no results" and raises an alert,
  requests are rate-limited and follow robots.txt, and tests run against saved HTML fixtures.
- **One great day shouldn't top the list.** Favorite foods were ranked by their latest best day, and
  the meal score was computed in three places. Now one model callback scores every meal, so the form,
  CSV import and JSON agree, and a migration rescored every stored feeding. A food's score is a
  recency-weighted average pulled toward the pet's usual score for its type, and a favorite has to
  beat that usual by a point. The same favorites pick which kibbles get a price check.
- **A log that reads on a phone.** The feeding log was a wide table with colored rows. It is now a
  day timeline: meals still missing their revisit times or leftover come first, each day shows its wet
  and dry grams, and editing a meal asks only for what's left to finish, with tap tiles and a live
  eaten bar. The rest of the app has since followed: a bottom tab bar on phones in place of the ☰
  menu, a Today page with what needs doing first, a card per vet visit, and food bags with a fill bar.
- **Unstructured to structured.** Gemini vision reads varied health-checkup photos into a form of 41
  values grouped by body system. It says how many it filled and outlines those boxes for the owner to
  check, and the result is validated as ActiveRecord records before anything is saved.
- **A public login on a live app.** The demo account's password is published, so one visitor could
  change it, delete the cat or sign everyone else out. A guard refuses those actions for the demo
  account only, while adding, editing and deleting single records still works. Each refused action
  stays on screen, greyed with a lock and "Not in the demo", in all three languages.

## Technical decisions

<div class="table-wrap" markdown="1">

| Decision | Why |
|---|---|
| A server-rendered monolith with Hotwire Native, not a separate mobile app | One codebase and one set of views for web, PWA and Android, maintained by one person. |
| Solid Queue, Cache and Cable on PostgreSQL | No Redis to run or pay for; one database to back up. |
| One role policy for every permission | Access rules live in one place instead of being repeated in each controller. |
| Polite, allow-listed scraping | Only two allow-listed sites, rate-limited, following robots.txt, with an alert when a page layout changes. |
| Validate AI output before saving | Gemini's output becomes validated ActiveRecord records, so a bad read is rejected instead of stored. |

</div>

The full system design, including the security review and its open items, is in the repo's
[architecture document](https://github.com/yuhruh/Pet_Feeding_Tracker_v4/blob/main/ARCHITECTURE.md).

## Results

- In daily use by my household.
- About 1,040 tests, 107 of them browser tests, with Brakeman, RuboCop and dependency audits in CI.
- Runs on web, as a PWA and as an Android app, in English, 繁體中文 and 日本語.
