---
name: legal-questions
description: Find the legal questions an app or website raises before launch - privacy notice, cookies and tracking, terms, refunds, subscriptions and cancelling, marketing emails, accessibility, children, reviews, user uploads, AI features - by reading what the code really does and checking official sources for the countries involved. Not legal advice. Use it before a launch or when adding analytics, payments, subscriptions, sign-up, emails, uploads or a chatbot, and whenever someone asks "do I need a privacy policy?", "do I need a cookie banner?", "is this legal?" or "what about GDPR?".
license: MIT
---

# Legal questions before launch

Most trouble comes from a gap between what a site says and what it does. An agent is good at finding that gap, because it
can read the code. It is not a lawyer. This skill produces facts, official links and a list of questions. A person,
and a lawyer where it matters, makes the decisions.

## Limits

- **Say that this is not legal advice**, once, at the top of the report. Never write that something "is compliant" or "is legal".
- **Laws change, and memory is out of date.** Look up every rule on an official page before stating it, and give the link and
  the date you looked. If you cannot reach an official source, say that it is unchecked.
- **No scare figures.** Do not quote maximum fines to push a decision.
- **Do not invent facts** for a policy: a company number, an address, a storage period, a certificate. Leave a marked gap and ask.
- **Never write reviews, testimonials, customer numbers or logos** that are not real.
- Suggest a lawyer before launch for health, money, children, employment, gambling, weapons, medicines, biometrics,
  or anything sold in several countries at once.

## Step 1: Ask three things

1. Where is the business, and which countries are the customers in? The customer's country usually matters too.
2. Who is it for: the public, businesses, children?
3. What does it sell, and how: once, by subscription, with a free trial?

## Step 2: Find out what it really does

From the code and by opening a local copy:
- **Personal data:** every form field, sign-in detail, log, upload and database column about a person. For each: why, where it goes, how
  long it stays, how it is deleted. Deleted from the database is not deleted from storage, backups and other services.
- **Other companies involved:** hosting, email, payments, analytics, AI, maps, chat, fonts, video. Read the packages, scripts
  and settings, then watch the network requests on a first visit.
- **Before consent:** which cookies, stored items and outside requests happen before anybody has agreed? Clear the browser, open the page,
  touch nothing, and list them. Then refuse, and list them again. Banners that change nothing are common.
- **What it promises:** claims, prices, guarantees, reviews, "secure", "free", "cancel at any time". Is each one true in the code?

## Step 3: Go through the questions

Read `references/questions.md` for the areas that apply, and `references/places.md` for starting points in the European Union, the
United Kingdom, South Africa and the United States. The second file shows the date it was checked. Check again: it is a map, not an answer.
For anywhere else, find the national data protection and consumer authorities' own sites.

## Step 4: Report

```
# Legal questions: <app>, <date>
Not legal advice. Countries considered: <list>. Official pages read on <date>.

## What the app does with people's data
| What | Why | Who receives it | Kept for | How it is deleted |

## Says one thing, does another
1. <the statement> / <what the code does, file:line> / <ways to settle it>

## Probably needed, with official source
## For a lawyer
## For you to decide or supply
## Looked fine
## Not checked
```

"Says one thing, does another" comes first because it is certain, it can be fixed today, and it is what people complain about.

## Step 5: If asked to write or fix

- **Fix behaviour first.** Not collecting something is better than explaining it. Hosting fonts yourself, dropping an unused tracker or
  deleting old uploads each remove a question.
- **Draft notices from the table in the report**, in plain words, marked as a draft to be checked. Do not copy another company's policy: it
  describes their business, and it is their text.
- **Keep them true:** suggest a check that fails when a new outside service or personal field appears without the notice changing.
