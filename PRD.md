# Product Requirements Document: AI-Powered Meta Ads Agency

**Version:** 1.2 (Content playbook added)  
**Date:** April 20, 2026  
**Author:** Brian (via Ada)  
**Status:** Draft — Ready for Client Presentation

---

## 1. Executive Summary

This agency is an AI-native Meta advertising shop built for the Andromeda era. While traditional agencies scramble to understand Meta's new AI infrastructure, we're already fluent in it.

**The Market Timing:** Meta's April 2026 rollout of Andromeda (AI ad retrieval) and Manus (AI agent in Ads Manager) has created a two-sided opportunity: advertisers are confused and need guidance, while AI-generated creative is finally good enough to outperform human-made ads at 10x the speed and 1/10th the cost.

**The Edge:** We don't just *use* AI tools—we've built automated workflows that produce Meta-optimized video ads in hours, not weeks. Clients get volume, velocity, and Meta-native creative that the algorithm already loves.

**Positioning:** "AI automation for Meta ads" — tight, niche, ownable. Inspired by @alexlindai's approach: 5 posts, 3K followers, crystal-clear value prop. No generalist bloat.

---

## 2. Problem Statement

Brands running Meta ads in 2026 face three compounding problems:

| Problem | Pain Level | Current Solutions |
|---------|-----------|-------------------|
| **Creative fatigue** — ads burn out in 5-7 days, requiring constant refresh | Critical | Expensive creative teams, stock footage mashups |
| **AI black box confusion** — Advantage+ and Andromeda make decisions brands don't understand | High | Guesswork, outdated agency playbooks |
| **Production bottleneck** — can't produce enough creative variants to feed Meta's AI | Critical | Underfed campaigns, wasted ad spend |

**The gap:** Most brands can't produce AI ad creatives at scale internally. They either pay $5K+ per video to traditional shops (slow, expensive) or try DIY tools (inconsistent, time-consuming). Neither feeds Meta's hungry algorithm fast enough.

---

## 3. Target Market

### Ideal Customer Profile (ICP)

| Attribute | Primary ICP | Secondary ICP |
|-----------|-------------|---------------|
| **Company size** | 5-50 employees | Solopreneurs with traction |
| **Monthly ad spend** | $5K-$50K | $2K-$10K |
| **Vertical** | E-commerce, coaching/courses, local services, SaaS | Info products, personal brands |
| **Sophistication** | Running Meta ads, aware they're underperforming | Knows they need ads, overwhelmed by complexity |
| **Trigger event** | Creative fatigue, ROAS decline, competitor using AI | Launch, rebrand, scaling decision |

### Verticals (Priority Order)
1. **DTC E-commerce** — highest volume, clearest ROI attribution
2. **Coaches & Course Creators** — high margins, testimonial-rich content
3. **Local Services (med spa, dental, fitness)** — repeatable playbooks
4. **B2B SaaS (SMB-focused)** — longer sales cycle but sticky

### Who We Don't Serve
- Enterprise (>$100K/month spend) — they need dedicated teams
- Brands requiring heavy compliance review (pharma, finance) — slows our velocity advantage
- Anyone not on Meta — we're specialists, not generalists

---

## 4. Service Offerings

### Tiered Packages

| Tier | **Starter** | **Growth** | **Scale** |
|------|-------------|------------|-----------|
| **Monthly Retainer** | $1,500 | $3,500 | $7,500 |
| **AI Video Ads/Month** | 4 | 12 | 30 |
| **Static Ads/Month** | 8 | 20 | 50 |
| **Ad Account Management** | Audit + setup | Partial management | Full management |
| **Advantage+ Optimization** | Setup only | Weekly optimization | Daily optimization |
| **Reporting** | Monthly snapshot | Bi-weekly + Slack | Real-time dashboard |
| **Strategy Calls** | 1x/month (30 min) | 2x/month (45 min) | Weekly (60 min) |
| **Ideal For** | Testing AI creative | Scaling what works | Full outsource |

### Add-Ons (À La Carte)
- **AI Workflow Training** — $2,500 one-time (teach your team our stack)
- **UGC-Style AI Avatars** — $500/avatar (custom trained on brand voice)
- **Landing Page Build** — $1,500/page (AI-assisted, conversion-optimized)
- **Creative Sprint** — $3,000 (20 ads in 5 days for launches/promos)

---

## 5. AI Tech Stack

### Creative Production
| Tool | Purpose | Why This One |
|------|---------|--------------|
| **Kling AI 2.0** | Video generation (primary) | Best motion quality, 1080p native |
| **Runway Gen-4** | Video generation (secondary) | Better for abstract/lifestyle |
| **Sora** | Video generation (premium) | Highest fidelity when budget allows |
| **ElevenLabs** | AI voiceover | Fastest, most natural voices |
| **HeyGen/Synthesia** | AI avatars | UGC-style talking head ads |
| **Midjourney v7** | Image generation | Photorealistic product shots |
| **Canva AI** | Rapid static variants | Speed + brand consistency |
| **CapCut** | Video editing/captions | Fast assembly, auto-captions |

### Automation & Workflow
| Tool | Purpose |
|------|---------|
| **Make.com** | Primary automation (creative pipeline, approvals, delivery) |
| **n8n** | Complex workflows, self-hosted option for clients |
| **Airtable** | Creative asset database, client approvals |
| **Slack** | Client communication, approval triggers |
| **Zapier** | Simple integrations, backup |

### Meta Ads Infrastructure
| Tool | Purpose |
|------|---------|
| **Meta Ads Manager** | Campaign deployment |
| **Advantage+ Shopping/App** | AI-optimized campaign types |
| **Andromeda** | Understanding the new retrieval layer |
| **Manus AI Agent** | Leveraging Meta's native AI assistant |
| **Triple Whale / Northbeam** | Attribution (for e-comm clients) |
| **Supermetrics** | Reporting automation |

---

## 6. Content Production Workflow

### The AI Creative Pipeline (5 Steps)

```mermaid
flowchart LR
  A["1. BRIEF\n30 min"] --> B["2. GENERATE\n2-4 hrs"]
  B --> C["3. REVIEW\n1 hr"]
  C --> D["4. APPROVE\nasync"]
  D --> E["5. DEPLOY\n30 min"]
```

**Step 1: Brief Intake** (30 min)
- Client fills Airtable form: product, audience, key messages, reference ads
- Auto-triggers Make.com workflow to prep creative brief

**Step 2: AI Generation** (2-4 hours)
- Creative lead prompts Kling/Runway/Midjourney based on brief
- Batch generate 3-5x the required variants
- ElevenLabs voiceover layered where needed
- CapCut assembly with hooks, CTAs, captions

**Step 3: Internal Review** (1 hour)
- Quality check: brand alignment, technical specs, hook strength
- Cull to best performers (2x deliverable count)
- Notes for revision if needed

**Step 4: Client Approval** (async)
- Airtable gallery view with approve/reject/revise buttons
- Slack notification for turnaround
- One revision round included

**Step 5: Deploy to Meta** (30 min)
- Upload to Ads Manager with proper naming conventions
- Set up in Advantage+ or manual campaigns per strategy
- Confirm tracking/pixels

**Total Turnaround:** 24-48 hours from brief to live (vs. 2-4 weeks traditional)

---

## 7. Competitive Differentiation

### vs. Traditional Agencies
| Factor | Traditional | Us |
|--------|-------------|-----|
| **Creative turnaround** | 2-4 weeks | 24-48 hours |
| **Cost per video** | $3,000-$10,000 | $300-$500 (effective) |
| **Volume capacity** | 2-4 ads/month | 30+ ads/month |
| **Meta AI fluency** | Learning Andromeda | Native to it |
| **Iteration speed** | Slow, expensive | Rapid, cheap |

### vs. DIY / In-House
| Factor | DIY | Us |
|--------|-----|-----|
| **Learning curve** | 50+ hours to master stack | Zero (we do it) |
| **Consistency** | Variable quality | Production-grade every time |
| **Opportunity cost** | Founder time wasted | Founders focus on business |
| **Meta expertise** | Generic tutorials | Platform specialists |

### Why We Win
1. **Speed-to-feed** — Meta's AI needs 50+ creatives to optimize. We deliver volume.
2. **Native understanding** — We're built for Andromeda, not retrofitting old playbooks.
3. **Automation-first** — Our workflows scale without linearly adding headcount.
4. **Organic proof** — Our own AI content goes viral; clients see the receipts.

---

## 8. Revenue Model

### Primary Revenue: Monthly Retainers
| Tier | Price | Target Mix | Monthly Revenue (at 20 clients) |
|------|-------|------------|--------------------------------|
| Starter | $1,500 | 40% (8 clients) | $12,000 |
| Growth | $3,500 | 40% (8 clients) | $28,000 |
| Scale | $7,500 | 20% (4 clients) | $30,000 |
| **Total** | | | **$70,000 MRR** |

### Secondary Revenue
- **AI Workflow Training:** $2,500 × 2/month = $5,000
- **Creative Sprints:** $3,000 × 3/month = $9,000
- **Add-ons (avg):** $1,000/month across clients = $5,000

### Year 1 Target
- **Month 6:** 10 clients, $25K MRR
- **Month 12:** 20 clients, $70K MRR + $19K ancillary = ~$90K/month

### Unit Economics
- Gross margin target: 70%+
- Client LTV (12-month avg): $30,000
- CAC target: <$1,500 (organic-first GTM)
- LTV:CAC ratio: 20:1

---

## 9. Go-to-Market Strategy

### The @alexlindai Playbook (Organic-First)

**Phase 1: Build the Machine (Days 1-30)**
- Launch Instagram account: "[Agency Name]" — bio: "AI automation for Meta ads. We make ads faster."
- Post 3x/week: AI-generated ad examples, before/after results, quick tutorials
- Use our own AI stack to create content (proof of concept)
- Engage heavily in Meta ads communities (Facebook groups, Twitter/X, Reddit r/FacebookAds)

**Phase 2: Demonstrate Value (Days 31-60)**
- Offer 3-5 free "AI Ad Audits" to build case studies
- Document results publicly (with permission)
- Create one viral-format explainer: "How I made this ad in 2 hours with AI"
- DM warm leads who engage with content

**Phase 3: Convert (Days 61-90)**
- Launch Starter tier publicly
- Run retargeting ads to profile visitors (eating our own cooking)
- Referral incentive: 1 month free for successful referrals
- Guest appearances on marketing podcasts (pitch the Andromeda angle)

### First 10 Clients Sources
1. **Personal network** — Brian's existing contacts (target: 2-3)
2. **Organic Instagram** — content-to-DM pipeline (target: 3-4)
3. **Facebook Groups** — value-first engagement (target: 2-3)
4. **Referrals** — from first 5 clients (target: 2)

---
## 9.1 Organic Content Playbook (The Reel Formula)

Based on analysis of 6 high-performing reference reels, every piece of top content follows the same three-layer structure. This is the exact playbook for the agency Instagram account.

### The 3-Layer Formula

| Layer | What It Does | Example |
|-------|-------------|---------|
| **Curiosity Hook** (0-2 sec) | Stops the scroll before the viewer knows the punchline | "He had no idea 😭", "Nobody is talking about this…" |
| **AI-as-Proof** (2-20 sec) | The tool working IS the content — show the output, not the process | AI-generated ad playing, agent building something live |
| **Comment Trigger** (caption) | Drives comments → DM automation → lead capture | "Comment 'ads' and I'll send you the exact workflow" |

### Reference Reel Analysis

| Creator | Hook | Engagement | Core Tactic |
|---------|------|------------|-------------|
| `stj.taneja` | "He had no idea 😭" | 757 likes | Comment "guide" → DM automation → email capture |
| `jonathonmj` | "Nobody is talking about how crazy AI is getting" | 723 likes, 59 comments | AI agent demo, curiosity + community pull |
| `pharaoh_joyce07` | AI-generated marketing video | 3,263 likes | Premium AI visuals drive organic reach at scale |
| `kxngjess` | "The best AI to use & not use, right now 💰" | High engagement | Authority positioning via tool breakdown |
| `eddiecumberbatch` | Brand marketing content | 102 likes | Quality signal — "Class" comments = peer recognition |
| `@alexlindai` | "Make ads faster with AI" | 2,963 followers / 5 posts | Tight niche, crystal CTA, zero fluff |

### The Comment Trigger Funnel

This is how organic views become booked calls — the core lead gen machine:

```mermaid
flowchart LR
  A["Post Reel\n(AI ad example)"] --> B["Comment Trigger\n\"Comment 'ads'\""]
  B --> C["ManyChat Auto-DM\nwithin 60 sec"]
  C --> D["Lead receives\ncase study / audit offer"]
  D --> E["Reply → Qualify\n→ Book call"]
  E --> F["Close as\nStarter or Growth client"]
```

**Setup requirements:**
- ManyChat account (free tier works to start, ~$15/month for Pro)
- Connect to Instagram via Meta Business Suite
- Keyword trigger: "ads", "guide", "workflow" (any word used in caption CTA)
- Auto-DM sequence: intro → value asset (case study PDF or Loom walkthrough) → soft CTA to book call
- Booking link: Calendly or Cal.com embedded in DM

### Content Calendar (Week 1-4 Template)

Post 3x/week. Rotate these 3 formats:

| Format | Frequency | Example |
|--------|-----------|---------|
| **AI Ad Demo** | 1x/week | "I made this Meta ad in 47 minutes with AI — here's how" |
| **Before/After** | 1x/week | Client ad creative: old vs. AI-generated version |
| **Insight/Opinion** | 1x/week | "Why your Meta ads are failing (and it's not your budget)" |

**Hook bank (use these verbatim or remix):**
- "Nobody in your industry is doing this yet…"
- "I made [deliverable] in [short time] using AI — here's the breakdown"
- "Your competitors are already using this. Are you?"
- "Stop paying $5,000 for ad creative. This took 40 minutes."
- "Comment '[word]' and I'll send you the exact template"

---



## 10. KPIs & Success Metrics

### Client-Facing Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| **ROAS (Return on Ad Spend)** | >3.0x for e-comm | Meta Ads Manager + attribution |
| **CPA (Cost per Acquisition)** | 20%+ improvement in 90 days | Before/after comparison |
| **Creative win rate** | >30% of ads beat control | A/B test performance |
| **Turnaround time** | <48 hours brief to live | Internal tracking |

### Internal Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| **Client retention** | >85% monthly | Churn tracking |
| **NPS (Net Promoter Score)** | >50 | Quarterly survey |
| **Revenue per employee** | >$15K/month | Financial tracking |
| **Creative production rate** | 50+ ads/week at scale | Airtable |
| **Gross margin** | >70% | P&L |

---

## 11. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Meta policy changes** | Medium | High | Diversify to TikTok/YouTube Shorts (Phase 2) |
| **AI tool pricing increases** | Medium | Medium | Multi-tool redundancy, enterprise deals |
| **Creative quality plateau** | Low | High | Continuous tool evaluation, human creative direction |
| **Client concentration** | Medium | High | No client >20% of revenue, diversify verticals |
| **Copycats** | High | Low | Speed of execution, relationship depth, workflow IP |
| **AI content detection/backlash** | Low | Medium | Transparent about AI use, focus on results not purity |

---

## 12. Roadmap

### Days 1-30: Foundation
- [ ] Register business entity
- [ ] Set up AI tool accounts (Kling, Runway, ElevenLabs, etc.)
- [ ] Build Make.com creative pipeline v1
- [ ] Create Airtable client workspace template
- [ ] Launch Instagram with 5 seed posts
- [ ] Produce 10 sample AI ads for portfolio
- [ ] Reach out to 20 warm network contacts
- [ ] Close 2-3 Starter clients

### Days 31-60: Traction
- [ ] Onboard first clients, document everything
- [ ] Produce first case study with real results
- [ ] Post 3x/week, grow to 500+ followers
- [ ] Offer 5 free AI Ad Audits
- [ ] Refine creative workflow based on client feedback
- [ ] Close 3-4 more clients (total: 6-7)
- [ ] Hire part-time creative assistant

### Days 61-90: Scale Prep
- [ ] Launch Growth tier publicly
- [ ] Automate reporting with Supermetrics
- [ ] Create client onboarding video/docs
- [ ] Run first retargeting campaign to profile visitors
- [ ] Guest on 2-3 marketing podcasts
- [ ] Hit 10 clients, $25K MRR
- [ ] Evaluate first full-time hire

---

## 13. Client Onboarding & Contracts

### Onboarding Checklist (Day 1-3 after signing)
- [ ] Signed service agreement (include: IP ownership, ad account access terms, AI disclosure clause, 30-day cancellation)
- [ ] Client grants Business Manager access (not personal ad account — always BM-level)
- [ ] Brand kit received: logo, fonts, colors, product photos/videos, USPs
- [ ] Ad account audit completed, baseline metrics documented
- [ ] Airtable workspace activated, client added
- [ ] Slack channel created, kickoff call scheduled
- [ ] First brief submitted by client

### Access Protocol
- **Always request Business Manager partner access** — never ask for login credentials
- Minimum permissions: Advertiser role on Ad Account + Page Editor on Facebook Page
- Document access dates in Airtable for offboarding

### Contract Essentials (consult attorney)
- AI disclosure: client consents to AI-generated content
- Creative IP: agency retains workflow IP; client owns final delivered assets
- Performance SLA: turnaround guarantees, not ROAS guarantees
- 30-day rolling cancellation with 2-week wind-down
- No exclusivity by default — exclusivity = 25% premium

---

## 14. Team Structure

### Solo Phase (Months 1-4, up to ~8 clients)
- **Brian** — strategy, client relationships, Meta account management, sales
- **AI tools** — creative production (Kling, Runway, ElevenLabs, etc.)
- **Make.com automations** — workflow, reporting, approvals
- Time budget: ~6 hrs/client/month at Growth tier; 10 hrs at Scale

### First Hire (Month 4-5, ~8-12 clients)
- **Creative AI Operator** (part-time → full-time)
  - Runs the generation pipeline, manages revisions
  - Frees Brian for sales and strategy
  - Hire profile: comfortable with AI tools, fast learner, eye for quality
  - Cost: ~$3,000-5,000/month to start

### Scale Phase (Month 9-12, 15-20 clients)
- Add Account Manager (client comms, reporting)
- Brian exits day-to-day execution, runs agency as CEO

---

## Appendix: Naming Ideas

(For consideration — not finalized)

- **VelocityAds** — speed positioning
- **Andromeda Agency** — Meta-native signal
- **AI Adsmith** — craft + automation
- **[Name] Creative Automation** — descriptive
- **MetaMachine** — playful, memorable

---

*This is a living document. Update as market conditions and client feedback dictate.*
