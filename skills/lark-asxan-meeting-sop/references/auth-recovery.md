# Authorization Recovery

## Principles

- Request only the scope required by the failed stage.
- Preserve existing event, message, and operation IDs.
- Do not restart device authorization while a code is still active.
- Never print or store access tokens.

## Device Authorization

1. Start a non-blocking minimal-scope flow:

```bash
lark-cli --profile <profile> auth login \
  --scope '<missing_scope>' \
  --no-wait --json
```

2. Read `verification_url` and `device_code` from the response. Treat the URL as opaque.
3. Generate and display a QR code together with the original URL:

```bash
cd /tmp
lark-cli auth qrcode '<verification_url>' \
  --output './lark-auth.png'
```

4. After the user completes authorization, resume with the same device code:

```bash
lark-cli --profile <profile> auth login \
  --device-code '<device_code>'
```

5. Retry only the failed stage. For example, if event creation succeeded and link retrieval failed, retry only the event read.

If a blocking login process is already waiting, allow that process to finish instead of starting a second flow.
