# Private Ecosystem Hub — Vakhtang Imerlishvili

A private international digital ecosystem connecting **Georgia, Kenya, East Africa, the Arab world, and global business markets**. This hub unifies projects, export platforms, B2B trade facilitation, hospitality, literary editions, and social channels in one structured directory.

**Live Site:** [https://mediterraneanco-sketch.github.io/my_ecosistem/](https://mediterraneanco-sketch.github.io/my_ecosistem/)

---

## Key Features

* **Bilingual Interface (`KA / EN`):** Instant language switching across the entire hub, including navigation, section descriptions, form labels, and placeholders.
* **Unified Live Intelligence Window:** Dynamic feed (`data/intelligence-feed.json`) with category filtering (`Global Economy & Business`, `Tourism & Travel`, `East Africa & Georgia`).
* **Project Search:** Real-time filtering across ecosystem cards by project name, sector, or language.
* **Africa–Arabia Trade Desk:** Dedicated multilingual (`EN / AR RTL / KA`) B2B trade facilitation showcase connecting Nairobi with Gulf markets.
* **Partnership & Inquiry Form:** Integrated Formspree AJAX submission (`FormData` + `Accept: application/json`) with validation, spam honeypot protection (`websiteTrap`), duplicate-submission lock, project-based routing, input preservation on failure, and network/CORS error diagnostics.
* **Responsive Design:** Lightweight static HTML/CSS/JS architecture with mobile drawer navigation and automatic image fallbacks.

---

## Ecosystem Sections

1. **Chargali Legacy** — Pshavi heritage, mountain hospitality, and cottage investment opportunities.
2. **Chargali Select** — B2B export platform for Georgian wine, brandy, chacha, and craft spirits.
3. **Travel & Two Roots** — Bespoke travel (`Two Roots Travel Georgia`), private aviation, VIP transfers, `Great Times Travel` partnership, and Two Roots locations in Mtskheta & Natakhtari.
4. **Africa Projects** — Kenyan specialty coffee (`Nandi Crest Coffee`), fresh agro-exports (`Kenya RiftBloom Exports`), and market intelligence (`Africa Forward Insights`).
5. **Africa–Arabia Trade Desk** — Independent B2B trade facilitation & commercial intelligence (Nairobi → UAE, Saudi Arabia, Qatar).
6. **Cultural Projects** — Digital literary adaptations of Vazha-Pshavela's works across Georgian, English, and international editions.
7. **Profiles & Shared Channels** — Founder links and ecosystem social channels.

---

## Repository Structure

```text
my_ecosistem/
├── index.html                  # Main single-file ecosystem hub
├── data/
│   └── intelligence-feed.json  # Approved live news/intelligence feed
└── README.md                   # Documentation
