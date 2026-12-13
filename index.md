# Privacy policy

_Last updated: 2026-12-04_

Backscroll is a browser extension that exports your own chats from WhatsApp Web to files on your computer.

## What we collect

**Nothing.** Backscroll has no server, no account, no analytics, no telemetry and no advertising. The developer never receives your messages, your settings or any information about how you use the extension. The extension makes no network requests of its own and does not load remote code.

## What the extension reads

When you start an export, the extension reads the messages of the chat you have open in `web.whatsapp.com` (sender, time, text, message type, reactions, quoted text) by reading the page you are already looking at. This happens only on `web.whatsapp.com` and only when you start an export.

## What is stored, and where

Everything stays in your browser or on your computer:

| Data | Where | How long |
|---|---|---|
| Your settings (formats, filters, templates) | `chrome.storage.local` of the extension | Until you remove the extension |
| Messages for the review screen (only if you turn on "review before export") | `chrome.storage.session` | Until the browser session ends |
| A partial copy of a chat from a cancelled or failed export, so the next attempt can resume | IndexedDB of `web.whatsapp.com` | Up to 7 days, or until you press "Delete saved data" in Settings, or until an export of that chat finishes |
| The exported files | Your Downloads folder, or the location you pick | Until you delete them |

Exported files contain your chat content in plain text unless you turn on encryption (AES-GCM with a password you choose). Keep them somewhere safe. The "anonymize" option replaces sender names and phone numbers with labels such as "User 1" and removes message ids, but it does not scan message text, so names written inside messages stay.

## Permissions

- `web.whatsapp.com` access: needed to read the open chat.
- `storage`: to keep your settings.
- `downloads`: to save the exported files.

## Third parties

None. Backscroll does not share data with anyone. It is not affiliated with, endorsed by, or sponsored by WhatsApp or Meta Platforms. "WhatsApp" is a trademark of its owner.

## Your responsibility

Only export chats you are entitled to export, and respect the privacy of the other people in them and the terms of the services you use.

## Changes and contact

If this policy changes, the new version is published at https://drummingbird1.github.io/backscroll-privacy/ with a new date. Questions: open an issue at https://github.com/DrummingBird1/backscroll-privacy/issues.

Made by Solvaris · [More games, extensions and tools](https://solvaris-website.vercel.app)
