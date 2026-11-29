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
<svg viewBox="0 0 760 270" role="img" aria-label="Architecture: web browsers, the PWA and a Hotwire Native Android app all load the same server-rendered Rails 8.1 app. Turbo Streams over Solid Cable push live updates. Solid Queue jobs send reminders through Firebase, LINE or email, run a monthly price check against BigGo and PChome, and make Google Drive backups. Gemini reads health-checkup photos. Everything is stored in PostgreSQL.">
  <defs><marker id="ah-pt" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path class="d-arrow" d="M0,0 L8,4 L0,8 z"/></marker></defs>
  <rect class="d-box" x="10" y="50" width="150" height="46" rx="8"/><text x="22" y="70">Browser · PWA</text><text class="d-muted" x="22" y="86">desktop and mobile</text>
  <rect class="d-box" x="10" y="150" width="150" height="46" rx="8"/><text x="22" y="170">Android app</text><text class="d-muted" x="22" y="186">Hotwire Native (Kotlin)</text>
  <rect class="d-core" x="230" y="30" width="270" height="210" rx="10"/>
  <text x="246" y="54">Rails 8.1 monolith</text>
  <text class="d-muted" x="246" y="72">same HTML for every client</text>
  <rect class="d-box" x="246" y="84" width="238" height="38" rx="6"/><text x="258" y="107">One household role policy</text>
  <rect class="d-box" x="246" y="130" width="238" height="38" rx="6"/><text x="258" y="153">Turbo Streams · Solid Queue</text>
  <rect class="d-box" x="246" y="176" width="238" height="38" rx="6"/><text x="258" y="199">PostgreSQL (no Redis)</text>
  <rect class="d-box" x="580" y="14" width="170" height="46" rx="8"/><text x="592" y="34">Reminders</text><text class="d-muted" x="592" y="50">Firebase → LINE → email</text>
  <rect class="d-box" x="580" y="76" width="170" height="46" rx="8"/><text x="592" y="96">Gemini vision</text><text class="d-muted" x="592" y="112">checkup photo → record</text>
  <rect class="d-box" x="580" y="138" width="170" height="46" rx="8"/><text x="592" y="158">BigGo · PChome</text><text class="d-muted" x="592" y="174">monthly price check</text>
  <rect class="d-box" x="580" y="200" width="170" height="46" rx="8"/><text x="592" y="220">Google Drive</text><text class="d-muted" x="592" y="236">daily backups</text>
  <path class="d-edge" d="M160 73 H228" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M160 173 H228" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M500 60 L578 37" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M500 105 L578 99" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M500 160 L578 161" marker-end="url(#ah-pt)"/>
  <path class="d-edge" d="M500 205 L578 223" marker-end="url(#ah-pt)"/>
</svg>
</div>

A server-rendered Rails monolith with Hotwire. The same HTML serves desktop browsers, the installable
PWA and an Android app built on Hotwire Native, which gets a `:native` view variant. Background jobs,
caching and WebSocket pub/sub all run on PostgreSQL through Solid Queue, Solid Cache and Solid Cable.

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
