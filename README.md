# Mi Muse Agent — Your Own AI Agent for Your Business

> *Lee esta guía en español: [README.es.md](README.es.md).*
>
> **Build your own AI agent with Muse:** one brain that answers the phone,
> replies to SMS, WhatsApp and email, and chats on your website — all from a
> single knowledge base you edit in one place.
>
> This is a living, step-by-step guide. It is updated whenever the stack
> changes. Every value below is an **example** — replace it with your own
> business data. Nothing here belongs to a real person or business.
>
> **Example business used throughout:** Example Business LLC, domain
> `example.com`, contact `agent@example.com`, business phone
> `+1 (555) 010-0000`.
>
> **Want someone to build it for you?** Contact us at
> [jfscaramazza.com](https://jfscaramazza.com).
>
> **New here?** Start at the
> [Mi Muse Agent landing page](https://muse.ai/s/mi-muse-agent-landing-xnxg7kxavxtxip3xj/YUdUN4zWgeLdUerErFidaP-6RGnZ4Yc5qyePkEyQjrI)
> — it links to every channel and tool, and to the questionnaire below.

---

## What you are building

One assistant (your Muse agent) that serves your customers on every channel,
trained from **one single knowledge base**:

```text
                    ┌──────────────────────────────┐
                    │  ONE KNOWLEDGE BASE (master) │
                    │  services, prices, area,     │
                    │  hours, booking links, rules │
                    └──────────────┬───────────────┘
        ┌────────────┬─────────────┼─────────────┬──────────────┐
        ▼            ▼             ▼             ▼              ▼
   Phone in/out   SMS        WhatsApp        Email        Web chatbot
   (voice agent)  (phone app (Meta /        (your domain  (chatbot
                  or Telnyx) Telnyx)        via Resend)   builder)
```

Rules that hold everywhere:

1. **One master document.** Change a fact there first, then sync it to each
   channel. Never edit business facts directly inside a channel.
2. **Never invent data.** If a price or fact is not in the knowledge base,
   the agent says the team will prepare it and takes a message (name + phone
   + reason).
3. **Nothing is sent, paid, deleted or published without your yes.** Drafts
   first, approval second.
4. **Each channel is only transport.** The brain is the same everywhere.

## Cost overview (examples, check current pricing)

| Piece | Example cost |
|---|---|
| Phone number (Telnyx) | ~$1/month + ~$1 one-time |
| Voice calls (Telnyx + Gemini Live) | ~$0.037/min total (~$0.007 line + ~$0.023 AI + Telnyx fees) — ~$10 ≈ 240 min |
| SMS via your own phone app (OpenSMS) | $0/message beyond your phone plan |
| SMS via Telnyx (dedicated number) | ~$0.008/message + 10DLC registration |
| WhatsApp (Meta Cloud API, direct) | First 1,000 service replies/month free, then ~$0.0034/message (US utility/service) |
| Email sending (Resend) | Free tier 3,000/month, 100/day; Pro $20/month for 50,000 |
| Web chatbot (BotWeaver or self-hosted) | Depends on plan; open-source alternative $0 (see Step 6) |
| Payments (Stripe) | ~2.9% + 30¢ per successful charge |

## Prerequisites

- A Muse account (your AI agent).
- A domain you own (example: `example.com`) with DNS managed in
  Cloudflare (or your DNS provider).
- Accounts: Telnyx, Resend, Google (Gmail + Calendar), Stripe, and a
  chatbot builder account (BotWeaver) or a server for the open-source
  alternative.
- An Android phone (for the free SMS route) or a Telnyx number with SMS.

---

## Step 0 — Tell us about your business (questionnaire)

Before installing anything, answer the
[questionnaire (CUESTIONARIO.md)](CUESTIONARIO.md): 13 short sections,
mostly multiple choice — what you sell, your prices, your area, your hours,
which channels you want the agent to handle, and how it should talk to your
customers. You can answer it in writing or **by voice, in a conversation
with your Muse agent**: just say you want to answer the business
questionnaire by voice and it will ask you one question at a time.

Your agent builds your **single knowledge base** from your answers and
syncs it to every channel.

## Step 1 — Get a business phone number (Telnyx)

1. Create a Telnyx account and add balance in the Mission Control portal
   (top-up is portal-only; there is no API for adding a payment method).
2. Create a **v2 API key** and store it in your agent's secure vault —
   never paste keys in chat.
3. Search for an available number in your area code and buy one
   (~$1/month + ~$1 one-time, voice + SMS).
   Example result: `+1 (555) 010-0100`, status active.
4. Check the balance after the purchase; the charge may post a few minutes
   later.

> Keep the number's ID and the order ID. You will need the number ID to
> attach it to the voice application in Step 2.

## Step 2 — The voice agent (calls in and out)

**Stack:** Pipecat (open source) + Gemini Live + Telnyx.

- **Inbound calls** use a Telnyx **TeXML application** (Call Control is
  outbound-only — do not use it for inbound).
- **Outbound calls** use the Telnyx Call Control / dial API.
- **Brain:** Gemini Live (most natural voice). Model example:
  `models/gemini-3.8-live`. Free local alternative: Ollama + Whisper +
  Kokoro on your own machine ($0/min, noticeably more robotic voice).

### Project layout

```text
voice-agent/
├── bot.py              # Pipecat bot: Telnyx frames + Gemini Live
├── run.sh              # start script
├── requirements.txt    # pipecat-ai, telnyx, google-genai, ...
├── .env.example        # variable names only, NO real secrets
├── prompts/
│   ├── prompt_es.md    # Spanish receptionist prompt (test version first)
│   └── prompt_en.md    # English receptionist prompt
└── README.md           # install + run steps for your server
```

### Build order

1. Write the prompts **from your knowledge base** (Step 7) — business name
   with exact pronunciation, services, prices, service area, hours,
   booking link, human contact. Leave `[BRACKETED]` slots for anything you
   do not know yet; never invent a price, area or contact.
2. Run the bot on your server, expose it with a tunnel (example:
   Cloudflare Tunnel) and create the TeXML application in Telnyx pointing
   at the public URL. Attach your number to that application.
3. Test with a real call to the number: greeting, a question about
   services, a booking question, and a message-taking flow (name + phone
   + reason).
4. Add a control API in front of the agent (or use your agent platform's
   one) with at least:
   - `GET /config` — read voice + prompts (always read before editing).
   - `PUT /config` — update voice or prompts.
   - `POST /notes` — day-to-day instructions injected into the next call
     (preferred route for temporary changes; never rewrite the base prompt
     for a one-day note).
   - `GET /leads`, `GET /calls` — review messages and call history.
   - `GET /availability`, `POST /appointments` — real availability from
     your calendar + booking system.
   - `POST /message` — smart send: WhatsApp first, SMS fallback.

### Known pitfalls

- The agent must **never claim it sent something that failed**. Report the
  real channel (WhatsApp vs SMS) and the real result.
- WhatsApp sending needs a **valid sender number** in the provider. An
  invalid sender fails silently on the customer's side — check it before
  promising WhatsApp delivery.
- There is no hang-up function in some control APIs; plan for it.

## Step 3 — SMS

**Cheapest route (recommended): OpenSMS on your own Android phone.**

1. Install the OpenSMS Bridge app on the Android phone. It serves a small
   HTTP API on your local network (example port `9293`):
   - `GET /health` (no auth) — status, carrier, Wi-Fi, battery.
   - `GET /messages` (Bearer API key) — read the inbox.
   - `POST /sms/` with `{"number": "...", "text": "..."}` — send.
2. The API key is persistent (format example: `osms_...`). Store it in the
   secure vault; never paste it in chat. Sends with the key return
   `{"status": "sent", "id": "..."}`.
3. Keep the phone charged and on Wi-Fi. Check `/health` before relying on
   it — a dead battery means no SMS.
4. If the vault-stored key ever returns `403 Invalid API key` while the
   same key pasted directly works, **do not re-enter it blindly**:
   diagnose first whether the stored value or the request path is wrong.

**Dedicated-number route:** Telnyx SMS from your business number
(~$0.008/message + 10DLC registration). Use this when you want customers
to reply to the business number instead of a personal mobile line.

**Inbound SMS:** nothing pushes by default. Either poll the inbox on a
schedule you agree on, or forward each arrival with a webhook to an
endpoint you build.

## Step 4 — WhatsApp

No route is "just turn it on". Choose one deliberately:

| Route | Cost | Trade-off |
|---|---|---|
| Meta Cloud API (direct) | $0 platform; Meta per-message rates | Cheapest; most setup (Meta Business verification, templates) |
| Telnyx WhatsApp | Meta rates + ~$0.004/message | One invoice; number must be valid in Telnyx |
| Open source (Evolution API / WAHA) | Software $0 | Unofficial; ban + maintenance risk — only with a written risk acceptance and an official fallback route |

Rules:

- The **first 1,000 service replies per number per month are free**; then
  ~$0.0034/message for utility/service in the US (marketing is higher).
- Text freely only inside the 24-hour customer-service window; outside it,
  use an approved Meta template.
- Smart send: try WhatsApp first, fall back to SMS automatically when
  there is no active window.

## Step 5 — Email from your own domain (Resend)

**Goal:** customers see mail from `agent@example.com`, not from your
assistant's mailbox. Resend is **send-only**; receiving stays in Gmail /
your assistant's mailbox.

1. Create a Resend account and an API key (dashboard → API Keys; the raw
   key is shown once). Store it in the secure vault, never in chat.
2. Add your domain in Resend (example: `example.com`). Resend returns 4
   DNS records to publish in Cloudflare:
   - DKIM TXT at `resend._domainkey`
   - MX at `send` → your region's feedback SMTP host, priority 10
   - TXT at `send` → `v=spf1 include:amazonses.com ~all`
   - CNAME at `rsend` → the Resend return-path host
3. **These records live on subdomains** (`send`, `resend._domainkey`,
   `rsend`). They do **not** touch your root MX (Google), your root SPF
   or your Google DKIM. Your Gmail keeps receiving and sending exactly as
   before.
4. Trigger verification in Resend. Status goes `not_started` → `pending`
   → `verified` (usually minutes, up to 72 hours).
5. Send a test email from `agent@example.com` to your own address and
   check its delivery status. Example first-send result: `delivered`.
6. **Default sender:** make every business email go out from
   `agent@example.com` (or your chosen agent address) unless you name
   another one for a specific message.

> Tip: if your account already has a verified subdomain (example:
> `lists.example.com`), you can send from it on day one while the root
> domain verifies.

## Step 6 — Web chatbot

**Recommended: keep the chatbot you already have.** If you have a chatbot
builder on your own domain (example: BotWeaver), keep it as the single web
chatbot — do not run two. Feed it the same knowledge base as the voice
agent (Step 7) and route its leads to the same place.

- It trains on Markdown/files and embeds with one snippet; it supports
  human handoff with a transcript.
- If its file upload fails, paste the content through its own manual
  knowledge-entry form — the training content is identical either way.
- If an old knowledge entry cannot be deleted (unresponsive delete
  button), empty it in place and mark it superseded so it feeds no
  outdated facts.

**Open-source / cheap alternative ($0):** AnythingLLM + Ollama on your own
machine, or self-hosted Typebot.

## Step 7 — The unified knowledge base (the heart of the system)

Create **one master document** (example:
`base-conocimiento-unica.md`). Everything below lives there, and only
there:

- Identity: business name, location, **service area**, website, booking
  link, hours, human contact (phone, WhatsApp, email).
- Pronunciation: how the business name must be said on calls.
- Services (each with what it includes).
- Prices and booking: every price that exists, with its booking link and
  payment methods. If a service has no fixed price, write "quoted per
  project" — never a guessed number.
- FAQs: how long a project takes, how to request a custom quote.
- Attention rules: never invent data; answer only what was asked; bookings
  go through the booking link; take messages with name + phone + reason;
  never ask for card details; if the customer is upset or asks for a human,
  offer to take a message or give the direct contact.

### Sync table

| Channel | How it is fed from the master document |
|---|---|
| Voice agent | Its ES/EN prompts are generated from the document (PUT /config). Day-to-day changes go as notes, not prompt rewrites. |
| Web chatbot | The same Markdown file is uploaded as its training source; re-upload on every change. |
| Email | Your agent drafts replies consulting the document, never from memory. |
| SMS / WhatsApp | The same brain answers through the message API; the text comes from the document. |
| Your assistant | Consults the document before answering for the business on any channel. |

### Example facts (replace with yours)

- Service area: the metropolitan area of your city; beyond it, by
  agreement with the client.
- Photo session (1 hour) and video recording (1 hour): **$150 USD each,
  per full hour, not prorated**.
- Consultation (30 min): free. Advisory 1:1 (60 min): $99 USD. Tech
  support (1 hour): $74.99 USD.

## Step 8 — Editor Space + sync button

Build a private Space (web app) where you edit the knowledge base in
sections — identity, pronunciation, services, prices, FAQs, rules,
change log — with a **"Sync now"** button.

- The Space stores your edits persistently.
- The button asks your Muse agent to push the changes to the voice agent,
  the chatbot, the email drafts and the master document, and reports the
  result per channel.
- Any edit marks its channels "unsynced changes" until the next sync.
- The Space itself stays private inside Muse (no public link) until you
  decide otherwise. Publishing it or moving it to your own Cloudflare with
  email-only access is a separate project — the editor app cannot be
  exported as a static file as-is.

## Step 9 — Payments (Stripe)

Two steps, in order:

1. **No-code first:** Stripe Payment Links, one per plan (example plans
   $19 / $39 / $79 — replace with your own). Customers pay through the
   link; no code needed.
2. **Later:** Stripe Checkout + subscriptions inside your app, with a
   webhook that credits what the customer paid for (example: call minutes)
   only after payment succeeds.

## Step 10 — Incoming mail: draft, don't send

Set up a watch (poll every 60 seconds) on mail arriving at your agent
address (example: `agent@example.com`, forwarded to your assistant's
mailbox):

1. When mail arrives, read the full message and find the same message in
   your Gmail account, so any reply goes out in-thread.
2. Draft the reply automatically from the knowledge base.
3. Save it as a **real Gmail draft** in-thread, from the agent address.
4. Notify yourself with a short summary + the exact draft, and ask for
   review and approval.
5. **Nothing is sent without your explicit yes.** When you approve, send
   the approved text (or your edited version) from the agent address as a
   reply-all in the same thread.
6. Spam, system notifications and mail that needs no reply stay silent —
   no notification, no draft.

The same treatment applies to mail that clients send directly to your
assistant's public contact address: summary + draft + your approval,
nothing sent without it. Quote or invoice requests must list the price
inputs needed (service, size, frequency) before anything is prepared.

## End-to-end test checklist

Run these in order before calling the service "live":

- [ ] Call the business number: greeting, services question, price
      question, booking question, message-taking.
- [ ] Outbound test call from the agent to your own phone.
- [ ] SMS send from the phone app to your own phone; reply to the agent
      address and confirm the draft flow.
- [ ] Email: send from `agent@example.com` to yourself (delivered?);
      reply to `agent@example.com` and confirm a Gmail draft is created
      and you are notified for approval.
- [ ] Web chatbot: ask it the price and the service area; confirm it
      answers from the same knowledge base as the voice agent.
- [ ] Change one fact in the master document, sync, and ask every channel
      the same question — all must give the same answer.
- [ ] Confirm nothing was sent, paid or published without your approval
      at any point.

## Maintenance — keeping this guide current

This document is maintained by the business owner's Muse agent:

- When a price, area, service or rule changes, the master document is
  updated first, then every channel is re-synced (Step 7's table).
- Each change is logged in the master document's change log with its date.
- This guide's own "Last updated" line below moves with every stack
  change, so a reader can tell how fresh it is.

---

*Last updated: 2026-12-06. Stack at that date: Telnyx + Gemini Live +
Pipecat for calls, OpenSMS for SMS, Resend for email from your own domain,
BotWeaver for the web chatbot, Stripe for payments.*

*Want this built for your business? Contact us at
[jfscaramazza.com](https://jfscaramazza.com).*
