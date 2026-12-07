<div align="center">
  <img src="docs/assets/kalceria_stack_banner.png" width="820" alt="Kalceria and Technology Stack" />

  # KALCERIA

  Automotive Culture and Digital Art Collective
</div>

> "This has grown from a typical college final project into something truly refined. I gathered my creativity and turned it into art; you cannot rush art, as someone once said in a Disney film."

Kalceria is a digital platform and interactive community space designed for automotive enthusiasts and creative culture. Originating from an academic final project, the application brings together real-time spatial telemetry, interactive WebGL vehicle inspection, community event coordination, and contemporary visual design.

The platform architecture bridges client-side state transitions with a decoupled backend service layer. Through custom telemetry visualizations, interactive mapping, and hardware-accelerated rendering pipelines, Kalceria provides automotive communities with a shared hub for meetups, morning drives, track days, and discussions.

## Interactive System Walkthroughs

### Desktop Landing Experience

Demonstration of the entry preloader, viewport transitions, three-dimensional vehicle inspection, and responsive sections across the primary landing interface.

<div align="center">
  <img src="docs/assets/demos/kalceria-landing.gif" width="100%" alt="Desktop Landing Experience Walkthrough" />
  <p><em>Desktop landing experience walkthrough</em></p>
</div>

### Tactical Map and Parallel Event Telemetry

Demonstration of the spatial telemetry interface, featuring the startup sequence, parallel multi-event card exploration, and live multimedia feeds.

<div align="center">
  <img src="docs/assets/demos/kalceria-map.gif" width="100%" alt="Tactical Map Telemetry and Parallel Event Popups Walkthrough" />
  <p><em>Tactical map telemetry and parallel event popups walkthrough</em></p>
</div>

### Mobile Viewport Architecture

Demonstration of the touch-first mobile interface, adaptive sliding drawer telemetry, and compact navigation HUD.

<div align="center">
  <img src="docs/assets/demos/kalceria-mobile.gif" width="60%" alt="Mobile Responsive Layout Walkthrough" />
  <p><em>Mobile responsive layout walkthrough</em></p>
</div>

## Technical Stack

Kalceria uses a decoupled full-stack architecture built on modern web standards, prioritized for rendering performance, hydration isolation, and bounded memory usage.

### Frontend Layer

- Framework: Next.js 16 with Turbopack and React 19 Client Components
- Styling and Theme: Tailwind CSS with hardware-accelerated glassmorphism and backdrop filter pipelines
- Spatial Mapping: Leaflet integrated via custom DOM reconciliation with non-blocking cluster rendering
- Three-Dimensional Rendering: Three.js and React Three Fiber for WebGL automotive model display
- Motion and Micro-Interactions: Framer Motion and custom HTML5 Canvas particle systems
- Media Handling: Vercel Blob client integration with private streaming route fallbacks

### Backend and Persistence Layer

- Server Runtime: Node.js with Express application server
- Database: PostgreSQL hosted on Neon Serverless with connection pooling
- Object-Relational Mapping: Prisma ORM with strongly typed schema definitions
- In-Memory Cache and Real-Time State: Redis hosted on Upstash for presence tracking and status broadcasting
- Authentication and Delivery: Google OAuth 2.0, Resend transactional email, OpenStreetMap geocoding, and Cloudflare R2 / Vercel Blob media storage

## Platform Capabilities

### Real-Time Spatial Telemetry and Parallel Popups

The mapping engine is built on Leaflet with custom vector overlays and marker styling. Unlike conventional map configurations where selecting a new marker closes the active card, Kalceria supports parallel multi-event exploration so users can inspect multiple gathering spots, technical clinics, and headquarter telemetry simultaneously.

### Community Event Coordination

Authenticated community members can create local gatherings across four categories: Cafe Meeting, Something Special, Eat Together, and Discuss More. Events support media uploads stored in Vercel Blob and maintain an ephemeral lifecycle with active countdowns and automatic expiration.

### Interactive Vehicle Inspection

The platform embeds WebGL viewports powered by Three.js, allowing users to orbit, zoom, and inspect automotive models directly in the browser without external plugins.

### Unified Operational Dashboard

Administrative operations run through an authenticated management interface where operators monitor active community signals, review service bookings, moderate broadcasts, and check service health metrics.

## Mobile Layout Adaptations

- The telemetry list transitions from a persistent sidebar into an off-canvas drawer controlled by gestures and a dedicated trigger button.
- Interactive elements satisfy WCAG 2.2 Success Criterion 2.5.8 with touch targets of at least 44 by 44 pixels.
- HUD controls, status modals, and telemetry readouts collapse into single-column lower-screen layouts for one-handed ergonomics.
- Visibility gating (`document.visibilityState` and `IntersectionObserver`), lazy media loading, AVIF/WebP negotiation, and immutable cache headers conserve cellular data quota and mobile battery draw.

## Local Development Setup

### System Prerequisites

- Node.js version 20.x or higher
- PostgreSQL database instance
- Redis server instance

### Repository Installation

```bash
git clone https://github.com/JoshRiang/Kalceria.git
cd Kalceria
```

### Backend Service Setup

```bash
cd backend
npm install
npx prisma generate
npm run dev
```

The backend server runs on `http://localhost:4000`.

### Frontend Client Setup

```bash
cd frontend
npm install
npm run dev
```

The client application runs on `http://localhost:3000`.

## Lighthouse Audit Results

Performance and compliance audits executed on Google Chrome Lighthouse across mobile and desktop profiles:

| Metric Category | Desktop Score | Mobile Score | Audit Status |
| :--- | :--- | :--- | :--- |
| Performance | 96 / 100 | 91 / 100 | Passed |
| Accessibility | 100 / 100 | 100 / 100 | Perfect |
| Best Practices | 100 / 100 | 100 / 100 | Perfect |
| SEO | 100 / 100 | 100 / 100 | Perfect |
