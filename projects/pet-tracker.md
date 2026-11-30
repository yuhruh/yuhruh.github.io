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

A server-rendered Rails monolith with Hotwire. The same HTML serves desktop browsers, the installable
PWA and an Android app built on Hotwire Native, which gets a `:native` view variant. Background jobs,
caching and WebSocket pub/sub all run on PostgreSQL through Solid Queue, Solid Cache and Solid Cable.

### System architecture & data flow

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

## Engineering challenges

- **Who may do what.** Owners invite caregivers, who record care, and viewers, who only look, through
  an account or a personal read-only link. One household policy sits behind every permission check.
- **Everyone sees the same page.** A one-tap care log shows up live on everyone else's page through
  Turbo Streams, so everyone works from the same up-to-date page.
- **The right reminder at the right local time.** Care and weight reminders fire at each household's
  local time, by the channel each person picked, falling back from Android push to LINE to email.
- **Shopping sites that change without notice.** The scraper's selectors survive hashed class names
  that change on every redeploy. A changed layout is told apart from "no results" and raises an alert,
  requests are rate-limited and follow robots.txt, and tests run against saved HTML fixtures.
- **Unstructured to structured.** Gemini vision reads varied health-checkup photos, and its output is
  validated as ActiveRecord records before anything is saved.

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
- About 700 tests, 61 of them browser tests, with Brakeman, RuboCop and dependency audits in CI.
- Runs on web, as a PWA and as an Android app, in English, 繁體中文 and 日本語.
