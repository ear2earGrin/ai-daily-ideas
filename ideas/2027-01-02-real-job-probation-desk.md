---
title: Real-Job Probation Desk for AI Agent Sellers
date: 2027-01-02
status: ready
category: agent implementation
tags: [agents, solopreneur, smb, freelance, testing, validation, b2b]
monetization: per-probation fees and monthly retainers
effort: small
slug: 2027-01-02-real-job-probation-desk
summary: A one-person operator plus agents runs 3-5 of a small-business client's actual recent jobs through a new agent workflow, surfaces the real failures, and ships a cited probation pack before anyone calls it live or pays a large setup fee.
---

# Real-Job Probation Desk for AI Agent Sellers

**Date:** January 2, 2027

## X signal (today)

X entering 2027 is full of two overlapping New Year themes around selling AI to small businesses:

1. Solopreneurs and indie hackers declaring Q1 goals to ship profitable one-person products and studying the ones who publish real numbers.
2. The practical failure mode of demos that never become real runs. One clear account (MMK / @teslaretire, 1 Jan): first client paid A$3,000; agents were tested only on last month's emails and transcripts; the demo looked great; the client immediately wanted more agents. When the first real monthly reporting cycle ran, the agent invented surnames and meeting dates, forced nine projects into one template, and missed the finance tables that actually mattered. Client reply: "Still a fair bit of work to do." Contrast: the working client only started paying after five real jobs on their actual work, then switched to A$100 per job.

Adjacent noise: applied-AI layers still needed for enterprises, one-person companies doing big-company work, and buyer-agents picking vendors from plain service pages. The missing productized layer is a short, cited probation on real jobs before the setup fee or the "go live" declaration.

This catalog has zero-touch managed floors (2027-01-01), many audit and exception packs, and buyer-visibility packs. It does not have a productized real-job probation desk that turns "demo on old data" into "five real runs with a failure ledger."

## Concept

Sell a **real-job probation pack** when a solopreneur, freelancer, or micro-agency is about to sell (or has just sold) an AI agent/automation to a small business and needs to prove it on the client's actual recent work before calling it live or collecting a large setup fee.

The customer (the agent seller) provides:

- the agent workflow, prompts, or tools they intend to sell
- 3-5 of the client's recent real jobs, inputs, and the human-produced outputs they already accepted (or a clear description of what "good" looked like)
- any known constraints (tools available, data they will share)

Agents plus one human operator return, within a few days:

1. A reconstructed run for each job: inputs → agent steps → output, with every invented fact or missing table tagged.
2. A failure ledger: invented names/dates, wrong templates, missed required tables, manual steps the client still had to do, and what the last approved version actually contained.
3. A scope matrix: each required element tagged `met / partial / missing / never specified` against the real accepted output.
4. A recommended posture: ready for paid per-job, needs N more free runs, or kill this workflow. Written as a recommendation, not a guarantee.
5. A short client-facing one-pager the seller can share: what worked, what still needs a human, and the proposed next step (per-job pricing or another probation week).
6. A source appendix: every claim points at a job file, timestamp, or "not in the record."

This is **not** a full custom build and **not** a promise the agent will never fail. It is a productized probation desk: agents draft the runs and ledger, a human ships a pack both sides can trust before money or "live" status changes hands.

## Target user

- Primary buyer: solopreneurs and freelancers already selling (or about to sell) AI agents/automations to local service businesses who have seen or fear the "demo looked perfect, first real cycle failed" outcome.
- Urgent pain: the demo on last month's data went well, the client is ready to pay a large setup fee or wants more agents, but the seller has never run the workflow on a real accepted job. Or they already did five free jobs ad-hoc and want a repeatable pack for the next client.
- Existing workaround: demo on old data and hope, do unstructured free jobs, or demand a big retainer before any real work is seen.

## Why this works

- Market signal: a concrete, recent public case of the exact failure (demo ≠ real run) and the exact success pattern (five real jobs first, then per-job pricing). Buyers are already talking about one-person businesses; the missing piece is a short, cited probation that builds trust without a large upfront fee.
- Agent advantage: ingest messy real jobs, align outputs to the accepted human version, refuse to invent facts that are not in the record, keep a citation ledger.
- Solo-operator advantage: one person can run 3-6 probation packs a week once the template is stable. The moat is the judgment about what still needs a human and the relationship, not the model.

## Monetization

- Primary model: per-probation service + optional follow-on managed run.
- First price test: 190 EUR for a 3-job probation pack (cited failure ledger + one-pager); 290 EUR for 5 jobs or when the workflow needs material cleanup. Then optional 49-99 EUR per additional real job or 149 EUR/month managed run once it graduates.
- Upsell: 99 EUR "client share pack" (cleaned one-pager + suggested per-job language); 190 EUR/month full managed ops after probation; public sample probation as marketing.
- Fun / public variant: publish one anonymized before/after (demo-on-old-data version vs real-job failure ledger) as a short X thread.

## Validation plan

1. Riskiest assumption: a solopreneur who already sells (or plans to sell) AI to SMBs will pay 190 EUR for a cited real-job probation pack instead of demoing on old data or doing unstructured free jobs.
2. Demand test: post one short before/after sample on X and in 2-3 freelancer/indie-hacker groups. DM 20 people who recently posted about selling agents to small businesses, client abandonment after setup, or "how do you test before going live." Offer the first 4 packs at 129 EUR with a 5-day SLA.
3. Success bar: 5 serious replies and 2 paid packs in 14 days. Kill if 25 outbound touches produce zero deposits.

## Execution plan (one person + agents)

**Agent 1 — Intake.** Accept the workflow description, tools, and 3-5 real job packages (inputs + accepted human outputs). Detect what "good" looked like.

**Agent 2 — Run reconstructor.** Replay or re-execute the agent steps on the real inputs. Tag every invented fact, wrong template, or missing required element.

**Agent 3 — Ledger and matrix writer.** Fill the failure ledger and scope matrix. Every cell must cite a source id or `not-in-record`.

**Agent 4 — One-pager writer.** Client-facing summary and recommended next step (more free runs, per-job pricing, or stop).

**Human operator.** Delete invented facts, adjust the recommended posture, export the pack, and record the short handoff. Never let the model email the end client.

Stack to start: existing coding/browser agents, one LLM, Stripe Payment Link, a mailbox or Notion inbox. No product UI until the fifth paid pack. Client laptop installs and full custom software builds are explicitly out of scope for v1.

## First 7-day action plan

1. Write a default probation standard (what counts as a real job, an accepted output, an invented fact, a required table).
2. Convert one public or synthetic workflow into a sample pack (demo-on-old-data vs real-job ledger).
3. Publish the sample + prices.
4. Send 25 outbound notes to recent agent-to-SMB sellers or "how do you test" posts.
5. Run two paid pilots.
6. Time human review. Target under 75 minutes per simple 3-job pack after job two.
7. Keep or kill.

## Risks and mitigations

- Client data and access: process only what the seller already has permission to use; isolate runs; delete after 30 days unless they opt in; never store end-client credentials on a shared machine.
- Over-promising reliability: the pack includes a failure ledger and a recommended posture; it is not a claim of zero future failures.
- Scope creep into full custom software or free ongoing work: v1 is a fixed 3-5 job probation. Ongoing runs are a later upsell.
- Appearing to compete with the seller's own offer: position as the probation layer that lets them sell with evidence; optional white-label language.

## Open questions

- [ ] Is the first buyer the person who already has a failed install, or the person about to sell their first SMB agent?
- [ ] Should v1 refuse workflows where the seller cannot supply any real accepted human outputs?
- [ ] Is a simple PDF pack enough, or do buyers expect the agent re-run in their own stack on day one?

## Success metrics

- 1 public before/after sample this week.
- 25 outbound touches.
- 2 paid packs.
- Human review under 75 minutes on a standard 3-job probation.

**Status:** Execution-ready brief for a productized real-job probation desk.
