# WhatsApp + ChatGPT + Shopify Admin Portal (Urdu Plan)

یہ ڈاکیومنٹ ایک **پروفیشنل SaaS-لیول WhatsApp Commerce & Support Platform** کا عملی بلیوپرنٹ ہے، جس میں:

- WhatsApp Official API (Meta Cloud API یا BSP)
- OpenAI/ChatGPT-powered replies
- Shopify integration (orders, fulfillments, notifications)
- Live chat + agent handoff
- پاکستانی کورئیر انٹیگریشن (Leopards, TCS, Pakistan Post/PCS)
- Admin dashboard, templates, automation, reports

## 1) High-Level Goals

1. کسٹمر WhatsApp پر میسج کرے تو فوری AI + human-like جواب ملے۔
2. Shopify آرڈر events (created/paid/fulfilled/cancelled) پر WhatsApp updates جائیں۔
3. Live agents dashboard سے chat سنبھالیں اور AI assist استعمال کریں۔
4. WhatsApp template messages (OTP, order confirm, shipping updates) compliant طریقے سے بھیجے جائیں۔
5. Courier tracking updates خودکار طور پر کسٹمر تک پہنچیں۔
6. مکمل admin portal: ٹیم، رولز، inbox، campaigns، analytics، billing، audit logs۔

---

## 2) Recommended Tech Stack

## Backend
- **Node.js (NestJS)** یا **Python (FastAPI)**
- **PostgreSQL** (core data)
- **Redis** (queues, caching, rate-limits, session state)
- **Queue**: BullMQ / RabbitMQ (webhook jobs, retries)
- **Object Storage**: S3-compatible (media, logs export)

## Frontend
- **Next.js + TypeScript**
- **UI**: Tailwind + shadcn/ui (یا MUI)
- **State**: React Query + Zustand

## AI Layer
- OpenAI Responses API/Chat Completions
- Function calling / tools for:
  - order lookup
  - shipment status
  - FAQ retrieval
  - ticket creation
- RAG: pgvector یا external vector DB

## Integrations
- Meta WhatsApp Business Platform (Cloud API)
- Shopify Admin API + Webhooks
- Courier APIs (Leopards/TCS/پاکستان پوسٹ دستیاب endpoints)

---

## 3) Core Modules (Admin Portal)

## 3.1 Authentication & Roles
- Admin, Manager, Agent, Analyst roles
- 2FA, SSO (optional), IP allowlist (optional)
- Audit logging

## 3.2 Omni Inbox (WhatsApp)
- Conversation list + customer profile sidebar
- Assign/unassign chats
- Labels/tags (VIP, COD risk, repeat buyer)
- Canned replies + multilingual templates
- Internal notes (customer کو نظر نہ آئیں)

## 3.3 AI Copilot
- Suggested reply (Urdu/English/Roman Urdu)
- Tone control: formal, friendly, sales-focused
- Hallucination guardrails:
  - prices/orders ہمیشہ tools سے fetch ہوں
  - unknown state پر safe fallback
- Human handoff policy:
  - low confidence
  - payment/complaint/escalation intents

## 3.4 Shopify Module
- OAuth install flow
- Webhooks:
  - orders/create
  - orders/paid
  - fulfillments/create
  - orders/cancelled
- Customer/order timeline sync
- Click-to-open Shopify order from chat

## 3.5 WhatsApp Template Center
- Template lifecycle (draft → submit → approved)
- Variables + preview
- Language variants
- Broadcast/campaign sender with opt-in compliance

## 3.6 Courier Integrations
- Shipment create API
- AWB/tracking نمبر store
- Tracking poll/webhook listener
- Event mapping:
  - dispatched
  - in transit
  - out for delivery
  - delivered
  - failed attempt

## 3.7 Automation Engine
- If-this-then-that rules:
  - “If order paid → send confirmation template”
  - “If fulfilled → send tracking message”
  - “If delivery failed → alert agent”
- Quiet hours + retry policies

## 3.8 Reports & Analytics
- First response time
- Resolution time
- AI vs agent handled ratio
- Template delivery/read rates
- Campaign conversion and revenue attribution

---

## 4) Database Design (Starter Schema)

اہم ٹیبلز:

- `users` (id, name, email, role, status)
- `teams` (id, name)
- `customers` (id, phone, name, locale, shopify_customer_id)
- `conversations` (id, customer_id, channel, status, assignee_id, last_message_at)
- `messages` (id, conversation_id, direction, type, content, metadata_json)
- `shopify_stores` (id, domain, access_token_encrypted)
- `orders` (id, store_id, shopify_order_id, customer_id, status, total, currency)
- `shipments` (id, order_id, courier, awb, status, tracking_url)
- `templates` (id, wa_template_id, name, language, status)
- `automation_rules` (id, trigger, conditions_json, actions_json, active)
- `ai_logs` (id, conversation_id, prompt_tokens, completion_tokens, latency_ms, confidence)
- `audit_logs` (id, actor_id, action, entity_type, entity_id, payload_json)

Security:
- حساس tokens encrypted-at-rest
- message PII masking for exports
- row-level tenancy (multi-store/SaaS mode)

---

## 5) API Blueprint (Sample)

## Auth
- `POST /api/auth/login`
- `POST /api/auth/refresh`

## Conversations
- `GET /api/conversations`
- `GET /api/conversations/:id/messages`
- `POST /api/conversations/:id/reply`
- `POST /api/conversations/:id/assign`

## Shopify
- `GET /api/shopify/install-url`
- `POST /api/webhooks/shopify`
- `GET /api/orders/:id`

## WhatsApp
- `POST /api/webhooks/whatsapp`
- `POST /api/messages/template/send`
- `POST /api/messages/session/send`

## Courier
- `POST /api/shipments/create`
- `GET /api/shipments/:id/track`
- `POST /api/webhooks/courier/:provider`

## AI
- `POST /api/ai/reply-suggestion`
- `POST /api/ai/summarize-conversation`

---

## 6) Message Flows (Critical)

## 6.1 Incoming WhatsApp Message
1. Meta webhook hit
2. signature verify
3. customer/conversation upsert
4. intent detect (FAQ/order/support/sales)
5. AI generate draft (tools with constraints)
6. policy check
7. auto-send یا agent review queue

## 6.2 Shopify Fulfillment Update
1. Shopify webhook: fulfillment created
2. order + shipment data sync
3. courier tracking URL build
4. approved template send via WhatsApp
5. delivery receipts capture (sent/delivered/read)

---

## 7) Compliance & Security Checklist

- WhatsApp opt-in records required
- Template category compliance (utility/marketing/authentication)
- GDPR-like controls: export/delete customer data
- RBAC + audit logs
- Rate-limits and anti-spam controls
- Webhook signature validation (Meta + Shopify + courier)
- Backup + disaster recovery policies

---

## 8) 12-Week Delivery Roadmap (Practical)

## Phase 1 (Week 1-2): Foundation
- Repo setup, auth, org/team model
- WhatsApp webhook receive/send basic
- Shopify OAuth + webhook ingestion skeleton

## Phase 2 (Week 3-5): Inbox + Core Automation
- Conversation UI, agent assignment
- Template sender
- Order confirm automation

## Phase 3 (Week 6-8): AI + Guardrails
- AI assistant with tool-calling
- confidence scoring + human handoff
- FAQ knowledge base

## Phase 4 (Week 9-10): Courier + Tracking
- Leopards/TCS/PCS connector adapters
- shipment events to WhatsApp flow

## Phase 5 (Week 11-12): Hardening + Launch
- analytics dashboards
- load testing, security testing
- SOPs + support playbooks + go-live

---

## 9) MVP Scope (Start Fast)

اگر آپ فوراً لانچ کرنا چاہتے ہیں تو MVP میں یہ رکھیں:

1. WhatsApp official send/receive
2. Shopify order + fulfillment webhook notifications
3. One inbox + manual agent replies
4. AI suggested replies (human approval required)
5. Basic templates (order confirm + shipped)
6. One courier integration first (مثلاً Leopards)

اس کے بعد Phase-2 میں campaigns, advanced analytics, multi-brand tenancy add کریں۔

---

## 10) Next Step (Execution)

اگر آپ چاہیں تو اگلے مرحلے میں ہم اسی repo میں:

1. NestJS backend skeleton
2. Next.js admin portal skeleton
3. WhatsApp webhook module
4. Shopify webhook module
5. PostgreSQL schema migrations

کا **working starter codebase** بنا سکتے ہیں تاکہ development فوراً شروع ہو جائے۔
