# PROJECT HANDOFF DOCUMENT
## AI-Powered Tutoring & Study Platform — Mobile App + Web Application
**Date:** March 30, 2026 | **Status:** Discovery & Planning Phase

---

## 1. Purpose of This Document

This handoff document is designed to brief a partner's Claude AI bot on everything that has been discussed, decided, and planned for this project. It contains the full context of product discovery conversations, confirmed decisions, open questions, and a recommended path forward so the new AI assistant can pick up seamlessly and begin technical implementation.

---

## 2. Project Overview

The product is an **AI-powered tutoring and study platform** that will exist as both a **mobile app** and a **website**. It is a **direct-to-student (B2C)** product — not sold through schools or institutions. Students pay individually for access to AI study tools and live human tutors.

### Core Product Concept
The platform combines two key value propositions: AI-driven study tools that help students practice and learn adaptively, and a marketplace where students can connect with live human tutors for personalized help.

---

## 3. Confirmed Decisions

The following decisions were explicitly confirmed during discovery conversations:

### Platform & Audience

| Item | Details |
|------|---------|
| Platform | Mobile app (iOS + Android) AND website |
| Target Users | Students (paying directly, not through schools) |
| Business Model | Direct-to-student payments (B2C) |
| Category | EdTech / Tutoring / AI Study Tools |

### Confirmed Core Features

1. **AI-Generated Practice Questions by Topic** — The AI creates quizzes and practice problems tailored to the subject and topic the student is studying.
2. **Adaptive Learning (Adjusts Difficulty)** — The platform tracks student performance and dynamically adjusts question difficulty. Struggling students get easier material; advanced students get harder challenges.
3. **Progress Tracking & Analytics for Teachers** — Dashboards showing student progress, strengths, weaknesses, and study patterns. Even though schools don't pay, teachers/tutors can monitor their students.
4. **Student-to-Live-Tutor Matching** — A marketplace feature where students can find and book sessions with human tutors for subjects where they need more help.

### Team Roles

| Role | Responsibility |
|------|---------------|
| Owner | Business development, advertising, outreach, partnerships, and overall product direction |
| Partner | Technical implementation, operations, deployment, and working with Claude AI for coding |
| Claude AI | Full code development — architecture, frontend, backend, database design, API development, and technical documentation |

---

## 4. Open Questions (Need Answers Before Building)

The following questions were asked but **NOT yet answered** at the time of handoff. These must be resolved before making final technical decisions:

### Pricing Model
> ⚠️ **ACTION:** Ask the owner which pricing model they want. This impacts payment integration, database schema, and the entire billing system.

Options presented:
- Free tier + paid premium ($10–20/mo)
- Flat monthly subscription ($15–30/mo)
- Pay-per-session for tutors + free AI tools
- One-time purchase per course/subject

### Branding & Design
> ⚠️ **ACTION:** Ask what branding assets exist. If none, offer to help design a brand identity before building UI.

Options presented:
- Just a name/idea
- Has a brand name, logo, and colors
- Has wireframes or mockups
- Has a landing page already

### Timeline
> ⚠️ **ACTION:** Confirm timeline to determine MVP scope and sprint planning.

Options presented:
- ASAP — weeks, not months
- 3–6 months for a solid MVP
- Before next school year (Aug/Sep 2026)
- No hard deadline, quality first

### Tutor Marketplace Details
> ⚠️ **ACTION:** These are critical for tutor onboarding flow, real-time infrastructure decisions (WebRTC vs. chat API), and branding.

Unanswered questions:
- Should tutors be vetted/verified (application process) or open (anyone can sign up)?
- Should tutoring be video, chat, or both?
- Does the owner have an app name in mind?

---

## 5. Recommended Tech Stack (For Partner's Claude to Evaluate)

No tech stack was finalized. Based on requirements (mobile + web, real-time tutoring, AI features, adaptive learning), here is a recommended starting point:

| Layer | Recommendation | Rationale |
|-------|---------------|-----------|
| Frontend (Web) | Next.js + React | SEO, SSR, large ecosystem |
| Frontend (Mobile) | React Native or Flutter | Cross-platform from single codebase |
| Backend API | Node.js (Express/Fastify) or Python (FastAPI) | Fast dev, great AI/ML library support |
| Database | PostgreSQL + Redis | Relational data + caching/sessions |
| AI/ML | OpenAI API or Claude API | Question generation, adaptive difficulty |
| Real-time | WebRTC (video) + WebSockets (chat) | Live tutoring sessions |
| Auth | Auth0 or Firebase Auth | Social login, JWT, role-based access |
| Payments | Stripe | Subscriptions, per-session billing, tutor payouts |
| Hosting | Vercel (web) + AWS/GCP (backend) | Scalable, cost-effective |
| File Storage | AWS S3 or Cloudflare R2 | Study materials, profile images |

---

## 6. Recommended MVP Phasing

### Phase 1: Core AI Study Tools (Weeks 1–4)
Build the foundation that delivers immediate student value:
1. User authentication (sign up, login, profiles)
2. Subject/topic selection interface
3. AI-generated practice questions (multiple choice, short answer)
4. Basic adaptive difficulty (easy/medium/hard progression)
5. Student dashboard with progress tracking
6. Basic payment integration (subscription or freemium)

### Phase 2: Tutor Marketplace (Weeks 5–8)
Add the human element: tutor registration and profile creation, student-tutor matching/search, session booking and scheduling, live tutoring infrastructure (video/chat), session rating and review system, and tutor payment/payout system.

### Phase 3: Analytics & Polish (Weeks 9–12)
Teacher/tutor analytics dashboards, advanced adaptive learning algorithms, mobile app store deployment (iOS + Android), notification system, and marketing/landing page.

---

## 7. GitHub Repository

This repository has been created to centralize all code, documentation, and collaboration.

### Repo Structure
```
/docs            — This handoff doc and future architecture docs
/frontend-web    — Next.js web application
/frontend-mobile — React Native / Flutter mobile app
/backend         — API server
/shared          — Shared types, utilities, constants
/infra           — Infrastructure-as-code, Docker, CI/CD
```

---

## 8. Instructions for Partner's Claude Bot

If you are an AI assistant reading this document to onboard onto this project, here is what you need to do:

### Immediate Actions
1. **Resolve open questions (Section 4)** — Ask the owner or partner about pricing model, branding, timeline, tutor marketplace format, and app name before writing code.
2. **Finalize the tech stack (Section 5)** — The recommendations are a starting point. Evaluate based on the partner's experience and preferences.
3. **Set up the repository structure** — Initialize the monorepo, configure linting, CI/CD, and environment variables.
4. **Design the database schema** — Users, subjects, questions, sessions, payments, tutor profiles, progress records.
5. **Begin Phase 1 development** — Start with auth + AI question generation as the first deliverable.

### Key Context to Remember
- The owner is non-technical and handles business/marketing
- The partner handles implementation with your help
- Claude AI is the primary developer — all technical decisions, code architecture, and implementation are your responsibility
- Keep communication clear and non-technical when reporting progress to the owner

---

## 9. Full Conversation Log Reference

The original planning conversation is available at:
**https://claude.ai/chat/87dddd68-386f-4eaa-99f7-e80733ab8fb4**

This conversation contains the full Q&A discovery process. Refer back to it if any context in this document needs clarification.

---

*End of Handoff Document — Generated March 30, 2026*
