# Backlog

A holding area for ideas we want to revisit — not immediate priorities, but worth building properly.

---

## Echo: Contextual Multi-Year Pricing Intelligence

**Status:** Idea — not started
**Suggested tool/owner:** Echo
**Added:** 2026-05-19

### The problem

When producing single and multi-year renewal quotes, we're currently doing it ad hoc. A recent example: Pennsylvania College of Tech were up for renewal (with us since 2024, strong student engagement) and a colleague produced the following:

> 1 year: $10,500 (5% increase)
> 2 year: $21,000
> 3 year: £30,000 (10% decrease)

The pricing logic and discount curve weren't grounded in consistent data — and there's an open question about whether multi-year discounting is being applied coherently across accounts.

### The idea

Build a lightweight, contextual pricing aid — likely within **Echo** — that pulls together the key signals before a quote is generated, so the rep or CS person is working from a consistent baseline rather than intuition.

**Data points to pull in automatically:**
- Student headcount (current and trend)
- Last year's price / contract value
- Renewal date
- Funding source (e.g. Title III, institutional budget, grant-backed)
- Engagement score or usage metrics

**Insights layer:**
- How have recent proposals at similar accounts gone? (accepted, negotiated, churned)
- What multi-year discount curves have we offered historically?
- Any notes from HubSpot on the account's budget sensitivity or past negotiation

### What we already have (don't stand down)

- The Slack nudge/note is useful — it prompts a real conversation, keep it
- HubSpot notes + the quote itself are probably sufficient for now as a manual baseline

### The gap

There might be a simple, neat hack here — not a full pricing engine, just enough to surface the right data points and recent comparable proposals at the moment of quoting, so multi-year pricing feels consistent and contextual rather than improvised.

### Next step (when we pick this up)

1. Audit what data Echo already has access to (students, renewal date, last price, funding source)
2. Check if HubSpot notes and deal history are surfaceable via Echo
3. Define the 3–4 signals that would meaningfully improve consistency
4. Prototype a simple prompt/template that Echo could run at quote time

---
