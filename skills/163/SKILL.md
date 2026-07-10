---
name: "163"
description: Human-in-the-loop business research SOP for the logged-in NetEase Foreign Trade service. Use when a user explicitly requests targeted company research through the visible SaaS UI, with zero paid-credit actions by default, bounded batches, business-contact privacy controls, action logging, quality review, and no outbound email. Triggers include “163 account-name”, “163 batch batch-id”, and “163 next”.
---

# 163 Business Research SOP

Turn targeted research in a logged-in SaaS interface into a controlled, auditable workflow. This Skill does not authorize outreach, bulk scraping, access-control bypass, or paid data actions.

This is the public edition. Internal customer cases, CRM paths, trackers, and organization-specific operating rules are intentionally omitted.

## Preconditions

- The user is authorized to access the SaaS account and target companies.
- A human-owned browser session is already logged in.
- The output schema and restricted storage location are configured.
- Applicable platform terms, privacy law, and organizational policy permit the planned research.

If any precondition is uncertain, stop and ask for clarification.

## Scope

Allowed:

- research a user-specified company or bounded batch;
- verify the company entity using legal name, domain, industry, and visible evidence;
- collect business-role information that the UI exposes without a paid action;
- record company-level research, visible business contacts, email-pattern evidence, and collision signals;
- produce a quality-controlled research handoff.

Not allowed:

- sending marketing email or other outreach;
- bypassing access controls, CAPTCHAs, paywalls, masks, or export restrictions;
- activating paid credits without explicit per-target authorization;
- collecting sensitive personal data unrelated to a legitimate business purpose;
- unattended bulk crawling or parallel agents sharing one logged-in browser session;
- committing contact-level data to a public repository.

## Invocation

| Request | Behavior |
|---|---|
| `163 <account>` | Research one configured account |
| `163 <account1,account2>` | Research a bounded explicit set |
| `163 batch <id>` | Resume a configured batch |
| `163 next` | Select the next pending target from the configured tracker |

Default to 1-3 companies per batch. A larger batch requires a demonstrated safe throughput and explicit approval.

## Five-Stage Pipeline

1. **Select**: resolve the requested account IDs and load only the minimum company metadata needed for entity verification.
2. **Research**: use the logged-in UI serially, one company at a time.
3. **Quality control**: verify entity match, role relevance, visible-data limits, and zero paid actions.
4. **Audit**: compare captured counts, pattern evidence, restricted-data placement, and tracker state.
5. **Writeback**: update the configured restricted record and a non-personal progress tracker.

Do not skip stages. Retry a failed company explicitly; never silently mark it complete.

## Per-Company SOP

### 1. Visibility Probe

Record what the free UI visibly exposes before opening details:

- visible company matches;
- visible business-contact count;
- whether email or phone data is complete, masked, or absent;
- whether an action is marked as paid.

Do not click a paid or unmasking action.

### 2. Verify the Company Entity

Search by legal company name and confirm with the official domain plus at least one additional business fact. Reject same-name companies with mismatched domains or industries.

If the exact entity is not found, use a documented fallback sequence such as domain, brand, then parent company. Record every attempted query when blocked.

### 3. Collect Relevant Business Roles

Use filters available in the normal UI to find relevant functions such as procurement, supply chain, quality, research, operations, or executive management.

Collect only information visibly available under the authorized account and necessary for the defined business purpose. Stop when the role threshold is met; do not exhaustively enumerate people.

When browser tooling is used, extract only content already rendered in the current UI. Do not call hidden bulk endpoints or bypass interface controls.

### 4. Email-Pattern Evidence

- Use complete, visible business emails as evidence.
- Never use masked addresses as pattern samples.
- Require multiple independent samples before assigning high confidence.
- Mark any inferred address as inferred and disallow outreach until separately verified.

### 5. Collision and Ownership Signals

Treat a platform “colleague activity” signal as a weak observation, not authoritative ownership. Use the configured CRM or account owner field as the source of truth for internal coordination.

### 6. Writeback

Write contact-level data only to the configured restricted store. Keep the progress tracker limited to company IDs, counts, booleans, dates, statuses, and role categories; do not place names, emails, or phone numbers in a public or version-controlled tracker.

## Suggested Restricted Schema

```yaml
research_status: complete | partial | minimal | blocked
entity_verified: true | false
verification_evidence: []
free_visible_count: 0
paid_actions_used: 0
business_contacts:
  - name: <restricted>
    role: <business role>
    email: <restricted or null>
    email_inferred: false
    outreach_allowed: false
email_pattern:
  pattern: <pattern or null>
  confidence: low | medium | high | none
collision_signal:
  platform_observation: false
  authoritative_owner: <restricted reference or null>
research_notes: <non-sensitive summary>
```

The schema is illustrative. Follow the destination system's own field definitions and retention policy.

## Completion States

- `complete`: entity verified and the configured research threshold met.
- `partial`: entity verified but the visible free data is insufficient.
- `minimal`: only public company-level evidence is available.
- `blocked`: the entity cannot be verified after documented fallback attempts.

Partial and minimal are valid outcomes. Never fabricate data to force completion.

## Browser Reliability

- Re-read the page after dialogs or navigation change the DOM.
- Treat element references as short-lived.
- Clear or verify input values before typing; do not assume a fill operation replaces text.
- Use screenshots for visual verification and accessibility snapshots only when element references are needed.
- Prefer small structured extraction from the currently rendered page over capturing an entire large accessibility tree.
- Stop on login loss, unexpected paid prompts, anti-automation warnings, or uncertain target identity.

## Audit Checklist

- Correct legal entity and domain.
- Roles match the configured business purpose.
- Captured contact count does not exceed the free-visible count.
- No masked email was treated as evidence.
- Inferred addresses are labelled and blocked from outreach.
- Paid actions used equals zero unless separately authorized.
- Contact-level data is absent from public or version-controlled files.
- Tracker and restricted record agree on status and counts.

## Return Format

```text
163 Research:
- Target / Batch:
- Status:
- Entity verification:
- Visible data level:
- Relevant roles captured:
- Paid actions used:
- Risks / Blocks:
- Restricted writeback:
- Tracker update:
- Next step:
```

Do not include contact-level personal data in the conversational summary.
