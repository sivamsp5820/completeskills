---
name: auth-multi-tenancy
description: Implements secure multi-tenancy and role-based access control (RBAC) for solo creators, talent managers, talent, editors, and external sponsor guests.
---

# Multi-Tenancy & RBAC Architecture

Enforces tenant isolation and role permissions across organizations and creator profiles.

## Entity Hierarchy
- **Account / User:** Authenticated user identity (email, OAuth).
- **Organization (Tenant):** The agency or solo business entity.
- **Creator Profile:** A specific creator brand/channel identity within an Organization.
- **Membership & Roles:**
  - `SOLO_CREATOR` (or `ORG_OWNER`): **Complete, unrestricted access to 100% of the platform's features.** The solo creator is the executive, agent, writer, talent, editor, QA, and accountant all in one. No feature is hidden or gated.
  - `TALENT_MANAGER`: Manages deals, contracts, and communication across all or assigned Creator Profiles in an agency.
  - `CREATOR_TALENT`: Access scoped strictly to their own Creator Profile (deals, schedule, payouts) in an agency roster.
  - `EDITOR_CREW`: Access scoped to production deliverables, raw footage links, and draft upload tasks.
  - `BRAND_GUEST`: External tokenized read-only link for review, revisions, and approval.

## Solo Creator Principle ("The One-Person Powerhouse")
A solo creator account must never be limited by role gates:
1. They have instant access to all pipelines: Deals, Contracts, Scripting, Verification, Filming, Invoicing, and Analytics.
2. They can seamlessly self-verify content, override compliance checks, generate their own invoices, and send brand review links.
3. If they ever hire a freelancer (e.g. an editor for a single video), they can invite them with restricted permissions (`EDITOR_CREW`) without losing their own master control.

## Isolation Rules
All database queries must enforce tenant separation:
- Every table holding customer data has `organization_id`.
- Content and deal tables also have `creator_id`.
- Middleware verifies permissions on every API route and Server Action.
