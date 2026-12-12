# API Pulse ⚡

A lightweight, zero-backend, local-first API health and latency telemetry dashboard built with vanilla HTML, CSS, and JavaScript.

## Features
- **Real-Time Latency & Status Checks:** Tracks `UP`, `SLOW` (>1500ms cold starts), and `DOWN` states with rolling 20-check sparklines.
- **CORS Fallback Probe:** Automatically falls back to `no-cors` `HEAD` reachability checks for endpoints without browser CORS headers.
- **One-Click cURL Benchmark:** Generates terminal latency commands for any monitored endpoint.
- **Local-First & Exportable:** Persists endpoint configs and telemetry history in `localStorage` with JSON export.
- **AI Agent Ready:** Includes `SKILL.md` for AI coding workflows.

## Quick Start
Open `index.html` in any browser or deploy directly via **GitHub Pages**.
