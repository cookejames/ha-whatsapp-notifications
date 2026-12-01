# Changelog

## 0.1.3

- **Fix:** since 1 Dec 2026 WhatsApp rejects every connection and login with status 405 when the client reports an outdated WhatsApp Web version, and the version Baileys reports is already behind (Baileys issue #2943). The gateway now reads the live client revision from web.whatsapp.com first, then falls back to Baileys' stored version, then the last version that worked, then a built-in constant (raised to 2.3000.1056722174). A 405 makes the next reconnect fetch the version again instead of reusing the 6-hour cache. The log line "Using WA Web version" shows which version was used and where it came from.

## 0.1.2

- **Fix:** Baileys warned at startup that disabling all history sync prevents it from learning phone-number/LID mappings, which can make the session unstable. The gateway now allows only the small `INITIAL_BOOTSTRAP`, `PUSH_NAME` and `NON_BLOCKING_DATA` syncs. Bulk message history (`FULL`, `RECENT`, `ON_DEMAND`) and status sync stay off, and nothing from any sync is stored.
- **Docs:** the security model now says plainly that add-ons using host networking share Home Assistant Core's internal address. The source-IP check cannot exclude them, so the API key is the only barrier for those add-ons.

## 0.1.1

- **Fix:** the add-on failed to start on Home Assistant OS with `/bin/sh: can't open '/init': Permission denied`. The AppArmor profile now allows s6-overlay's start-up (`/init`, `/package`, `/command`, `/run`) plus the capabilities, signals and unix sockets it uses.
- **CI:** a new job runs the add-on under its AppArmor profile and fails on any denial.

## 0.1.0

Initial release.

- **WhatsApp Gateway add-on:** links to WhatsApp as a companion device using Baileys (`@whiskeysockets/baileys` 7.0.0-rc14, pinned exactly). Pairing by code or QR, authenticated API, rate-limited send queue, ingress status page.
- **WhatsApp (Gateway) integration:** config flow with reauth, notify entities per person or group, `whatsapp.send_message` (text, image URL or path, document, captions) and `whatsapp.list_groups` services, and a connectivity binary sensor.
