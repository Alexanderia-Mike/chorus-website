# Chorus Website — Project Plan

**Version 1.0 · May 2025**

---

## 1. Overview

This document describes the requirements, technical decisions, and implementation plan for the chorus group's public-facing website. The site is designed to be low-maintenance, cost-free to host, and editable by non-technical team members.

---

## 2. Pages & Requirements

all the pages need both Chinese and English version, with a language toggle at the corner of the page.

### 2.1 Home

- Introduction and mission statement of the chorus
- Roster section: headshots and short bios of members
- Conductor profile with photo and background
- FAQ accordion (e.g. rehearsal schedule, audition info)

### 2.2 Events

- Card-based listing of past and upcoming performances
- Each card shows: title, date, venue, description, photo, and video link
- Content managed via Google Sheets — no code changes required to add new events
- Frontend pagination (6 events per page) for scalability

### 2.3 Join Us

- Embedded Google Form for prospective member applications
- No backend required; form submissions go directly to Google Sheets

### 2.4 Contact

- Form with fields: name, email, optional message
- On submission: team receives an email notification (via Formspree)
- Submitter's email is automatically added to the mailing list (via Mailchimp integration)

### 2.5 Donate

- Brief copy explaining how donations are used
- Single prominent CTA button linking to the Venmo donation page
- No payment processing on-site — redirect only

---

## 3. Technical Decisions

### 3.1 Architecture: Static site with third-party data sources

A fully static site deployed on Vercel is recommended. This eliminates server maintenance costs and operational overhead. Dynamic content (events) is handled by reading from Google Sheets via its public REST API, giving non-technical team members a familiar spreadsheet interface to manage content without touching code.

| Component     | Choice                                               | Cost    |
| ------------- | ---------------------------------------------------- | ------- |
| Framework     | Next.js (React)                                      | Free    |
| Styling       | Tailwind CSS                                         | Free    |
| Hosting       | Vercel                                               | Free    |
| Domain        | Custom domain via Namecheap or similar registrar     | ~$12/yr |
| Events data   | Google Sheets + Sheets API (ISR, revalidates hourly) | Free    |
| Contact form  | Formspree (free tier: 50 submissions/month)          | Free    |
| Mailing list  | Mailchimp (free tier: up to 500 subscribers)         | Free    |
| Video hosting | YouTube embeds                                       | Free    |
| Image hosting | Google Drive (public links) or repository            | Free    |
| Join Us form  | Google Form (embedded iframe)                        | Free    |
| Donations     | Redirect to Venmo link                               | Free    |

### 3.2 Events content workflow

Team members update events by editing a shared Google Sheet. Each row is one event, with columns for title, date, venue, description, image URL, video URL, and status. Only rows with status set to "Published" appear on the website. The site re-fetches the sheet hourly via Next.js ISR (Incremental Static Regeneration), requiring no redeployment.

### 3.3 Contact form & mailing list

Formspree handles form submission and sends an email notification to the team. The Mailchimp integration (supported natively by Formspree) automatically adds the submitter's email to the chorus mailing list on submission.

### 3.4 Account ownership

All service accounts (Vercel, Google, Formspree, Mailchimp, domain registrar) must be registered under a shared chorus email address — not an individual member's personal account — to ensure continuity when members rotate.

---

## 4. Milestones & Tasks

The project is structured into five sequential phases. Each phase can be completed in a single focused session using AI-assisted code generation.

| Phase   | Milestone                   | Key Tasks                                                                                                                                                                                   | Notes                                                  |
| ------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Phase 1 | Setup & scaffolding         | Register shared chorus email; buy domain (~$12/yr); create Vercel account, connect GitHub repo; scaffold Next.js + Tailwind project; configure domain on Vercel                             | All accounts should use the shared chorus email        |
| Phase 2 | Static pages                | Build Home page (bio, roster, FAQ); build Join Us page (embed Google Form); build Donate page (Venmo CTA button); build site-wide header and footer nav; responsive design & mobile testing | Content can be placeholder; finalize copy in Phase 4   |
| Phase 3 | Dynamic events page         | Create Google Sheet with event schema; enable Sheets API, generate API key; implement `getStaticProps` with ISR; build event card components; implement frontend pagination                 | Sheets API free quota is generous; no billing needed   |
| Phase 4 | Contact form & mailing list | Register Formspree account; register Mailchimp account; build Contact page form; configure Formspree → Mailchimp integration; test end-to-end submission flow                               | Formspree free: 50/mo. Mailchimp free: 500 subscribers |
| Phase 5 | Content & launch            | Finalize all copy and photos; add real events to Google Sheet; cross-browser & mobile QA; set up Google Analytics (optional); launch & share URL                                            | Hand off Sheets editing guide to non-technical members |

---

## 5. Out of Scope

- Member login portal or private pages
- On-site ticket sales or payment processing
- Custom backend or self-hosted database
- Native mobile app

---

## 6. Open Questions

- Finalize the Venmo donation page URL
- Confirm Google Form URL for the Join Us embed
- Decide on primary brand colors and any existing logo assets
- Confirm who will own and maintain the shared chorus email account

---

_Chorus Website Project Plan · v1.0 · May 2025_
