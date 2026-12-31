# Security Policy — NULL (NULL SOCIETY)

## How Pairing Works

NULL connects to your WhatsApp account as a **linked device** using a pairing code issued by [`@nullsocietyBot`](https://t.me/nullsocietyBot). Linking a device grants the bot session access to receive and process events on that account.

## Session Storage & Data Handling

- **Session credentials:** [session/auth files are isolated per-number folders on the server, and they are encrypted.]
- **Message logging:** [Incoming/outgoing message text or media are not logged, stored, rather they're discarded in memory.]
- **Who has access:** [I administers the host server running the bot.]
- **Session deletion:** [Disconnecting automatically doesn't wipe the session folder rather you get reconnected cleanly and /delnumber is used to delete your own session only by you.]

## How to Unlink Your WhatsApp Immediately

You do not need Telegram or admin approval to cut off access:

1. Open **WhatsApp → Linked Devices**.
2. Tap the linked session associated with NULL.
3. Tap **Log out**.

## Reporting a Vulnerability or Abuse

If you discover a security flaw, session leak, bypass, or unauthorized bug payload hitting the bot:

- Do **not** post account numbers, pairing codes, or session files in public issues.
- Report it privately via [t.me/Clin_ai].
- Only report issues affecting NULL or your own linked accounts.
