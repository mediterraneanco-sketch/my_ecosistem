# Private Ecosystem Hub — Vakhtang Imerlishvili

Live website: [https://mediterraneanco-sketch.github.io/my_ecosistem/](https://mediterraneanco-sketch.github.io/my_ecosistem/)

A private international digital ecosystem connecting **Georgia, Kenya, East Africa, the Arab world, and international business markets** in one structured, bilingual (`KA / EN`) static hub hosted on GitHub Pages.

---

## Ecosystem Structure

1. **Chargali Legacy** — Family-owned initiative in Chargali / Pshavi (Georgia) uniting heritage, mountain hospitality, and blog publications.
2. **Chargali Select** — B2B export showcase for Georgian wine, brandy, chacha, and craft spirits.
3. **Two Roots Travel & Two Roots** — Bespoke travel across Georgia, East Africa, and the Middle East, private aviation, VIP transfers, partner tourism (`Great Times Tours & Travel`), and Two Roots spaces in Mtskheta and Natakhtari.
4. **Africa Projects** — Specialty coffee (`Nandi Crest Coffee`), fresh agro-exports (`Kenya RiftBloom Exports`), and market intelligence (`Africa Forward Insights`).
5. **Africa–Arabia Trade Desk** *(Strategic Desk)* — Independent B2B trade facilitation and commercial intelligence based in Nairobi, Kenya, targeting the UAE, Saudi Arabia, and Qatar (initial focus: Kenyan specialty coffee; future categories: avocados, cut flowers, and selected East African agro-products). Presented in English, Arabic (`RTL`), and Georgian.
6. **Cultural Projects** — Digital adaptations of Vazha-Pshavela's literary works across Georgian, English, and international editions (*Host and Guest*, *The Fawn’s Tale*, *The Withered Beech*).
7. **Founder & Social Channels** — Personal executive profiles and ecosystem-related social links.
8. **Contact & International Partnerships** — Project-routed inquiry form with anti-spam honeypot and Formspree-ready JSON submission.

---

## Key Features

- **Bilingual UI (`KA / EN`)** with full switching across navigation, section content, form labels, and placeholders.
- **Scoped Arabic `RTL` Support** inside the Africa–Arabia Trade Desk section using `Noto Sans Arabic`.
- **Responsive Mobile Navigation** with a toggleable drawer (`#mobileDrawer`).
- **Live Project Search** across all ecosystem cards.
- **Global Economic & Tourism Intelligence** window wired to `data/intelligence-feed.json` (renders approved items only; no fictional placeholder news).
- **SEO & Metadata** including Open Graph tags, Twitter Cards, canonical URL, favicon, JSON-LD `Organization` schema, `robots.txt`, and `sitemap.xml`.
- **Zero Build Step** — Pure HTML, CSS, and vanilla JavaScript compatible with GitHub Pages.

---

## Files

- `index.html` — Main single-file ecosystem hub.
- `robots.txt` — Search engine crawling instructions pointing to the sitemap.
- `sitemap.xml` — XML sitemap for GitHub Pages indexing.
- `data/intelligence-feed.json` *(optional)* — Approved feed items for the Intelligence section.

---

## Configuration

### Contact Form (Formspree)
The contact form does **not** send messages until a real endpoint is configured.

1. Create a form in [Formspree](https://formspree.io/).
2. Open `index.html` and locate `ECOSYSTEM_INTEGRATION`:
   ```js
   const ECOSYSTEM_INTEGRATION = {
     formspreeEndpoint: "[https://formspree.io/f/YOUR_FORM_ID](https://formspree.io/f/YOUR_FORM_ID)",
     ...
   };
