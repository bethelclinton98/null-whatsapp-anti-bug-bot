# Security Policy — NULL (NULL SOCIETY)

## How Pairing Works

NULL connects to your WhatsApp account as a **linked device** using a pairing code issued by [`@nullsocietyBot`](https://t.me/nullsocietyBot). Linking a device grants the bot session access to receive and process events on that account.

## Session Storage & Data Handling

- **Session credentials:** [REPLACE: State where session/auth files are stored, e.g., isolated per-number folders on your server, and whether they are encrypted at rest.]
- **Message logging:** [REPLACE: State truthfully whether incoming/outgoing message text or media is logged, stored, or discarded in memory.]
- **Who has access:** [REPLACE: State who administers the host server running the bot.]
- **Session deletion:** [REPLACE: State whether disconnecting automatically wipes the session folder or which Telegram command deletes it, if any.]

## How to Unlink Your WhatsApp Immediately

You do not need Telegram or admin approval to cut off access:

1. Open **WhatsApp → Linked Devices**.
2. Tap the linked session associated with NULL.
3. Tap **Log out**.

## Reporting a Vulnerability or Abuse

If you discover a security flaw, session leak, bypass, or unauthorized bug payload hitting the bot:

- Do **not** post account numbers, pairing codes, or session files in public issues.
- Report it privately via [REPLACE: your admin Telegram handle or security contact email].
- Only report issues affecting NULL or your own linked accounts.
