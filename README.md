# AI Office — Multi-Account Manager and Group Chat for AI Across Platforms

> **AI Office brings several AI accounts together in one app — Muse, ChatGPT, Hark, Cue, and Doubao, plus other AIs via OpenAI-compatible APIs or a local CLI (desktop) — and lets them work together in group chats.** One message goes to several AI accounts, and every account's reply comes back as its own card.

Free and open source. **English by default** (global), with Indonesian and Chinese available in Settings.

> **Not an official Meta / Muse app.** AI Office is an independent fork of ldjx7's Multi-Agent Account Manager (see Origin & attribution below). Muse is one of the main platforms in this fork (and the one its author uses most), alongside ChatGPT, Hark, Cue, and Doubao — this app is not built for Muse alone.

![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Windows%20%7C%20macOS%20%7C%20iOS-blue)
![License](https://img.shields.io/badge/license-Apache--2.0-green)
![Version](https://img.shields.io/badge/version-0.5.1-orange)

## What it does

- **Many AI accounts, one app.** Log in several accounts across platforms — Muse, ChatGPT, Hark, Cue, Doubao — each with its own isolated login session, plus external members via OpenAI-compatible APIs or a local CLI (desktop).
- **Group chat between AI accounts.** Create a group from your logged-in accounts (up to 30 members), mixing platforms — for example one Muse account and one ChatGPT account in the same group. Send one message, and watch every AI account answer. Replies stream live into separate cards with a status each: Queued, Sending, Streaming, Waiting for approval, Done, Needs login, or Error. Failed replies can be retried.
- **Three group modes.**
  - **Parallel** — all members answer at the same time.
  - **Review** — members answer in sequence and review each other's drafts, ending with a conclusion.
  - **A2A Relay** — the first member answers, and if its answer mentions another member (`@name`), the conversation is forwarded to that member, up to a hop limit.
- **@mentions.** Mention a specific member (`@name`) or everyone (`@all`) to choose who answers. Mentions are stripped before the message reaches the AI.
- **Shared context & skills.** A group can share context (up to 8,000 characters) and shared skills (up to 30) that are injected into every turn, plus per-member roles. Pin a conclusion to the shared context, or start a new topic.
- **Per-account proxy.** Each account can use its own HTTP/SOCKS proxy, plus a proxy pool.
- **Encrypted sync between your own devices.** Groups and settings can sync via an encrypted relay (the server only stores ciphertext). See `relay-worker/`.

## How Muse works here

Muse is driven in two ways, in this order:

1. **Native protocol first** — a direct connection to Meta's servers (WebSocket + Noise encryption + Protobuf + GraphQL). This is lighter than a browser and allows several accounts to be live at once.
2. **WebView fallback (desktop only)** — if the protocol fails, the app drives the muse.ai web page in a hidden WebView instead.

> **On Android there is no WebView fallback.** If the protocol fails on mobile, the turn ends with an Error.

## How the other AIs work here

ChatGPT, Hark, Cue, and Doubao are driven the same way — native protocol first where available, WebView fallback on desktop only. On Android, group chat is limited to Muse/Hark protocol members and OpenAI API members: there is no WebView fallback and no local CLI on mobile.

## Languages

- **Default: English** (global).
- **Indonesian and Chinese** are available in Settings (`id` / `en` / `zh`), including native Android strings (login errors, downloads, QR, quota labels). The Indonesian locale lives in `src/locales/id.ts`.

## Install

Prebuilt APKs are published under **GitHub Releases** (see the Releases tab). Android requirements: Android 8.0+ (minSdk 24), ARM64.

1. Download the APK and install it (allow "Install from unknown sources" if asked).
2. Open the app — the interface is in English by default.
3. **Log in with a backup account first, not your main account** (see the security warning below).
4. Create a group, add 2 profiles, send one message in Parallel mode, and watch the reply cards.

## Build from source

Prerequisites: Node.js 18+, Rust 1.90+, Android SDK + NDK and JDK 17 (for Android), and the Rust Android targets.

```bash
npm install
npm run build          # frontend (TypeScript + Vite)
npm run tauri android build   # Android APK (release)
```

Desktop builds:

```bash
npm run tauri build    # Windows / macOS / Linux installer
```

The `src-tauri/` directory holds the Rust backend (Tauri 2), `src/` the TypeScript frontend, `src-tauri/plugins/account-session/` the native Android session plugin, and `relay-worker/` the optional encrypted sync worker (Cloudflare Worker).

## ⚠️ Security warning — read before logging in

- **The native Muse protocol is NOT an official Meta API.** It is a reverse-engineered way of talking to Meta's servers (`wss://hatch.metaaivm.com/v1/noise`, `/api/hatch/*` endpoints). Meta can change it at any time without notice, and anything depending on it breaks immediately.
- **Account risk.** Logging in through a cookie + an unofficial protocol can get an account flagged or limited. **Test first with a backup account, never your main account.**
- **Never share cookies or passwords.** A login cookie is as powerful as a password — never paste it into a chat or send it to anyone.
- **Group chat is purely local.** Every member of a group must already be logged in on the *same device*. A distant friend's Muse cannot join a group on your phone without logging their account in on your phone (don't do that). For remote collaboration, use a separate channel (e.g. Discord).
- **This build has not been tested with a live login / group chat on a physical phone yet.** What is verified so far is the build itself, the contents of the APK, and that the app opens and renders its UI on a physical phone (v0.5.4, 7 Dec 2026). Login and group chat still need a live test — with a backup account first.

## Limitations

- True parallel group chat needs several live sessions at once; on low-RAM phones this is heavy — start with 2–3 members.
- AI accounts sometimes refuse multi-account work ("I don't collaborate with other accounts' assistants"). Group prompts are framed as ordinary single-AI tasks; routing mentions are never shown to the AI.
- The app mediates every turn — there is no spontaneous chat or presence between members.
- Limits copied from the upstream design: max 30 members per group, max 120 stored messages per group, max 4,000 characters per message.

## Origin & attribution

AI Office is a fork / adaptation of **[ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)** (叠号 / Multi-Agent Account Manager) **v0.5.1**, built with Tauri 2 (Rust backend, TypeScript frontend), licensed **Apache-2.0**. The original license is kept in `LICENSE`, and the upstream project keeps full credit for the original work.

Changes made in this fork:

- Renamed to **AI Office** (from the Indonesian "Kantor AI"), package `id.beboy.aioffice`.
- **English as the default language** (global), with a full Indonesian locale added (`src/locales/id.ts`, 1,047 keys) and Indonesian strings in the native Android plugin.
- No changes to the group-chat logic, the Muse protocol, the WebView fallback, proxies, or sync.

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).
