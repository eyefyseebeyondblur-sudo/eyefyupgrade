# EYEFY Preview Loading, Video Streaming & Resilience Plan

This plan eliminates the blank screen, partial section rendering, broken background video, and preview rate-limit errors inside the AI Studio preview pane while keeping the interactive cream rolling shutter and complete EYEFY layout intact.

## User Review & Critical Decisions

> [!IMPORTANT]
> **Confirmed Requirements from Clarification**
> - **Observed Issue**: The website loads partially with broken video or sections (and intermittent blank screen / rate-limit errors) inside the AI Studio preview pane.
> - **Cream Shutter Behavior**: Keep the interactive click-to-open cream rolling shutter exactly as designed, while ensuring the underlying page and media load cleanly and reliably.
> - **Visual Layout**: Preserve the EYEFY header, hero showcase, principles video section with four translucent value cards, wellness tools, optical reference tables, newsletter, and footer video guide.

## 1. Overview & Core Concept

- **What It Does**: Eliminates development-server WebSocket stalls, trims the initial module and media request waterfall so the preview proxy never hits edge rate limits, caches static video/image assets cleanly, and guarantees every image, video, and section renders a complete visual fallback even under constrained iframe bandwidth.
- **Target Audience / Persona**: Visitors testing the EYEFY optical screening storefront inside the AI Studio preview pane as well as desktop and mobile browsers.
- **Key Value**: Fast, predictable first paint behind the cream shutter with zero broken video frames, zero hanging loaders, and smooth playback once the shutter opens.

## 2. User Experience & Visual Design

- **Key User Flows**:
  1. **Immediate Entry Paint**: The page boots cleanly with zero WebSocket retry loops; the cream rolling shutter renders immediately with an inline SVG eye-emblem fallback ready if the emblem asset is delayed.
  2. **Smooth Shutter Reveal**: Clicking anywhere on the cream shutter triggers the crisp 3-stage unlatch, upward roll, and fade reveal, exposing the fully hydrated hero frame and interactive sections underneath.
  3. **Seamless Video & Section Playback**: The HD optical background video streams smoothly on scroll into the principles section while displaying its high-contrast studio poster underneath, so no blank or broken media frame ever appears.
  4. **Graceful Recovery**: If any transient module or media failure occurs, a lightweight error boundary and per-element media fallbacks preserve layout continuity and offer one-click retry.
- **Visual Identity & Theme**:
  - *Aesthetic Direction*: Warm luxury optical editorial storefront on honed travertine ivory (`#F7F1E9`, `#F0E8DE`), deep obsidian contrast panels (`#111111`, `#0B0B0B`), and brushed champagne gold accents (`#B69A68`, `#D6C2A0`).
  - *Typography & Hierarchy*: `Cormorant Garamond` display headlines and `Manrope` body copy (`text-wrap: balance`, `tabular-nums` for optical diopters and indices).
  - *Component Styling & Layout*: Single-level obsidian glass cards (`backdrop-blur-md`) over the principles background video with a measured dark gradient scrim (`>= 4.5:1` contrast) and hairline borders.
- **Interactive Feedback & Motion**:
  - Compositor-only animations (`transform`, `opacity`) honoring `prefers-reduced-motion`.
  - Background and footer videos defer heavy range streaming until visible (`IntersectionObserver` + `preload="none"`/`metadata`) and gracefully fall back to their studio backdrop if playback is interrupted.

## 3. Key Product Decisions & Trade-Offs

- **Decision 1: Disable Dev HMR WebSocket & Lazy-Load Secondary Modals/Views**
  - *Chosen Approach*: Disable Vite's unproxied HMR WebSocket server (`hmr: false`) and code-split non-initial drawers, modals, and secondary views via dynamic imports (`React.lazy` + `Suspense`).
  - *Why*: Eliminates hanging WebSocket connections on unmapped ports inside the preview iframe and reduces initial ESM module HTTP requests per page load by more than half, directly preventing proxy rate-limit (`429`) bursts.
  - *Alternatives Considered*: Keeping eager imports and default Vite HMR, which repeatedly reconnects and floods the preview auth bridge.
- **Decision 2: Stream-Optimized Video Delivery & Viewport-Gated Playback**
  - *Chosen Approach*: Serve static media with explicit cache headers (`Cache-Control: public, max-age=3600`), keep the showcase video compact and fast-start encoded (`movflags +faststart`), gate background video playback with `IntersectionObserver`, and layer it cleanly over its static studio poster with an `onError` handler.
  - *Why*: Looping high-bitrate MP4s without caching triggers repeated `206 Partial Content` range requests through the preview proxy, which causes broken video frames or stalled loads. Viewport gating + caching ensures single-pass loading and instant visual readiness.
  - *Alternatives Considered*: Removing the background video entirely, which would conflict with the requirement to keep the HD background video behind the four value cards.
- **Decision 3: Resilient Top-Level Error Boundary & Media Fallbacks**
  - *Chosen Approach*: Wrap the application root in a React error boundary and add lightweight `onError` fallbacks to hero, shutter, and background media slots.
  - *Why*: Guarantees the user never sees an unrecoverable blank white screen if a browser extension, iframe sandbox rule, or transient proxy drop interrupts an asset.

## 4. Technical Architecture & Data Strategy

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    AI Studio Preview Iframe & Proxy                     │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Minimal HTTP Burst (Cached Assets, No HMR)
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   Express Server & Static Media Cache                   │
│  • /assets/* served with explicit Cache-Control & Range support         │
│  • /api/* endpoints (OTP auth, UPI ₹29 verification, newsletter)        │
│  • Vite middleware with HMR disabled (no hanging :24678 WebSocket)      │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Lightweight Initial Entry Bundle
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   React Root + ErrorBoundary Shell                      │
│  ┌─────────────────────┐   ┌──────────────────────────────────────────┐ │
│  │    CreamShutter     │   │      Homepage Core (Eager First Paint)   │ │
│  │  • Instant Paint    │   │  • Header & Hero Showcase (Image Fallback)│ │
│  │  • Emblem Fallback  │   │  • Principles Section (Poster + Gated HD │ │
│  └─────────────────────┘   │    Video via IntersectionObserver)       │ │
│                            │  • Vision Hub, Specs, Newsletter, Footer │ │
│                            └────────────────────┬─────────────────────┘ │
│                                                 │ On User Interaction   │
│                            ┌────────────────────▼─────────────────────┐ │
│                            │   Lazy-Loaded Views & Payment Modals     │ │
│                            │  (Eye Test, UPI/Razorpay, Catalog, Auth) │ │
│                            └──────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

- **State & Media Lifecycle**:
  - Initial mount renders the `CreamShutter` and homepage core sections immediately while keeping background and footer videos idle (`preload="none"`/`metadata`) until needed.
  - Once the principles section approaches the viewport, `IntersectionObserver` sets the video source/playback active and attaches `onCanPlay` / `onError` listeners so the crisp studio poster always remains visible underneath if streaming fails.
  - Secondary views and modals load dynamically on click (`onContinueTest`, logo login, merchant verification, footer links), keeping boot latency minimal without removing any feature.
