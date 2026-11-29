---
name: deliverable-brief-parser
description: Ingests unstructured brand emails, PR briefs, and PDF guidelines to extract clean deliverable checklists, strict dos/don'ts, talking points, and due dates.
---

# Deliverable Brief Parser

Transforms chaotic sponsor email threads, PDF decks, and guidelines into an actionable, step-by-step production checklist.

## Extraction Targets

1. **Key Milestones & Deadlines:**
   - Script / Concept Due Date
   - First Draft Video Cut Due Date
   - Feedback Window (e.g. brand must review within 48h)
   - Go-Live Date & Time Window

2. **Required Deliverables:**
   - Video length, platform, aspect ratio (16:9 vs 9:16).
   - Pinned comment requirement, UTM tracking links, discount promo codes.
   - Social amplification posts (IG Stories, Tweets, Community tab).

3. **Mandatory Talking Points & Call to Actions (CTAs):**
   - Must-say brand claims or product benefits.
   - Exact CTA (e.g., "Click the link in description and use code CREATOR20 for 20% off").

4. **Strict "Do Not Say" / Compliance Rules:**
   - Competitor mentions to avoid.
   - FTC / ASA disclosure requirements (#ad, "Sponsored by").
   - Brand safety guidelines (no swearing during integration window, etc.).

## Output
Structured JSON/Markdown deliverable object that automatically populates the CRM deal task board and production calendar.
