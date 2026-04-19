# Dev Kumar — C++ Low-Latency Engineer · Portfolio

[![Live site](https://img.shields.io/badge/live-dsp25scm14k.github.io-00f5d4?style=flat-square)](https://dsp25scm14k.github.io/_dev_OxfordKnight_CppSoftwareEngineer/)
![Stack](https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20SVG-111318?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-2b2f38?style=flat-square)

Personal portfolio built for the **Oxford Knight — C++ Software Engineer** role.
A single-page technical site showing the stack, architecture diagrams, latency budgets,
experience, and projects relevant to an HFT / prop-trading / market-making C++ role.

---

## Live site

**[https://dsp25scm14k.github.io/_dev_OxfordKnight_CppSoftwareEngineer/](https://dsp25scm14k.github.io/_dev_OxfordKnight_CppSoftwareEngineer/)**

---

## What's inside

- **Hero panel** with representative latency / throughput metrics
- **Ethos / Manifesto** — why low-latency, why microseconds matter
- **Architecture diagram** — full hot-path data flow (Exchange → Fiber → NIC → FPGA
  → Lock-free Ring → Book Builder → Strategy → FPGA TX → NIC → Exchange)
- **Latency budget** — before/after kernel-bypass & FPGA offload, with per-stage breakdown
- **Stack** — modern C++, Linux internals, concurrency, networking, FPGA, trading, tooling, systems design
- **Experience timeline** — Sprouts AI, Resilience Inc, Tata Steel with measurable impact metrics
- **Projects** — CME MDP 3.0 Multicast Feed Handler, TradeSentinel surveillance platform
- **Publication** — IEEE INCOFT 2021 paper
- **Education** — IIT Chicago (M.S.), NIT Calicut (B.Tech)
- **Contact** — email, phone, GitHub, LeetCode

---

## Design notes

- **Aesthetic:** Bloomberg-terminal-meets-engineering-portfolio. Dark theme, monospace type,
  hairline grids, live-data accent colors. Nothing here is generic.
- **Typography:** JetBrains Mono (body / technical) paired with Instrument Serif (display)
- **Palette:** near-black background (`#07080a`), cyan accent (`#00f5d4`) for live-data highlights,
  amber (`#ffbe0b`) for secondary/egress, green/red for ticker P&L
- **Motion:** subtle pulse, ticker-style symbol scroll, staggered inview reveals,
  bar-fill animations on the latency panels, dashed flow arrows on the architecture SVG
- **Diagrams:** hand-built inline SVG — architecture flow (1200×440), feed-handler pps bars,
  price-series anomaly marker for surveillance, bar-chart latency panels

---

## Run locally

It's a single self-contained HTML file. No build step.

```bash
git clone https://github.com/DSP25SCM14K/_dev_OxfordKnight_CppSoftwareEngineer.git
cd _dev_OxfordKnight_CppSoftwareEngineer
# Open in any browser
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## File structure

```
.
├── index.html        # entire portfolio (HTML + CSS + SVG + vanilla JS)
├── README.md         # this file
└── LICENSE           # MIT
```

Zero npm dependencies, zero build tooling, zero frameworks. Just the web platform.

---

## Contact

- **Email:** [devkumar.dklv@gmail.com](mailto:devkumar.dklv@gmail.com)
- **Phone:** +1 (312) 532-8223
- **GitHub:** [@devthedevil](https://github.com/devthedevil)
- **LeetCode:** [dev_kumar_dklv](https://leetcode.com/u/dev_kumar_dklv/)

---

## License

MIT — see [`LICENSE`](./LICENSE).
