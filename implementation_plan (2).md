# EYEFY Editorial Layout & Visual Polish

A focused visual and spatial refinement pass across EYEFY’s existing homepage sections to unify container widths, remove nested-card clutter, tighten typographic hierarchy, and elevate the luxury optical atelier feel without altering existing features or previously removed elements.

---

### User Review & Critical Decisions

> [!IMPORTANT]
> **Confirmed Scope from Clarification**
> - **Confirmed Goal**: Polish visual design and page layout across existing sections while preserving all current functionality, copy, and prior layout removals.
> - **Confirmed Scope**: Focused improvement to existing homepage sections rather than adding new features or redesigning the header or hero glasses.
> - **Recommended Target Sections**: Unify container alignment and polish the **Vision Wellness Hub**, **Optical Reference Matrix**, **Room Readiness & FAQ**, and **QR Direct Access** sections so every section shares one editorial grid and refined luxury rhythm.

---

### 1. Overview & Core Concept

- **What It Does**: Harmonizes spacing, container boundaries, surface contrast, and typographic proportions across the core editorial bands beneath the hero showcase.
- **Target Audience**: Visitors browsing EYEFY on desktop (`1440px` baseline) and mobile viewports who expect a calm, high-contrast luxury optical studio aesthetic (`ivory`, `obsidian`, `champagne` gold).
- **Key Value**: Eliminates subtle grid misalignments, reduces nested border clutter ("cards within cards"), and brings consistent editorial balance to every interactive tool and reference table on the homepage.

---

### 2. User Experience & Visual Design

- **Key User Flows**:
  1. **Hero to Optical Principles**: Existing hero showcase and obsidian principles section remain untouched in structure, establishing the `1360px` outer editorial frame and warm ivory-to-obsidian contrast rhythm.
  2. **20-20-20 Vision Wellness Hub**: Users switch between the `20-Sec Gaze Break` and `20-Min Focus Cycle` modes and control the countdown timer inside a unified single-elevation atelier frame separated by a subtle hairline divider instead of nested bordered boxes.
  3. **Refractive Screening Matrix**: Users scan the Snellen, LogMAR, and estimated diopter table in a refined obsidian editorial ledger with clearer tabular alignment, balanced header-to-CTA spacing, and legible row hierarchy.
  4. **Room Readiness Checklist & Optical FAQ**: Users check off preparation steps with a clean linear completion indicator and expand FAQ items in a balanced two-column split with aligned vertical rhythm and crisp micro-interactions.
  5. **Newsletter & Direct QR Access**: Users enter their email or scan/copy/download the website QR code inside matching `1360px` alignment gutters without orphaned single-button toggle boxes.

- **Visual Identity & Theme**:
  - **Aesthetic Direction**: Minimalist Parisian-inspired optical atelier—warm limestone ivory surfaces paired with obsidian ink and muted champagne brass hairlines.
  - **60-30-10 Color Discipline**:
    - *60% Dominant Neutral Canvas*: Warm ivory (`#F7F1E9`, `#FAF6F0`, `#F0E8DE`) alternating cleanly between sections.
    - *30% Structural Surfaces*: Crisp hairline rules (`#E5DBCF`, `#D8CEC0`), obsidian focal table (`#111111`), and muted taupe prose (`#5C544B`).
    - *10% Accent Budget*: Concentrated champagne brass (`#9F8354`, `#D6C2A0`) strictly on active hairline dividers, primary icons, tabular metrics, and active progress tracks.
  - **Typography & Hierarchy**:
    - *Display Serif*: `Cormorant Garamond` with balanced wrapping (`text-wrap: balance`) on all section headings and large tabular timer/matrix numerals.
    - *Body Sans*: `Manrope` at `13px–15px` (`1.5–1.65` line height) with `tabular-nums` enforced across all timers, distances, and refractive measurements.
  - **Component Styling & Restraint**:
    - **Single-Elevation Surfaces**: Replace nested bordered containers inside cards with whitespace (`2rem–3rem`) and `1px` hairline dividers.
    - **Zero-Pill Metadata**: Render static labels and status descriptors as clean inline typography with `·` separators rather than boxed capsules or single-option button frames.
    - **Unified Grid Gutters**: Align all primary content bands on a shared `1360px` container width with `48px` desktop horizontal padding (`px-4 sm:px-8 lg:px-12`) so left and right vertical sightlines stay unbroken from top to bottom.

- **Interactive Feedback & Motion**:
  - Checklist toggles, timer controls, and FAQ accordions settle within `150–200ms` using `cubic-bezier(0.16, 1, 0.3, 1)` compositor-only transitions (`transform`, `opacity`), respecting `prefers-reduced-motion`.
  - All interactive buttons maintain minimum `44px` touch targets, `whitespace-nowrap`, and visible focus rings (`focus-visible:ring-[#B69A68]`).

---

### 3. Key Product Decisions & Trade-Offs

- **Decision 1: Unified `1360px` Editorial Container Alignment**
  - *Chosen Approach*: Align the QR Direct Access section from `1200px` to `1360px` so every band between the hero and footer shares exact left/right editorial margins.
  - *Why*: Eliminates the subtle inward step between the Newsletter band and the QR band, making page scrolling feel cohesive on desktop (`1440px`).
  - *Alternatives Considered*: Narrowing all sections to `1200px`; passed over because the refractive table and two-column FAQ benefit from `1360px` breathing room.

- **Decision 2: Hairline Partitioning Over Nested Borders ("Cards Within Cards")**
  - *Chosen Approach*: Replace nested white bordered sub-cards inside the 20-20-20 Timer and Room Readiness Checklist with shared container padding and clean internal `1px` hairline dividers or subtle tonal surface shifts.
  - *Why*: Reduces visual noise, honors luxury retail restraint, and draws immediate focus to the countdown numerals and interactive checklist items.
  - *Alternatives Considered*: Increasing drop shadows for layered elevation; passed over because multi-level shadows clash with the crisp editorial aesthetic.

- **Decision 3: Clean Inline Label for Single-Mode QR Link**
  - *Chosen Approach*: Replace the single-button segmented box above the QR URL field with quiet uppercase inline metadata text (`Public Share Link · Ready for Mobile Camera`).
  - *Why*: A switcher box with only one remaining option reads as an orphaned control; plain typographic metadata keeps the focus on Copy, Download PNG, and Share.
  - *Alternatives Considered*: Keeping the bordered box; passed over to maintain zero spurious UI framing.

---

### 4. Technical Architecture & Data Strategy *(Technical Reference)*

- **Component & Visual Layout Hierarchy**:

```
┌──────────────────────────────────────────────────────────────────────┐
│ EYEFY Homepage Vertical Flow (1360px Shared Editorial Grid)          │
├──────────────────────────────────────────────────────────────────────┤
│ 1. Hero Showcase (Unchanged)                                         │
│    └─ Macro Glasses + "CONTINUE THE TEST" CTA                        │
├──────────────────────────────────────────────────────────────────────┤
│ 2. Optical Principles & Benchmarks (Unchanged Structure)             │
├──────────────────────────────────────────────────────────────────────┤
│ 3. Vision Wellness Hub (Refined Hairline Partition)                  │
│    ├─ Left: Mode Tabs (20s Break / 20m Focus) + Ergonomic Specs      │
│    └─ Right (lg hairline divider): Chronograph Timer + Progress Bar  │
├──────────────────────────────────────────────────────────────────────┤
│ 4. Refractive Screening Matrix (Refined Table Rhythm & Contrast)     │
│    ├─ Editorial Header + "Start ₹29 Eye Test" CTA                    │
│    └─ Obsidian Snellen / LogMAR / Diopter Reference Ledger           │
├──────────────────────────────────────────────────────────────────────┤
│ 5. Room Readiness & Optical FAQ (Balanced 2-Column Alignment)        │
│    ├─ Left: 4-Step Interactive Checklist + Progress Line + Distances │
│    └─ Right: Accessible Accordion FAQ List                           │
├──────────────────────────────────────────────────────────────────────┤
│ 6. Newsletter Dispatch + 7. Direct Mobile QR (1360px Grid Aligned)   │
│    └─ Clean Inline Share Metadata + Copy / PNG Download / QR Card    │
└──────────────────────────────────────────────────────────────────────┘
```

- **Interactive Component & State Mapping**:
  - **20-20-20 Timer**: Preserves `timerMode` (`break` | `focus`), `secondsLeft`, `timerRunning`, `switchTimerMode`, and `resetTimer` handlers with interval cleanup and completion messaging.
  - **Room Readiness Checklist & FAQ**: Preserves `checkedIds` (`role="checkbox"`, `aria-checked`) and `openFaqId` (`aria-expanded`) state transitions plus `onContinueTest` trigger into the payment/test modal.
  - **QR Direct Access**: Preserves live QR PNG generation (`generateWebsiteQrDataUrl`), `navigator.clipboard.writeText` copy feedback, PNG download, and Web Share API fallback.
- **Verification Plan**: Compile and lint TypeScript cleanly, restart the server, and inspect rendered desktop/mobile DOM via headless Chromium to verify alignment, contrast, interactive handlers, and zero console errors.
