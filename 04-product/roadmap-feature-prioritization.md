# Roadmap & Feature Prioritization

**Popcorn Media Platform - 2025 Strategic Product Roadmap**

This document outlines the product development roadmap for 2025, feature prioritization framework, and strategic initiatives to achieve market leadership in the Dr. Green NFT ecosystem.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Vision & Strategic Goals](#vision--strategic-goals)
3. [Prioritization Framework](#prioritization-framework)
4. [Q1 2025 Roadmap (Jan-Mar)](#q1-2025-roadmap-jan-mar)
5. [Q2 2025 Roadmap (Apr-Jun)](#q2-2025-roadmap-apr-jun)
6. [Q3 2025 Roadmap (Jul-Sep)](#q3-2025-roadmap-jul-sep)
7. [Q4 2025 Roadmap (Oct-Dec)](#q4-2025-roadmap-oct-dec)
8. [2026-2027 Strategic Initiatives](#2026-2027-strategic-initiatives)
9. [Feature Request Process](#feature-request-process)
10. [Technical Debt Management](#technical-debt-management)

---

## Executive Summary

**Current State (December 2024):**
- 245 active tenants (15% of TAM)
- 5 storefront templates available
- Core features: Multi-tenant architecture, Dr. Green API integration, consultation forms, audit logs, webhooks
- MRR: $61,250 (~$735K ARR)

**2025 Goals:**
- Reach 500 tenants (31% of TAM) by Q4 2025
- Launch 3 new premium templates (Q2, Q3)
- Implement Stripe billing automation (Q2)
- Achieve $3.5M ARR by year-end

**Strategic Priorities:**
1. **Conversion Optimization** - Improve onboarding completion rate from 65% to 85%
2. **Retention** - Reduce churn from 5% to 3% via proactive support and feature adoption
3. **Monetization** - Upsell 30% of Starter tenants to Growth/Pro plans
4. **Dr. Green Partnership** - Deepen integration with exclusive features for NFT holders

---

## Vision & Strategic Goals

### Mission Statement
*"Empower every Dr. Green NFT holder to launch and scale a world-class medical cannabis dispensary through innovative SaaS technology."*

### 2025 Strategic Pillars

**1. Product Excellence**
- Launch 3 new templates (Q2, Q3, Q4)
- Achieve 95% uptime SLA
- Ship 2 major features per quarter

**2. Customer Success**
- Onboard 255 new tenants (250 → 500 total)
- Achieve 85% onboarding completion rate
- Maintain NPS > 50

**3. Dr. Green Partnership**
- Co-create 2 exclusive features with Dr. Green team
- Attend 4 Dr. Green community events
- Launch joint marketing campaign (Q2)

**4. Revenue Growth**
- Achieve $3.5M ARR (500 tenants × $7,000 ACV)
- Upsell 30% of Starter tenants to Growth/Pro
- Launch Enterprise tier ($799/mo) for high-volume dispensaries

---

## Prioritization Framework

### RICE Scoring Model

Features are prioritized using the RICE framework:

- **Reach** (1-10): How many users benefit?
- **Impact** (0.25-3): How much does it improve their experience?
  - 3 = Massive impact (game-changer)
  - 2 = High impact (major improvement)
  - 1 = Medium impact (nice-to-have)
  - 0.5 = Low impact (minor improvement)
  - 0.25 = Minimal impact
- **Confidence** (0-100%): How confident are we in the estimates?
- **Effort** (person-months): Engineering time required

**RICE Score = (Reach × Impact × Confidence) / Effort**

### Example: Stripe Billing Integration

- **Reach:** 500 (all tenants by Q4)
- **Impact:** 2 (high - eliminates manual billing overhead)
- **Confidence:** 90% (well-defined requirements)
- **Effort:** 1.5 person-months

**RICE Score = (500 × 2 × 0.9) / 1.5 = 600**

### Priority Tiers

- **P0 (Critical):** RICE > 500, blocks other features, security/compliance
- **P1 (High):** RICE 200-500, significant customer demand
- **P2 (Medium):** RICE 50-200, quality-of-life improvements
- **P3 (Low):** RICE < 50, experimental, nice-to-have

---

## Q1 2025 Roadmap (Jan-Mar)

**Theme:** Foundation & Scale  
**Goals:** 50 new tenants, improve onboarding UX, strengthen Dr. Green integration

### Confirmed Features

#### 1. Onboarding Flow Redesign (P0)
**RICE Score:** 750 | **Effort:** 2 weeks | **Status:** Planning

**Problem:** 35% of tenants abandon onboarding at NFT verification step.

**Solution:**
- **Step 1:** Basic info (business name, email, country)
- **Step 2:** NFT verification (auto-check via Dr. Green API)
- **Step 3:** Template selection (visual preview carousel)
- **Step 4:** Branding basics (logo, primary color)
- **Step 5:** Success screen with quick-start checklist

**Success Metrics:**
- Increase completion rate from 65% to 85%
- Reduce time-to-onboard from 18 minutes to 8 minutes

**Release Date:** Jan 31, 2025

---

#### 2. Custom Domain Automation (P0)
**RICE Score:** 680 | **Effort:** 3 weeks | **Status:** In Development

**Problem:** Pro plan tenants must manually configure DNS for custom domains (high support overhead).

**Solution:**
- Integrate Namecheap API for automatic subdomain provisioning
- One-click SSL certificate issuance (Let's Encrypt)
- DNS verification dashboard with step-by-step guidance
- Support for popular registrars (GoDaddy, Cloudflare, Namecheap)

**Technical Approach:**
- Use `dns-packet` library for DNS TXT record verification
- Store domain verification status in `Tenant.customDomainStatus` field
- Webhook from Vercel when domain is ready

**Release Date:** Feb 15, 2025

---

#### 3. Multi-Language Support (P1)
**RICE Score:** 420 | **Effort:** 4 weeks | **Status:** Not Started

**Problem:** 40% of tenants serve non-English-speaking patients.

**Solution:**
- Add language switcher to storefront header
- Translate 5 core pages (Home, About, Products, Consultation, Contact)
- Supported languages: English, Portuguese, Spanish, French, German, Thai
- Use `next-intl` library for translations

**Translation Workflow:**
- Extract strings to JSON files (`/locales/{lang}/common.json`)
- Hire professional translators (not machine translation)
- Community review period (2 weeks)

**Release Date:** Mar 20, 2025

---

#### 4. Product Filtering & Search (P2)
**RICE Score:** 180 | **Effort:** 1 week | **Status:** Backlog

**Problem:** Tenants with large catalogs (>50 products) have poor user experience.

**Solution:**
- Add filter sidebar (category, CBD/THC range, price range)
- Search bar with fuzzy matching (Fuse.js)
- Sort options (price, name, popularity)
- URL query parameter support for deep linking

**Release Date:** Mar 30, 2025

---

### Q1 Milestones

- **Jan 15:** Onboarding redesign launches
- **Jan 31:** 25 new tenants onboarded
- **Feb 15:** Custom domain automation live
- **Feb 28:** 50 new tenants onboarded (300 total)
- **Mar 20:** Multi-language support launches
- **Mar 31:** Q1 retrospective, plan Q2

---

## Q2 2025 Roadmap (Apr-Jun)

**Theme:** Monetization & Growth  
**Goals:** 75 new tenants, launch Stripe billing, release 2 new templates

### Confirmed Features

#### 1. Stripe Billing Integration (P0)
**RICE Score:** 600 | **Effort:** 6 weeks | **Status:** Not Started

**Problem:** Manual invoicing and payment tracking is time-consuming (8 hours/week).

**Solution:**
- Migrate from manual billing to Stripe Billing
- Subscription management UI (tenant-admin dashboard)
- Automatic invoicing and payment retries
- Support for multiple payment methods (credit card, SEPA, iDEAL)
- Proration for plan upgrades/downgrades

**Technical Approach:**
- Use `@stripe/stripe-js` and `stripe` Node.js library
- Store `stripeCustomerId` and `stripeSubscriptionId` in Tenant model
- Webhook handler for `invoice.payment_succeeded`, `invoice.payment_failed`

**Release Date:** May 30, 2025

---

#### 2. Advanced Analytics Dashboard (P1)
**RICE Score:** 380 | **Effort:** 3 weeks | **Status:** Not Started

**Problem:** Tenants lack insights into customer behavior and conversion funnels.

**Solution:**
- **Metrics:** Revenue, orders, customers, consultations, conversion rate
- **Charts:** Time-series graphs, top products, customer cohorts
- **Filters:** Date range, product category, customer segment
- **Exports:** CSV, PDF reports

**Visualizations:**
- Revenue trend (line chart)
- Top 10 products (bar chart)
- Consultation funnel (funnel chart)
- Customer retention cohort (heatmap)

**Release Date:** Jun 15, 2025

---

#### 3. New Template: Modern Minimalist (P1)
**RICE Score:** 320 | **Effort:** 4 weeks | **Status:** Design Phase

**Target Market:** Professional clinics, high-end dispensaries

**Design Principles:**
- Clean, spacious layout
- Large hero image with subtle animations
- Typography-focused (Playfair Display + Inter)
- Neutral color palette (grays, whites, blacks)
- Minimal distractions, focus on content

**Components:**
- Hero: Full-screen image with fade-in text
- Navigation: Sticky header with underline hover effect
- Product cards: Hover zoom effect
- Footer: Multi-column layout with social icons

**Release Date:** Jun 30, 2025

---

#### 4. New Template: Tropical Paradise (P1)
**RICE Score:** 300 | **Effort:** 4 weeks | **Status:** Design Phase

**Target Market:** Thailand dispensaries, beach-town clinics

**Design Principles:**
- Vibrant, tropical colors (teal, coral, sand)
- Organic shapes and patterns
- Beach/palm tree imagery
- Playful, relaxed tone

**Components:**
- Hero: Video background (beach waves)
- Navigation: Transparent header with color transition on scroll
- Product cards: Wavy borders, drop shadows
- Footer: Wave pattern divider

**Release Date:** Jun 30, 2025

---

### Q2 Milestones

- **Apr 15:** Stripe integration testing begins
- **Apr 30:** 25 new tenants onboarded (325 total)
- **May 30:** Stripe billing goes live
- **May 31:** 50 new tenants onboarded (350 total)
- **Jun 15:** Advanced analytics dashboard launches
- **Jun 30:** 2 new templates released, 75 new tenants onboarded (375 total)

---

## Q3 2025 Roadmap (Jul-Sep)

**Theme:** Engagement & Retention  
**Goals:** 75 new tenants, launch email automation, improve customer retention

### Confirmed Features

#### 1. Email Marketing Automation (P0)
**RICE Score:** 520 | **Effort:** 5 weeks | **Status:** Not Started

**Problem:** Tenants lose 40% of consultation leads due to no follow-up.

**Solution:**
- Pre-built email templates (welcome, abandoned cart, order confirmation, consultation follow-up)
- Visual email builder (drag-and-drop)
- Automation triggers (signup, order placed, consultation approved)
- Integration with SendGrid or Mailchimp

**Email Workflows:**
- **Welcome Series:** 3-email onboarding sequence
- **Abandoned Consultation:** Reminder after 24 hours
- **Order Confirmation:** Sent immediately after purchase
- **Re-engagement:** Monthly newsletter with new products

**Release Date:** Aug 15, 2025

---

#### 2. Customer Reviews & Testimonials (P1)
**RICE Score:** 280 | **Effort:** 2 weeks | **Status:** Not Started

**Problem:** Storefronts lack social proof (conversion rate 8% lower than industry average).

**Solution:**
- Review submission form (order confirmation page)
- Star rating + text review
- Display reviews on product pages
- Tenant moderation dashboard (approve/reject reviews)
- Review request emails (7 days after order delivery)

**Release Date:** Jul 30, 2025

---

#### 3. New Template: Corporate Professional (P2)
**RICE Score:** 240 | **Effort:** 4 weeks | **Status:** Design Phase

**Target Market:** Large clinics, enterprise dispensaries

**Design Principles:**
- Professional, corporate aesthetic
- Bold hero section with CTA buttons
- Trust badges (certifications, awards)
- Structured layout with clear hierarchy

**Release Date:** Sep 30, 2025

---

### Q3 Milestones

- **Jul 30:** Customer reviews feature launches
- **Jul 31:** 25 new tenants onboarded (400 total)
- **Aug 15:** Email automation goes live
- **Aug 31:** 50 new tenants onboarded (425 total)
- **Sep 30:** Corporate template released, 75 new tenants onboarded (450 total)

---

## Q4 2025 Roadmap (Oct-Dec)

**Theme:** Enterprise & Scale  
**Goals:** 50 new tenants (500 total by year-end), launch Enterprise tier

### Confirmed Features

#### 1. Enterprise Tier Launch (P0)
**RICE Score:** 680 | **Effort:** 6 weeks | **Status:** Not Started

**Target Market:** High-volume dispensaries (>$50K/month revenue), multi-location chains

**Pricing:** $799/month

**Features:**
- **Priority Support:** Dedicated Slack channel, 2-hour response SLA
- **Custom Template Design:** Bespoke template created by design team
- **Advanced Analytics:** Custom dashboards, data exports
- **API Access:** RESTful API for custom integrations
- **White-Label Option:** Remove "Powered by Popcorn Media" branding
- **Multi-Location Support:** Manage 5+ storefronts from single dashboard

**Release Date:** Nov 15, 2025

---

#### 2. AI-Powered Product Recommendations (P1)
**RICE Score:** 360 | **Effort:** 4 weeks | **Status:** Research Phase

**Problem:** Patients struggle to find the right products for their conditions.

**Solution:**
- Questionnaire (symptoms, severity, preferences)
- AI model trained on Dr. Green product catalog
- Personalized product recommendations (top 5)
- "Patients like you also bought..." section

**Technical Approach:**
- Use OpenAI GPT-4 API or custom TensorFlow model
- Store recommendation history in database
- A/B test recommendation algorithm

**Release Date:** Dec 15, 2025

---

#### 3. Mobile App (MVP) (P2)
**RICE Score:** 200 | **Effort:** 8 weeks | **Status:** Exploration

**Problem:** 60% of storefront traffic is mobile, but no native app experience.

**Solution:**
- React Native app for iOS and Android
- Features: Browse products, place orders, track shipments, contact support
- Push notifications for order updates
- Integration with existing backend API

**Release Date:** Dec 31, 2025 (soft launch)

---

### Q4 Milestones

- **Oct 31:** 25 new tenants onboarded (475 total)
- **Nov 15:** Enterprise tier launches
- **Nov 30:** 30 new tenants onboarded (500 total) - **500 TENANT GOAL ACHIEVED**
- **Dec 15:** AI product recommendations live
- **Dec 31:** Mobile app MVP soft launch

---

## 2026-2027 Strategic Initiatives

### 2026 Goals
- **Tenants:** 850 (15,000 NFT holders × 5.7% penetration)
- **ARR:** $6M
- **New Markets:** Expand to 3 new Dr. Green countries (e.g., Canada, Germany, Australia)

### Major Initiatives

**1. Multi-Tenant Management Dashboard (Q1 2026)**
- For dispensary chains managing 5+ locations
- Centralized branding, inventory, reporting
- Role-based access control (regional managers)

**2. Loyalty Program Integration (Q2 2026)**
- Points-based rewards system
- Birthday discounts, referral bonuses
- Integration with Dr. Green patient accounts

**3. Telehealth Video Consultations (Q3 2026)**
- In-app video calls with licensed doctors
- Integrated with Dr. Green prescription approval
- HIPAA-compliant infrastructure

**4. Blockchain Traceability (Q4 2026)**
- Track product journey from cultivation to delivery
- QR code scanning on product pages
- Partnership with blockchain provider (VeChain, IBM Food Trust)

### 2027 Vision
- **Tenants:** 1,500 (10% of 15,000 NFT holders)
- **ARR:** $12M
- **Platform Expansion:** Launch adjacent products (inventory management, POS system, CRM)

---

## Feature Request Process

### How Customers Request Features

**Channels:**
1. **In-App Feedback Button:** Available in tenant-admin dashboard
2. **Email:** features@popcornmedia.io
3. **Community Forum:** forum.popcornmedia.io (launching Q2 2025)
4. **Support Tickets:** support@popcornmedia.io

### Request Evaluation Workflow

**1. Submission (Customer)**
- Fill out form (feature description, use case, priority)
- Automatic ticket created in Linear

**2. Triage (Product Team, Weekly)**
- Review new requests
- Assign RICE score
- Tag with category (template, integration, UI, etc.)

**3. Prioritization (Quarterly)**
- Rank features by RICE score
- Consider strategic alignment and technical feasibility
- Allocate to quarterly roadmap

**4. Communication (Product Manager)**
- Email requestor with status update
- If accepted: Add to public roadmap with ETA
- If declined: Explain reasoning, suggest alternatives

### Public Roadmap

**URL:** roadmap.popcornmedia.io (launching Q1 2025)

**Statuses:**
- **Planned:** Accepted, in roadmap
- **In Progress:** Engineering work started
- **In Testing:** QA and beta testing
- **Launched:** Live for all tenants

**Voting:**
- Tenants can upvote features (limited to 10 votes)
- Upvotes factor into RICE score (Reach)

---

## Technical Debt Management

### Current Technical Debt Inventory

**High Priority (Q1 2025):**
1. **Database Query Optimization**
   - Problem: Slow queries on `/tenant-admin/analytics` (3-5 seconds)
   - Solution: Add indexes on `Order.createdAt`, `Order.tenantId`
   - Effort: 1 week

2. **Image Optimization Pipeline**
   - Problem: Hero images not optimized (5MB files slow page load)
   - Solution: Auto-convert to WebP, generate responsive sizes
   - Effort: 2 weeks

**Medium Priority (Q2 2025):**
3. **API Rate Limiting**
   - Problem: No rate limiting on public endpoints (vulnerable to DDoS)
   - Solution: Implement `express-rate-limit` middleware
   - Effort: 1 week

4. **Error Tracking**
   - Problem: No centralized error logging (debugging is difficult)
   - Solution: Integrate Sentry for error tracking
   - Effort: 1 week

**Low Priority (Q3 2025):**
5. **Code Cleanup**
   - Problem: Dead code from old templates (1,500 lines)
   - Solution: Remove unused components and styles
   - Effort: 3 days

### Technical Debt Policy

- **Allocation:** 20% of engineering capacity per quarter
- **Prioritization:** Security > Performance > Code Quality
- **Review:** Quarterly technical debt retrospective

---

**Document Version:** 1.0  
**Last Updated:** December 2024  
**Next Review:** March 2025
