# Design Reference Research

## 1. Design Reference Research and Project Goals

- **Project Name:** Deepak Cinematic Portfolio
- **Research Objective:** Define an evidence-based, recruiter-friendly portfolio design by evaluating visual benchmarks, interactive 3D, motion design, typography, and project presentation models from verified reference screenshots.
- **Target Audience and Design Goals:**
  - **Identity:** Deepak C.
  - **Role:** Full Stack Developer
  - **Tagline:** Building digital experiences that feel alive.
  - **Target Audience:** Internship recruiters, technical hiring managers, and university placement teams seeking capable full-stack engineering talent.
  - **Visual System:** Dark cinematic atmosphere using deep obsidian tones paired with vibrant electric-blue accents:
    - Background: `#05070D`
    - Surface: `#0D1220`
    - Primary Accent: `#1685FF`
    - Secondary Accent: `#9DD5FF`
  - **Core Goal:** Deliver an immersive, high-impact aesthetic experience that remains strictly recruiter-friendly—ensuring key skills, project proof, and contact avenues are accessible in seconds without friction.
  - **Planned Architecture:** Next.js, Tailwind CSS, GSAP, ScrollTrigger, Lenis, and Three.js / React Three Fiber.

---

## 2. Reference One — Bruno Simon

- **Reference Name:** Bruno Simon — Creative Developer
- **Website URL:** `https://bruno-simon.com/` (Recorded & independently verified)
- **Screenshot Path:** `public/images/references/ref-1.png` (Verified present in workspace)
- **Visible Design (from Screenshot):**
  - An interactive 3D scene set within an atmospheric, deep purple environment overlaid with a regular grid of glowing cross markers.
  - A circular spotlight illuminates a centered low-poly toy truck with glowing headlights and an illuminated streetlamp glowing in warm amber.
  - Stylized low-poly trees and a fence behind the vehicle.
  - A prominent handwritten callout reading “CLICK TO START” with a directional arrow and a sound toggle icon.
  - A left vertical navigation toolbar providing quick access to scene tools and settings.
- **Directly Observed Features (from Live Verification):**
  - Interactive 3D physics playground built with WebGL, Three.js, and Cannon.js.
  - Navigation relies on driving a toy vehicle through a virtual environment using arrow keys/WASD on desktop or an on-screen virtual joystick on mobile devices.
  - Content billboards, project demonstrations, and interactive obstacles (ramps, bricks, bowling pins) are distributed across an expansive 3D ground plane.
- **Subjective Design Impressions:**
  - *Visual mood:* Playful, technically ambitious, luxury craft, and unforgettable.
  - *Information usability:* Mixed. While creatively remarkable, driving a virtual vehicle introduces significant navigation friction for time-constrained recruiters who require instant access to project descriptions, source code, and credentials.
- **Design Lessons:**
  - Immersive 3D presentation and distinctive atmospheric lighting establish an immediate, memorable creative identity.
  - Visual atmosphere must support, rather than gate, immediate information discovery.
- **Features Proposed for Deepak's Portfolio:**
  - Create an unforgettable visual signature through purposeful motion and refined atmospheric details.
  - Incorporate a lightweight, mouse-reactive 3D hero accent that enhances visual depth without hijacking scroll or blocking access.
  - Keep all primary portfolio information (headline, role, bio, project cards, resume, contact) in conventional, readable document flow.
  - Provide a toggle or automatic fallback for graphics performance and reduced motion.
- **Features Rejected:**
  - Gating core portfolio content behind game-like controls or mandatory 3D navigation.
- **Evidence Limitations:**
  - The screenshot confirms the visual composition of the initial interactive viewport; it does not independently establish mobile responsiveness, animation performance, accessibility compliance, or current live-site behavior.

---

## 3. Reference Two — Signal-A Studio

- **Reference Name:** Signal-A Studio
- **Domain / Visible URL:** `signal-a.studio/case-studies` (Visible in browser address bar; exact full live-site URL verification pending)
- **Screenshot Path:** `public/images/references/ref-2.png` (Verified present in workspace)
- **Classification Note:**
  - Earlier draft notes labeled Reference 2 as “Awwwards”. Inspection of the captured screenshot confirms the reference is specifically **Signal-A Studio**, which displays an “AWWWARDS: SITE OF THE DAY” recognition badge within its case-studies section.
- **Visible Design (from Screenshot):**
  - Minimalist, high-editorial layout characterized by generous whitespace, clean horizontal rules, and a disciplined black-and-white structural palette.
  - Clean top horizontal navigation with underlined categories: `HOME`, `● CASE STUDIES` (active section indicator), `ARCHIVE`, `ABOUT`, `CONTACT`, `FOLLOW`.
  - Strong typographic hierarchy: brand mark `S — A`, large classical serif heading `CASE STUDIES` on the upper right, and a bold left-aligned uppercase manifesto paragraph.
  - Structured case-study presentation with thumbnail preview card and “SHOWREEL IS COMING SOON” callout.
  - Lower metadata grid dividing projects by artist/index (`ARTIST A - 1`), preview photography (white dove), and a dedicated “NOTABLE RECOGNITIONS” block displaying awards: “AWWWARDS: SITE OF THE DAY”, “SITE INSPIRE”, “CSS WINNER: SITE OF THE DAY”.
- **Subjective Design Impressions:**
  - *Visual mood:* Sophisticated, editorial, disciplined, and authoritative.
  - *Information usability:* High. Navigation is immediate, typography is commanding, and project case studies are structured with clear demarcation.
- **Design Lessons:**
  - Generous whitespace and disciplined typography give a portfolio an authoritative, senior aesthetic.
  - Project case studies benefit from clear categorization, visible problem/client summaries, and verified recognition proof.
- **Features Proposed for Deepak's Portfolio:**
  - Adopt structured, scannable project cards with prominent titles, role/timeline metadata, and technical summaries.
  - Use high-contrast typography to create immediate visual hierarchy between section titles and body text.
  - Adapt the clean, horizontal navigation bar with active section indicators for Deepak's single-page layout.
  - Integrate these layout strengths into Deepak's dark cinematic palette (`#05070D`, `#0D1220`) with electric-blue highlights (`#1685FF`).
- **Features Rejected:**
  - Stark pure-white background (Deepak's portfolio requires a dark cinematic visual tone).
  - Dense all-caps body text paragraphs that reduce reading speed.
- **Evidence Limitations:**
  - The screenshot confirms the layout, typography, and case-study structure of the captured page; it does not independently establish mobile responsiveness, animation performance, accessibility compliance, or current live-site behavior.

---

## 4. Reference Three — Superpower

- **Reference Name:** Superpower
- **Domain / Visible URL:** `superpower.com` (Visible in browser address bar; exact full live-site URL verification pending)
- **Screenshot Path:** `public/images/references/ref-3.png` (Verified present in workspace)
- **Classification Note:**
  - Earlier draft notes labeled Reference 3 as “Godly Design”. Inspection of the captured screenshot confirms the reference is specifically **Superpower**, an exemplary commercial landing page discovered during visual benchmark research.
- **Visible Design (from Screenshot):**
  - High-impact cinematic portrait hero featuring warm circular amber/orange backlight creating an atmospheric halo on a dark background.
  - Clean top navigation bar: logo `superpower`, links (`What we test`, `Reviews`, `FAQs`, `For Employers`), and direct action buttons (`Log in`, `Become a member`).
  - Clear value proposition hierarchy: badge checkmark (`✓ HSA/ FSA eligible`), bold concise headline (`Your new health membership`), and quantitative subheadline (`Members get 100+ lab tests from one blood draw. $199 per year.`).
  - Prominent dual CTA button group: high-contrast primary pill button (`Become a member`) and translucent secondary pill button (`See what we test`).
  - Dark visual contrast with dramatic rim lighting focusing attention on the hero subject.
- **Subjective Design Impressions:**
  - *Visual mood:* Cinematic, intimate, premium, authoritative, and clean.
  - *Information usability:* Exceptional. The headline, subheadline, and primary calls to action are immediately intelligible within two seconds of viewport entry.
- **Design Lessons:**
  - Cinematic hero lighting (glowing halo/rim light) paired with a dark canvas creates instant visual drama without sacrificing readability.
  - Clear, concise headline messaging combined with distinct primary and secondary CTA buttons maximizes user conversion.
- **Features Proposed for Deepak's Portfolio:**
  - Adopt the cinematic lighting aesthetic: subtle radial electric-blue backlighting (`#1685FF`) behind the hero visual to create focal depth.
  - Mirror the clear hero hierarchy: prominent name and role headline, quantitative/concrete tagline, and dual CTA buttons ("View Featured Work" and "Get in Touch").
  - Maintain the dark canvas contrast (`#05070D`) with high-contrast text and crisp pill-shaped interactive buttons.
- **Features Rejected:**
  - Generic commercial/e-commerce subscription patterns unsuited to an engineering portfolio.
- **Evidence Limitations:**
  - The screenshot confirms the visual lighting, typography hierarchy, and CTA grouping of the captured page; it does not independently establish mobile responsiveness, animation performance, accessibility compliance, or current live-site behavior.

---

## 5. Design Synthesis: Adopt, Adapt, Reject

### Adopt
1. **Clear and Predictable Navigation:** Persistent or sticky header with accessible semantic links (`Work`, `About`, `Skills`, `Experience`, `Contact`) and a direct resume download action (inspired by Signal-A Studio and Superpower).
2. **Bold, Readable Typography:** High-contrast typographic scale (modern sans headline paired with clean technical font) with strict WCAG AA contrast against `#05070D` (inspired by Signal-A Studio).
3. **Structured Project Cards:** Modular cards containing project preview imagery, clear titles, role/timeline, concise descriptions, technology tags, and direct GitHub/demo links (inspired by Signal-A Studio).
4. **Cinematic Hero Lighting:** Dramatic atmospheric lighting and ambient focal depth on dark surfaces (inspired by Bruno Simon and Superpower).
5. **High-Contrast Dual CTAs:** Distinct primary and secondary call-to-action pairings for immediate user orientation (inspired by Superpower).
6. **Accessible Interactions:** Full keyboard focus states, semantic HTML5 landmarks, and touch-friendly interactive targets (target specification: minimum 44x44px).

### Adapt
1. **Atmospheric Hero Scene:** Implement a lightweight, mouse-reactive 3D scene (or optimized canvas/video backdrop) that enhances visual depth without blocking page load or trapping scrolling (inspired by Bruno Simon's 3D craft).
2. **Electric-Blue Lighting System:** Translate Superpower's warm rim lighting into Deepak's electric-blue palette (`#1685FF` primary, `#9DD5FF` secondary glow) on `#05070D` obsidian background.
3. **Editorial Scannability:** Adapt Signal-A Studio's structured layout into a dark-mode card grid with electric-blue hover glows.
4. **Scroll-Triggered Reveals:** Use GSAP and ScrollTrigger for smooth element transitions, ensuring content is immediately displayed if scripting is unavailable.
5. **Motion Intensity Controls:** Respect OS-level `prefers-reduced-motion` settings and provide an option to reduce or disable continuous canvas animations (inspired by Bruno Simon's user settings).

### Reject
1. **Game-Like / Gated Navigation:** Avoid requiring visitors to steer a vehicle, solve a puzzle, or navigate a 3D labyrinth to view basic resume or project information (rejected from Bruno Simon).
2. **Stark Light-Mode Backgrounds:** Reject pure-white canvases in favor of the established dark cinematic aesthetic (rejected from Signal-A Studio).
3. **Dense All-Caps Body Copy:** Avoid long paragraphs in uppercase that impair reading speed (rejected from Signal-A Studio).
4. **Gratuitous Animations:** Avoid decorative motion that serves no communication purpose or artificially delays content consumption.
5. **Hover-Dependent Content:** Avoid hiding essential project descriptions, technologies, or links behind mouse hover states.
6. **Scroll Hijacking:** Avoid intrusive momentum modifications that fight native trackpad or wheel scrolling.
7. **Heavy, Unoptimized 3D Assets:** Reject multi-megabyte 3D models or unthrottled render loops that cause frame drops, thermal throttling, or mobile crashes.

---

## 6. Proposed Portfolio Experience

- **Opening Sequence and Hero:**
  - Brief, lightweight entry transition revealing the hero without an unskippable full-page preloader.
  - Deep obsidian canvas (`#05070D`) with subtle radial electric-blue glow (`#1685FF`).
  - Prominent headline: "Deepak C. — Full Stack Developer" with the core tagline: "Building digital experiences that feel alive."
  - Primary call-to-action buttons:
    - "View Featured Work" (anchoring to `#projects`).
    - "Get in Touch" (anchoring to `#contact`).
    - "Resume" (will link to the confirmed resume file once placed in `public/resume/`; currently pending confirmed resume path).
  - Subtle, non-blocking 3D background accent or particle/geometry canvas.

- **About:**
  - Concise, compelling professional narrative highlighting engineering mindset, full-stack competencies, and passion for polished user experiences.
  - Key focus metrics or core strengths displayed as clean, readable statistic callouts.

- **Skills:**
  - Categorized skill architecture (e.g., Frontend Engineering, Backend & Architecture, DevOps & Tools).
  - Clean badges/pills with electric-blue accents, avoiding subjective percentage bars.

- **Projects:**
  - Flagship project showcase utilizing structured cards with visual preview thumbnails/mockups.
  - Comprehensive project metadata: title, concise problem/solution summary, technology badges, live deployment link, and verified GitHub repository link.
  - Clear distinction between live production builds, prototypes, and open-source packages.

- **Experience and Education:**
  - Structured, chronological timeline of educational milestones, internships, and technical roles.
  - Clear company/institution names, roles, dates, and concise bullet points emphasizing measurable achievements.

- **Certificates:**
  - Dedicated credentials block displaying genuine certifications with issuing organizations, completion dates, and direct credential verification links.

- **Contact and Footer:**
  - High-visibility contact portal with direct email address (`mailto:`), LinkedIn profile link, GitHub profile link, and one-click resume download CTA.
  - Semantic `<footer>` featuring copyright, tech stack attribution (Next.js, Tailwind CSS, GSAP, Three.js), and quick back-to-top navigation.

---

## 7. Motion and Interaction Guidelines

- **Scroll-Triggered Reveals:**
  - Proposed Target: Execute subtle upward fades (`y: 24` to `y: 0`, `opacity: 0` to `1`) using GSAP ScrollTrigger.
  - Proposed Target: Trigger points set at `top 85%` of viewport to ensure content is already visible when the user reaches it.
  - Proposed Target: Stagger delays capped at 0.08s per item to maintain snappy scanning.

- **Hover Interactions:**
  - Proposed Target: Micro-interactions on buttons, project cards, and links using CSS transitions (target duration: 200–250ms, ease: `cubic-bezier(0.16, 1, 0.3, 1)`).
  - Proposed Target: Subtle electric-blue glow (`box-shadow: 0 0 20px rgba(22, 133, 255, 0.25)`) and delicate border illumination (`rgba(22, 133, 255, 0.5)`).
  - Proposed Target: Gentle translateY lift (-2px to -4px) for cards; no disorienting scale distortion.

- **Smooth Transitions:**
  - Proposed Target: Integrate Lenis smooth-scrolling configured for subtle inertia without disrupting native scroll velocity or scroll snapping.
  - Proposed Target: Internal anchor clicks execute smooth, programmatic scroll jumps to section IDs.

- **Desktop and Mobile Behavior:**
  - *Desktop:* Richer ambient canvas effects, subtle pointer parallax on hero visuals, multi-column layout configurations.
  - *Mobile:* Touch-optimized gestures, native vertical scrolling, full-width single-column cards, and disabled pointer parallax.

- **Reduced-Motion Accessibility:**
  - Strict support for `@media (prefers-reduced-motion: reduce)`.
  - In reduced-motion mode: zero out animation durations (`0.01ms`), disable continuous 3D rotations, remove translate/stagger offsets, and ensure all content renders immediately at full opacity.

- **Performance Considerations:**
  - Proposed Target: Target consistent 60 FPS on standard desktop and mobile hardware (to be profiled during implementation).
  - Animate only GPU-accelerated CSS properties (`transform`, `opacity`).
  - Pause Three.js render loops (`frameloop="demand"` or intersection observer disconnect) when the canvas is scrolled out of the viewport.
  - Keep initial bundle size compact through code-splitting and dynamic `next/dynamic` imports for heavy 3D components.

---

## 8. Responsive Design Guidelines

- **Fluid Layout & Breakpoints (Proposed Specifications):**
  - Mobile: `< 768px` (single-column layout, compact header, collapsible menu).
  - Tablet: `768px – 1024px` (two-column project grid, expanded spacing).
  - Desktop: `> 1024px` (two or three-column project grid, side-by-side hero composition, max-width container capped at 1280px).
- **Typography Scaling (Proposed Target):**
  - Implement fluid typographic scales using CSS `clamp()` (e.g., `clamp(2.25rem, 5vw + 1rem, 4rem)` for hero headlines) to prevent awkward word wraps on narrow displays.
- **Touch Usability (Target Standard):**
  - All interactive elements must maintain a minimum touch target area of 44x44 CSS pixels.
  - Form fields and buttons styled with generous padding and visible `:focus-visible` rings.
- **Mobile Navigation:**
  - Accessible mobile navigation drawer or sliding panel with explicit `aria-expanded` and `aria-controls` bindings.
- **Media Optimization:**
  - Responsive imagery served via modern WebP/AVIF formats with explicit `srcset` and `sizes` attributes.
  - Fallback static imagery or CSS gradients displayed when WebGL is uninitialized or unsupported.

---

## 9. Evidence Gaps, Pending Work, and Day 2 Completion Status

### Evidence Verification & Gaps

- **Reference Screenshots (Verified in Workspace):**
  - [x] `public/images/references/ref-1.png` — Bruno Simon: File confirmed present (843 KB).
  - [x] `public/images/references/ref-2.png` — Signal-A Studio: File confirmed present (263 KB).
  - [x] `public/images/references/ref-3.png` — Superpower: File confirmed present (735 KB).

- **Live URL Verifications:**
  - [x] Bruno Simon: `https://bruno-simon.com/` confirmed active and verified.
  - [ ] Signal-A Studio: Screenshot confirms domain `signal-a.studio/case-studies`; live-site behavior and current live URL verification remain pending.
  - [ ] Superpower: Screenshot confirms domain `superpower.com`; live-site behavior and current live URL verification remain pending.

- **Empirical Verifications Pending Future Testing:**
  - [ ] Conduct independent mobile device testing on physical iOS and Android hardware (screenshot observations establish desktop viewport appearance only).
  - [ ] Perform real-world Lighthouse, Web Vitals, and frame-rate profiling on the implemented build rather than assuming speed benchmarks.
  - [ ] Confirm and place the finalized resume PDF in `public/resume/` and update the resume link target.

### Day 2 Completion Status

- **Sprint Milestone:** Day 2 — Visual & Interactive Benchmark Research (October 18, 2026).
- **Design Direction Approved:** Dark Cinematic with Electric-Blue accents (`#05070D`, `#0D1220`, `#1685FF`, `#9DD5FF`), bold typography, structured project cards, and non-blocking motion.
- **Document Status:** Complete and aligned. Reference research documentation accurately reflects the three verified screenshot files (`ref-1.png`, `ref-2.png`, `ref-3.png`) and correctly identifies Bruno Simon, Signal-A Studio, and Superpower.
- **Evidence Status:** **Evidence Aligned** — All three reference screenshot files verified in the workspace. Live-site verification for References 2 and 3 and physical hardware testing remain pending as documented.
- **Next Phase Gate:** Day 3 — UI/UX Information Architecture & Wireframing (Will begin only upon explicit user approval of this document).