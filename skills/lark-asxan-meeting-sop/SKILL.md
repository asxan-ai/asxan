---
name: lark-asxan-meeting-sop
description: Run a modular Lark/Feishu meeting lifecycle for ASXAN teams. Use for calendar preflight, meeting creation, bot announcements, pre-meeting reminders, action-first meeting handoff, governance writeback, acknowledgement lookup, or a resumable end-to-end meeting SOP. Individual modules and the full state machine can be invoked independently.
---

# ASXAN Meeting SOP

Use existing Lark/Feishu calendar, IM, VC, document, task, and event tools. This Skill orchestrates those capabilities; it does not reimplement their APIs.

This is the public edition. Configure identities, chat routes, and governance destinations locally; do not commit deployment values.

## Module Selector

| Intent | Module |
|---|---|
| Check availability and permissions | Meeting preflight |
| Create a calendar event and VC link | Schedule meeting |
| Announce an existing meeting | Bot announcement |
| Remind participants before the meeting | Pre-meeting reminder |
| Extract decisions and action items | Action-first handoff |
| Update a task board or audit log | Governance writeback |
| Run all applicable stages | Full meeting SOP |

Equivalent natural-language requests should trigger the matching module. Never require the user to use an exact command phrase.

## Operating Contract

1. Treat a request that clearly names the action, time, and recipient as authorization for that specific operation.
2. A request for a draft, recommendation, or preflight does not authorize calendar creation or message sending.
3. Stop at a human approval gate before expanding recipients, changing an existing event, adding permissions, publishing externally, or overwriting records.
4. Use user identity for personal calendar operations and the configured bot identity for bot announcements.
5. Read only the specified event, meeting artifact, chat, or time window. Do not scan an entire calendar or mailbox.
6. Never store secrets, tokens, full meeting transcripts, customer lists, contracts, pricing, payment data, or production credentials.
7. Governance records contain summaries, tasks, owners, deadlines, risks, source links, gates, and verification IDs, not source-system replicas.

## Meeting Specification

Normalize the following fields before execution:

- `title`
- `route` or team
- `start`, `end`, and `timezone`
- organizer identity
- attendees or destination chat
- agenda and required inputs
- required outputs
- source links
- sending identity

Load deployment-specific values from [configuration.md](references/configuration.md). Ask only for missing fields that cannot be inferred safely.

## A. Meeting Preflight

1. Verify the configured CLI profile and identity.
2. Check only the target time window for conflicts.
3. Report conflicts, missing scopes, and the proposed next action.
4. Do not create an event or send a message.

## B. Schedule Meeting

1. Run preflight.
2. Create the calendar event as the configured user identity and request a native VC link.
3. Add only confirmed attendees or a confirmed group chat.
4. Read back the single created event to obtain its meeting URL and app link.
5. Persist the returned `event_id` immediately. Resume from that ID after authorization interruptions; never create the event again merely because link retrieval failed.

See [cli-playbook.md](references/cli-playbook.md).

## C. Bot Announcement

1. Require a meeting URL or resolvable event ID.
2. Send a standard Markdown message by default. Use an interactive card only when the request requires buttons, acknowledgement, or dynamic updates.
3. Generate an idempotency key from route and start time.
4. Include title, time, participants, meeting link, required inputs, expected outputs, and supporting links.
5. Store the returned `message_id`. Do not send again after a successful response with the same idempotency key.

## D. Pre-Meeting Reminder

1. Default checkpoints are T-24h and T-4h; allow meeting-specific overrides.
2. T-24h requests updated briefs, risks, blockers, priority opportunities, forecasts, and decisions needed.
3. T-4h summarizes missing inputs, decision queues, and cross-team gates for the meeting owner.
4. Use a scheduler or automation service for future execution. This Skill must not pretend to remain active in the background.
5. Record message or automation IDs.

## E. Action-First Handoff

1. Read only the meeting artifact explicitly supplied or directly associated with the event.
2. Extract explicit action items before decisions, risks, and general summary.
3. Produce:

```text
Meeting:
Source link:
Scope:
Decisions:
Action items: [task, owner, deadline, input, output, acceptance]
Risks:
Needs approval:
Suggested route:
Evidence IDs:
```

4. The intake bot may draft the handoff. A responsible human or governance agent owns prioritization, task linkage, and final writeback.
5. Do not archive a full transcript or make decisions on behalf of the meeting owner.

See [templates.md](references/templates.md).

## F. Governance Writeback

1. Convert the handoff into tasks, decisions, risks, gates, and the next checkpoint.
2. Reuse existing task IDs whenever possible.
3. Update only the configured task board, status record, and audit log.
4. Store verification fields such as `event_id`, meeting URL, `message_id`, and handoff source.
5. Report changed records and unresolved items.

## Full State Machine

```text
S0 Spec Ready
  -> S1 Scheduled (event_id + meeting_url)
  -> S2 Announced (message_id)
  -> S3 Preflight Ready (reminder state)
  -> S4 Handoff Drafted (source + action items)
  -> S5 Governance Logged (task IDs + audit record)
```

The lifecycle is asynchronous. Advance only the stages requested by the user, then return a resume handle for the next stage.

## Idempotency and Recovery

- Derive an operation key from route and start time.
- Use `event_id` as the unique scheduling resume handle.
- Use `message_id` and the idempotency key as announcement evidence.
- Retry only the failed stage.
- Follow [auth-recovery.md](references/auth-recovery.md) for minimal-scope device authorization.

## Return Format

```text
Meeting SOP:
- Module / State:
- Status:
- Event ID:
- Meeting URL:
- Message ID:
- Handoff source:
- Governance records:
- Approval / Risk:
- Next trigger:
```

Return only fields supported by actual evidence.
