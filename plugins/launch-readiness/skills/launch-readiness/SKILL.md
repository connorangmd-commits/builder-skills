---
name: launch-readiness
description: Check whether an app is ready for real people to depend on - tests, failures and retries, duplicate payments, slow queries, backups that restore, alerts, releases that can be undone, running costs - sized to the app, with proof for each answer. Use it before a launch, a first paying customer or a big rise in users, after an outage, and whenever someone asks "is it ready?", "is this production ready?", "what am I missing before I launch?", "will it cope with more users?" or "what happens if it goes down?".
license: MIT
---

# Launch readiness

A demo works when everything goes right. An app that people depend on is judged by what happens when something goes
wrong. This skill finds the few gaps that would hurt most, and does not bury a small app under big-company process.

## Step 1: Size it

Ask, or work out from the project:
- Who will use it, how many, and when are they busiest?
- What is the worst realistic day? Lost data, a double charge, a morning offline, or only an annoyed visitor?
- Who looks after it, and will they notice at night?
- How long can it be down, and how much recent work could be lost? Get both as a time. They decide most of the rest.

| Size | Looks like | Aim for |
|---|---|---|
| Small | Friends, a trial, a brochure site | The must-haves below |
| Relied on | Paying customers or staff who need it to work | Must-haves, plus the "relied on" parts of the checks |
| Heavy | Many customers, money moving, contracts promising uptime | All of it, and a person experienced in running such systems |

Do not recommend microservices, several regions, queues or a feature flag service to a small app. Each is another
thing to go wrong.

## Step 2: The must-haves

Whatever the size:
1. **A backup that has been restored**, into a separate empty place, with the result checked.
2. **Someone is told when it breaks**, by a message they will see, not a log they would have to open.
3. **A bad release can be undone** in minutes, and somebody has tried it.
4. **The main journeys are tested automatically:** signing up, the thing people come for, paying.
5. **Pressing the button twice does not do the thing twice.**
6. **When a service it depends on is down**, people get a clear message and nothing is lost.
7. **Spending has a limit or an alert** on every service that charges by use.

## Step 3: Check

Read `references/checks.md` and go through the parts that fit the size. For each, look for the place in the code or
settings that does it, and then for proof that it works. "There is a retry helper" is not an answer; "checkout uses it,
and this test shows one charge after a timeout" is.

Where proof is missing, get it on a local or test copy: stop the database, make the payment service time out, submit the
form twice, fill the table with realistic numbers of made-up rows, run a restore. Never do this on the live system or with real
customer data unless the person asks for exactly that.

## Step 4: Report

```
# Ready for <who>? <Yes / Not yet: n things / No>
Size: <size and why>. Can be down for <time>. Can lose <time> of work.

## Before launch
### 1. <what would happen to people, in plain words>
Now: <what the code does, file:line>
Do: <the smallest thing that fixes it>
Proof: <how we will know it works>

## Soon after
## Not needed at this size
## Already good, with proof
## Not checked
```

Keep "before launch" short, five items or so, in order of harm. "Not needed at this size" is useful: it stops the person
worrying about advice meant for much bigger companies.

## Will people stay?

Offer this when the app has a price, or rivals. It needs no new tools.

**Before launch, learn from rivals' unhappy customers.** Read a few dozen of the lowest reviews of two or three similar products, by hand or through a source that allows it.
Note the complaint, not the person. Count what comes up most, then try each on this app: does it have the same problem? Fix those that apply. If the app truly
does better, say so on the page in the words customers use, without naming the rival or claiming more than you can show.

**After launch, learn why people stop.** Someone who opens the payment page and turns back is telling you something. Many payment tools report "cancelled" apart from "failed": treat
them differently.
- Ask one question, easy to skip: "What stopped you?" with three or four answers and a space to write.
- Match the reply to the answer: the smaller plan for price, a real look at the feature for "not sure", help for "it did not work".
- Ask once. No guilt, no false countdown, no hidden way out. Tricks like these are unkind, and can be unlawful.
- Look at the answers each week and change the most common cause.

**Going into an app store?** Missing basics are a common reason for being sent back. Have the privacy policy, prices, a working test account and an answer to each reviewer's
question ready before sending it in ([Apple's rules](https://developer.apple.com/app-store/review/guidelines/)).

## Also ask

Security, legal and accessibility checks are separate work. Say whether they have been done; do not fold a shallow
version of them into this one.
