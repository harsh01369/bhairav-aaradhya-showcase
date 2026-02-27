# Bhairav Aaradhya

A spiritual technology platform for devotees of Bhairava. Live in production with real users and real payments. Three repositories: a React frontend, an Express backend API, and a content automation engine.

[Live Site](https://www.bhairavaaradhyaa.com/)

## Metrics

| Metric | Value |
|--------|-------|
| Monthly Organic Reach | 700,000+ |
| Followers (cross-platform) | 6,000+ |
| Auto-generated Content Pieces | 3,500+ |
| Pre-rendered SEO Pages | 192 |
| Database Models | 12 |
| API Route Groups | 8 |
| Bhairava Forms Documented | 65 |
| Sanskrit Verses with Translation | 108+ |
| Payment Gateways | 2 (Stripe + Instamojo) |

## Architecture

```
                    ┌─────────────────────┐
                    │   Firebase Auth      │
                    │  (Email + Google)    │
                    └────────┬────────────┘
                             │
┌──────────────┐    ┌────────┴────────────┐    ┌──────────────────┐
│   Frontend   │◄──►│   Backend API       │◄──►│   PostgreSQL     │
│  React 19    │    │   Express 5         │    │   Neon.tech      │
│  Vercel      │    │   Railway           │    │   (Serverless)   │
└──────────────┘    └────────┬────────────┘    └──────────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────┴───┐  ┌──────┴─────┐  ┌────┴────────┐
     │  Stripe    │  │ Instamojo  │  │   Brevo     │
     │  (GBP)    │  │  (INR)     │  │  (Email)    │
     └────────────┘  └────────────┘  └─────────────┘

┌───────────────────────────────────────────────────────┐
│              Content Automation Engine                  │
│  Reads Frontend Data → Generates Images (Puppeteer)    │
│  Schedules Posts → Publishes via Platform APIs         │
│                                                        │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Instagram   │  │  Pinterest   │  │  Twitter/X   │ │
│  │ Graph API   │  │  API v5      │  │  API v2      │ │
│  └─────────────┘  └──────────────┘  └──────────────┘ │
└───────────────────────────────────────────────────────┘
```

## Frontend

**Stack:** React 19, TypeScript (strict), Tailwind CSS, React Router v7, Firebase Auth, Framer Motion, i18next, React Helmet Async

**Scale:** 35 pages, 46 components, 13 data files (2MB+ of structured spiritual content)

**Content Sections:**
- 65 Bhairava Forms with iconography, mantras, and philosophical teachings
- 108+ Sanskrit Stotras with transliteration and translation
- 31 Shastra Stories with moral teachings and philosophical insights
- 17 Tattva deep-dives into core philosophical concepts
- Naam Japa mantra counter with offline-first sync, achievements, and streaks
- Life Purpose Quiz: 6-step questionnaire that recommends a Bhairava form
- Sadhana Tracker: 11/40/90-day spiritual practice commitment system
- Pilgrimage Places directory
- Ritual guides (Vidhis) with step-by-step instructions

**Performance and SEO:**
- Lazy-loaded routes via React.lazy() for code splitting
- Puppeteer pre-renders 192 pages at build time for search engine indexing
- React Helmet manages meta tags on every page
- Internationalization ready via i18next

## Backend API

**Stack:** Express 5.2, TypeScript, PostgreSQL (Neon.tech serverless), Prisma 5, Firebase Admin SDK, Zod v3

**Scale:** 19 TypeScript files, 8 route modules, 4 service modules, 12 database models

**API Groups:**

| Route Group | Endpoints | Purpose |
|-------------|-----------|---------|
| Auth | 5 | Register, Google OAuth, profile, age verify, password reset |
| Users | 3 | Profile CRUD, GDPR data export, cascading account deletion |
| Japa | 6 | Sync offline sessions, stats, history, achievements, settings |
| Life Purpose | 4 | Access check, questionnaire, scoring algorithm, tier selection |
| Payments | 5 | Geo-based pricing, intent creation, Stripe webhook, Instamojo webhook |
| Contact | 1 | Form submission |
| Newsletter | 2 | Subscribe, unsubscribe with token |
| Sadhana | 4 | Dashboard, start journey, daily completion, history |

**Payment System:**
- Stripe handles international users (GBP). Instamojo handles Indian users (INR via UPI, cards, netbanking).
- MaxMind GeoIP detection routes users to the correct gateway based on country.
- Stripe webhooks verified with HMAC-SHA256. Instamojo webhooks verified with SHA1 MAC.
- Age verification required before paid features.

**Life Purpose Algorithm:**
- 6-step questionnaire collects data on life stage, challenges, goals, experience, and readiness.
- Scoring engine evaluates responses across multiple dimensions.
- Returns 1 of 65 Bhairava forms with a confidence score (0 to 100).
- Includes 2 to 3 alternative recommendations.
- Generates a personalized practice plan with daily, weekly, and monthly rituals.

**Security:**
- Firebase manages all password hashing. No plaintext storage.
- Webhook signature verification on both payment gateways.
- Rate limiting on authentication endpoints.
- Helmet security headers on every response.
- Zod validation on every input.
- Cascade deletes on user account removal (GDPR compliant).

## Content Automation Engine

**Stack:** Node.js, Express 5.2, Puppeteer 24, Sharp, node-cron, React 19 dashboard (Vite)

**How it works:** Reads structured TypeScript data from the frontend repository. Renders HTML templates into PNG images using Puppeteer. Generates captions with platform-specific formatting. Schedules and publishes to social platforms via their APIs.

**Generated Content:**

| Platform | Content Type | Count |
|----------|-------------|-------|
| Instagram | Namavali cards (4 themes) | 302 |
| Instagram | Sahasranama cards (1000 names) | 2,000+ |
| Instagram | Story carousels (7 slides each) | 217 slides |
| Instagram | Stotra verse cards | 150+ |
| Instagram | Mantra cards | 65 |
| Instagram | Form spotlight carousels | 325 slides |
| Pinterest | Wisdom quotes, spotlights, morals, tips | 600+ |
| Twitter | Tweets, threads, hooks, quizzes | 200+ |
| **Total** | | **3,500+** |

Enough content for 2 to 5 years of daily posting across all platforms.

**Dashboard:** React 19 with Vite. Shows real-time generation progress via SSE. Manages the publishing queue. Displays history and account connections.

## Deployment

| Component | Platform |
|-----------|----------|
| Frontend | Vercel |
| Backend API | Railway.app |
| Database | Neon.tech (serverless PostgreSQL) |
| Auth | Firebase |
| Email | Brevo |
| Content Automation | Self-hosted |

## Technical Highlights

**1. Geo-based payment routing with dual gateway webhooks.**
MaxMind GeoIP detects the user's country. Indian users see INR pricing and pay via Instamojo (UPI, cards, netbanking). International users see GBP pricing and pay via Stripe. Each gateway has its own webhook endpoint with signature verification (HMAC-SHA256 for Stripe, SHA1 MAC for Instamojo).

**2. Offline-first japa counter with backend sync.**
The mantra counter works without internet. It stores sessions in localStorage. When connectivity returns, it syncs accumulated sessions to the backend in a single batch. The backend reconciles counts and updates statistics, achievements, and streak data.

**3. Life purpose scoring algorithm.**
A 6-step questionnaire profiles users across life stage, challenges, spiritual goals, practice experience, time availability, and devotional inclination. The algorithm scores each of the 65 Bhairava forms against this profile and returns the best match with a confidence percentage, alternatives, and a personalized practice plan.

**4. Puppeteer pre-rendering for SEO.**
At build time, a Puppeteer script visits all 192 pages, waits for React to render, and saves static HTML. This means search engines index fully rendered content without needing JavaScript. The pre-rendering runs as part of the build pipeline on every deployment.

**5. Content automation from structured TypeScript data.**
The automation engine imports TypeScript data files from the frontend repo using tsx. It extracts names, verses, mantras, stories, and philosophical concepts. It renders them into platform-specific templates (1080x1080 for Instagram, 1000x1500 for Pinterest). It generates captions with hashtags. It schedules posts with rate limiting (2/day Instagram, 9/day Pinterest, 4/day Twitter).

**6. Cross-platform rate limiting and scheduling.**
Each platform has safe daily limits. A cron job runs every 2 minutes, checks for due posts, and publishes them. Posts queue as DRAFT, move to QUEUED on approval, then to PUBLISHING and PUBLISHED. Failed posts retry. The scheduler respects timezone-aware send windows.

---

Source code is private. This repository showcases the architecture and technical details of a live production startup.
