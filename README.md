<div align="center">

# NULL — WhatsApp Anti-Bug & Account Recovery Bot

**By NULL SOCIETY**

Protect your WhatsApp account from crash bugs without losing your app data or stickers—paired directly through Telegram with no server or PC setup required.

[![Telegram Bot](https://img.shields.io/badge/Telegram-@nullsocietyBot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/nullsocietyBot)
[![Prefix](https://img.shields.io/badge/Prefix-comma_(,)-111111?style=for-the-badge)](#commands)
[![Platform](https://img.shields.io/badge/Platform-WhatsApp_Linked_Device-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](#how-to-pair--get-started)
[![Protection](https://img.shields.io/badge/Defense-Active_Recovery-crimson?style=for-the-badge)](#what-happens-when-you-get-bugged)

**[Pair Now on Telegram →](https://t.me/nullsocietyBot)**

</div>

---

## Overview

**NULL** is a **WhatsApp anti-bug and crash recovery bot** built by **NULL SOCIETY**.

Most WhatsApp bug attacks force users to **uninstall and reinstall WhatsApp**, wiping unsaved chats and favorite stickers in the process. **NULL does not promise to stop your app from crashing on impact**—instead, it provides protection and recovery so you can **get back into your WhatsApp without deleting the app**, keeping your setup and favorite stickers intact.

Pairing runs directly through Telegram via [`@nullsocietyBot`](https://t.me/nullsocietyBot), so you don't need Termux, Node.js, or a VPS to use it.

---

## What Happens When You Get Bugged

Read this before pairing so you know what to expect:

- **Your app may still crash or force-close at first.** NULL does **not** prevent WhatsApp from force-closing when a bug payload lands.
- **Do NOT delete or uninstall WhatsApp.** If your app starts force-closing, **be patient**—it is only temporary while the attack clears and the session stabilizes.
- **Your app returns to normal with your data intact.** Once recovery settles, you can open and use WhatsApp again without reinstalling, so your **favorite stickers remain intact**.
- **Turn on Godmode for stronger protection.** Without `,godmode on`, you still receive baseline protection, but it is noticeably weaker than full Godmode immunity.

---

## Features

- **Anti-Bug Recovery (No Reinstall Needed):** Lets you recover and keep using WhatsApp after a bug attack instead of wiping and deleting the app.
- **Stickers & App Setup Stay Intact:** Avoids the uninstall loop that normally costs users their favorite stickers.
- **Two-Tier Protection System:** Baseline protection runs automatically after pairing; `,godmode on` activates stronger bug immunity.
- **No-Server Telegram Pairing:** Link directly using `/addnumber` on [`@nullsocietyBot`](https://t.me/nullsocietyBot).
- **Universal Raw-Text Menu (`,setmenu text`):** Converts the bot menu into plain text that every device can display cleanly.

---

## Protection Modes

| Mode | Trigger | Protection Level | When to Use |
| :--- | :--- | :--- | :--- |
| **Default (Baseline)** | Automatic after pairing | Basic / limited protection | Passive fallback if Godmode is not enabled yet |
| **Godmode** | `,godmode on` | **Strongest available** bug immunity | Enable immediately after pairing and leave on |

> **Important:** Turn on `,godmode on` as soon as you link your account. Baseline protection helps, but it is not as strong as Godmode if someone targets your account.

---

## How to Pair & Get Started

1. **Open the Telegram Bot**
   Go to [`@nullsocietyBot`](https://t.me/nullsocietyBot) (`https://t.me/nullsocietyBot`).

2. **Join the Required Group**
   Join the Telegram group prompted by the bot *(for bot notices, pinned commands, and access verification)*.

3. **Request Your Pairing Code**
   Send your WhatsApp number in international format — **country code included, digits only** (no `+`, spaces, or dashes):
   ```text
   /addnumber 2348012345678
   ```
   *(Replace the example with your own country code and number.)*

4. **Link Your Device in WhatsApp**
   Open **WhatsApp → Linked Devices → Link a device → Link with phone number instead**, then enter the pairing code from Telegram.

5. **Open the Menu (Use a Comma, Not a Dot)**
   The bot prefix is **`,`** (comma). If you're used to typing `.menu`, **it will not respond** — send:
   ```text
   ,menu
   ```
   If the menu doesn't appear on your device after pairing, switch it to raw text that every device can see:
   ```text
   ,setmenu text
   ```

6. **Enable Bug Immunity (Godmode)**
   Activate full protection right away:
   ```text
   ,godmode on
   ```

---

## Commands

Bot prefix: **`,`** *(comma — `.menu` and other dot commands will not work)*

### Telegram Commands (`@nullsocietyBot`)

| Command | Example | Description |
| :--- | :--- | :--- |
| `/addnumber` | `/addnumber 2348012345678` | Generates a WhatsApp pairing code *(country code, digits only)* |

### WhatsApp Commands

| Command | Description |
| :--- | :--- |
| `,menu` | Displays the NULL bot menu after pairing |
| `,setmenu text` | Changes the bot menu to plain raw text that every device can see |
| `,godmode on` | Turns on bug immunity (strongest protection tier) |

---

## Troubleshooting

- **WhatsApp keeps force-closing after getting hit**
  Do not uninstall WhatsApp immediately. The bot does not prevent initial force-closes—wait patiently until the app stabilizes and goes back to normal so your favorite stickers stay intact.
- **`,menu` isn't responding**
  Check your prefix. You must use a **comma** (`,menu`), not a period (`.menu`).
- **Bot responds, but the menu won't show up**
  Send `,setmenu text` to switch the menu into raw text format compatible with all devices, then run `,menu` again.
- **`/addnumber` isn't returning a pairing code**
  Make sure you joined the required Telegram group first and typed your full number with **country code and digits only** (e.g., `2348012345678`, no `+` or leading `0`).

---

## Security & Legal

- See [`SECURITY.md`](SECURITY.md) for how linked sessions are handled and how to unlink your number at any time.
- See [`DISCLAIMER.md`](DISCLAIMER.md) for crash/recovery limitations, unofficial bot risks, and acceptable use rules.

---

## Links

- **Telegram Bot:** [`@nullsocietyBot`](https://t.me/nullsocietyBot)
## Links

- **Telegram Bot:** [`@nullsocietyBot`](https://t.me/nullsocietyBot)
- **WhatsApp Channel (Updates & Downtime Alerts):** [Join NULL SOCIETY Channel](https://whatsapp.com/channel/0029VbEPHzP4o7qKRE7vmR0G)
- **Team:** **NULL SOCIETY**
- **Support & Bug Reports:** Open an issue in this repository for pairing issues, crashes that fail to recover, or feature questions.

---

<div align="center">

*NULL SOCIETY — Recover your WhatsApp without starting over.*

</div>
