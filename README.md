<p align="center">
  <img src="assets/lynx-hero-anim.webp" alt="Lynx: every channel in, every agent on a leash. Phone lines, Gmail, WhatsApp, Telegram and SMS go into one hub, and an MCP router decides what each agent may do." width="100%">
</p>

> **This is a showcase repository.** The source code is private. This page explains what Lynx does and how it is built.

## What it is

My communication is spread across phone lines, several Gmail accounts, WhatsApp, Telegram and the SIM in my phone. My AI agents need some of it, and none of them should get all of it.

Lynx is one hub for all of it. Every channel comes in through its own official connector and lands in one store, grouped by person the way a messaging app groups chats. Agents reach it only through an MCP router with a routing table: each agent gets exactly what I allow, and nothing it sends goes out without my approval.

## From a message to an agent

<img src="assets/flow.png" alt="Connect, store, route, serve, approve." width="100%">

1. **Connect.** Each phone line, mailbox, WhatsApp and Telegram number is an asset with its own connector: the telephony provider's API, Gmail, WhatsApp as a linked device, Telegram, and a relay for SMS that arrive on the phone's SIM.
2. **Store.** Messages, calls and recordings land in one store. People are listed by latest activity, with their whole history across every channel, and contacts sync both ways with Google Contacts.
3. **Route.** The routing table decides, per agent, per asset and per capability, what it may read or do.
4. **Serve.** Agents search over MCP, receive what matches their routes in a personal inbox, or are triggered by Flows.
5. **Approve.** Every send, call, calendar event or task an agent asks for is queued until I approve it.

**Flows.** A visual workflow builder with filters, routers, delays, AI steps and actions. Lynx also mines the last 90 days for recurring patterns (missed calls, one-time codes, shipping updates, invoices) and proposes ready-made flows, each with its evidence.

## The routing table

<img src="assets/router.png" alt="A routing table: an assistant reads everything and writes with approval; a deliveries agent sees only order mail in one mailbox." width="100%">

- **Default deny.** No rule means no access. The most specific rule wins, and on a tie the stricter action wins.
- **Content filters.** A read rule can narrow what an agent sees. My deliveries agent reads one mailbox, and only order, shipping and pickup mail in it. The filter fails closed.
- **Access requests.** When an agent asks for something it has no rule for, I get a request I can grant in one click.
- **Spam goes both ways.** Reporting a sender hides it everywhere in Lynx and marks it as spam or blocks it in the original service where that service allows it.
- **Built to be trusted.** Credentials are sealed with AES-256-GCM, every read, write and approval goes to a hash-chained audit log, sign-in uses passkeys, and the whole thing is reachable only over my private network.

## Inside the console

<img src="assets/console-v2.png" alt="Mock-ups of the Lynx console with made-up data: a person's conversation across WhatsApp and email, an agent's routing table, and a flow for missed calls." width="100%">

*Mock-ups with made-up names and numbers; the real console holds real conversations, so it stays private.*

## Everyday use

- One console for messages, calls and recordings, with replies, voice notes and attachments, in English or Hebrew, light or dark.
- An asset registry that also records the accounts that have no API: numbers, providers, two-factor and recovery details.
- My personal assistant gets alerts for what matters, and my other agents each see only their own slice.

## At a glance

| | |
| --- | --- |
| **Stack** | Next.js 16 · React · TypeScript · Prisma 7 · Postgres 16 · Docker |
| **Channels** | Telephony REST API · Gmail and Google APIs · WhatsApp (linked device) · Telegram (MTProto) · SMS relay from an Android phone |
| **Interface** | MCP server with 20 tools (writes always go through approval) · web console in English and Hebrew |
| **AI** | Claude in Flow steps · pattern mining for suggested flows |
| **Hosting** | Self-hosted, private network only, passkey sign-in |
| **Status** | Running daily |

## About

Lynx is my own project. I'm Igal Taflev, and I put AI to work and keep it accountable. More at [taflev.com](https://taflev.com) and on [LinkedIn](https://www.linkedin.com/in/igal-taflev).

Happy to walk through the routing table and the MCP setup in a conversation.
