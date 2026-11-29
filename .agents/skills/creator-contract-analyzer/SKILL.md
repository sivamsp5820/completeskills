---
name: creator-contract-analyzer
description: Analyzes sponsorship and brand deal contracts for creators, identifying perpetual rights, IP ownership traps, broad exclusivity, unlimited revisions, and unfavorable payment terms.
---

# Creator Contract Analyzer

Analyzes sponsorship agreements, Statements of Work (SOW), and master service agreements (MSA) to protect content creators and agencies from predatory terms.

## What It Analyzes

1. **Usage Rights & Ownership Traps:**
   - Detects *perpetual* or *in perpetuity* licensing vs. time-bound usage rights (e.g., 30, 60, or 90 days).
   - Flags work-for-hire provisions transferring full copyright/ownership of creator assets to the brand.
   - Identifies whether paid whitelisting/boosting (Meta Spark Ads, TikTok Spark Ads) has a hard end date.

2. **Exclusivity Scope:**
   - Detects overbroad category exclusivity (e.g., "all beverages" vs. "energy drinks only").
   - Flags excessive exclusivity periods before or after publish date.

3. **Deliverables & Revisions:**
   - Revisions cap: Flags open-ended or unlimited rounds of revisions. Recommends standard limit of 1–2 rounds.
   - Kill fee / cancellation clauses: Ensures 50%–100% kill fee if brand cancels after filming begins.

4. **Payment Terms & Penalties:**
   - Highlights payment schedules exceeding Net-30 (e.g., Net-60 or Net-90).
   - Invoicing requirements and late fee provisions.

## Output Schema
When analyzing a contract, provide:
- **Risk Score:** Low / Medium / High / Critical.
- **Red Flags Summary:** Bullet points with exact clause citations and risks.
- **Recommended Redlines:** Drop-in replacement counter-language for the creator/agency.
