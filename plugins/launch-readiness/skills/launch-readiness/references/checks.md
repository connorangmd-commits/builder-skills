# Checks

**S** = every app. **R** = apps people rely on. **H** = heavy use only.

Contents: when things fail, doing things once, data, speed, tests, seeing trouble, releases, costs, people.

## When things fail
| | Check | Good answer |
|---|---|---|
| S | Calls to other services | Each has a time limit. Without one, a slow service freezes yours |
| S | What the person sees | A plain message, what they can do, and their typing kept |
| R | Retries | Only for faults that may pass, a few times, waiting longer each time with some randomness. Only for actions safe to repeat. See [timeouts, retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) |
| R | One part down | The rest carries on: a broken recommendation box does not stop checkout |
| R | Shutting down | Work in progress finishes or is picked up again after a restart |
| H | A service that keeps failing | Stop calling it for a while, then try again gently |
| H | More work than it can do | Turn some away early with a clear answer, in place of failing for everyone |

## Doing things once
| | Check | Good answer |
|---|---|---|
| S | Double click, refresh, back button | One order, one charge, one email |
| S | Payments | An idempotency key for each attempt ([Stripe's explanation](https://docs.stripe.com/api/idempotent_requests)); the amount worked out on the server |
| S | Webhooks | Signature checked, event id remembered, any order accepted, answered quickly with slow work done after ([Stripe's guide](https://docs.stripe.com/webhooks)) |
| R | Two people, one record | The second save is told about the first, or changes are combined. The last to save does not silently win |
| R | Counting and booking | Stock, seats and balances change inside a transaction or with a database rule, not read, then written |
| R | Scheduled jobs | Safe to run twice, and noticed when they do not run at all |

## Data
| | Check | Good answer |
|---|---|---|
| S | Backups | Automatic, kept somewhere a stolen login or deleted account cannot reach, and restored as a test. Uploaded files included |
| S | Rules in the database | Required fields, unique values and links between tables enforced there, not only in the form |
| R | Changing the structure | Add the new, copy across, switch over, remove the old later, so the running version keeps working throughout |
| R | Deleting | People can recover from a mistake; what must be erased really is, on a date |
| R | Times and money | Times stored in UTC with the person's zone known; money never held in floating-point numbers |

## Speed
| | Check | Good answer |
|---|---|---|
| S | Real amounts of data | Lists tested with as many rows as a year would bring |
| S | Queries inside loops | One query for the list, not one more for every row |
| S | Long lists | Fetched in pages, with a limit the server sets |
| R | Slow queries | Known from measurement; indexes on what is searched, sorted and joined |
| R | Database connections | Shared through a pool. Serverless hosting often needs one in front of the database |
| R | Pages | [Web Vitals](https://web.dev/articles/vitals) from real visits: main content within 2.5 s, response to a press within 200 ms, layout shift under 0.1, for three visits in four |
| R | Slow work | Reports, imports and emails done in the background, with progress shown |
| H | Expected peak | Tested on a copy at twice the busiest hour, and the first thing to give way is known |

Add a cache only for a measured problem, and say how old an answer may be. Stale data is a harder fault than a slow page.

## Tests
| | Check | Good answer |
|---|---|---|
| S | They run by themselves | On every change, and a failure stops the release |
| S | The main journeys | Tested in a real browser, few and reliable |
| S | Rules and sums | Many small, quick tests of prices, dates, permissions and limits |
| R | Pieces together | Tested against a real database of the same kind, not a pretend one |
| R | Failure paths | Time out, refusal and empty result each tested |
| R | Unreliable tests | Fixed or removed. People stop believing a suite that cries wolf |

## Seeing trouble
| | Check | Good answer |
|---|---|---|
| S | Outside check | Something elsewhere opens the app every few minutes and sends a message on failure |
| S | Errors | Collected with enough detail to find the cause, with no passwords, tokens or personal details in them |
| R | A health page | Says whether the app can do its job, database included, without showing private detail |
| R | Four figures | How much traffic, how many errors, how slow, how full ([Google's explanation](https://sre.google/sre-book/monitoring-distributed-systems/)) |
| R | Alerts | Few, each needing action, each saying what to do first |
| R | One request, followed | An id carried through the logs of every part |

## Releases
| | Check | Good answer |
|---|---|---|
| S | Going back | One known step, tried before it was needed |
| S | Settings and keys | Outside the code, listed by name in an example file; the app refuses to start if one is missing |
| R | A test copy | As close to live as is affordable, with made-up data |
| R | Risky changes | Turned on for a few people first, with a switch to turn off. Old switches removed |
| R | Others who use your API | Old versions keep working, and people are told in good time |

## Costs
| | Check | Good answer |
|---|---|---|
| S | Pay-by-use services | A spending limit where there is one, otherwise an alert at half and at most of the budget |
| S | Expensive actions | AI calls, uploads, texts and emails limited for each person, on the server |
| R | Growth | Rough monthly cost at ten times the users, and which bill grows fastest |

## People
| | Check | Good answer |
|---|---|---|
| S | Getting help | An address that somebody reads |
| S | Accounts | Hosting, domain, database and payments each have two-step sign-in, a second way in, and renewals that will not lapse |
| R | When it breaks | One page: how to tell, who to call, how to undo, how to tell customers. Kept outside the app |
| R | Afterwards | A short note of cause and fix, without blame ([why](https://sre.google/sre-book/postmortem-culture/)) |
