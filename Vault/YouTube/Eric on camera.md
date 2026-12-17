---
tags:
  - gtm-engineering
  - youtube
  - outbound
status: seed
company:
date: 2026-12-14
---

`Vault/YouTube/Eric on camera.md`

[[Home]]

# Eric on camera

Two talks, captions only. [How we send 8 million cold emails a month](https://www.youtube.com/watch?v=s2hShfYo7Wo) and [how we test signals](https://www.youtube.com/watch?v=3THIdISjTkk). He runs Growth Engine X. This is the machine he described, in the order he described it.

## Why he still uses Clay

People tell him Claude Code replaced Clay. He says that is false. Code breaks. He has an internal tool that has broken the same way for six weeks, and he has thrown both Claude Code and Codex at it. The last mile, the email a person actually receives, is not where he wants a brittle script.

Clay is the visual check. If the title is director of finance, this message. If the title is head of marketing, that message. He can see the prompt move. A coded exception he did not see becomes a wrong email. Clay also hosts the run and the API connections, so a failure is something a person can look at.

Claude Code does the boring repeat: the same Prospeo call, page after page, into Supabase. Clay does the judgment and the send-ready row.

## The list, before any email exists

1. Build the search in the Prospeo interface.
2. One click copies the JSON for that filter.
3. Drop the JSON into an internal app. It creates the Clay table with their own API keys and scrapes the whole search.
4. If the search is 250,000 people, the app splits it into ten searches.
5. Contacts land in Supabase, indexed by client, then by campaign.
6. Dedupe on the LinkedIn URL and again on the email, so the same person is not in two campaigns.

## The email waterfall he is actually running

A column says whether they have already tried to find this person's email.

1. Cache. Look up the LinkedIn slug. If they have found this email before, and it was validated less than 90 days ago, keep it. He also said 45 days in the same talk when he was speaking more loosely. The step he walked is 90 days, then recheck. If the cached email is older, revalidate it with MillionVerifier. If it is still valid, keep it. Cache hits are basically free.
2. If there is no cache hit, Prospeo finds the email. He picked it for quality, for how many requests per second it will take, and because Prospeo says every verification also goes through BounceBan. He is willing to keep catch-all addresses that BounceBan has already passed, and he has not seen bounces rise from trusting those without a second MillionVerifier pass.
3. Smartlead's email-finding API is last, because it is slow. He likes it because the address comes from real send data: someone on the platform already sent there and it was fine. The response also says which finder validated it, including LeadMagic.

Other finders get used in a weekly cleanup. They are not the main chain.

Every hour, an edge function runs the cache and the waterfall for anyone still missing an email. Forecasting how many emails a search will yield happens before the Clay spend, because the finding already happened in Supabase.

## Into Clay, then the sequencer

trigger.dev fires at 2 a.m. Clay webhooks are limited per workspace, so he sends about 25 contacts per webhook. Only rows that already have a verified email move. Clay then does company description, segment, job-title segment, the AI lines, and client case studies. Verification is not repeated there.

He does not want the final delivery to be something he vibe-coded the week before.

## How he tests a signal

He says he has overhyped triggers, including his own posts. A better reply rate does not prove the signal caused the yes. The person may have been a buyer anyway.

Do not stand up one campaign per custom signal across the whole list when the signal is expensive and you are not sure it works. Put every positive reply into a Clay table. Run a checklist of what else is true about those companies. Run the same checklist on negative replies if you want the contrast. The signals that show up on the yeses, and not only on the yeses you already targeted for that reason, are the ones worth paying to detect up front.

Known signals he already trusts, such as someone new in the seat, do not need this test if the reply rate already moves when you use them. The test is for the custom ones.

## What this is not

He does not dictate a full email in these two talks. The offer and the creative-ideas shape are still on [[Outbound Economics]], from his written playbook. These captions are the factory.

## Links

- [[Eric Nowoslawski]]
- [[Outbound Economics]]
- [[Clay]]
- [[Smartlead]]
- [[LeadMagic]]
- [[Enrichment Waterfall]]
- [[Signals]]
- [[What the videos said]]
- [[Transcript Index]]

## Connected Nodes

### Out

- [[Home]]
- [[Outbound Economics]]
- [[Eric Nowoslawski]]
- [[Clay]]
- [[Smartlead]]
- [[LeadMagic]]
- [[Enrichment Waterfall]]
- [[Signals]]
- [[What the videos said]]
- [[Transcript Index]]

### In

- [[Home]]
- [[What we are missing]]
- [[What the videos said]]
