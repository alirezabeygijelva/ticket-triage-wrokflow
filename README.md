# Ticket Manager

An end-to-end, multi-channel support triage system. Customers write in through the **website**, **email (Gmail)**, or **Telegram**. An **n8n** workflow uses an LLM to classify each message as an FAQ question, a question that needs a human, a booking request, or spam. Results are stored in **Supabase**, and a **Next.js** dashboard lets staff answer open questions and review bookings in real time.

---

## Table of contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Repository layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
  - [1. Supabase](#1-supabase)
  - [2. n8n workflows](#2-n8n-workflows)
  - [3. Dashboard](#3-dashboard)
- [How it works](#how-it-works)
  - [Message types](#message-types)
  - [Ticket lifecycle and statuses](#ticket-lifecycle-and-statuses)
  - [Conversation threading](#conversation-threading)
  - [Booking rules](#booking-rules)
- [Data model](#data-model)
- [API / webhook contracts](#api--webhook-contracts)
- [Testing the pipeline](#testing-the-pipeline)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Further documentation](#further-documentation)

---

## Features

- **Multi-channel intake:** website form, Gmail inbox, and Telegram bot all feed into one pipeline.
- **AI intent classification:** Google Gemini, with a Groq fallback, labels each message `question`, `booking`, or `spam`.
- **RAG-powered FAQ answers:** questions are matched against a pgvector FAQ store and answered automatically when the knowledge base covers them.
- **Human escalation:** questions the FAQ can't answer are flagged `pending_staff`. The customer is told a staff member will reply.
- **Calendar booking:** checks Google Calendar availability, books free 30-minute slots, or suggests the next two free times.
- **Threaded conversations:** one open ticket per customer per channel. Follow-ups are appended to the same thread.
- **Real-time staff dashboard:** an auth-gated inbox with filters, a full chat transcript, booking details, and **Send & Resolve** to reply on the customer's original channel.

## Screenshots

| Inbox | Ticket detail |
| --- | --- |
| ![Inbox](./docs/screenshots/Ticket%20Dashboard%20-%20tickets.png) | ![Ticket detail](./docs/screenshots/Ticket%20Dashboard%20-%20ticket.png) |

| Ticket detail (staff reply) | Public submit form |
| --- | --- |
| ![Ticket detail 2](./docs/screenshots/Ticket%20Dashboard%20-%20ticket%202.png) | ![Submit form](./docs/screenshots/Ticket%20Dashboard%20-%20submit.png) |

## Architecture

```
Website /submit  ─┐
Gmail            ─┼─► n8n: normalize → AI Agent (Gemini + FAQ vector tool)
Telegram         ─┘                     │  (on error: vector search → Groq)
                                        ▼
                  Find or create open ticket thread → log customer message
                                        │
                ┌───────────────────────┼────────────────────────┐
                ▼                       ▼                        ▼
         FAQ auto-reply           Staff notify             Google Calendar
         (auto_resolved,          (pending_staff)          confirm slot, or
          closed)                       │                  suggest 2 free slots
                                        ▼
                     Dashboard "Send & Resolve" → n8n /staff-reply
                                        │
                                        ▼
                     Reply on original channel → ticket resolved
```

| Component | Role |
| --- | --- |
| [`dashboard/`](./dashboard/) | Next.js app: public submit form, auth-gated inbox, ticket detail, staff reply |
| [`n8n-workflow/`](./n8n-workflow/) | **FAQ embeddings** (one-shot seeder) and **Ticket Manager** (intake, RAG, routing, Calendar, outbound replies) |
| Supabase | Postgres (`tickets`, `ticket_messages`, `bookings`, `faq` with pgvector), Auth, Realtime |

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Backend / DB | Supabase (Postgres, pgvector, Row Level Security, Realtime, Auth) |
| Automation | n8n |
| LLMs | Google Gemini (chat and embeddings), Groq (fallback) |
| Integrations | Gmail, SMTP, Telegram Bot API, Google Calendar |

## Repository layout

```
.
├── README.md                          ← you are here
├── docs/
│   └── screenshots/                   ← dashboard screenshots
├── dashboard/                         ← Next.js ticket manager
│   ├── app/
│   │   ├── page.tsx                   ← inbox (/)
│   │   ├── login/                     ← /login
│   │   ├── submit/                    ← public /submit form
│   │   └── tickets/[id]/              ← ticket detail
│   ├── components/                    ← UI components (TicketList, TicketDetail, badges, filters…)
│   ├── lib/
│   │   ├── supabase/                  ← server + middleware clients
│   │   ├── supabase.ts                ← browser client
│   │   └── types.ts                   ← Ticket / Booking / Message types
│   ├── proxy.ts                       ← auth gate for protected routes
│   ├── supabase/migrations/           ← SQL schema (0001–0005)
│   └── .env.local.example
└── n8n-workflow/
    ├── FAQ embeddings.json            ← FAQ vector store seeder
    └── ticket-triage-workflow.json    ← main Ticket Manager workflow
```

## Prerequisites

- **Node.js** 20+ and npm
- A **Supabase** project
- An **n8n** instance (self-hosted or cloud) reachable over HTTPS for webhooks
- API access or credentials for:
  - Google Gemini (AI Studio API key)
  - Groq (optional fallback)
  - Gmail OAuth2 and SMTP (email channel)
  - Telegram bot token (Telegram channel)
  - Google Calendar OAuth2 (bookings)

## Setup

### 1. Supabase

1. Create a new Supabase project.
2. Run the migrations in `dashboard/supabase/migrations/` **in order**, using the SQL editor or the Supabase CLI:

   | Migration | Effect |
   | --- | --- |
   | `0001_create_tickets.sql` | Base `tickets` table, RLS, Realtime |
   | `0002_semantic_search.sql` | `pgvector`, `faq` table (3072-dim embeddings), `match_documents()` RPC |
   | `0003_intent_booking.sql` | Channel/intent columns on `tickets` and the `bookings` table |
   | `0004_ticket_messages.sql` | `ticket_messages` conversation table and `tickets.updated_at` |
   | `0005_ticket_closed.sql` | `tickets.closed` flag; backfills confirmed bookings and FAQ replies as closed |

3. Under **Authentication → Users**, create an email/password user for each staff member.
4. Note your **Project URL**, **anon key**, and **service role key**. n8n uses the service role key.

### 2. n8n workflows

1. Import both files from `n8n-workflow/`.
2. Reconnect credentials on every node that shows a warning. Exports use placeholder IDs (`REPLACE_ME_*`).

   | Credential | Used by |
   | --- | --- |
   | Google Gemini (PaLM) API | Chat model and embeddings |
   | Supabase API (service role) | Tickets, bookings, FAQ search |
   | SMTP | Email replies |
   | HTTP Header Auth | Groq fallback (`Authorization: Bearer …`) |
   | Gmail OAuth2 | Email intake trigger |
   | Telegram | Intake and outbound replies |
   | Google Calendar OAuth2 | Availability and event creation |

3. Replace `support@example.com` on the Email nodes (FAQ, Staff Wait, Booking, Staff Reply).
4. On the **Validate Staff Session** node, set the URL to `https://<your-project-ref>.supabase.co/auth/v1/user` and set the `apikey` header to your Supabase anon key.
5. Run **FAQ embeddings** once to seed the knowledge base.
6. Activate **Ticket Manager** and copy the production webhook URLs for `/new-ticket` and `/staff-reply`.

See the [n8n workflow README](./n8n-workflow/README.md) for the full pipeline and the threading node setup.

### 3. Dashboard

```bash
cd dashboard
cp .env.local.example .env.local
```

Fill in `.env.local`:

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon (public) key |
| `NEXT_PUBLIC_N8N_WEBHOOK_URL` | n8n production URL for `/new-ticket` |
| `NEXT_PUBLIC_N8N_STAFF_REPLY_WEBHOOK_URL` | n8n production URL for `/staff-reply` |

Then install and run:

```bash
npm install
npm run dev
```

Open <http://localhost:3000>, sign in with the user you created, and send a test message from `/submit`.

| Script | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

**Routes**

| Path | Access | Purpose |
| --- | --- | --- |
| `/` | Staff | Inbox with tabs: All / Needs staff / Bookings / Resolved |
| `/tickets/[id]` | Staff | Conversation thread, booking info, **Send & Resolve**, **Close ticket** |
| `/login` | Public | Email/password sign-in |
| `/submit` | Public | Customer form that posts to n8n `/new-ticket` |

## How it works

### Message types

| Type | Behavior |
| --- | --- |
| Question covered by the FAQ | Auto-reply from the knowledge base; ticket set to `auto_resolved` and closed |
| Question not covered by the FAQ | Customer is told staff will answer; ticket set to `pending_staff`; staff reply with **Send & Resolve** |
| Booking request | Google Calendar is checked. A free slot is reserved, a busy one gets 2 suggested alternatives, and a message with no time gets a request for a preferred time |
| Spam | Stored with status `spam`; no reply is sent |

The AI agent returns a strict JSON contract:

```json
{
  "intent": "booking|question|spam",
  "answer_source": "faq|staff_needed|not_applicable",
  "reply_if_question": "string or null",
  "extracted_datetime": "YYYY-MM-DDTHH:mm:00 or null"
}
```

### Ticket lifecycle and statuses

| Status | Meaning | Closed automatically? |
| --- | --- | --- |
| `auto_resolved` | FAQ answer sent | Yes |
| `pending_staff` | Waiting for a human; customer notified | No |
| `resolved` | Staff reply sent via `/staff-reply` | No (use **Close ticket**) |
| `booking_pending` | Waiting for a time or for the customer to pick a slot | No |
| `booking_confirmed` | Calendar event created | Yes |
| `spam` | Ignored | No |
| `pending_review` | Legacy status from older rows; treated as "Needs staff" | No |

Dashboard tabs map to statuses as follows:

- **Needs staff:** `pending_staff` and `pending_review`, excluding closed tickets
- **Bookings:** `booking_pending` and `booking_confirmed`
- **Resolved:** `resolved`, `auto_resolved`, and closed tickets

### Conversation threading

- There is one **open** ticket per customer per channel. Website and email tickets are keyed by `customer_email`; Telegram tickets are keyed by `contact_id`.
- Each turn is stored in `ticket_messages` with role `customer`, `bot`, or `staff`, and bumps `tickets.updated_at`.
- Closed tickets are never reused. The customer's next message starts a new ticket.
- A spam-classified follow-up does not overwrite the status of an existing legitimate thread.
- Quoted email history (Gmail `On … wrote:`, Outlook `Original Message`, `>` lines) is stripped, so only the latest reply is classified and shown.

### Booking rules

- Slot length: **30 minutes**
- Working hours: **Monday–Friday, 09:00–17:00 (Asia/Istanbul)**
- If the requested time is busy, the next **2** free slots are suggested
- The customer confirms an alternative by replying on the same thread, which re-enters the booking path

## Data model

| Table | Key columns | Notes |
| --- | --- | --- |
| `tickets` | `id`, `message`, `customer_email`, `contact_id`, `channel`, `intent`, `answer_source`, `extracted_datetime`, `suggested_reply`, `staff_reply`, `status`, `closed`, `created_at`, `updated_at` | One row per conversation thread. `category`, `urgency`, and `source` are legacy columns |
| `ticket_messages` | `id`, `ticket_id` → `tickets`, `role` (`customer`/`bot`/`staff`), `body`, `created_at` | Chat transcript; cascades on ticket delete |
| `bookings` | `id`, `ticket_id` → `tickets`, `requested_start`, `confirmed_start`, `duration_minutes`, `status`, `calendar_event_id`, `suggested_slots` | Booking state per ticket |
| `faq` | `id`, `content`, `metadata`, `embedding vector(3072)` | Vector store queried through `match_documents()` |

All app tables have **Row Level Security** enabled and allow read/write only to authenticated users. `tickets`, `ticket_messages`, and `bookings` are published to **Supabase Realtime**, so the dashboard updates without a page refresh.

## API / webhook contracts

**New ticket:** `POST /webhook/new-ticket` (used by the website form)

```json
{
  "ticket_message": "What are your opening hours?",
  "customer_email": "customer@example.com"
}
```

**Staff reply:** `POST /webhook/staff-reply`

Header: `Authorization: Bearer <supabase access token>`

```json
{
  "ticket_id": "uuid",
  "reply": "Here is the answer from our team…"
}
```

n8n checks the bearer token against Supabase `GET /auth/v1/user`. An invalid session returns **401** and the ticket is left unchanged. A valid session delivers the reply on the original channel, logs it, marks the ticket `resolved`, and returns **200** `{ "ok": true }`.

Gmail and Telegram triggers are normalized inside n8n to the same shape (`ticket_message`, `channel`, plus `customer_email` or `contact_id`).

## Testing the pipeline

```bash
curl -X POST "https://<n8n-host>/webhook/new-ticket" \
  -H "Content-Type: application/json" \
  -d '{"ticket_message":"What are your hours?","customer_email":"you@example.com"}'
```

```bash
curl -X POST "https://<n8n-host>/webhook/staff-reply" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <supabase-access-token>" \
  -d '{"ticket_id":"<uuid>","reply":"Here is our answer."}'
```

Suggested manual checks:

1. Ask an FAQ question. You should get an instant reply, and the ticket should appear under **Resolved**.
2. Ask something outside the FAQ. The ticket should appear under **Needs staff**. Reply from the dashboard and check that the customer receives it.
3. Request a booking (for example, "Can I book Tuesday at 10:00?"). Check the confirmation or the two suggested slots, and the event in Google Calendar.

## Security notes

- The dashboard uses only the Supabase **anon key**. The **service role key** belongs in n8n credentials only and must never be put in `NEXT_PUBLIC_*` variables.
- `/staff-reply` validates the caller's Supabase session before doing anything, so it cannot be triggered anonymously.
- The `/new-ticket` webhook is public by design. Consider rate limiting or a CAPTCHA in production.
- Workflow exports contain placeholder credential IDs and emails only. Don't commit real credentials.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Dashboard doesn't update live | Realtime publication missing; re-run migrations `0001`, `0003`, `0004` |
| Staff reply returns 401 | Wrong project URL or anon key on the **Validate Staff Session** node, or an expired session (sign in again) |
| FAQ questions always go to staff | **FAQ embeddings** not run, or the embedding dimension doesn't match `vector(3072)` |
| Follow-ups create new tickets | Ticket was closed, or the threading nodes and migrations `0004`/`0005` are missing |
| Bookings never confirm | Google Calendar credential missing, or the requested time is outside Mon–Fri 09:00–17:00 Istanbul time |

## Further documentation

- [Dashboard README](./dashboard/README.md): app structure, inbox behavior, environment setup
- [n8n workflow README](./n8n-workflow/README.md): full pipeline, threading node setup, Code node snippets, credential details
