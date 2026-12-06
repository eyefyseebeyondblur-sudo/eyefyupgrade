# EYEFY Website Smoothness, Performance & Bug-Fix Optimization Plan

Optimizes the EYEFY website for fluid 60/120fps scrolling, calm editorial transitions across views and overlays, faster hero media loading, reliable mobile touch ergonomics, and zero runtime console errors—while preserving the current Parisian Atelier visual design intact.

---

## User Review & Critical Decisions

> [!IMPORTANT]
> All core optimization priorities and motion direction have been confirmed through your Phase 1 answers. The visual layout, warm parchment palette, typography, and existing interactive flows remain unchanged unless subtle under-the-hood refinements are needed for responsiveness and stability.

- **Confirmed Decision 1 — Motion Feel**: Use calm editorial motion (`cubic-bezier(0.16, 1, 0.3, 1)`) and smooth page, modal, and drawer transitions, honoring `prefers-reduced-motion`.
- **Confirmed Decision 2 — Optimization Scope**: Address all four priority areas together:
  1. Mobile touch targets (`>= 44px` hit areas) and responsive layout smoothness.
  2. Smooth scrolling, view transitions, modals, and slide-over drawers.
  3. Faster image and video loading performance (prioritizing above-the-fold hero media while warming below-the-fold video safely).
  4. Fixing console warnings, layout glitches, scroll-lock conflicts, uncleaned timers, and broken links.
- **Confirmed Decision 3 — Design Preservation**: Keep the exact current design tokens, spacing rhythm, and page structure while polishing performance and interaction smoothness underneath.

---

## 1. Overview & Core Concept

- **What It Does**: Elevates the browsing, eyewear shopping, and digital vision-screening journey across EYEFY so every scroll, card inspection, bag/wishlist adjustment, eye-test payment verification, and guide pop-up feels effortless and unhurried on both desktop and mobile devices.
- **Target Audience / Persona**: Mobile-first and desktop eyewear shoppers and online eye-screening visitors who expect luxury atelier polish, immediate tactile response on touchscreens, and fast visual loading even on cellular networks.
- **Key Value**: Eliminates hero scroll jitter, abrupt modal/page snaps, awkward tiny mobile tap targets, spurious startup console errors, and dead footer links without altering a single aspect of the established brand identity.

---

## 2. User Experience & Visual Design

- **Key User Flows**:
  1. **Arrival & Scroll Discovery**: Opening shutter lifts smoothly and releases scroll control safely; Hero typography and eyewear visual hold steady during subtle upward/downward micro-scrolls without re-blurring or flickering; editorial sections glide into view with gentle opacity and vertical settle.
  2. **Navigation & View Switching**: Switching between Home, Catalog, Brand Story, Online Eye Test, and Journal views cross-fades cleanly via coordinated mount/exit transitions, and page scroll resets smoothly.
  3. **Shopping Bag, Wishlist & Quick View**: Tapping eyewear swatches, bag quantity steppers, or "Quick View" triggers responsive 44px+ touch areas on mobile; drawers slide in and dismiss with smooth backdrop fades while locking background page scrolling so content underneath never bleeds through.
  4. **Footer Exploration & Contact**: Compact brand QR code opens cleanly in a smoothly animated modal; the studio film plays seamlessly once scrolled near without starving initial page paint; contact details display accurately without launching broken mobile dialer prompts.
- **Visual Identity & Theme** *(Preserved)*:
  - *Aesthetic Direction*: Warm Parisian optical atelier—high-contrast editorial restraint, thin 1px hairlines, and balanced breathing room.
  - *Color Palette & Mood*: Warm parchment canvas (`--background`: `#F7F1E9`), elevated ivory surfaces (`--surface`: `#FAF6F0`), deep ink typography (`--foreground`: `#111111`), warm antique gold accents (`--accent`: `#9F8354`), and stone borders (`--border`: `#D6C2A0`).
  - *Typography & Hierarchy*: *Cormorant Garamond* editorial display headlines paired with *Manrope* geometric body and tracked uppercase utility micro-labels.
  - *Component Styling & Layout*: Zero-pill architectural geometry for cards, modals, and drawers; transparent outer touch wrappers (`44px × 44px`) around delicate visual swatches and close icons so visual proportions remain untouched while mobile ergonomics meet accessibility standards.
- **Interactive Feedback & Motion**:
  - Replace GPU/layout-heavy CSS `filter: blur(...)` and `letterSpacing` scroll animations with pure compositor `transform` (`translate3d` / subtle `scale`) and `opacity` transitions.
  - Wrap all conditional modals, slide-over drawers, and top-level view switches in coordinated exit-capable transitions so closing an overlay animates out just as smoothly as opening it.
  - Add clean visual feedback states (copy confirmation, bag additions, payment verification unlock) backed by properly cleaned timers.

---

## 3. Key Product Decisions & Trade-Offs

- **Decision 1 — Scroll & Hero Stability Over Scroll-Driven Remounting**:
  - *Chosen Approach*: Throttle scroll-phase evaluation with `requestAnimationFrame` hysteresis and remove dynamic animation reset keys on the hero headline and frame accents, shifting to pure `transform` and `opacity` keyframes.
  - *Why*: Dynamically changing element keys during scroll previously forced the hero headline to unmount and replay blur animations on slight upward scroll nudges, causing visible flicker and frame drops.
  - *Alternatives Considered*: Keeping blur-based `letterSpacing` transitions with debouncing; rejected because animating `letterSpacing` and blur triggers repeated main-thread layout and GPU filter passes on mobile.
- **Decision 2 — Coordinated Scroll Lock & Modal Exit Transitions**:
  - *Chosen Approach*: Introduce a shared reference-counted body scroll lock and wrap all drawers, quick-view sheets, QR modal, payment modal, and view transitions in coordinated mount/unmount motion containers.
  - *Why*: Prevents background scrolling bleed on touch devices and avoids the opening curtain accidentally unlocking body scroll while another dialog is open.
  - *Alternatives Considered*: Per-modal inline `overflow: hidden` toggles; rejected because nested modals (such as opening Guides or Verification inside flows) cause race conditions on close.
- **Decision 3 — Prioritized Media Loading & Bundle Splitting**:
  - *Chosen Approach*: Preload critical above-the-fold Hero background/eyewear imagery with high fetch priority, add explicit width/height sizing hints and async decoding to secondary images, split heavy vendor modules into cacheable chunks, and defer preloading the multi-megabyte Explore video until the browser is idle or the user scrolls near the lower page.
  - *Why*: Keeps First Contentful Paint and Largest Contentful Paint rapid on slow connections while preserving instant video playback by the time the visitor reaches the footer.
  - *Alternatives Considered*: Eager `preload="auto"` on the multi-megabyte video at startup; rejected because competing with hero images delays initial visual readiness.
- **Decision 4 — Clean Runtime & Invisible Mobile Hit Targets**:
  - *Chosen Approach*: Remove unauthenticated startup database connection probes that trigger permission errors in logs, convert the masked `XXXX` phone placeholder from a broken `tel:` anchor to plain copy, add cleanup refs to all `setTimeout` callbacks, and expand mobile touch hit-boxes transparently around small swatches/close buttons.
  - *Why*: Eliminates red console noise, broken mobile dialer prompts, stale state updates after modal close, and missed mobile taps without altering visual design.

---

## 4. Technical Architecture & Data Strategy *(Technical Reference)*

- **Architecture & Component Diagram**:

```text
┌───────────────────────────────────────────────────────────────────────────┐
│                         Application Shell & Router                        │
│  ┌──────────────────────────┐        ┌─────────────────────────────────┐  │
│  │  Reduced-Motion & Scroll │◄──────►│   Ref-Counted Body Scroll Lock  │  │
│  │   RAF Observer Engine    │        │  (Shutter / Drawers / Modals)   │  │
│  └────────────┬─────────────┘        └──────────────┬──────────────────┘  │
└───────────────┼─────────────────────────────────────┼─────────────────────┘
                │                                     │
                ▼                                     ▼
┌───────────────────────────────┐     ┌─────────────────────────────────────┐
│   Animated View Transitions   │     │      Animated Overlay Stack         │
│  • Opening Curtain (Safe Lock)│     │  • Search & Account Drawers         │
│  • Hero Atelier (No Remount)  │     │  • Shopping Bag & Wishlist Drawers  │
│  • Editorial Scroll Reveals   │     │  • Eyewear Quick View (>=44px hits) │
│  • Catalog / Eye Test Views   │     │  • Payment / Guide / QR Modals      │
└───────────────┬───────────────┘     └──────────────┬──────────────────────┘
                │                                    │
                ▼                                    ▼
┌───────────────────────────────┐     ┌─────────────────────────────────────┐
│    Media & Bundle Pipeline    │     │   Hardened Data & Timer Handlers    │
│  • LCP Hero Preload Hints     │     │  • Clean Ref-Tracked Timers         │
│  • Async Decode & Dimensions  │     │  • Auth-Gated DB Probe (Zero Noise) │
│  • Idle/Near-Viewport Video   │     │  • Validated Payment & Contact Info │
│  • Vendor Bundle Chunking     │     │  • Zero Broken Placeholder Links    │
└───────────────────────────────┘     └─────────────────────────────────────┘
```

- **Data Model & State**:
  - **UI Overlay & Lock State**: Reference-counted active overlay counter guarantees `overflow: hidden` remains active whenever at least one curtain, drawer, or modal is open, restoring scroll cleanly only when count reaches zero.
  - **Scroll Progress & Visibility State**: Single `requestAnimationFrame`-throttled scroll tracker updates the header progress hairline and hero depth transforms without triggering uncoordinated React re-renders.
  - **Timer Registry**: Component-scoped timeout refs automatically cancel pending feedback or transition delays (bag confirmation pill, QR copy toast, payment confirmation redirect) upon modal closure or unmount.

- **Interactive Component & State Mapping**:
  - **Hero Reveal & Scroll Behavior**: Removes key-driven component remounting during scroll; transitions hero framing and emblem smoothly with GPU-only transforms and `prefers-reduced-motion` fallbacks.
  - **Scroll-Triggered Section Reveals**: Intersection observer drives compositor-only `opacity` and `translateY` entry curves cleanly across editorial blocks and journal cards without permanent `will-change` layer bloat.
  - **Drawers, Quick View & Modals**: All overlays render inside exit-enabled transition wrappers; mobile icon buttons, steppers, swatch pickers, accordion headers, and secondary modal actions enforce minimum `44px` tap targets via transparent outer hit padding while keeping visual strokes crisp.
  - **Footer Media & Contact Reliability**: Studio Explore film upgrades from blind startup bandwidth competition to idle/near-viewport preloading; the masked studio phone number renders cleanly without a broken `tel:` href; Instagram `@eyefy_` and compact QR modal remain preserved.
  - **Runtime & Network Hygiene**: Database bootstrap skips unauthenticated diagnostic reads to eliminate console permission warnings; payment verification and eye-test guide modal triggers remain intact with clean timer teardown.
