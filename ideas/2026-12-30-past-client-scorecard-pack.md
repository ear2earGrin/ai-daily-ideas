---
title: Past Client Scorecard Pack for 2027 Targeting
date: 2026-12-30
status: ready
category: client operations
tags: [agents, freelance, solopreneur, outreach, planning]
monetization: per-pack fees and monthly retainers
effort: small
slug: 2026-12-30-past-client-scorecard-pack
summary: A one-person operator plus agents turns a year of invoices, emails, and project notes into a ranked client scorecard and ready-to-send outreach so solopreneurs know who to pursue harder in 2027.
---

# Past Client Scorecard Pack for 2027 Targeting

**Date:** December 30, 2026

## X signal (today)

X in the last 48 hours keeps returning to the same year-end friction for solos and small operators:

1. Scoring the clients you already have beats hunting new ones blind. Brian MacDonald (@BmacBuilds) put it simply: before looking for more customers, score the last ten. Points for "I'd take ten more like them," "they paid on time," "they got a great result," "they sent me somebody." Top two show who to go find in 2027; bottom two show when to say no. QuickBooks data in the same thread: 59% of small businesses have invoices more than 30 days overdue.
2. Admin still eats the week. DrakonSystems and others are selling custom agents for invoices, enquiries, late payers, and weekly reports, with the explicit rule that payments wait for a human yes. Pricing talk (Sane @san3xr) says charge based on the salary the job replaces, not the weekend it took to build.
3. Lead response and booking remain broken. One builder shipped an n8n + Gemini sales assistant that qualifies furniture leads, collects order details, and books showroom visits. Slow replies still lose deals.
4. Year-end reflection is in the air (new year posts, client scoring, "who owes me"), but nobody is productizing the data dump into a decision pack a solo can actually act on between Christmas and January.

This catalog has late-invoice chase, missed-call booking, and various outreach packs. It does not have a ranked past-client scorecard that turns operational history into a 2027 targeting list.

## Concept

Sell a **48-hour past-client scorecard pack** for freelancers, solopreneurs, and 1-5 person shops.

The customer uploads (or grants read access to):

- last 12 months of invoices / Stripe / QuickBooks export
- a folder of project files or a short list of completed jobs
- email or Slack exports with those clients (or just the invoice list if they want the light version)
- optional: notes on referrals, revisions, or "never again"

Agents plus one human operator return:

1. A ranked scorecard of every client (or the top 20 by revenue): payment speed, revenue, margin proxy, revision count, referral mentions, sentiment flags.
2. A "take ten more like them" shortlist and a "say no" shortlist with one-sentence reasons.
3. Draft outreach for the top 5: short retainer/expansion note or warm re-engagement, ready to edit and send.
4. A one-page 2027 targeting memo: who to prioritize, what offer to lead with, which channels those clients already respond to.
5. A source ledger: every score cites an invoice number, date, or message excerpt (or "not in the record").

This is **not** a full CRM rebuild and **not** automated sending. It is a productized research desk that turns a messy year into a clear next-quarter list.

## Target user

- Primary buyer: EU/UK/US freelancers, indie hackers, and 1-5 person agencies who did 15-80 client jobs in 2026 and are staring at January with no prioritized list.
- Urgent pain: the year is over; they know some clients were great and some were painful, but the evidence is scattered across invoices, inboxes, and memory. They will either spray generic outreach or do nothing.
- Existing workaround: spreadsheet of gut feel, or nothing until the first slow week of January.

## Why this works

- Market signal: today's X feed treats client scoring and late payments as live year-end topics. Operators already feel the pain; they just lack a fast, cited way to turn it into a list.
- Agent advantage: parse invoice exports, extract payment dates and amounts, scan message threads for referral or complaint language, refuse to invent scores without a source.
- Solo-operator advantage: one person who has run freelance or agency work can sanity-check the ranking and tighten the outreach tone in under an hour per pack. Domain pattern recognition is the product; the model is the clerk.

## Monetization

- Primary model: per-pack service.
- First price test: 149 EUR for the light version (invoices + short job list, up to 30 clients); 249 EUR for the full version (plus email/Slack exports). 48-hour SLA. Half price if they accept 5 days.
- Upsell: 79 EUR rush (24h); 99 EUR "draft the actual 2027 retainer offers"; 290 EUR/month retainer that refreshes the scorecard quarterly; 49 EUR per additional outreach sequence.
- Fun / public variant: publish one anonymized scorecard (synthetic data) every week as marketing. Strong year-end content.

## Validation plan

1. Riskiest assumption: a solopreneur will pay 149-249 EUR for a cited scorecard and drafts instead of sorting the spreadsheet themselves or asking ChatGPT to "summarize my clients."
2. Demand test: post one anonymized sample scorecard on X and in 3 freelancer communities. DM 20 people who just posted year-end reflections or "who to work with next year." Offer the first 5 packs at 99 EUR / 48h.
3. Success bar: 5 serious replies and 2 paid packs in 14 days. Kill if 25 outbound touches produce zero deposits.

## Execution plan (one person + agents)

**Agent 1 — Intake.** Accept CSV/PDF/XLSX/zip of invoices and optional message exports. Normalize client names. Detect currency and date format.

**Agent 2 — Payment scorer.** Calculate days-to-pay, total revenue, average job size. Flag anything >30 days.

**Agent 3 — Signal extractor.** Scan messages or notes for referral language, praise, complaints, revision requests. Tag only with source quotes.

**Agent 4 — Ranker.** Apply a simple weighted score (payment speed 30%, revenue 25%, referrals 20%, low-friction 25%). Produce the shortlists.

**Agent 5 — Outreach drafter.** Write 3-sentence notes for the top clients. Human tone, no invented results.

**Human operator.** Delete hallucinated scores, adjust ranking weights to the customer's actual priorities, export a clean PDF or Notion pack. The model does not email anyone.

Stack to start: coding + browser agents, pandas or simple CSV tools, one LLM, Stripe Payment Link, a mailbox or Notion inbox. No product UI until the fifth paid job.

## First 7-day action plan

1. Write a default scoring rubric (payment, revenue, referral, friction) and a sample synthetic pack.
2. Publish the sample + prices on a one-page site and X.
3. Send 25 outbound notes to recent year-end or client-reflection posts.
4. Run two paid pilots.
5. Time human review. Target under 50 minutes after job two.
6. Collect the actual 2027 targeting language customers end up sending.
7. Keep or kill.

## Risks and mitigations

- Incomplete data: if only invoices are uploaded, label the pack "payment and revenue only; sentiment not scored." Offer the message-export upsell.
- Privacy: isolated processing, no training on client data, delete after 30 days unless they opt in. Redact client names in any public sample.
- Over-fitting to last year's revenue: the memo explicitly says "score is a starting point, not a contract." Human operator can override.
- Getting pulled into ongoing client management: deliver the pack. Stop. Upsell the quarterly refresh if they want more.

## Open questions

- [ ] Is the first buyer a pure freelancer (high volume, lower ticket) or a small agency that already has a bookkeeper?
- [ ] Should v1 refuse jobs with fewer than 10 clients in the export?
- [ ] Is a simple CSV upload enough, or do people want a one-click QuickBooks/Stripe connect in week one?

## Success metrics

- 1 public sample scorecard this week.
- 25 outbound touches.
- 2 paid packs.
- Human review under 50 minutes on a standard 20-client year.

**Status:** Execution-ready brief for a productized past-client ranking desk.
