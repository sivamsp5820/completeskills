---
name: video-production-verifier
description: Verifies video planning markdown, script compliance against sponsor briefs, mandatory talking points, FTC disclosures, and production readiness across each stage.
---

# Video Production Verifier

Performs automated and guided verification checks on each video project before shooting, editing, and publishing.

## Verification Gates

### 1. Pre-Production / Script Verification Gate
Before camera rolls:
- **Talking Points Audit:** Cross-checks script markdown against the parsed sponsor brief to ensure all required claims are included.
- **Negative Constraint Check:** Flags forbidden words, competitor brand names, and negative associations.
- **CTA Verification:** Ensures promo code, custom link/UTM format, and on-screen graphic notes are specified.

### 2. Production / Shooting Gate
- Shot list completion: Checks off primary A-roll, product B-roll close-ups, and demo screencasts.
- Asset link check: Ensures raw footage folder (Drive/Dropbox/local) is linked.

### 3. Post-Production / Brand Sign-Off Gate
- **Draft Cut Verification:** Verifies integration start time, duration (e.g. minimum 60s), and seamless transition.
- **Legal & Compliance:** Confirms FTC disclosure placement (#ad, on-screen text, YouTube "Includes paid promotion" checkbox).
- **Description & Links Audit:** Verifies video description text, pinned comment draft, and affiliate/sponsor links.

## Output Schema
- **Status:** `Pass` / `Warnings` / `Blocked`
- **Missing Items:** List of omitted talking points or required assets.
- **Readiness Score:** Percentage of production criteria fulfilled.
