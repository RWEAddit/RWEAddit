Hi, I'm Randy (RWEAddit) 👋

Systems-focused builder engineering zero-bloat offline geospatial navigation, low-level automotive OBD/CAN diagnostics, and data-driven sales intelligence tools.

🏍️ Flagship Project: RideTuner (Private Beta — Launching Soon)

An offline-first motorcycle navigation engine engineered from scratch to eliminate heavy SDK bloat, cloud loading spinners in dead zones, and generic car-style routing.
• Zero-Dependency Graph Engine: Custom A* and Reverse-Dijkstra routing written in pure Vanilla JavaScript using TypedArrays inside a dedicated Web Worker—paired with a custom HTML5 Canvas map renderer and compressed regional OpenStreetMap road packs (2,187 validated packs).
• Sub-20ms Offline Rerouting: Benchmarked across 807,487 directed road segments (337 km test corridor, 66 simulated off-route diversions):
	• Point-to-Point Reroute (p95): Cut from 358.44 ms → 18.44 ms in Node (11.1 ms in Chromium) using a 3.55 MiB Destination Time Cache—a 94.9% latency reduction with 66/66 exact route parity.
	• Multi-Target GPX Rejoin (Max): Cut worst-case spikes from 338.18 ms → 87.36 ms while strictly preserving skipped-distance penalties, via-way turn restrictions, and mandatory stops.
• Rider-Centric Route Control: Decouples windiness profiles (Calm, Fun) from post-generation legal road-speed filters (30–130 km/h), allowing riders to strip urban crawl zones or highway slabs on demand.
• On-Device Motorcycle IMU Telemetry: Offline-validated vibration and surface classifier using speed-bucketed rolling baselines, gyro/braking rejection gates, and merged impulse detection to identify rough tarmac and potholes without draining battery.
• Test-Driven Reliability: Backed by a virtual-rider GPS replay harness and 546/546 passing automated regression tests.
Code tonen
Diagram-svg downloaden

🔌 Automotive Diagnostics: OBDSuite (Custom VAG / OBD-II Telemetry & Diagnostics)

A full-featured, commercial-grade automotive diagnostics and telemetry suite built from scratch—implementing everything possible up to Volkswagen Group's OEM cryptographic gateway (SFD / SecurityAccess dealer-signed lockouts):
• Deep Protocol Integration: Direct communication over OBD-II / CAN / ISO-TP / UDS protocols for real-time live sensor streaming, full-module fault-code (DTC) interrogation, freeze-frame inspection, and unencrypted adaptation/diagnostic routines.
• High-Frequency Live Telemetry: Low-latency polling and custom visualization of engine, transmission, boost, and chassis parameters without bloated commercial subscriptions.
• Hardware-to-UI Ownership: Built end-to-end from raw hex frame parsing, multi-frame ISO-TP reassembly, and checksum handling up to a responsive, zero-clutter diagnostic interface.

📈 Commercial & Data Engineering: Sales Intelligence & Funnel Systems

Alongside mobility and hardware telemetry, I design and build internal Sales Intelligence and Funnel Optimization tools focused on turning raw commercial data into actionable pipeline velocity:
• Pipeline & Funnel Analytics: Automated stage-conversion tracking, bottleneck detection, and velocity scoring to pinpoint where prospects stall or drop off.
• Lead Enrichment & Signal Scoring: Structuring multi-source account and behavioral signals to prioritize high-intent opportunities without manual CRM busywork.
• Lean, Zero-Bloat Tooling: Built around fast queries, clear decision dashboards, and automated workflows rather than bloated enterprise software.

🛠️ Core Technical Focus

Geospatial Graph Algorithms • Offline-First Routing (OSM) • TypedArray Optimization • Edge Sensor Fusion • OBD-II / CAN / UDS Diagnostics • Sales Intelligence & Funnel Analytics • Android WebView • Cloudflare Workers & D1

📬 Connect & What's Next

• 📍 Based in Limburg, Netherlands
• 🚀 RideTuner public beta & technical devlogs coming soon — feel free to reach out regarding offline navigation, automotive telemetry, or sales intelligence systems.
• ⚡ Much more to come — plenty of ideas in the pipeline, currently only bottlenecked by AI credit & token limits :)
