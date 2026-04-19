# School Chatbot Receptionist

> The school's public-facing AI front desk. Converts any school's existing website into an interactive, authenticated, intent-aware conversational layer. Replaces the "form + phone call" pattern that loses 40–60% of admissions leads.

---

## §1. Why this exists

The first interaction a prospective parent has with a school today is a broken funnel:

- Parent visits school website → navigates menus → finds "Admissions" → submits a form → waits 2–3 days for a call-back → phone-tag begins.
- Schools report 40–60% drop-off between form submission and first conversation.
- The admissions team spends 60–70% of their time on repetitive Q&A that is objectively answerable from the school's existing information (fees, calendar, facilities, eligibility).
- Current-student parents also navigate the same dead-end pages to find "when's the PTM" or "what's the fee deadline".

This is our wedge into the school. A Receptionist that:
1. Knows everything the website knows (plus what's in Mintrix).
2. Can answer authenticated questions for existing parents.
3. Can route admissions leads to the Admissions Agent with full context.
4. Runs on WhatsApp, on the website as an embed, and inside the Mintrix app.

---

## §2. Three tiers of conversation

The same conversational surface adapts based on who is on the other end.

### Tier 1 — Anonymous visitor (public-facing)

**Scope:** anything published on the school website + public-info layer in Mintrix.

**Examples:**
- "What's the fee for Grade 3?"
- "Does the school offer STEM after-school?"
- "What's the transport coverage area?"
- "How do I apply?"
- "What are this year's admission dates?"

**Boundary:** no student-specific data. No PII access.

### Tier 2 — Authenticated parent / existing customer

**Scope:** everything in Tier 1 + their child's data + school operations visible to parents.

**Examples:**
- "When is Aarav's next PTM?"
- "What's pending on fees for this quarter?"
- "Has Aarav's bus left yet today?"
- "Who do I talk to about Aarav's Math score?"
- "Can I book a meeting with the Principal next week?"

**Boundary:** only their own children / own records. No other family's data.

### Tier 3 — Authenticated staff (Front Office, Admissions, Principal)

**Scope:** the Mintrix conversational assistant with operational reach.

**Examples:**
- "Summarise today's walk-in visitors."
- "How many admissions leads came in this week?"
- "Draft an auto-response for fee-related FAQs."

**Note:** Tier 3 overlaps with the existing Mintrix persona assistant — see [[Persona · Home]]. This doc focuses primarily on Tier 1 + Tier 2.

---

## §3. Conversion workflow — website → chatbot

Single-pass onboarding for a new school. Target: ≤ 15 minutes of admin time.

```
Step 1: Ingest
  - Admin provides school website URL
  - Crawler fetches public pages (respects robots.txt)
  - Sitemap + content extraction (text, tables, PDFs, images with captions)
  - Supplementary uploads: school handbook (PDF), admission brochure, fee list

Step 2: Extract
  - Structured data extraction via LLM:
    - About (history, leadership, accreditation)
    - Programs (grades offered, curricula, boards)
    - Admissions (process, dates, eligibility, fees)
    - Facilities (labs, sports, library, transport, boarding)
    - Staff (public profiles only)
    - Events (upcoming and recent)
    - Contact (addresses, phone, email, map)
    - Policies (uniform, leave, attendance — public-facing)
  - Each extracted fact gets a provenance stamp (source URL + extraction confidence)

Step 3: Validate
  - Admin reviews the extracted knowledge graph
  - Sees each fact with Accept / Edit / Reject
  - Flagged: contradictions (two pages disagree on fee amount)
  - Flagged: stale data (events from past academic year)

Step 4: Personify
  - Admin picks a persona: formal / warm / professional / youthful
  - Admin sets languages: English + regional (Hindi, Marathi, Tamil, etc.)
  - Voice tones previewed via 3 sample Q&As
  - Custom do-not-answer list: topics off-limits

Step 5: Deploy
  - Website embed (one-line script tag for school's existing site)
  - WhatsApp Business provisioning (if not already)
  - In-app presence (inside Mintrix parent/student apps)
  - Test mode before go-live: 48h admin shadow where every response is held for review

Step 6: Live + learn
  - Public launch with a "Beta" badge (optional)
  - Every interaction feeds back:
    - Unanswered questions → knowledge gap queue
    - Admin-corrected answers → factual correction loop
    - Conversation themes → content roadmap for website
```

---

## §4. Knowledge architecture

### 4.1 Knowledge graph

Chatbot backs onto a structured KG, not a vector-search-only bag of text.

```
School Node
├── metadata: name, board, grades, address, contact
├── Programs[]
│   └── grades, subjects, fees, class_size
├── Facilities[]
│   └── labs, fields, library, hostel, transport
├── Admissions
│   ├── process_steps
│   ├── dates[]
│   ├── eligibility_criteria
│   ├── fees (references FeeStructure)
│   └── required_docs[]
├── Events[] (references Event Pipeline)
├── Policies[]
├── Staff (public profiles only)
└── FAQs
    └── from crawl + admin-curated
```

Each node has: `content`, `source` (url or admin-entered), `confidence`, `effective_from`, `effective_to`, `last_verified_at`.

### 4.2 Retrieval stack

1. **Intent classifier** (LLM-based) — picks the top-level intent: `admissions`, `fees`, `events`, `transport`, `contact`, `complaint`, `other`.
2. **Entity resolution** — grade level, student name (Tier 2), event name, fee category.
3. **Graph walk** — structured lookup on the KG for facts.
4. **Vector fallback** — for free-form questions, embed + retrieve supporting pages; ground the answer in those sources.
5. **LLM compose** — generate answer with inline citations to the KG nodes or retrieved passages.
6. **Safety pass** — hallucination check (every claim must have a citation; if none, don't answer — escalate).
7. **Tone / language adapt** — translate + tonally match persona.

### 4.3 Hallucination prevention

- **No-citation-no-answer rule.** If a claim can't be grounded in the KG or a retrieved source, the chatbot says "I don't have that information — let me get it from the admissions team" and opens a handoff.
- **Fresh-data policy.** Anything tagged with `effective_to < now()` is not answered; re-verification ping sent to admin.
- **Hard-coded answers for critical facts.** Fees, admission dates, emergency contacts — these are KG-locked; LLM cannot paraphrase them incorrectly because they're rendered as-is.

---

## §5. Authenticated (Tier 2) capabilities

When a parent is logged in (OTP via registered phone, or deep-link from the Mintrix app), the chatbot gains access to their family's data.

### 5.1 Authentication flow

```
User on website/WhatsApp → "I'm Aarav's parent, can I ask about his fees?"
  → Bot: "Sure. I need to verify — I'll send an OTP to ****7812"
  → Parent enters OTP
  → Session authenticated for 30 minutes
  → Access: parent + dependents scope only
```

For WhatsApp, registered phone = implicit auth; confirmation required only for sensitive actions (payment, policy changes).

### 5.2 Capabilities

- Fee status, itemized breakdown, due dates.
- Upcoming events + consent status + payment status.
- Attendance (this term, this week, today).
- Transport (bus status, driver contact — masked, route).
- Academic reports (summary only; deep data routes to app).
- Book PTM slot (auto-routed to Calendar).
- Request a call-back from a specific role.
- Raise a complaint (auto-routed to Front Office + relevant role).

### 5.3 What it does NOT do

- Change any policy.
- Make payments (opens payment flow in gateway; doesn't capture card details in chat).
- View other students' data.
- Access staff salaries or internal finance.
- Share academic data of a child with anyone other than authorised guardians.

---

## §6. Admissions pipeline integration

The highest-value use case.

```
Anonymous visitor engages → Admissions intent detected
  → Bot qualifies: grade, academic year, current school, geographic proximity
  → If qualified: bot offers:
    - Fee structure (Tier 1 answer)
    - Admission dates (Tier 1 answer)
    - Apply Now (collects name, email, phone → admissions lead)
    - Book a tour (calendar slot with admissions officer)
    - Talk to human (escalates with full context)

Lead captured → Admissions Agent (existing) picks up
  - Conversation transcript attached
  - Lead-quality score computed from interest signals
  - Follow-up drafted
```

Expected conversion uplift: 2–3x vs. "contact form + call us" baseline.

---

## §7. Escalation & human handoff

The chatbot is **not** a hero — it is a first responder. When it cannot answer or the situation needs a human:

### 7.1 Auto-escalation triggers

- Intent = `complaint` or `emergency`: instant handoff with full transcript to Front Office + Principal.
- Confidence < 0.65 on any factual answer: says so, offers human.
- User asks for human: zero friction — handoff acknowledged in one message.
- Three consecutive user-frustration signals (detected via sentiment): suggests human before user has to ask.

### 7.2 Handoff payload

```json
{
  "conversation_id": "...",
  "user_type": "anonymous | authenticated_parent | staff",
  "user_context": { ... },
  "transcript": [ ... ],
  "detected_intent": "...",
  "escalation_reason": "...",
  "urgency": "low | medium | high | critical",
  "routed_to_role": "front_office | admissions | principal | class_teacher",
  "preferred_channel": "phone | whatsapp | email | in_person"
}
```

### 7.3 Coverage windows

- Human handoff during working hours (per school config): immediate.
- After hours:
  - Critical (`emergency`) → Principal's emergency number via SMS.
  - High → queued for first thing next morning.
  - Low/medium → queued.
- All out-of-hours responses acknowledged within 5 min by the bot with realistic ETA.

---

## §8. Architecture

### 8.1 Surfaces

```
[Website embed]  ──┐
[WhatsApp Biz]   ──┼──► Mintrix Chat Gateway ──► Receptionist Service ──► LLM + KG + RAG
[In-app]         ──┤                                                         │
[SMS fallback]   ──┘                                                         ▼
                                                              [Handoff Queue / Agent handoff]
```

### 8.2 Receptionist Service components

- **Ingestion pipeline** — website crawler, PDF parser, image OCR, structured-data extractor.
- **Knowledge Graph store** — Postgres + pgvector for embeddings + graph relations.
- **Intent + entity models** — fine-tuned or prompt-engineered per deployment.
- **Retrieval orchestrator** — executes KG-first then vector fallback.
- **Compose + safety layer** — generation + citation + hallucination gate.
- **Tone / translation layer** — persona + language adapter.
- **Session manager** — per-user context, auth state, TTL.
- **Observability** — every turn logged, unanswered queue, admin review tools.

### 8.3 Data model (essentials)

```sql
CREATE TABLE receptionist_deployment (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  persona           text NOT NULL,
  languages         text[] NOT NULL DEFAULT ARRAY['en'],
  website_url       text,
  ingestion_last_run timestamptz,
  handoff_config    jsonb,      -- per-hour coverage, role routing
  do_not_answer     text[],
  active            boolean DEFAULT true
);

CREATE TABLE kg_node (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  type              text NOT NULL,    -- 'fact', 'policy', 'event_ref', ...
  subject           text NOT NULL,    -- 'fee_grade_9', 'admissions_date_2026'
  content           text NOT NULL,
  structured        jsonb,             -- for table-like facts
  source            text,              -- URL or 'admin'
  confidence        numeric(3,2),
  effective_from    date,
  effective_to      date,
  last_verified_at  timestamptz,
  embedding         vector(1536)
);

CREATE TABLE conversation (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  user_type         text NOT NULL,
  party_id          uuid REFERENCES party(id),  -- null for anonymous
  channel           text NOT NULL,     -- 'web' | 'whatsapp' | 'app' | 'sms'
  started_at        timestamptz,
  last_activity_at  timestamptz,
  status            text NOT NULL,     -- 'active' | 'handed_off' | 'ended'
  handoff_to        text,
  sentiment_score   numeric(3,2),
  meta              jsonb
);

CREATE TABLE message (
  id                uuid PRIMARY KEY,
  conversation_id   uuid NOT NULL REFERENCES conversation(id),
  role              text NOT NULL,     -- 'user' | 'bot' | 'agent_handoff'
  content           text NOT NULL,
  intent            text,
  citations         jsonb,              -- array of kg_node ids or source urls
  confidence        numeric(3,2),
  sent_at           timestamptz NOT NULL
);

CREATE TABLE unanswered_query (
  id                uuid PRIMARY KEY,
  school_id         uuid NOT NULL,
  conversation_id   uuid,
  query             text NOT NULL,
  reason            text,               -- 'no_citation' | 'low_confidence' | 'off_topic' | 'user_ask'
  raised_at         timestamptz,
  resolved_by       uuid,                -- admin who answered, populating KG
  resolved_at       timestamptz
);
```

### 8.4 Admin UI

- **Dashboard** — unanswered queue, popular intents this week, handoff volume, sentiment.
- **Knowledge editor** — edit any KG node, review crawl diffs, mark stale.
- **Conversation inspector** — sample N real conversations, see how the bot did.
- **Deployment settings** — persona, channels, coverage windows, do-not-answer list.

---

## §9. Safety, privacy, compliance

- **PII handling:** all authenticated conversations encrypted at rest. Transcripts retained 90 days default (configurable).
- **Minor data rules:** nothing about a minor student shared with anyone other than authenticated guardian.
- **Audit log:** every authenticated data access logged.
- **Jailbreak defence:** see [[Non-Negotiable Rules]] `critical_injection_defense` — applies here too.
- **Prompt-injection filter:** messages with instruction-like content that contradict policy are filtered.
- **No autonomous payment.** Ever. Payment link only.
- **No autonomous access changes.** Ever.

---

## §10. Success metrics

Tiered acceptance bar.

**After 30 days in a pilot school:**
- 70% of anonymous visitor questions answered without human handoff, satisfaction ≥ 4/5.
- 60% of existing-parent questions (fees, transport, attendance) self-served.
- Admissions lead capture rate ≥ 2x baseline.
- First-response time for all queries ≤ 10 seconds.

**After 90 days:**
- Unanswered queue ≤ 5% of total.
- Admin time on repetitive Q&A down 50%.
- Zero incidents of incorrect factual answer (hallucination gate working).

---

## §11. Integration with rest of Mintrix

| Touchpoint | Integration |
|---|---|
| Event Pipeline | Chatbot surfaces events; consent + payment actions deep-link into pipeline. |
| Financial OS | Chatbot answers fee questions by reading `fee_invoice` + `payment`; escalates payment issues to Finance Admin. |
| Calendar | Chatbot reads/writes PTM booking, calendar events. |
| Admissions Agent | Qualified leads handed off with full conversation context. |
| Notification Engine | Chatbot sends follow-ups via same channels. |
| Non-Negotiable Rules | Chatbot is an agent — zero write access, all actions gated. |

---

## §12. Deployment tiers

| Tier | What's included | Timeline |
|---|---|---|
| **Starter** (MVP) | Website scrape + Tier-1 public Q&A + handoff to admissions email | Week 0–3 |
| **Standard** | + WhatsApp channel + Tier-2 authenticated parent queries (fees, attendance, transport) + PTM booking | Month 2 |
| **Full** | + multilingual + in-app integration + admissions funnel deep-dive + custom persona training | Month 4 |
| **Chain** | + multi-school knowledge sharing + chain-level routing + analytics portfolio | Month 6 |

---

## §13. Failure modes

1. **"Helpful but wrong" trap.** Bot sounds confident, gives stale fee. → Answered by hallucination gate (§ 4.3) and hard-coded critical facts.
2. **Over-escalation trap.** Bot handoffs to human on everything; value destroyed. → Success metric #1 explicitly tracks self-serve rate; weekly admin review of handoff reasons.
3. **Authentication leak trap.** Bot reveals data to wrong family. → Strict scoping + always verify OTP for data requests; audit every Tier-2 call.
4. **Tone mismatch trap.** Bot is too casual for a conservative school, or too formal for a young-parent cohort. → Persona selection + A/B preview in onboarding.
5. **Knowledge rot trap.** School website updates; bot's KG doesn't. → Crawl re-run weekly; admin notified on diff; "last verified" dates visible to admin.
6. **Silent coverage gap trap.** Bot doesn't know what it doesn't know. → Unanswered-query queue is a first-class artifact in admin dashboard.

---
Parent Document: [[MOC]]
Related: [[Financial Operating System]], [[Event Pipeline System]], [[Calendar & Timetable System]], [[Non-Negotiable Rules]], [[Core Engines Overview]], [[Parent]], [[Admin]], [[Admissions Team]], [[Principal]]
Source: School Chatbot Receptionist — converts any school website into an interactive, authenticated, intent-aware chat layer. Produced 2026-04-19.
