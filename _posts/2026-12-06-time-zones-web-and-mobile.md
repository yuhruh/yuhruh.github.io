---
layout: post
permalink: /notes/time-zones-web-and-mobile/
title: "What I learned debugging time-zone issues across web and mobile"
description: >-
  Six time-zone bugs from Pet Tracker, a Rails app used in the browser and in an Android app:
  9am reminders arriving at 5pm, a list sorted by UTC, an hour lost to daylight saving time, SQL built
  from a time zone, and a sign-in that dropped the phone's zone on its way through Chrome.
tags: [Rails, PostgreSQL, Time zones, Hotwire Native]
---

Pet Tracker logs my cats' meals, weight and care. The same server-rendered pages run in a browser,
as a PWA and inside an Android app (a Hotwire Native WebView). The people using it are in Taiwan and
Japan. The server runs in UTC.

That gap is eight or nine hours, and most of the bugs below came from it. Each time, two clocks
disagreed about what "now" or "today" meant, and the code quietly used the wrong one.

## 1. The server's clock is nobody's clock

The weight reminder was scheduled `every day at 9am`. Solid Queue reads that in the server's time
zone, and `config.time_zone` was never set, so 9am meant 9am UTC: 5pm in Taipei, 6pm in Tokyo.

The day count had the same problem. The job used `Date.current`, which is the UTC date, while the
dates it compared against were the dates people typed on their own phones. Between midnight and 8am
in Taipei, the server was still on yesterday, so "14 days since the last weighing" could land a day
off.

Changing `config.time_zone` wouldn't fix it: there's more than one user, and they aren't all in
the same zone. The fix was to stop scheduling in local time at all. The job now runs **every hour**,
and for each person it works out their own clock before deciding anything:

```ruby
def deliver
  local = @now.in_time_zone(ActiveSupport::TimeZone[@user.timezone.to_s] || ActiveSupport::TimeZone["UTC"])
  return unless SEND_HOURS.cover?(local.hour)   # 9:00–20:59 on their clock
  # ...
  today = local.to_date                         # their date, not the server's
```

The schedule stays in UTC, where the server can't get it wrong. "Is it 9am yet?" and "what's
today?" are always asked about a person. A unique key per pet and 14-day period makes sure the
hourly runs send each reminder only once.

The test that pins it down picks the hour where the two dates disagree:

```ruby
test "days are counted in the owner's time zone, not UTC" do
  @user.update!(timezone: "America/Los_Angeles")
  # ...
  # 8pm on day 13 in Los Angeles is already day 14 in UTC.
  assert_nil run_at(los_angeles.local(2026, 10, 14, 20))
  assert_equal "email", run_at(los_angeles.local(2026, 10, 15, 9, 10))
end
```

## 2. A time of day without a date

Each feeding has a `date` and a `feed_time`. Rails stores a `time` column as a time on the
placeholder date **2000-01-01**, in UTC, and converts it to the user's zone for display. That looks
fine on screen. It breaks when you sort.

For someone in Taipei, a 00:20 feeding is stored as 16:20 UTC and a 09:25 feeding as 01:25 UTC.
Ordering by `feed_time DESC` put the 00:20 feeding *above* the 09:25 one on the same day. The list
was sorted correctly, just by a clock nobody was looking at.

There had been an earlier attempt to fix this on PostgreSQL. The sort key was
`date DESC, feed_time DESC, (feed_time AT TIME ZONE ...) DESC`. The local-time key came *after*
the UTC key, and two feedings almost never share a UTC time, so it never broke a tie. It looked
like a fix and changed nothing. A test with two feedings either side of UTC midnight would have
caught it at once.

The obvious repair, sorting by `AT TIME ZONE` alone, has a subtler bug: **daylight saving time**.
PostgreSQL converts a bare `time` with the zone's offset *today*. Rails converted it with the
offset on 2000-01-01, which was winter. I checked it in a console:

```text
zone                offset on 2000-01-01   offset on 2026-07-01
Asia/Taipei         +8h                    +8h
Europe/Berlin       +1h                    +2h
America/New_York    −5h                    −4h
```

A Berliner who types 09:00 has it stored as 08:00 UTC. In summer, `AT TIME ZONE` would turn that
back into 10:00, so the sort order wouldn't match the time on the screen for half the year. Taiwan
has no DST, so I'd never have seen this myself.

The fix asks Rails for the exact offset it uses for display and hands the database an integer:

```ruby
# UTC offset, in seconds, that the app uses to display feed_time in this zone.
# Rails stores time columns on 2000-01-01 and converts them with that date's
# offset, so the same offset is used here. Unknown zones fall back to UTC.
def self.feed_time_offset(timezone)
  zone = ActiveSupport::TimeZone[timezone.to_s] || ActiveSupport::TimeZone["UTC"]
  Time.utc(2000, 1, 1).in_time_zone(zone).utc_offset
end

def self.local_feed_time_sql(timezone)
  offset = Integer(feed_time_offset(timezone))
  if connection_db_config.adapter.start_with?("sqlite")
    format("time(feed_time, '%+d seconds')", offset)
  else
    "(feed_time + INTERVAL '#{offset} seconds')"
  end
end
```

Adding seconds to a `time` wraps past midnight in both databases, so negative zones and half-hour
zones like India's work too. The same offset drives the feeding list, the public share page and
the "first time this food was served" marker, and later the food-bag stock calculation reused it,
so they all agree on the order of a day's feedings.

For newer features I avoided the problem entirely. A care event (fed, litter, water, meds) has a
single `occurred_at` timestamp in UTC, and it's converted only when shown. A time of day without a
date has no time zone that's right all year, so I don't store new data that way.

## 3. A time zone is user input

Until September 2026, the PostgreSQL version of that sort key looked like this:

```ruby
# Before: the user's time zone text goes straight into the SQL
"... date DESC, feed_time DESC, (feed_time AT TIME ZONE 'UTC' AT TIME ZONE '#{Current.user.timezone}') DESC"
```

The time zone came from a free-text profile field that was only checked for presence on sign-up.
That's SQL injection, and it hid behind the idea that a time zone is "configuration", not input.

There are two fixes, and either one alone would have been enough:

- **Validate it.** `User` rejects any zone `ActiveSupport::TimeZone[...]` can't resolve, whenever it
  changes, not only when the account is created.
- **Keep it out of SQL.** The integer offset above means the zone's name never reaches the query
  string. `Integer(...)` raises if anything else ever sneaks in.

The controller today still builds the sort with `#{...}`, but what it inserts is no longer the user's
text:

```ruby
# After: only the SQL that local_feed_time_sql builds from an integer offset
order_sql = "CASE WHEN come_back_to_eat = '' OR left_amount IS NULL THEN 0 ELSE 1 END ASC, " \
            "date DESC, #{Tracker.local_feed_time_sql(Current.user.timezone)} DESC"
```

For a user in Taipei, that inserts `(feed_time + INTERVAL '28800 seconds')` on PostgreSQL. Whatever
is stored as the time zone, the query only ever sees a number.

## 4. Where does the phone's zone come from?

The app never asks people for their time zone. The sign-up page reads it from the browser:

```js
this.tzTarget.value = Intl.DateTimeFormat().resolvedOptions().timeZone;
```

The Android app is a WebView showing the same pages, so the same line reads the phone's zone there
too. One code path covers browser, PWA and app. That's a real benefit of serving one set of pages to
every client.

It got harder with Google sign-in. Google won't show its sign-in page inside a WebView, so the app
runs the whole provider sign-in in a Chrome Custom Tab and brings it back into the app with a
one-time code. Chrome doesn't share the WebView's cookies or session. On the website, the sign-in
button adds the zone to the address it posts to, with the session as a fallback. The app's sign-in
starts on a new page that opens in Chrome, and that page didn't add it, while the session
fallback was back in the WebView. The callback in Chrome had no zone for a new account, and a time
zone is required to create one. I found this while testing on a Pixel, not in the test suite.

OmniAuth keeps the query string of the request that starts sign-in, so the Chrome start page
(running on the same phone, so `Intl` reports the same zone) now puts it there, as the website does:

```js
// OmniAuth keeps the start's query string, so the time zone goes there.
form.addEventListener("submit", () => {
  const action = new URL(form.action);
  action.searchParams.set("timezone", Intl.DateTimeFormat().resolvedOptions().timeZone);
  form.action = action.toString();
});
```

```ruby
user_timezone = request.env.dig("omniauth.params", "timezone") || session[:timezone]
```

The general lesson: when a flow crosses from a WebView into the system browser and back, nothing in
the session comes with it. Anything the end of the flow needs has to travel in the URL or a signed
value.

## 5. Whose "today"?

Households changed the question from *what time is it* to *whose time is it*. An owner, a
caregiver and a viewer can each have their own zone. I settled on two rules:

- **A household's day uses the owner's zone.** "Has anyone fed the cats today?" has to mean the same
  thing for everyone looking at the Today page, and the feeding log already used the owner's zone.
- **Reminders wait for 9am in each person's own zone.** The *due date* is the household's, but
  *when to bother someone* is theirs.

Even with everyone in one zone, midnight caused trouble. The Today page lists recent care taps
("Mom fed Aji", "litter cleaned"), and a caregiver may change or delete their own record for 24
hours, for example to fix a wrong tap. But the list showed only records from *today*:

1. At 23:50, Mom taps "fed" by mistake.
2. At 00:00 a new day starts. The record is no longer "today", so it drops off the page.
3. The next morning she wants to delete it. She's still inside her 24 hours, but there's nothing
   on the page to tap.

The rule said "24 hours" and the page said "today", and the two didn't match. The timeline now shows
the **last 24 hours**, so in the morning the mistake is still there, labelled "yesterday 23:50".
The summary rows at the top ("Fed 08:12 by Mom", "Not fed yet today") still mean today, because
"has the cat eaten today?" really is a calendar-day question. "Today" resets at midnight; "the last
24 hours" never does. They answer different questions, so each screen should pick the one its users
mean.

Exports had a plainer version of the same blind spot. You can download a cat's feedings as a CSV,
and the daily backups use the same file. It wrote `feed_time` exactly as stored, in UTC. For someone
in Taipei (UTC+8):

<div class="table-wrap" markdown="1">

| Meal      | In the app | In the CSV |
| --------- | ---------- | ---------- |
| Breakfast | 08:00      | 00:00      |
| Dinner    | 19:30      | 11:30      |

</div>

Every row was eight hours off from what the app showed. The export now takes the user's zone and
writes the same times you see on screen. If you open your backup and it says the cat ate at
midnight, you can't trust it without doing time-zone math in your head, and a backup you can't read
at a glance isn't much of a backup.

## 6. Tests that only fail before 8am

I live in Taipei, CI runs in UTC, and the tests didn't always say which one they meant.

A browser test for the kibble price page created "today's" price check with `Date.current`. The
page showed the **owner's** today. For eight hours a day, between midnight and 8am Taipei time,
those were different dates and the test failed. The rest of the day it passed. The fix was to make
the test ask the same question the page asks:

```ruby
# The page's "today" is the owner's (Asia/Taipei), not the test server's UTC.
def owners_today = Time.current.in_time_zone(@user.timezone).to_date
```

A CSV test went the other way: it parsed times with the machine's local zone, so it passed on my
laptop and could fail on a machine in another zone. It now builds them with `Time.utc(...)`.

The reminder tests now name the zone and the minute every time, and they deliberately pick the
edges: 8:59 and 9:00, 21:00, and the hour where the local and UTC dates disagree.

```ruby
def at(date, hour = 9, minute = 10) = TAIPEI.local(date.year, date.month, date.day, hour, minute)

assert_nil run_at(at(@weighed_on + 14, 8, 59))
assert_equal "email", run_at(at(@weighed_on + 14, 9, 0))
```

## What I'd take to any project

- **Store instants, not wall-clock pieces.** One UTC timestamp, converted at the edge. A date and a
  time of day stored apart need a zone and a date to make sense again, and they'll get the wrong one.
  ([§2](#2-a-time-of-day-without-a-date))
- **Schedule in UTC, decide in local time.** Run often and ask each person's clock, instead of
  trying to fire at "9am" on a server that has no idea whose 9am you mean.
  ([§1](#1-the-servers-clock-is-nobodys-clock))
- **Name the zone in every "today".** `Date.current` in a multi-user app is a question without a
  subject. Write whose today it is.
  ([§1](#1-the-servers-clock-is-nobodys-clock), [§5](#5-whose-today), [§6](#6-tests-that-only-fail-before-8am))
- **Use one conversion everywhere.** Display, sorting, exports and stock counts should all go through
  the same offset, or they'll disagree in exactly the zones you don't live in.
  ([§2](#2-a-time-of-day-without-a-date), [§5](#5-whose-today))
- **Treat time zones as input.** Validate them, and keep them out of SQL strings.
  ([§3](#3-a-time-zone-is-user-input))
- **Carry context explicitly across WebView ↔ browser hops.** Sessions and cookies don't cross.
  ([§4](#4-where-does-the-phones-zone-come-from))
- **Test at the edges, in a zone that isn't yours.** Two records either side of UTC midnight, a zone
  with daylight saving time, and a date where local and UTC disagree.
  ([§2](#2-a-time-of-day-without-a-date), [§6](#6-tests-that-only-fail-before-8am))

The code is in the [Pet Tracker repository](https://github.com/yuhruh/Pet_Feeding_Tracker_v4), and
its [architecture document](https://github.com/yuhruh/Pet_Feeding_Tracker_v4/blob/main/ARCHITECTURE.md)
covers the feed-time ordering in more detail.
