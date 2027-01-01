# Changelog — MELE Formula Archive

All notable updates to the published [MELE Formula Archive](https://thrustersx.github.io/mele-archive/) (`MELE_Formula_Archive.html`).

## [v1.1.0] — 2027-01-02 — Cross-Device Cloud Sync (Private Sync Code & QR Pairing)

- Cloud Sync: Added end-to-end encrypted cross-device sync (Cloudflare Worker + D1) with zero login required — each visitor gets an isolated private 80-bit Sync Code (MELE-XXXX-XXXX-XXXX-XXXX).
- One-Time QR Pairing: Built-in pure-JS QR code generator (ISO/IEC 18004 EC-M) and #pair= link handoff to pair a phone or tablet in one scan, with crisp white quiet-zone framing across Light, Dark, and OLED themes.
- Synced State & Conflict Handling: Syncs per-formula mastery points (Got It / Missed / subject Reset) plus theme and study mode using per-item Last-Write-Wins timestamps and atomic server compare-and-swap (409 merge-retry).
- Offline & Privacy: Client-side AES-256-GCM encryption (native WebCrypto + offline fallback), debounced background pushes, visibilitychange/online auto-sync, 2-step Disconnect (keeps local progress), and zero plaintext user data on the server.
- Build & QA: 51 topics, 209 subtopics, 575 formulas, 22 reference tables, 183 procedural CAD diagrams; verified live 2-device desktop-to-mobile sync with 0 console or KaTeX errors and 0px mobile overflow.
- Artifact: `MELE_Formula_Archive.html` (3,827.8 KB)

## [v1.0.0] — 2027-01-02 — Helical Spring Rate Formula, Derivation Notes & Automated Release Pipeline

- MDSP Springs: Helical Spring Rate now leads with k = F/y (k = F/y = G d^4 / (8 D_m^3 n_a)), with the matching stiffness proportionality form.
- MDSP Springs: Added axial load (F) and axial deflection (y) legend entries with hover unit callouts.
- MDSP Springs: Added step-by-step derivation notes (substitute y = 8 F C^3 n / (G d) and C = D_m / d into k = F / y).
- Release Infrastructure: Versioned GitHub Releases and this CHANGELOG.md; MELE_Formula_Archive.html is published as the main file on main (live via GitHub Pages).
- Build & QA: 51 topics, 209 subtopics, 575 formulas, 22 reference tables, 183 procedural CAD diagrams; 0 console or KaTeX errors on desktop and mobile.
- Artifact: `MELE_Formula_Archive.html` (3,769.6 KB)

