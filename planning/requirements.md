# Deepak Cinematic Portfolio — Requirements & Specification

> **Project Phase:** Day 1 — Planning & Architecture  
> **Status:** Specification Approved (Implementation Not Started — 0% Built)  
> **Project Window:** October 17, 2026 – November 5, 2026 (20-Day Sprint)  
> **Target Deployment:** Vercel  

---

## 1. Project Overview & Objectives

### 1.1 Overview
The **Deepak Cinematic Portfolio** is an interactive, high-performance web experience crafted to showcase the engineering capabilities, architectural depth, and design execution of **Deepak C.** The project moves beyond conventional, static resume-style sites by incorporating cinematic visual storytelling, ambient 3D graphics, and smooth scroll choreography.

### 1.2 Core Objectives
- **First-Impression Impact:** Hook recruiters and hiring teams within the first 5 seconds through an atmospheric preloader and cinematic hero experience.
- **Proof of Craft:** Demonstrate real full-stack capability by pairing production-grade frontend interaction (Three.js, GSAP, Tailwind) with detailed engineering breakdowns of full-stack systems.
- **Story-Driven Presentation:** Present projects not merely as code repos, but as end-to-end technical problem-solving journeys.
- **Recruiter Conversion:** Provide rapid access to actionable deliverables—verified GitHub repositories, live demonstrations, technical specifications, and one-click resume downloads.

---

## 2. Professional Identity & Target Audience

### 2.1 Identity Attributes
- **Owner / Developer:** Deepak C.
- **Professional Role:** Full Stack Developer
- **Tagline:** *Building digital experiences that feel alive.*
- **Core Philosophy:** Fusing resilient backend architecture with fluid, cinematic frontend interactions.

### 2.2 Target Audience
- **Internship Recruiters & University Placement Teams:** Seeking standout problem solvers with proven technical aptitude and attention to detail.
- **Engineering Leads & Technical Hiring Managers:** Evaluating code hygiene, system architecture, performance sensibilities, and production readiness.
- **Fellow Developers & Mentors:** Networking and peer technical evaluation within the web ecosystem.

### 2.3 Professional Goals
- Secure high-impact full-stack and frontend engineering internship roles for 2027.
- Establish a memorable personal brand that distinguishes Deepak C. from standard applicant pools.
- Demonstrate comprehensive mastery across modern web technologies, WebGL rendering, and responsive UI design.

---

## 3. Visual Identity & Design System

### 3.1 Visual Direction
The design direction is **Dark Cinematic with Electric-Blue Accents**. The visual atmosphere evokes high-end creative computing, deep space, and futuristic software studios, utilizing high contrast, atmospheric depth, subtle glow, and clean architectural lines.

### 3.2 Proposed Color Palette

| Token Name | Hex Code | Visual Role | Application / Context |
| :--- | :--- | :--- | :--- |
| **Deep Void** | `#05070D` | Canvas Background | Base background color for the document and 3D canvas backdrop |
| **Surface Charcoal** | `#0D1220` | Surface & Cards | Card containers, navigation bars, modal overlays, elevated surfaces |
| **Electric Blue** | `#1685FF` | Primary Accent | Primary buttons, active states, key highlights, glowing borders |
| **Ice Blue** | `#9DD5FF` | Highlight & Ambient Glow | Subheaders, ambient glow halos, particle accents, secondary interactive highlights |
| **Text Primary** | `#F0F4FF` | Typography | Primary headlines, titles, high-emphasis text content |
| **Text Muted** | `#8A98B4` | Typography | Body copy, metadata, secondary timestamps, tags |
| **Border Subtle** | `#1A243B` | Structural Line | Dividers, card boundaries, subtle glassmorphic outline strokes |

### 3.3 Typography & Visual Principles
- **Display Typography:** Modern geometric sans-serif (e.g., *Space Grotesk* or *Syne*) for commanding cinematic headlines and section markers.
- **Body Typography:** Ultra-clean neutral sans-serif (e.g., *Inter* or *Plus Jakarta Sans*) optimized for legibility at body scales across all viewports.
- **Monospace Typography:** Precision mono (e.g., *JetBrains Mono* or *Fira Code*) for terminal prompts, metadata tags, metric readouts, and code references.
- **Atmospheric Lighting:** Strategic radial gradients, soft volumetric backlights behind primary cards, and subtle dark vignettes along viewport edges.
- **Glassmorphism & Depth:** Restrained backdrop-blur effects (`backdrop-blur-md`), semi-transparent dark container fills, and crisp 1px borders to establish spatial hierarchy.

---

## 4. Required Portfolio Sections

The application will feature a unified, single-page narrative layout composed of seven essential sections:

```
[00: Loading Screen & Cinematic Hero]
       ↓
[01: About — Philosophy & Trajectory]
       ↓
[02: Skills — Technical Proficiency]
       ↓
[03: Projects — Featured Case Studies]
       ↓
[04: Experience & Education — Timeline]
       ↓
[05: Certificates & Credentials]
       ↓
[06: Contact & Footer — Network & Resume]
```

### Section 1: Loading Screen & Cinematic Hero
- **Preloader:** Minimalist atmospheric counter and branded glyph animation that preloads critical 3D assets, fonts, and textures.
- **Cinematic Scene:** Real-time Three.js / React Three Fiber backdrop (e.g., reactive particle mesh or undulating digital topography) responding subtly to mouse coordinates.
- **Typography & CTAs:** Bold reveal of Deepak C., role title (*Full Stack Developer*), tagline (*Building digital experiences that feel alive.*), and primary call-to-actions (*View Projects* and *Explore Story*).

### Section 2: About
- **Narrative Bio:** Concise personal narrative framing Deepak's development journey, problem-solving mindset, and passion for performance and aesthetics.
- **Philosophy Pillars:** Core tenets (Architecture Rigor, Interactive Craftsmanship, User-Centric Engineering).
- **Snapshot Metrics:** Key numbers (e.g., candidate projects completed, hours coded, technologies mastered).

### Section 3: Skills
- **Categorized Technical Arsenal:**
  - *Frontend & Creative:* React, Next.js, TypeScript, Tailwind CSS, GSAP, Three.js / R3F.
  - *Backend & APIs:* Node.js, Express, Python / FastAPI, RESTful & GraphQL APIs.
  - *Data & Persistence:* PostgreSQL, MongoDB, Redis, Prisma ORM.
  - *DevOps, Cloud & Tooling:* Git, Docker, Linux, Vercel, Postman, CI/CD Workflows.
- **Interaction Model:** Interactive category filtering and hover reveals showing practical contexts where each skill was deployed.

### Section 4: Projects (Featured Case Studies)
- **Deep-Dive Layout:** Large-format, immersive project cards presenting candidate works (Placement Portal, Invoice Manager, Project 3).
- **Component Elements per Project:**
  - High-resolution preview / mockups.
  - Problem statement, solution architecture, and key engineering innovations.
  - Interactive technology pills.
  - Verified repository links, live deployment links, and architectural takeaways.
- **Presentation Controls:** Smooth tabbed filtering or horizontal pinning via ScrollTrigger.

### Section 5: Experience & Education
- **Chronological Milestone Timeline:** Visual roadmaps detailing academic milestones, coursework, leadership responsibilities, hackathons, and internship contributions.
- **Impact Highlights:** Bullet points emphasizing engineering ownership, collaboration, and measurable deliverables.

### Section 6: Certificates
- **Credential Showcase:** Grid of verified professional certifications and coursework credentials.
- **Credential Verification:** Clear display of issuing organization, completion date, verification ID, and outbound verification links.

### Section 7: Contact & Footer
- **Direct Engagement Channel:** Integrated contact form with input validation and direct `mailto` fallback.
- **Social & Professional Links:** Direct links to GitHub, LinkedIn, Twitter/X, and technical blogs.
- **Resume Hub:** One-click download CTA for Deepak's verified resume PDF located at `/resume/`.
- **Footer Metadata:** Copyright notice, colophon (built with Next.js, Tailwind, GSAP, Three.js), and local time indicator.

---

## 5. Planned Animation & Interaction Choreography

| Feature / Effect | Target Library | Planned Behavior |
| :--- | :--- | :--- |
| **Inertia Smooth Scroll** | Lenis | Friction-based momentum scrolling across all pages for a weighted, luxury feel. |
| **Scroll Pinning & Progress** | GSAP ScrollTrigger | Pinning project cards during vertical scroll, driving scrubbed timeline progress bars. |
| **Text Reveals** | GSAP SplitText / Custom Stagger | Staggered character and line reveals with clip-path masks on entrance. |
| **3D Background Canvas** | Three.js / R3F | Dynamic ambient particle cloud or wireframe terrain gently animated at 60 FPS. |
| **Magnetic Cursor Elements** | Custom GSAP | Interactive buttons and pills that subtly gravitate toward the user's cursor on hover. |
| **Ambient Cursor Glow** | CSS / Pointer Events | Radial gradient flashlight effect tracking pointer movement across dark container cards. |

---

## 6. Technology Stack & Technical Rationale

| Technology | Role | Purpose & Rationale |
| :--- | :--- | :--- |
| **Next.js (App Router)** | Framework | Provides React Server Components (RSC), optimized client hydration, automatic code splitting, server-side metadata generation, and native image pipeline. |
| **Tailwind CSS** | Styling System | Utility-first CSS architecture ensuring rapid styling, deterministic bundle sizes via purge, custom color tokens, and consistent responsive primitives. |
| **GSAP & ScrollTrigger** | Motion Engine | Industry standard for reliable, high-performance scroll choreography, complex sequenced timelines, and seamless DOM tweening. |
| **Lenis** | Smooth Scroll | Lightweight smooth-scroll wrapper that standardizes scrolling physics across browsers and operating systems without breaking keyboard accessibility. |
| **Three.js / React Three Fiber** | 3D Graphics | WebGL rendering pipeline allowing declarative, hardware-accelerated 3D visual backdrops and custom GLSL shader possibilities. |
| **Lucide React** | Iconography | Clean, accessible vector icons with lightweight footprint and uniform stroke geometry. |
| **Vercel** | Hosting & CI/CD | Zero-config edge deployment, automated Git preview branches, serverless API support, and global CDN caching. |

---

## 7. Responsive Design Requirements

- **Breakpoint Architecture:**
  - Mobile Small/Medium: `360px – 480px` (optimized for single-thumb navigation, stacked layouts).
  - Mobile Large / Tablet: `481px – 768px` (adaptive 1-to-2 column grids, collapsed navigation drawer).
  - Laptop / Desktop: `769px – 1280px` (full cinematic layout, multi-column showcases, interactive canvas).
  - Large Screens / Ultra-wide: `1281px+` (max-width containment at `1440px` with ambient lateral bleeding).
- **Touch & Mobile Optimizations:**
  - Touch targets minimum `44 × 44 px` with generous tap buffers.
  - Disable heavy pointer-following glows on touch devices; replace with static touch highlight states.
  - Scale down WebGL geometry complexity, particle counts, and post-processing on mobile screens to preserve battery life and eliminate frame drops.

---

## 8. Accessibility & Reduced-Motion Requirements

- **WCAG 2.1 AA Compliance:**
  - Maintain color contrast ratio $\ge 4.5:1$ for all standard body copy and $\ge 3:1$ for large headings against `#05070D` and `#0D1220`.
  - Full keyboard navigability: accessible tab order, visible focus rings (`ring-2 ring-[#1685FF]`), and skip-to-content anchor.
  - Proper semantic HTML5 hierarchy (`<header>`, `<main>`, `<section>`, `<nav>`, `<footer>`, `<h1>` through `<h3>`).
  - Screen reader accessibility: descriptive `aria-label` attributes on icon buttons, external links, and interactive canvas overlays.
- **Reduced Motion (`prefers-reduced-motion: reduce`):**
  - Instant transitions instead of scrubbed animations.
  - Disable 3D camera sweeps, particle floating physics, and parallax offsets.
  - Replace complex staggered reveals with immediate visibility or subtle opacity fades ($\le 200\text{ms}$).

---

## 9. SEO, Performance & Security Requirements

### 9.1 SEO Requirements
- Metadata configured via Next.js Metadata API (Page Title, Meta Description, Keywords, Canonical URL).
- Open Graph (OG) and Twitter Card tags configured with custom branding previews.
- Structured Data (JSON-LD) embedding schema for `Person` and `ProfilePage`.
- Search engine artifacts: static `sitemap.xml` and restrictive/permissive `robots.txt`.

### 9.2 Performance Requirements
- **Core Web Vitals Targets:**
  - Largest Contentful Paint (LCP): $< 2.5\text{s}$
  - Interaction to Next Paint (INP): $< 200\text{ms}$
  - Cumulative Layout Shift (CLS): $< 0.1$
- **Asset Optimization:**
  - All profile and project images converted to modern formats (WebP / AVIF) using `next/image` with explicit aspect ratios.
  - 3D models/shaders loaded asynchronously via dynamic imports with fallback placeholders (`React.Suspense`).
  - Font subsets loaded with `font-display: swap`.

### 9.3 Security Requirements
- Safe external link handling: `rel="noopener noreferrer"` on all external links.
- Sanitized inputs on contact channels to prevent injection attacks.
- Strict Content Security Policy (CSP) headers configured in Next.js config.
- Zero client-side exposure of API secrets or private tokens.

---

## 10. Scope Matrix: Essential vs. Optional Stretch Goals

| Capability / Feature | Classification | Target Sprint | Description |
| :--- | :--- | :--- | :--- |
| Responsive 7-Section Architecture | **Essential (MVP)** | Days 3–14 | Complete single-page layout matching all required sections |
| Dark Cinematic & Electric Blue Theme | **Essential (MVP)** | Days 3–5 | Tailwind theme tokens and dark aesthetic implementation |
| Lenis Smooth Scrolling | **Essential (MVP)** | Days 4–6 | Base smooth scroll pipeline configured across all devices |
| GSAP ScrollTrigger Reveals | **Essential (MVP)** | Days 7–12 | Section transitions, heading reveals, card entrance tweens |
| Three.js / R3F Ambient Background | **Essential (MVP)** | Days 6–10 | Performant, reactive particle/mesh background canvas |
| Verified Projects Showcase | **Essential (MVP)** | Days 9–13 | Placement Portal, Expense Manager, Project 3 deep dives |
| Resume Download Hub | **Essential (MVP)** | Days 13–15 | Direct verified PDF delivery from `/resume/` |
| Accessibility & Reduced Motion | **Essential (MVP)** | Days 14–16 | Keyboard navigation, focus rings, reduced-motion bypass |
| Vercel Deployment & SEO Config | **Essential (MVP)** | Days 17–19 | Production build, domain binding, meta tag verification |
| Custom GLSL Ripple / Fluid Shaders | *Stretch Goal* | Day 20 | Interactive cursor displacement shader on hero background |
| Ambient Audio Experience | *Stretch Goal* | Post-Launch | Subtle sci-fi hover/transition audio with default-off mute toggle |
| Interactive Terminal (Cmd+K) | *Stretch Goal* | Post-Launch | Command palette allowing keyboard navigation and easter eggs |
| 3D Interactive Model Viewer | *Stretch Goal* | Post-Launch | Inspectable 3D device mockups showcasing application UIs |

---

## 11. Timeline, Milestones & Launch Deadline

- **Project Kickoff:** October 17, 2026
- **Final Launch Deadline:** November 5, 2026 (20-Day Total Duration)

```
Day 01 (Oct 17): Project Workspace Setup, Specifications & Architecture (Current)
Day 02 (Oct 18): Design References, Visual Moodboard & Wireframe Flow
Days 03–05: Next.js Foundation, Tailwind Tokens, Layout Scaffold & Assets
Days 06–08: Three.js / R3F Canvas & Cinematic Hero Experience
Days 09–12: Section Implementations (About, Skills, Projects Showcase)
Days 13–15: Timeline, Certificates, Contact Form & Resume Integration
Days 16–17: Animation Polish, Lenis Tuning & GSAP Scroll Orchestration
Days 18–19: Performance Optimization, Mobile Audits, A11y & SEO Hardening
Day 20 (Nov 05): Final Vercel Production Deployment, Live Verification & Launch
```

---

## 12. Acceptance Criteria for Project Completion

Before the portfolio is declared launch-ready on November 5, 2026, it must satisfy all of the following criteria:

- [ ] **Structural Completeness:** All 7 required sections are fully populated with genuine, verified information.
- [ ] **Design Authenticity:** Visual identity strictly adheres to the dark cinematic theme (`#05070D`, `#0D1220`, `#1685FF`, `#9DD5FF`).
- [ ] **Performance Benchmarks:**
  - Google Lighthouse Desktop: $\ge 90$ Performance, $\ge 95$ Accessibility, $\ge 95$ Best Practices, $\ge 95$ SEO.
  - Google Lighthouse Mobile: $\ge 85$ Performance, $\ge 90$ Accessibility.
  - Zero dropped frames during steady scrolling on modern desktop browsers (60 FPS).
- [ ] **Cross-Browser Verification:** Tested and visually validated on Chromium (Chrome/Edge), Safari (WebKit), and Firefox.
- [ ] **Responsiveness:** Flawless rendering from $360\text{px}$ up to $2560\text{px}$ viewports.
- [ ] **Accessibility:** Keyboard navigable from start to finish; visible focus indicators; passes automated accessibility checks with zero critical errors; respects `prefers-reduced-motion`.
- [ ] **Link & Asset Verification:** All project repository links, demo URLs, and the resume download link resolve without 404s.
- [ ] **Zero Console Errors:** Clean console output in production builds with zero unhandled exceptions or layout shift warnings.
- [ ] **Live Vercel Production:** Deployed on Vercel with automatic SSL, custom domain mapping, and operational analytics.

---

## 13. Current Implementation Status

> **Current Phase:** Day 1 — Planning  
> **Progress:** Architecture & planning documents created.  
> **Code Status:** No application code, UI components, dependencies, or build scripts have been initialized yet.
