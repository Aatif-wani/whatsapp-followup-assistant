# WhatsApp Follow-up Assistant

**Never leave a conversation hanging.** A Chrome extension (Manifest V3) that watches [WhatsApp Web](https://web.whatsapp.com) and reminds you about the chats that slipped through the cracks, with optional AI-drafted replies.

<p align="center">
  <img src="whatsapp-reply-reminder-SOURCE/screenshots/hero.png" alt="WhatsApp Follow-up Assistant: popup in follow-up mode, popup in reply mode, and the settings page" width="100%" />
</p>

Pick the direction that matters to you in Settings:

- **Follow-up mode:** you messaged someone and they went quiet. You get a reminder to nudge them.
- **Reply mode:** someone messaged you and you haven't answered. You get a reminder so nobody is left on seen.

> **Not affiliated with or endorsed by WhatsApp Inc. or Meta.** WhatsApp Web's DOM is unofficial and can change without notice. See [Limitations &amp; Maintenance](#limitations--maintenance).

---

## Features

- **Two tracking modes:** "waiting on them" (follow-up) or "your turn to reply", switchable any time in Settings.
- **Automatic reply detection:** a pending reminder clears itself as soon as the other side responds (or you do, in reply mode).
- **Reliable scheduled reminders:** built on `chrome.alarms`, so they still fire after Chrome unloads the service worker.
- **Desktop notifications** with quick actions: *Snooze 1h* and *Mark replied*, right from the notification.
- **Popup dashboard:** pending, overdue and replied-today counts, plus per-chat actions: mark replied, snooze, dismiss.
- **AI suggestions (optional):** drafts a short, natural reply or follow-up using the OpenAI API. Copy it, or use **Insert into chat** to drop it into the WhatsApp message box without sending it.
- **Ignored contacts:** exclude chats you never want tracked.
- **Fully configurable timing:** delay, reminder interval and maximum reminders per message.

<p align="center">
  <img src="whatsapp-reply-reminder-SOURCE/screenshots/settings.png" alt="Full settings page" width="560" />
</p>

---

## Getting Started

The extension source lives in [`whatsapp-reply-reminder-SOURCE/`](./whatsapp-reply-reminder-SOURCE).

**Requirements:** Node.js 18+ and Chrome 109+.

```bash
cd whatsapp-reply-reminder-SOURCE
npm install
npm run build
```

The build writes the extension to `dist/` (manifest, popup, options page, `background.js`, `content.js` and assets). It runs two Vite builds, one for the main bundle and one for the content script, so use `npm run build` and not a bare `vite build`.

### Load it into Chrome

1. Open `chrome://extensions`.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the `dist/` folder.
4. Open [web.whatsapp.com](https://web.whatsapp.com) and log in. The extension starts tracking automatically.

### Development

```bash
npm run dev          # rebuild on file changes
npm run type-check   # TypeScript, no emit
```

Chrome doesn't hot-reload MV3 service workers or content scripts. After each rebuild, click the refresh icon on the extension's card in `chrome://extensions`, then reload the WhatsApp Web tab.

---

## Configuration

Open **Settings** from the gear icon in the popup, or right-click the toolbar icon and choose *Options*.

| Setting                           | What it does                                                                                                |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **What to remind me about** | Choose follow-up mode (messages you sent) or reply mode (messages you received).                            |
| **Enable tracking**         | Master on/off switch.                                                                                       |
| **Desktop notifications**   | Show a system notification when a reminder is due.                                                          |
| **Follow-up delay**         | Minutes to wait before a message counts as due. Default 60.                                                 |
| **Reminder interval**       | Minutes between repeat reminders while still unanswered. Default 120.                                       |
| **Maximum reminders**       | Stop after this many notifications per message. Default 3.                                                  |
| **AI suggestions**          | Enable drafts and provide your OpenAI API key and model (`gpt-4o-mini`, `gpt-4o` or `gpt-3.5-turbo`). |
| **Ignored contacts**        | Exact chat names that should never be tracked.                                                              |

---

## How It Works

```
WhatsApp Web tab                    Extension
┌──────────────────┐   messages    ┌───────────────────────────┐
│ content script   │ ────────────► │ background service worker │
│ (DOM observer)   │               │  • message router         │
└──────────────────┘               │  • alarms & notifications │
                                   │  • follow-up service      │
┌──────────────────┐ ◄──────────── │  • OpenAI service         │
│ popup / settings │   read/write  └─────────────┬─────────────┘
│ (React UI)       │                             │
└──────────────────┘                    chrome.storage.local
```

1. The **content script** uses a `MutationObserver` to detect new outgoing and incoming messages in the open chat.
2. The **background service worker** is the single source of truth. It creates follow-ups, schedules `chrome.alarms`, fires notifications and handles every request from the UI.
3. The **popup and settings page** never touch storage directly. They talk to the background through `chrome.runtime.sendMessage`, so multiple open surfaces can't get out of sync.

### Project structure

```text
whatsapp-followup-assistant/
├── README.md
└── whatsapp-reply-reminder-SOURCE/
    ├── screenshots/                 # README images (hero.png, settings.png, ...)
    ├── popup.html · options.html    # Vite entry points
    ├── public/icons/                # 16 / 48 / 128 px icons
    └── src/
        ├── manifest.json            # MV3 manifest, copied into dist/
        ├── background/              # service worker: router, alarms, notifications
        ├── content/                 # content script + WhatsApp DOM observer
        ├── popup/ · options/        # React entry points
        ├── components/              # presentational React components
        ├── hooks/                   # useFollowUps, useSettings, useRuntimeBroadcast
        ├── services/                # storage, alarm, notification, followup, openai
        ├── types/ · utils/          # shared types, constants, helpers
        └── styles/globals.css       # Tailwind entry
```

**Tech stack:** TypeScript (strict) · React 18 · Vite 5 · Tailwind CSS · `chrome.storage` / `alarms` / `notifications` · OpenAI Chat Completions API.

---

## Privacy & Permissions

| Permission                 | Why it's needed                                                   |
| -------------------------- | ----------------------------------------------------------------- |
| `storage`                | Save follow-ups and settings locally.                             |
| `alarms`                 | Schedule reminders reliably, independent of tab state.            |
| `notifications`          | Show desktop reminders.                                           |
| Host: `web.whatsapp.com` | Run the content script that reads the chat name and message text. |
| Host: `api.openai.com`   | Request AI drafts, only when AI suggestions are enabled.          |

- Everything is stored locally in `chrome.storage.local`.
- Nothing leaves your machine unless you turn on AI suggestions. In that case, only the message text and contact name for the chat you ask about are sent to OpenAI.
- Your OpenAI API key is stored locally (unencrypted, as with any extension storage) and sent only to `api.openai.com`.

---

## Limitations & Maintenance

WhatsApp Web's markup is unofficial and changes without notice. All selectors live in one place, the `SELECTORS` constant in `src/content/whatsapp-observer.ts`. If detection stops working:

1. Open WhatsApp Web, right-click a chat's header title and choose *Inspect*.
2. Compare the current DOM with `SELECTORS`.
3. Update the selector constants. No other file needs to change.

---

## License

MIT. Provided as-is with no warranty. Use of the OpenAI API is subject to OpenAI's own terms and pricing.
