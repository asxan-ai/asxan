# Deployment Configuration

Keep deployment-specific routing outside the public Skill. Do not commit tokens or credentials.

## Required Values

| Key | Example | Purpose |
|---|---|---|
| `lark_profile` | `<profile>` | CLI profile used for authenticated operations |
| `organizer_identity` | `user` | Identity used for calendar events |
| `bot_identity` | `bot` | Identity used for bot announcements |
| `chat_aliases` | `team: <chat-id>` | Approved chat aliases and IDs |
| `default_timezone` | `Asia/Shanghai` | Default meeting timezone |
| `governance_workspace` | `<path>` | Optional local task and audit workspace |
| `task_board` | `<path-or-url>` | Optional task board destination |
| `status_record` | `<path-or-url>` | Optional status record destination |

## Example

```yaml
lark_profile: "<profile>"
organizer_identity: "user"
bot_identity: "bot"
default_timezone: "Asia/Shanghai"
chat_aliases:
  management: "<chat-id>"
  exploration: "<chat-id>"
governance_workspace: "<workspace>"
task_board: "<task-board>"
status_record: "<status-record>"
```

Chat IDs are routing pointers, not authorization. Never send to a configured chat unless the user explicitly names the destination or a pre-approved automation owns that action.

## Data Boundary

Safe to persist: meeting summaries, source links, tasks, owners, deadlines, gates, risks, states, and verification IDs.

Do not persist: secrets, tokens, full transcripts, customer lists, contracts, pricing floors, payment details, account credentials, or production configuration.
