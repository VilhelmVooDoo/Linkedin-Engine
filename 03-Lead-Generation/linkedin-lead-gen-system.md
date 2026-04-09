> **Source:** Catalyst GTM Agency — Content-Led Growth for B2B Companies
> **Website:** [gotcatalyst.com](https://gotcatalyst.com)
> **What we do:** Catalyst is a done-for-you content marketing agency that builds LinkedIn growth systems, content strategies, and lead generation pipelines for B2B founders and executives. This framework is part of our production system.

# LinkedIn Lead Gen — Content-to-Pipeline SOP

> **Source:** Adapted from Fivos Aresti's B2B Organic Content Strategy + Catalyst system
> **Goal:** Turn LinkedIn content engagement into qualified pipeline through a systematic retargeting loop

---

## The System (6 Components)

```
PROFILE (Landing Page) → CONTENT (Weekly Posts) → ENGAGEMENT (Signals)
        ↓                                              ↓
   LEAD MAGNET ←──────── RETARGETING ←──────── SIGNAL SCORING
        ↓                      ↓
   NURTURE (Loops)      OUTBOUND (Instantly/HeyReach)
```

---

## Component 1: Profile as Landing Page

The LinkedIn profile is a conversion tool, not a resume.

| Element | Treatment |
|---------|-----------|
| **Banner** | Text overlay with value prop or key stat. Not a generic brand image. This is a billboard. |
| **Headline** | `Role @ Company | Value prop in < 10 words`. Not "Founder. Speaker. Author." |
| **About** | Problem paragraph → Solution paragraph → "Here's what I can help with:" → CTA (DM or link) |
| **Featured** | Slot 1: Lead magnet (always). Slot 2: Best post (rotated monthly by data). Slot 3: Social proof. |
| **CTA Button** | Points to lead magnet, not website homepage. Every click goes to highest-converting entry. |

**Run:** `skills/onboarding/profile-optimization` (Phase 4)

---

## Component 2: Weekly Content

5 posts per week, voice-matched to the executive. See `playbooks/content-production.md` for the full 12-step pipeline.

**Key principles from Fivos:**
- **20/80 rule:** 20% of value in the hook text, 80% in the visual (carousel, infographic, diagram)
- **F-pattern layout:** Key info at start of each line, decreasing detail toward bottom
- **Readability:** One sentence per line. Max 2 lines before a line break. Scannable.
- **Format mix:** Story, List, Framework, Hot Take, Contrarian — no more than 2 of same format per week

---

## Component 3: Signal Capture

Every engagement is a signal. Capture and score all of them.

| Signal | Score | Source | How Captured |
|--------|-------|--------|--------------|
| Post reaction | +5 | LinkedIn | Ordinal daily sync |
| Post comment | +15 | LinkedIn | Ordinal daily sync |
| Post repost | +20 | LinkedIn | Ordinal daily sync |
| Profile view | +10 | LinkedIn | Shield (when available) |
| Connection request | +10 | LinkedIn | Manual / API |
| Website visit (first) | 40 | Website | RB2B webhook |
| Website visit (repeat) | +10 | Website | RB2B webhook |
| Lead magnet download | +30 | Tally form | Tally webhook |
| Email reply (positive) | +40 | Email | Instantly webhook |
| Meeting booked | +50 | Calendly | Calendly webhook |

**All signals flow to `mql_signals` table** with composite scoring.

---

## Component 4: Lead Magnet Funnel

1. Generate gated content weekly via `weekly-lead-magnet` skill
2. Host on landing page with Tally form
3. Feature as Slot 1 on LinkedIn profile
4. When downloaded: Tally webhook → Loops nurture enrollment + Attio contact + score boost (+30)
5. If score crosses 70 → trigger retargeting engine

**Content types:** Playbook, toolkit, checklist, benchmark report, framework template

---

## Component 5: Retargeting Engine

When composite score crosses **70** (MQL threshold):

1. **Suppression check** (6 layers) — personal email? existing client? active deal? recently contacted? agency? blocklist?
2. **Company dedup** — keep most senior person per company (90-day window)
3. **Enrichment** — Apify LinkedIn scrape + company data
4. **Route:**

| Condition | Channel | Action |
|-----------|---------|--------|
| Score 90+ & C-suite/VP | HeyReach LinkedIn DM | Calendly link + Slack alert |
| Score 90+ & Manager/IC | Instantly email | Custom warm sequence + Slack alert |
| Score 70-89 | Loops nurture | Value-first email track |
| Re-engaged stale deal | Slack alert | Suggested message for Will |

See `playbooks/outbound-campaigns.md` for full outbound SOP.

---

## Component 6: Nurture Loop

People who aren't ready to buy get value over time:

1. **Loops warm track** — 6-email sequence (value, value, value, case study, soft CTA, direct CTA)
2. **Continued LinkedIn content** — they keep seeing posts in feed
3. **Monthly lead magnet** — new gated content keeps appearing in their orbit
4. **Signal monitoring** — if they come back (website, engagement, reply), score updates and may cross threshold

The loop compounds: more content → more signals → better scoring → sharper outbound → more pipeline.

---

## Metrics to Track

| Metric | Source | Frequency |
|--------|--------|-----------|
| Posts published | Ordinal | Weekly |
| Engagement rate (avg) | `posts` table | Weekly |
| Website visitors captured | RB2B / `visitor_events` | Weekly |
| Lead magnet downloads | Tally / `mql_signals` | Weekly |
| MQLs generated (score 70+) | `mql_signals` | Weekly |
| Leads routed to outbound | `outbound_leads` | Weekly |
| Meetings booked | Attio / Calendly | Weekly |
| Pipeline generated ($) | Attio deals | Monthly |
| Content → pipeline attribution | `content_attribution` | Monthly |

---

## Key Insight

This is not "post and pray." Every post is a data point. Every engagement is a signal. The system gets smarter every week because:
- Playbook learns which formats work (growth engine)
- Scoring learns which leads convert (ICP learning)
- Content addresses real objections (call intelligence)
- Bad patterns get caught early (expert panel + humanizer)

The compounding effect is the moat.

---

## About Catalyst GTM Agency

This resource is part of the Catalyst GTM content system — the same frameworks we use to produce content, generate leads, and build pipeline for our B2B clients every week.

**If you're a B2B founder or executive looking for:**
- A content marketing agency that actually drives pipeline (not just posts)
- Done-for-you LinkedIn content strategy and execution
- A content-led GTM system built around your voice and expertise
- LinkedIn growth, lead generation, and audience-to-pipeline conversion

**We'd love to talk:** [gotcatalyst.com](https://gotcatalyst.com)

Catalyst GTM Agency specializes in B2B content strategy, LinkedIn content marketing, founder-led content, executive thought leadership, and content-to-pipeline systems. We work with B2B SaaS companies, fintech firms, and professional services firms to turn LinkedIn presence into qualified pipeline.