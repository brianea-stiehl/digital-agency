# PRD Review: AI-Powered Meta Ads Agency
**Reviewer:** Ada (Codex pass)  
**Date:** April 20, 2026  
**PRD Version reviewed:** 1.0 → applied fixes in v1.1

---

## Overall Score: 8.5/10
Solid, specific, and actionable. Rare for a first draft. The positioning is tight and the @alexlindai-inspired GTM is smart. A few structural gaps that would trip up execution, now patched in v1.1.

---

## Critical Issues (fixed in v1.1)

### 1. ❌ No client onboarding / contract section
**Problem:** The PRD describes what you sell but not how you operationally onboard a client. Day 1 is chaos without this. Specifically missing:
- How you get ad account access (very common client friction point — always BM partner access, never logins)
- What legal documents are required (especially AI content disclosure — Meta's policies require this)
- IP ownership of AI-generated assets (who owns the final video?)

**Fix applied:** Added Section 13 with full onboarding checklist, access protocol, and contract essentials.

### 2. ❌ No team/capacity section
**Problem:** Revenue targets assume 20 clients at Month 12 but there's no staffing plan. A solo operator hitting 20 clients at mixed tiers is physically impossible (~150+ hrs/month of delivery). Without this, the financial projections are fantasy.

**Fix applied:** Added Section 14 with solo phase capacity math, first hire profile, and scale phase structure.

### 3. ❌ ASCII art workflow diagram (anti-pattern)
**Problem:** The Step 5 pipeline used ASCII box-drawing characters — breaks in Notion, GitHub, and Slack previews. Replaced with Mermaid.

**Fix applied:** Converted to `mermaid` flowchart.

---

## Important Improvements (for v1.2)

### 4. ⚠️ Starter pricing is thin
$1,500/month for 4 AI videos + 8 statics + setup + monthly call is underpriced relative to the tool costs and time, especially early when you're slower. Quick math:
- Kling/Runway subscriptions: ~$100-200/month
- ElevenLabs: ~$50/month
- Airtable/Make: ~$80/month
- Your time (@ 6 hrs at $150/hr): $900
- **Cost floor: ~$1,130** → margin is ~$370 on a $1,500 Starter. That's 25%, not 70%.

**Recommendation:** Price Starter at $2,000 OR reduce deliverables (2 videos, 4 statics). The 70% margin target requires either higher prices or faster production (achievable by Month 6, not Month 1).

### 5. ⚠️ Month 6 / 10 clients is aggressive with organic-only GTM
Organic Instagram builds slowly. 3 posts/week for 6 months might get Brian to 2K followers, not 10 paying clients. The Facebook groups + personal network path is more realistic for first 10.

**Recommendation:** Add a "paid seeding" budget — even $500-1,000/month in retargeting your own Instagram content gets the flywheel spinning faster. Brian should be eating his own cooking on ads.

### 6. ⚠️ Missing: Results guarantee / performance SLA language
The KPIs section shows what you measure, but doesn't define what happens when results don't hit. Clients will ask. Recommended language: "We guarantee creative turnaround within 48 hours. Campaign performance targets are directional goals, not contractual guarantees — results depend on client ad spend, offer quality, and market conditions."

---

## Minor Polish (v1.3)

- **Naming section** is buried in Appendix — promote to a decision item in GTM if it's not finalized
- **TikTok** is mentioned only as a risk mitigation, but could be a Phase 2 upsell service — worth flagging explicitly
- **Supermetrics** in the stack: solid choice, but Looker Studio (free) is often good enough for early clients. Consider tiering the reporting stack by client tier.
- **Landing page add-on at $1,500** is underpriced — market rate is $3,000-5,000 for a proper conversion page. Raise it or cut it.

---

## What's Strong — Don't Touch

✅ **ICP table** — precise, actionable, with "who we don't serve" list  
✅ **Competitive differentiation tables** — the 24-48hr vs. 2-4 weeks contrast is the killer hook  
✅ **Revenue model with unit economics** — LTV:CAC of 20:1 is a credible target  
✅ **GTM phases** — organic-first with the @alexlindai model is differentiated and authentic  
✅ **Risk matrix** — covers the right things, especially AI content backlash  
✅ **Roadmap checkboxes** — specific, dated, no vague "explore" tasks  

---

## Summary of Changes Applied to v1.1
1. Version bumped to 1.1
2. Added Section 13: Client Onboarding & Contracts
3. Added Section 14: Team Structure
4. Converted ASCII workflow diagram to Mermaid
5. Status updated to "Ready for Client Presentation"

**Not yet applied (Brian to decide):**
- Starter pricing adjustment ($1,500 → $2,000)
- Paid seeding budget addition to GTM
- Performance SLA language in Section 10
- Landing page add-on price increase
