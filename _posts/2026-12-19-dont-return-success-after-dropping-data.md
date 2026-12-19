---
layout: post
permalink: /notes/dont-return-success-after-dropping-data/
title: "Why a webhook handler shouldn't return success after silently dropping data"
description: >-
  A 200 tells the sender "I have it, never send this again". When a handler says that after
  throwing the data away, nobody finds out. How I give every incoming message a recorded outcome,
  using Household Tracker's bill-email intake as the example.
tags: [Rails, Webhooks, Reliability, Observability]
---

A webhook is a promise in both directions. The sender promises to retry until you acknowledge the
event. You promise that when you acknowledge it, you have it.

The status code is the whole conversation. A `2xx` means "I have it, don't send this again". A `5xx`
or a timeout means "try again later". The sender has no way to see anything else, so whatever your
handler does after that, the status code is what they believe.

This note is about the most common way that promise gets broken, and how I avoid it in Household
Tracker, which takes bills in from forwarded utility emails. It reads a mailbox rather than
receiving HTTP calls, but the contract is the same: once a message is marked handled, it's never
read again.

## 1. The bug: `200 OK`, data gone

It usually looks harmless. A handler that wants to be "robust" catches everything and acknowledges
anyway, so the sender stops retrying and the logs stay quiet:

```ruby
# A made-up example of the pattern, not from any real codebase
def create
  event = JSON.parse(request.raw_post)
  order = Order.find_by(external_id: event.dig("data", "order_id"))
  return head :ok unless order          # unknown order: dropped, no trace

  order.update(status: event.dig("data", "status"))   # validation fails: false, ignored
  head :ok
rescue StandardError => e
  Rails.logger.info("webhook failed: #{e.message}")   # buried among thousands of lines
  head :ok                                            # the sender won't retry
end
```

There are three silent drops in eleven lines:

- **An event for a record we don't know yet** is acknowledged and forgotten. If it arrived before
  the record was created, which happens with out-of-order delivery, the update is lost for good.
- **`update` returns `false`** when a validation fails. Nobody checks it, so the handler says `200`
  after writing nothing.
- **Every exception becomes `200`.** A database timeout, a bug in a new deploy and a payload in a
  format we've never seen all look the same to the sender as success, so it never retries.

Each one was added for a reasonable-sounding reason: don't spam the error tracker, don't let one
bad event make the provider disable the endpoint, don't block the queue. The result is a system
where the dashboard is green and the data is wrong, and the first person to notice is a user asking
why their order still says "pending".

## 2. Decide what each outcome *means* before you pick a status code

The fix isn't "always return `500`". Some events really should be acknowledged and dropped, and an
endpoint that fails forever on one bad payload gets disabled by the provider. The fix is to stop
treating "I'm done with this" as one outcome. There are at least four:

| Outcome | Example | Acknowledge? | Record it? |
|---|---|---|---|
| **Applied** | the bill was written | yes | yes, as done |
| **Ignored on purpose** | a sender we don't accept | yes | yes, *with the reason* |
| **Broken: this message** | a payload we can't parse | yes, but keep the message | yes, as an error someone sees |
| **Broken: not now** | the database or an API is down | **no**: let it retry | logged |

The difference that matters is between the last two. If the failure is about *this* message,
retrying will fail the same way, so take it out of the stream, keep it and tell someone. If the
failure is about *the system right now*, refusing it is the only way to get it again later.

## 3. What that looks like in Household Tracker

Household Tracker's electricity and water bills arrive by email: each family member's Gmail
forwards the utility company's bill to an address for their household, and a job reads that
mailbox every five minutes. Every message it reads ends in exactly one of five results, and the
loop that reads them separates "this message is broken" from "Gmail is broken":

```ruby
inbox.unprocessed(addresses).map do |id|
  forwarded = new(Mail.new(inbox.raw(id)), inboxes)
  result = forwarded.call                     # :bill, :confirm, :ignored or :unknown
  inbox.done!(id, bill: (forwarded.company if result == :bill))
  result
rescue *Inbox::UNAVAILABLE
  raise # Gmail itself can't be reached: stop here and read everything again next time
rescue StandardError => e
  # One message that can't be handled must not hold up every ledger's mail: it's reported,
  # labelled handled like any other but kept out of Trash to look into, and what it left
  # half-changed is dropped
  Rails.error.report(e, context: { gmail_message_id: id })
  forwarded&.discard_changes
  inbox.done!(id, trash: false)
  :failed
end
```

Mapped onto the table above:

- **Applied.** A genuine bill is labelled for its company and handed to that company's reader,
  which writes it into the ledger.
- **Ignored on purpose.** Plenty of mail should be refused: a message that claims to be from the
  power company but isn't signed by it, a forward from someone who isn't in the household, a
  company the household hasn't turned on. None of these is dropped quietly. Each one writes a line
  to the account's activity, with the reason, which the household sees on the Electricity or
  Water page:

  ```ruby
  def ignore(reason, detail)
    noted_by.each { it.add_activity([ { "kind" => "ignored", "reason" => reason, "detail" => detail } ]) }
    :ignored
  end
  ```

  So "my bill didn't show up" has an answer on the page, such as *Ignored an email: claims to be
  from …@taipower.com.tw but failed Gmail's sender check*, or *Ignored an email: a Taiwan Water email, but Taiwan Water
  isn't turned on for this ledger*. The bill reader does the same when it gets as far as the bill
  but won't apply it: *Couldn't read a bill in a Taiwan Power Company email. Nothing was changed.*
- **Broken: this message.** The error goes to Sentry with the message's ID, any half-made changes
  are reloaded away so they can't leak into the next message, and the message is labelled handled
  but **kept out of Trash**, so I can open the exact email that failed.
- **Broken: not now.** If Gmail can't be reached or the app's access was revoked, the error is
  re-raised before anything is labelled. Nothing is marked handled, so the next run reads the same
  messages again.

One ordering detail does a lot of work: `done!` labels a message *before* it moves it to Trash. If
trashing fails, the message is still marked handled, so it isn't processed a second time.

## 4. Make "acknowledge" safe to repeat

"Refuse it and let it retry" only works if a retry is harmless. If processing the same email twice
added the same bill twice, I'd be tempted to acknowledge everything just to avoid duplicates, which
is exactly how silent drops start.

So the bill writer matches before it adds: a bill is matched to one the household already has by
the reference it was created with, then by the same billing period, or a due date within seven
days with the same or no amount. One match is updated, no match is added, and two or more possible
matches change nothing and are listed for a person to look at. There's a test for it: *every
handled message is moved to Trash, and a bill forwarded again after that isn't added twice*.

Idempotency and honest status codes go together. Each makes the other affordable.

## 5. Watch for the data that never arrives

Everything above handles messages that arrive. The quietest failure is the one where nothing
arrives at all: a Gmail filter someone deleted, a forwarding address that changed, a company that
changed its sender. No handler runs, so no handler can report it.

Household Tracker covers that with a second job. Utility bills come every two months, so when a
bill email is a week later than expected, the household's owner gets a notification to check
the company's app and the Gmail filter. It's sent once per missed bill, not every day.

Reminder delivery gets the same treatment: once a day, the owner gets one summary of every
reminder that failed to reach someone, by a channel other than the one that failed, and an
external heartbeat is pinged with `/fail` whenever anything did. A delivery failure that only
lives in a log table hasn't been reported to anyone.

## 6. Pin it down with tests

Each outcome has a test, named for what it promises rather than how it works:

- *a message that can't be handled is reported and labelled, and doesn't hold up the others*
- *a Taiwan Power email that isn't signed by Taiwan Power is ignored, even when nothing says it failed*
- *anything else is ignored, and says why*
- *a subject the database can't store is still handled, so the mail after it is read*
- *the job only logs when Gmail can't be read yet*

The last one matters as much as the others: "Gmail is down" is expected and temporary, so it
shouldn't page anyone, but it also shouldn't mark a single message as done.

## What I'd take to any project

- **A `2xx` is a promise, not a courtesy.** Only send it when the data is stored, or when you've
  deliberately decided it shouldn't be and written down why.
- **"Ignored" needs a reason someone can read.** Put it where the person affected will look, not
  only in the logs.
- **Separate "this message is bad" from "we're down right now".** Keep the first and tell someone;
  refuse the second so it comes back.
- **Make processing idempotent first.** Then retries are cheap, and there's no reason left to
  acknowledge something you didn't keep.
- **Watch for silence.** Expect data on a schedule, and alert when it doesn't come.

The code is in the [Household Tracker repository](https://github.com/yuhruh/HouseHold_Notification).
