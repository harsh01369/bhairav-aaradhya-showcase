# Bhairav Aaradhyaa

A live platform with real users and real payments: a React frontend, an Express API and a content automation engine. I build and run it on my own.

The source code is private. This page gives the scale and the engineering in outline.

[Live site](https://www.bhairavaaradhyaa.com)

![Bhairav Aaradhyaa](images/hero.png)

## Results

Figures as of 14 December 2026. All growth is organic, with no paid ads.

| Measure | Value |
|---|---|
| Pages in the live sitemap | 2,300+ |
| Google Search clicks, 15 June to 14 December | 7,783 |
| Google clicks a month | 76 in the first 30 days, 2,394 in November |
| Of those clicks, through Google AI answers | 1,460 |
| Times shown on Google | 271,209 |
| Instagram followers (17 December) | 7,234 |
| Countries that clicked through from Google | 107 |
| Social content assets generated | 3,500+ |

## Scale

| Part | Size |
|---|---|
| Frontend page views | 73 |
| Components | 126 |
| Typed content data | about 7 MB |
| Database models | 14 |
| API endpoints | 60+ |
| Payment gateways | 2 |

## Architecture

![Architecture](images/architecture.png)

## What it does

- Two content sections, with the interface in English and Hindi
- Sign in with Google or email
- A practice counter that works offline and syncs later
- A guided questionnaire with a free result and a paid personal reading
- A daily habit tracker
- A films section with launch emails
- An installable web app with push notifications
- Account data export and deletion

## Engineering notes

**More than 900 pages inside a build time limit.** Pages are turned into full HTML at build time so search engines can read them. About half the site is long chapter pages. Rendering those in a headless browser would push the build past the host's 45 minute limit, so they are written straight to static HTML, and the browser step handles the other public pages.

**Payments routed by country.** A location lookup sends each visitor to Stripe or Instamojo. Both payment webhooks are signature checked.

**Offline first counter.** Sessions are stored on the device and sent in one batch when the connection returns. The server reconciles totals and streaks.

**One source, two outputs.** The website and the content engine read the same typed content files, so an edit on the site reaches the social posts too.

## Security

Managed authentication, validated input, rate limiting, security headers and signed payment webhooks.

## Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Tailwind CSS, React Router, Framer Motion |
| Backend | Express 5, TypeScript, Prisma |
| Database | PostgreSQL |
| Auth | Firebase |
| Payments | Stripe, Instamojo |
| Email | Brevo |
| Hosting | Vercel (frontend), Railway (API) |
| Automation | Node.js, Puppeteer, Sharp |
