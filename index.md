# Privacy policy

_Last updated: 2026-12-18 (version 2.0.0)_

Backscroll is a browser extension that saves your own WhatsApp chats as files on your computer.

## What we collect

**Nothing.** Backscroll has no server, no account, no analytics, no telemetry and no advertising. The developer never receives your messages, your settings or any information about how you use the extension. The extension makes no network requests of its own and does not load remote code.

To do its work, the extension handles personal communications and website content on your computer. They are not sent to the developer or to anyone else.

## What the extension reads

- **The chat that is open in `web.whatsapp.com`.** The content of messages is read only after you start an export or run Diagnostics: sender (name, and phone number or WhatsApp id), time, text, type of message, reactions, quoted text, poll options, the address in a message, names, sizes and lengths of files, whether a message was edited, forwarded or starred, and the ids of messages and chats.
- **The name of the open chat and the ids of its messages** are also read when you open the popup or click in the chat list. They are used only in memory, to tell one chat from another.
- **A WhatsApp export file (ZIP or TXT) that you choose**, including its photos, videos and voice messages. It is read on your computer and never uploaded.

When Backscroll recognizes that Advanced Chat Privacy is on, it does not export the chat. It writes only a placeholder for view-once messages and does not recover deleted messages.

## What is stored, and where

Everything stays in your browser or on your computer:

| Data | Where | How long |
|---|---|---|
| Your settings (file types, fields, filters, templates, and the words you chose to hide in the copy without names) | `chrome.storage.local` of the extension | Until you remove the extension |
| The version you updated from, and whether you closed its summary in the popup | `chrome.storage.local` | Until the next update |
| A copy of the settings of version 1, made once by the update | `chrome.storage.local` | 30 days |
| The last export: name of the chat, number of messages (in all and of each type), whether it was complete, date | `chrome.storage.local` | Until the next export, or until you delete the saved data |
| How your WhatsApp Web writes dates (day first or month first) | `chrome.storage.local` | Until you delete the saved data |
| Messages of a chat whose export was not finished, so that it can go on | IndexedDB of the extension | 7 days |
| Messages of a finished export, or of an export file you opened, for the archive page, with the messages you starred, left out or hid | IndexedDB of the extension | 1 day, unless you choose "Keep this chat in the browser" |
| A page that waits for the print window | IndexedDB of the extension | Until it is opened, at most 1 day |
| The exported files | Your Downloads folder, or the location you pick | Until you delete them |

Data past its time is deleted the next time the browser starts, the extension is updated or begins to work, or you open the popup or the archive page.

Photos, videos and voice messages from an export file are not stored by the extension. They are read from the file while it is open.

Insights on the archive page are worked out in the page each time it opens and are not stored. The page that opens after an update is part of the extension and loads nothing from the internet. Its links, and the links in the popup and the settings, to the Solvaris site and to Ko-fi, Buy Me a Coffee and Patreon, open only when you click them, and carry no information about you.

"Delete all saved data" in Settings, Privacy deletes everything in this table except your settings, their version 1 copy and the files you saved. Removing the extension deletes everything except the files.

Version 1 kept unfinished exports in the storage of `web.whatsapp.com`. The update moves the ones that clearly belong to one chat and are not older than 7 days, deletes the rest, and tells you how many it moved and how many it deleted because they held more than one chat. If you press "Delete all saved data" before that, the old ones are deleted the next time a WhatsApp Web tab opens.

## The files

Exported files hold the chat in plain text, unless you turn on encryption (AES-256-GCM, with a key made from a password you choose). There is no way to recover a lost password. Keep the files somewhere safe.

"Make a copy without names" replaces the names of the people in the chat with labels such as "Person 1", removes phone numbers, emails and message ids, and empties notices. It lists parts of these names that are still in the text. Names of other people that appear in the messages are not found. It is not full anonymity: the text itself can still tell who wrote it.

## Permissions

- `web.whatsapp.com` access: to read the chat you export.
- `storage`: to keep your settings, the details of the last export and the date order.
- `downloads`: to save the exported files and to know that they were saved completely.

## Limited Use

The use of information received from Google APIs will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements. The data is used only to make the files you ask for. It is not sold, not transferred, not used for advertising or credit decisions, and no person reads it.

## Third parties

None. Backscroll does not share data with anyone. It is not affiliated with, endorsed by, or sponsored by WhatsApp or Meta Platforms. "WhatsApp" is a trademark of its owner.

## Your responsibility

Only export chats you are entitled to export, and respect the privacy of the other people in them and the terms of the services you use.

## Changes and contact

If this policy changes, the new version is published at https://drummingbird1.github.io/backscroll-privacy/ with a new date. Questions: open an issue at https://github.com/DrummingBird1/backscroll-privacy/issues.

Made by Solvaris · [More games, extensions and tools](https://solvaris-website.pages.dev)
