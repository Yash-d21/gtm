---
tags:
  - gtm-engineering
  - youtube
  - playbook
status: seed
company:
date: 2026-12-14
---

`Vault/YouTube/What the videos said.md`

[[Home]]

# What the videos said

The detailed write-ups from the captions are [[Eric on camera]], [[Leslie on camera]], [[The email shape]], [[MEDDPICC on camera]], and [[SPICED on camera]]. This page is the map of the other talks. The other files were too short to teach a method (a welcome bumper, a 60-word clip). Captions are automatic. When a name sounds wrong, the link on [[Transcript Index]] is the check. This is what the speech actually contained, not a recap of the older catalog notes.

## Signals are a hypothesis until the replies say so

[[Eric Nowoslawski]], [How We Test Cold Email Signals with Clay](https://www.youtube.com/watch?v=3THIdISjTkk). He says he has overhyped triggers. A higher reply rate does not prove the signal caused the yes. The person might have bought if you had emailed them with a plain offer.

His test: do not build a campaign per signal across the whole list. Put every positive reply into a [[Clay]] table. Run a checklist of what else is true about those companies. Compare with negative replies if you want. Then you know which signals are worth paying to detect, and which ones you only noticed after the fact. Custom signals that are expensive to run on the whole TAM get judged on the people who already answered.

On the same channel's later talk, [8 million emails a month](https://www.youtube.com/watch?v=s2hShfYo7Wo), the operating line is: stop using the company description or the homepage as the first line. "You sell hot tubs" is not an opener anymore. They write the message variants outside Clay, cheaper, through a batch API, then only the verified rows go into Clay. Webhooks are limited per workspace, so he sends about 25 contacts per webhook. The push of verified email runs at 2 a.m. Their waterfall ends in validation (he names BounceBan) and [[Smartlead]] last. Every email they have ever found sits in their own database for 45 days, then it is checked again. Lookalike sourcing: take what you already found, exclude it, and ask a lookalike tool for more. If the list is already "anyone with a Google review" or "any 20–50 person company," he says do not keep waterfalling companies. You will not find enough new ones to pay for it.

A placement anecdote in [the infrastructure interview](https://www.youtube.com/watch?v=kvwCrwZCcqA): same body, different subject, inbox score from 3/10 to 10/10 on a Mailreach test. He then bought a thousand placement tests. The subject is an infrastructure variable, not only a copy variable.

## The email shape, from people who send them

[[Jason Bay]], [meetings without hours of personalizing](https://www.youtube.com/watch?v=LEzzJjCHGC4). A first name in the subject is how the room says they know it is a pitch. Some executives filter those out. Colleagues do not title emails with each other's first names. Subject and preview are one unit. A decent subject with a bad preview still gets deleted.

On [subject lines with Belal Batrawy](https://www.youtube.com/watch?v=ZQzX4uTV87Y), the same show: the subject cannot eat the preview. You need both.

[[Leslie Venetz]], [stop feature dumping](https://www.youtube.com/watch?v=ZnZpeKmZxas). She teaches features, advantages, benefits, and then tells you to leave features and advantages out of the email. Features tell. Benefits sell. The line has to answer why it matters to them. She says she has seen that shift double reply rate, and she says it assumes you already know the [[ICP]]. She calls it step four of a nine-step formula and says most teams are not ready for it because the ICP is wrong. Segment-specific value props are the next video, not this one.

[[Lars Nilsson]], on the [SaaStr stage](https://www.youtube.com/watch?v=c0RM0xRj5GA) and again on [Accelerate](https://www.youtube.com/watch?v=xfObUXnzVHA). The first email in a batch goes to everyone at once. The subject has to earn the open. The first sentence is the hook that earns the rest of the read. Then you hope for a reply or a forward. He had subject-matter experts, about six, one per vertical, each with decades in that industry, writing 10 to 15 use cases into a library the SDR picks from. The example he walks is a director of data architecture at an airline. The subject is the airline plus Hadoop. The hook is not a biography.

[[Morgan J. Ingram]], [Sales Navigator](https://www.youtube.com/watch?v=vno7VsbAbFk). He says the system is what his clients used for over $6 million of pipeline and, collectively, over $48 million closed. Subject lines come from the filter, not from a clever line. Past company: the subject is the company name. A post they wrote: the subject is the post. Headcount up: the subject is the growth. Emails stay three to five sentences. An InMail can point at the email ("I sent you one with the subject marshmallows") instead of repeating the pitch.

Flip the Script's [Sales Olympics, day 8](https://www.youtube.com/watch?v=2PfckVI1ed4). Their send rules on that day: no more than about 50 emails a day. Do not reuse one subject across people, even at different companies. Do not send the batch at one clock time or on a perfect interval. Shortened URLs no. GIFs hurt. Images are a problem past a small count. Words they say push you into promotions: free, discount, click here, limited time, percent off.

## Waterfalls, as people build them on camera

Every tutorial that had captions said the same mechanic. Try a source. If the cell fills, stop. If it is empty, try the next. You pay for the hit, not for every vendor on every row.

[Deepika](https://www.youtube.com/watch?v=1AB3H7aWJ0Q) shows a company waterfall: domain first (Clearbit, then another source, then Google), then funding, and she maps the company-name column or the step errors. [AJ Cassata](https://www.youtube.com/watch?v=6l8CThrSJEY) builds the email and phone version and says one verifier on an Apollo export is weaker because coverage differs by market. [Sunil Kumar](https://www.youtube.com/watch?v=tW_WVYlP9xc) names his stack as [[LeadMagic]], Findymail, Prospeo, then LeadMagic again to validate, and a phone vendor after. He claims about 2–3x coverage versus a single source. That is his claim on camera.

## Phone intent is not buying intent

[[Joey Gilkey]], [operationalizing phone intent](https://www.youtube.com/watch?v=9lxz6pOCjNA) and [rescoring](https://www.youtube.com/watch?v=VaCaiEetduw). A beautiful Clay list handed to reps who treat every row the same does not change the connect rate. He says parallel dialing is a bad long-term habit. His stated target is about a 25% connect rate so you do not hire your way out of a bad list. Two scores: Lightning, signals over about 24 hours. Titan, signals over about 5 days, meant to show almost everyone who will and will not pick up. Enrichment is a second waterfall whose job is more numbers per person (he contrasts about 1.5 from a typical file with up to about four) so the right number is in the set. Re-score when the TAM is small and each account is expensive. Low intent does not get fixed by a seventh dial.

## Qualification, said out loud

Winning by Design, [The Fundamentals of SPICED](https://www.youtube.com/watch?v=fB7oggVEFWs). Deal reviews use the words. For deals over $50k, every week: what is the situation, what is the pain, what is the impact, who decides. They say you do not have to throw out MEDDIC. The two Ds, criteria and process, overlap. Metrics should be the customer's, not yours.

[Canva, on Winning by Design's channel](https://www.youtube.com/watch?v=4oApUS9xklE). They adopted the bowtie because teams had no shared language once customers outnumbered employees. A success manager who can say the pain and the impact of fixing it is how they show value after the sale. They call SPICED a cookbook with room inside the guardrails. This clip is 546 words. It is a testimonial, not a training.

[[Andy Whyte]], [MEDDPICC in ten minutes](https://www.youtube.com/watch?v=l4yTE-5R5Zo). Metrics are quantified value. Early in the deal you will not have the customer's number, so you bring proof from customers you already have. The I, for him, is implicate the pain, not only name it. Indicating means saying what the pain costs. Do not open a 30-slide deck. Decision criteria differ by person. If you created the opportunity, they often have no written criteria, so you help write them. Paper process is the contract path, separate from the decision path, which is why some teams say MEDDPICC instead of MEDDIC. Competition includes another vendor, a team that will build it, and doing nothing. Do not insult the other vendor.

[[Keenan]], [discovery](https://www.youtube.com/watch?v=uyJs3F3Nxds). Buyers are tired of product-shaped sellers. If you are not the right fix, say so and point them elsewhere. Leaders have to make reps say, in the deal review, why this account should buy, from notes that are actually in the CRM. If leadership never asks, nobody captures it.

## Positioning, from April, not from a summary of her book

[[April Dunford]], [Lenny's Podcast](https://www.youtube.com/watch?v=hdjlCLb9Hl8) and [TechTO](https://www.youtube.com/watch?v=tlfSkPdQDSU). A homepage is not "good positioning" because a stranger understands it. It is good if the buyer lands and recognizes themselves. Weak positioning shows up as marketing that does not get a response, and as a pipeline that stays dark until the third sales call.

Her five blanks, in the order she says to fill them. Start with competitive alternatives. She does not mean other startups in your deck. She means what the buyer does today on a real deal, including a spreadsheet. Then the attributes those alternatives do not have. Then the value of those attributes. Then which customers care about that value. Then the market category. She says marketing school told her she would "just know" what fills the blanks, and that was useless, because every product she had could sit in more than one market.

The origin story on TechTO: a product positioned as a Microsoft Access killer did not sell. People were already using it for something else. They repositioned to that use. She says she had an engineering degree and no marketing training when the budget landed on her.

## What the growth people said about distribution

[[Chris Walker]], [dark social keynote](https://www.youtube.com/watch?v=aIov1q6lBBU) and the [podcast with Sam Dunning](https://www.youtube.com/watch?v=OX0nVwuG4LE). Buyers learn inside social networks, not on the blog. Companies skip that work because attribution software cannot see it, so the marketer does not get credit. His move is a subject-matter expert who is not paid like a closer, posting where attention already is, including short LinkedIn video where the post text is the test, not only the video. On the podcast he says his own company spent nothing on SEO or Google ads and put the money into the channels that already had attention. Three to seven vendors in a category look the same by the time the buyer is comparing websites. Winning earlier is how you stop being a commodity.

[[Elena Verna]], [growth playbooks](https://www.youtube.com/watch?v=Vc6ij1ilhwc). A product with no distribution dies slowly. The companies she points at grow by loops, not funnels. She says about 60% of Dropbox's acquisition at the time of the talk came from the product loop, not from marketing or sales. At Lovable she let people on the team post, and she says a larger company with a legal team often will not.

[[Adam Robinson]], [RB2B to $5M](https://www.youtube.com/watch?v=TBKUsO2Vb5s). The host says zero to $5M ARR in 13 months, and Retention.com bootstrapped to $13M with about six people. In a different video, [identifying visitors](https://www.youtube.com/watch?v=IS4rbNLdPOk), he says Retention.com reached $25M. Those two captions do not match. Treat them as two claims, not one history. What is consistent: company-level deanonymization is not a person. He says 97% of visitors leave without a form. LinkedIn, written by him, was most of the distribution. He says he publishes revenue numbers because the product category sounds untrustworthy and the numbers are what spread.

## Pricing and the enterprise handoff

[[Kyle Poyar]], [SaaS pricing](https://www.youtube.com/watch?v=WQMQ4XPTJ_U). He thinks a large share of B2B companies still have no public pricing page, on the order of two thirds without one. The page is the lever. A good cancellation flow shows the value they are about to drop. Canva is his example. Do not train people to cancel, claim the price is too high, and wait for a discount. Zoom's free meeting that cuts off is his picture of a value metric: internal chats can stay free, the call you cannot afford to lose is what you pay for.

[[Varun Anand]], [Notion interview](https://www.youtube.com/watch?v=g5Ve-gfXzZY). Seven demos to sell a $200 a month product became, over 9 to 12 months, no demo. Feedback from those calls went into the product the same week. He hired Bruno to run growth marketing before he spent his own time on sales. People who "could just pay on the website" often cannot: no time, security rules, no one whose job it is. That is the enterprise motion. The insight is the constraint. Without it, execution has nothing to execute.

## What this pass did not do

I did not watch the picture. I read captions. I did not get a clean word-for-word email template from Eric or Jordan in these files. Jordan's talk spends its force on a bad template, the hat joke, to show what not to send: a costume fact, then a pitch. His rule in that room is the company situation. If you can describe the problem the owner of that situation already has, you do not need a personal trivia line. [[Justin Michael]], in two interviews, says the same from the other side. AI-shaped prose is now visible, so the human rewrite matters. Higher in the account, slower and more specific. Lower, more automated. Volume without inbox health is why a subject-line debate is beside the point. He tells one client sending 200 a day from a burned setup to stop arguing about personalization.

## Links

- [[Transcript Index]]
- [[Eric Nowoslawski]]
- [[Outbound Economics]]
- [[Signals]]
- [[Enrichment Waterfall]]
- [[Personalisation]]
- [[Leslie Venetz]]
- [[Earn the Right]]
- [[Lars Nilsson]]
- [[ABM Tiers]]
- [[April Dunford]]
- [[Positioning]]
- [[Qualification]]
- [[Andy Whyte]]
- [[Keenan]]
- [[Gap Selling]]
- [[Joey Gilkey]]
- [[Chris Walker]]
- [[Elena Verna]]
- [[Adam Robinson]]
- [[Varun Anand]]
- [[Clay GTM]]
- [[Kyle Poyar]]
- [[Jason Bay]]
- [[Justin Michael]]
- [[Morgan J. Ingram]]
- [[Jordan Crawford]]
- [[Pain Qualified Segments]]

## Connected Nodes

### Out

- [[Home]]
- [[Eric on camera]]
- [[Leslie on camera]]
- [[The email shape]]
- [[MEDDPICC on camera]]
- [[SPICED on camera]]
- [[Transcript Index]]
- [[Eric Nowoslawski]]
- [[Clay]]
- [[Smartlead]]
- [[Jason Bay]]
- [[Leslie Venetz]]
- [[ICP]]
- [[Lars Nilsson]]
- [[Morgan J. Ingram]]
- [[LeadMagic]]
- [[Joey Gilkey]]
- [[Andy Whyte]]
- [[Keenan]]
- [[April Dunford]]
- [[Chris Walker]]
- [[Elena Verna]]
- [[Adam Robinson]]
- [[Kyle Poyar]]
- [[Varun Anand]]
- [[Justin Michael]]
- [[Outbound Economics]]
- [[Signals]]
- [[Enrichment Waterfall]]
- [[Personalisation]]
- [[Earn the Right]]
- [[ABM Tiers]]
- [[Positioning]]
- [[Qualification]]
- [[Gap Selling]]
- [[Clay GTM]]
- [[Jordan Crawford]]
- [[Pain Qualified Segments]]

### In

- [[Eric on camera]]
- [[Leslie on camera]]
- [[MEDDPICC on camera]]
- [[SPICED on camera]]
- [[The email shape]]
- [[Transcript Index]]
