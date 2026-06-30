# Wear-OS-Heartbeat-Send

**PulseLink** is an MVP concept for a Pixel Watch + Android app that captures a short, real heartbeat and turns it
into a clip you can send to anyone. Every clip exports as a self-contained video (universal playback, no install
required) plus a deep link that unlocks animated + haptic playback for people who install the app. If the watch
returns no usable heart-rate signal, recording fails clearly instead of inventing a number.

## Planning page

Open [`index.html`](./index.html) in a browser for the full plan. Revision 2 covers:

- the MVP product definition and product decisions
- **what changed from the first roadmap** (the three weakest assumptions, corrected)
- tech stack and architecture (Compose for Wear, Health Services `MeasureClient`, Wearable Data Layer, MP4 export, App Links)
- the hold-to-record user flow
- **heartbeat capture reality** — why beat-to-beat (RR/IBI) timing isn't available to third-party apps, and the BPM-reconstruction design
- **sharing**, evaluated as a trade-off table with a recommended *hybrid* (MP4/GIF + deep link)
- the concrete, versioned clip schema and deep-link encoding
- distribution / cold-start strategy and success metrics
- a re-sequenced roadmap that de-risks sensor capture and share delivery *before* polish
- privacy stance, messaging/RCS constraints, and technical pitfalls

## Status

Concept and plan only — no app code yet. The first build step is the **Phase 0 spikes**: validate `MeasureClient`
capture on real Pixel Watch hardware, and confirm an exported MP4 plays inline through Messages/WhatsApp.
