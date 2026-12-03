# Deepak Cinematic Portfolio

> **"Building digital experiences that feel alive."**

A bespoke, high-performance developer portfolio designed to immerse viewers in an atmospheric, interactive narrative. Engineered for **Deepak C.**, Full Stack Developer, this project is crafted specifically to engage internship recruiters, placement teams, and engineering leaders through visual depth and engineering precision.

---

## Current Status

- **Sprint Phase:** Day 1 — Project Workspace Setup & Planning
- **Implementation State:** Initialized directory structure, planning specifications, candidate project tracker, and design reference framework. Application code and dependencies have not been installed yet.
- **Sprint Window:** October 17, 2026 – November 5, 2026 (20-Day Target)
- **Deployment Target:** [Vercel](https://vercel.com) (Planned)

---

## Project Purpose & Vision

The primary purpose of this portfolio is to elevate Deepak C.'s candidature for competitive software engineering internships and placement opportunities. Rather than presenting a conventional list of links, the platform provides:
- A memorable, immersive first impression that commands recruiter attention within seconds.
- Tangible demonstrations of frontend engineering craftsmanship, performance discipline, and 3D graphics integration.
- Transparent, verified architectural case studies of full-stack projects that solve real-world problems.

---

## Visual Concept

- **Theme:** Dark Cinematic with Electric-Blue Accents
- **Core Palette:**
  - Deep Void: `#05070D` (Canvas Background)
  - Surface Charcoal: `#0D1220` (Cards & Overlays)
  - Electric Blue: `#1685FF` (Primary Interactive Accent)
  - Ice Blue: `#9DD5FF` (Glows & Highlights)
- **Aesthetic Pillars:** Spatial depth, subtle ambient backlighting, sharp typography, fluid momentum scrolling, and restrained WebGL interaction.

---

## Planned Technology Stack

| Technology | Category | Role in Portfolio |
| :--- | :--- | :--- |
| **Next.js (App Router)** | Framework | Server-side rendering, routing, static optimization, dynamic metadata, and image pipelines |
| **Tailwind CSS** | Styling | Utility-first CSS architecture with custom color tokens, responsive breakpoints, and animations |
| **GSAP & ScrollTrigger** | Animation | Advanced timeline sequencing, scroll-driven triggers, pin controls, and text reveals |
| **Lenis** | Smooth Scroll | Friction-modeled momentum scrolling across all desktop and mobile browsers |
| **Three.js / React Three Fiber** | 3D Graphics | WebGL rendering pipeline for interactive ambient particle fields and backdrop scenes |
| **Lucide React** | Icons | Uniform, accessible vector iconography |
| **Vercel** | Hosting | Edge delivery, automated deployment, serverless functions, and SSL |

---

## Intended Portfolio Sections

The experience will be structured into seven continuous, narrative-driven sections:

1. **Loading Screen & Cinematic Hero:** Branded preloader followed by a full-bleed interactive 3D hero with headline reveal and primary CTAs.
2. **About:** Personal narrative, core philosophy (Architecture, Craft, Performance), and high-level trajectory.
3. **Skills:** Categorized interactive matrix spanning Frontend, Backend, Databases, and Cloud/DevOps tools.
4. **Projects:** Deep-dive case studies featuring the *AI-Powered Student Placement Portal*, *AI Smart Invoice & Expense Manager*, and a third candidate project.
5. **Experience & Education:** Chronological roadmap of academic milestones, coursework, leadership, and technical achievements.
6. **Certificates:** Showcase of verified credentials with issuing authority details and verification links.
7. **Contact & Footer:** Direct inquiry channels, social profiles, copyright details, and a one-click resume download CTA.

---

## Repository Structure

```
Design  1(Cinematic Story) /
├── planning/
│   ├── requirements.md          # Comprehensive specification & acceptance criteria
│   ├── project-shortlist.md     # Candidate project verification & tracking worksheet
│   └── design-references.md     # Day 2 visual & interaction benchmark worksheet
├── public/
│   ├── images/
│   │   ├── profile/             # Profile photos & personal brand assets
│   │   └── projects/            # High-resolution screenshots of candidate projects
│   ├── videos/                  # Project walkthrough clips & hero screen recordings
│   ├── resume/                  # Verified resume PDF files
│   └── icons/                   # Custom SVG icons and favicon assets
├── src/                         # Next.js source root (to be initialized on Day 3)
└── README.md                    # Project overview & workspace guide
```

---

## Asset Placement Instructions

Please populate the asset directories in `public/` as materials become available:

### 1. Profile Images (`public/images/profile/`)
- Place professional portraits, headshots, or stylized avatar images here.
- **Recommended format:** PNG or WebP, minimum resolution $800 \times 800\text{px}$, with transparent or dark backgrounds matching `#05070D`.

### 2. Project Screenshots (`public/images/projects/`)
- Place high-resolution UI captures for each featured project:
  - `placement-portal/` — Dashboard, student drive view, eligibility filter, AI resume feedback.
  - `expense-manager/` — Receipt scan workflow, OCR extraction review, analytics charts.
  - `project-3/` — Relevant product screens.
- **Recommended format:** WebP or PNG, $1920 \times 1080\text{px}$ (16:9 ratio).

### 3. Demonstration Videos (`public/videos/`)
- Place short, silent, looping video walkthroughs or WebM screencasts demonstrating project user flows.
- **Recommended format:** MP4 (H.264) or WebM, compressed under 10MB each for web streaming.

### 4. Resume (`public/resume/`)
- Place the latest verified PDF resume directly into this directory (e.g., `Deepak_C_Resume.pdf`).
- Ensure the filename is consistent and does not contain spaces for clean URL linking.

### 5. Icons (`public/icons/`)
- Place any custom SVG logos, favicon files (`favicon.ico`, `apple-touch-icon.png`), or custom tech stack marks.

---

## 20-Day Project Roadmap

- **Day 01 (Oct 17, 2026):** Project Workspace Setup, Specification & Planning *(Completed)*
- **Day 02 (Oct 18, 2026):** Design Benchmarking, Moodboard & Reference Analysis
- **Days 03–05:** Next.js Foundation, Tailwind Configuration, Layout Scaffold & Assets
- **Days 06–08:** Three.js / R3F Canvas & Cinematic Hero Experience
- **Days 09–12:** Core Content Sections (About, Skills, Projects Showcase)
- **Days 13–15:** Experience Timeline, Credentials, Contact Form & Resume Integration
- **Days 16–17:** GSAP Scroll Choreography, Lenis Physics & Micro-Interactions
- **Days 18–19:** Performance Tuning, Mobile Optimization, WCAG Accessibility & SEO Auditing
- **Day 20 (Nov 05, 2026):** Production Build, Vercel Deployment & Public Launch

---

## License & Attribution

Designed and engineered by **Deepak C.** © 2026. All rights reserved.
