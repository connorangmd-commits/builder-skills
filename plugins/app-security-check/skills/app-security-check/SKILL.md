---
name: app-security-check
description: Check a web app's own code for the security holes that most often reach production - exposed keys, missing permission checks, editable prices, unsafe uploads, weak sign-in, injection - and report each with evidence and a fix. Use it before a launch, a release or making a repository public, after adding sign-in, payments, uploads, an API route, webhooks or an AI feature, and whenever someone asks "is this safe?", "can this be hacked?", "check my app before I launch" or mentions secrets, row-level security, rate limits or access control. For code the person owns or may test.
license: MIT
---

# App security check

A passing build says the code runs, not that it is safe. This skill reads the code the way someone looking
for a way in would, then proves or drops each suspicion before reporting it.

## Limits

- Work only on code the person owns or has permission to test. If that is unclear, ask.
- Read code and test on a local copy with made-up data. Do not send test attacks to a live site, a shared
  database or somebody else's service, even the person's own live site, unless they ask for exactly that:
  it can lock out customers, change real records and break a host's terms.
- If you find a real secret, never print it. Give the file, the line, the kind of key and at most its last
  four characters.
- This finds common problems. It is not a penetration test and does not prove an app is safe. Say so.

## Step 1: Map what matters

Before looking for faults, write a short list of:
- **What is worth taking or changing:** money, personal data, accounts, files, paid services.
- **Every way in:** pages, API routes, server actions, webhooks, uploads, scheduled jobs, admin tools, AI
  features, and anything a phone app calls.
- **Who may do what:** each role, and how records are separated between customers.
- **Where decisions are made:** the functions that check sign-in, permission and ownership.

Most serious holes are not clever. They are one way in that was left off this list, so take it from the
code (route files, handlers, configuration), not from the documentation.

## Step 2: Check, in order of harm

Read `references/checks.md` and go through the parts that apply. The order is deliberate: secrets, then who
can see and change what, then money, then untrusted input, uploads, sign-in and running costs.

If the app uses any of these, also read `references/less-obvious.md`: single sign-on, JWTs, two-factor codes,
GraphQL, WebSockets, a cache or proxy in front, XML or Office files, templates, or database views together
with row-level security.

For every protection you find, look for the place that **calls** it. A rate limiter, permission check or
validator that exists and has tests but is never used on the real route protects nothing, and it is easy to
miss because the code looks reassuring.

## Step 3: Prove it or drop it

For each suspicion, write down the path: which request, from whom, reaching which line, with what result.
Then try to disprove it. Is there a check earlier, in middleware, in the database, in the framework? If it
can be shown safely on a local copy, write a test that fails because of the hole; the same test later proves
the fix. Anything you cannot trace goes under "Not confirmed", never in the main list. A long list of maybes
gets ignored, along with the real one inside it.

## Step 4: Report

```
# Security check: <app>, <date>
Checked: <areas>. Not checked: <areas and why>.

## Fix before launch
### 1. <what an attacker could do, in plain words>
Where: <file:line>
How: <the request or steps, briefly>
Evidence: <the failing test, or the code path>
Fix: <the smallest change that closes it>

## Fix soon
## Not confirmed
## Already good
```

Rank by what could really happen to the people using the app, not by the name of the fault. "Already good"
matters: it shows what was looked at and stops good protections being removed later.

## Step 5: Fix and check again

Fix only when asked. Fix the cause in one shared place in preference to patching each route. Then run the
failing test again, run the whole suite, and look for the same mistake elsewhere: it is seldom made once.

**A leaked key must be replaced at the provider.** Deleting it from the code is not enough, because it stays
in Git history and may already have been copied. Replace it first, check the provider's logs for use, and
only then consider rewriting history, which affects everyone who has a copy. The person does the replacing;
do not ask them to paste the new key into the chat.
