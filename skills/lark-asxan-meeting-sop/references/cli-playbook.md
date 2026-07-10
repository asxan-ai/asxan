# CLI Playbook

Treat these commands as workflow templates. Read the currently installed Lark CLI help before execution; flags and scopes can change.

## Preflight

```bash
lark-cli --profile <profile> auth status

lark-cli --profile <profile> calendar +freebusy --as user \
  --start '<ISO-8601 start>' \
  --end '<ISO-8601 end>'
```

Query only the target time window.

## Create a Meeting

```bash
lark-cli --profile <profile> calendar +create --as user \
  --summary '<title>' \
  --start '<ISO-8601 start>' \
  --end '<ISO-8601 end>' \
  --attendee-ids '<confirmed user or chat IDs>' \
  --description '<agenda, inputs, outputs, and links>'
```

Save the returned `event_id`. If the response omits the meeting URL, read only that event:

```bash
lark-cli --profile <profile> calendar +get --as user \
  --event-id '<event_id>'
```

Read `vchat.meeting_url` and `app_link`. If read permission is missing, authorize it and retry `+get`; do not repeat `+create`.

Common calendar scopes:

| Action | Scope |
|---|---|
| Create event | `calendar:calendar.event:create` |
| Update event | `calendar:calendar.event:update` |
| Read event | `calendar:calendar.event:read` |

## Bot Announcement

```bash
lark-cli --profile <profile> im +messages-send --as bot \
  --chat-id '<chat_id>' \
  --markdown '<announcement>' \
  --idempotency-key 'meeting-<route>-<YYYYMMDD-HHmm>'
```

Store the returned `message_id`. Stop if the same idempotency key has already succeeded.

## Meeting Artifacts

Choose the narrowest source tool available:

- known meeting record: VC meeting tool
- known minutes token: minutes tool
- known note ID: meeting-note tool
- known document URL: document tool
- task creation or update: task tool

Read only the supplied artifact. If it contains an explicit action-item section, extract it before reading the general summary.

## Verification

- Scheduling: creation response with `event_id`.
- Meeting link: single-event response with `meeting_url`.
- Announcement: send response with `message_id`.
- Handoff: source link plus structured action items.
- Writeback: changed destination plus a local or remote verification result.
