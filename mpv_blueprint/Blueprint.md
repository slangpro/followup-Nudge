# 🚀 Follow-up Nudge — MVP Technical Blueprint

Automated follow-up SaaS for clients, payments, appointments & promises.

---

## 🎯 Product Goal

Automatically send professional follow-ups via:

- Email
- WhatsApp (Premium)
- Stop when reply is detected
- Smart scheduling + AI tone rewrite

---

# 🧱 High Level Architecture (HLD)

Client (Next.js)
→ API Layer (Node.js / NestJS)
→ PostgreSQL Database
→ Redis Queue (BullMQ)/ SQS / KAfka -- based on research 
→ Worker Service
→ Email API / WhatsApp API
→ Webhooks (Reply Detection)

---

## 🔁 End-to-End Flow

User creates follow-up  
→ Store in DB  
→ Schedule job in queue  
→ Worker sends message  
→ Log message  
→ Wait for reply webhook  
→ Stop or reschedule  

---

# 📦 Service Breakdown

Frontend:
- Auth
- Follow-up creation
- Dashboard
- AI rewrite
- Billing

Backend Modules:
AuthModule  
UserModule  
ContactsModule  
FollowupModule  
SchedulerModule  
WebhookModule  
AIModule  
BillingModule  

Worker:
- Message sending
- Retry
- Scheduling

---

# 🧠 Scheduling Logic

If followup not active → exit  
Send message  
If reply detected → stop  
Else reschedule until retries complete  

---

# 🎨 UI Screens

Landing:
Stop chasing people. We follow up for you.

Dashboard:
Client | Channel | Next Send | Status

Create Follow-up:
Contact → Message → Schedule → Channel

---

# 🗃️ Database Tables

users  
contacts  
followups  
followup_rules  
messages_log  

---


Become the default follow-up engine for freelancers and small businesses.
