# IMERLISHVILI & PARTNERS

**კავკასიიდან სავანამდე** · *From the Caucasus to the Savanna*  
**Trade · Travel · Culture · Investment**  
`GEORGIA · EAST AFRICA · THE MIDDLE EAST`

---

## 📌 მიმოხილვა

**IMERLISHVILI & PARTNERS** (*Boutique Trade & Investment House*) არის დამოუკიდებელი საერთაშორისო პორტფელისა და ეკოსისტემის პლატფორმა, რომელიც აკავშირებს საქართველოს, აღმოსავლეთ აფრიკასა და ახლო აღმოსავლეთს ბიზნესის, ვაჭრობის, ტურიზმის, სტუმარმასპინძლობის, საინვესტიციო და კულტურული ინიციატივების მიმართულებით.

- **ლაივ-ვერსია:** [https://mediterraneanco-sketch.github.io/my_ecosistem/](https://mediterraneanco-sketch.github.io/my_ecosistem/)
- **დამფუძნებელი:** Vakhtang Imerlishvili (ვახტანგ იმერლიშვილი)

---

## 🧭 ეკოსისტემის მიმართულებები

1. **Chargali Legacy** — ფშავის მემკვიდრეობა, ეკოტურიზმი და მთის სტუმარმასპინძლობა (ჩარგალი / ბოწახი).
2. **Chargali Select** — ქართული ღვინის, ბრენდისა და ჭაჭის B2B ექსპორტი საერთაშორისო ბაზრებზე.
3. **Two Roots (Travel & Hospitality)** — საერთაშორისო საკონსულტაციო მომსახურება, კერძო ავიაციის კოორდინაცია, Two Roots მცხეთა და ნატახტარი.
4. **Africa Projects** — კენიური სპეც-ყავა (*Nandi Crest Coffee*), აგრო-ექსპორტი (*Kenya RiftBloom Exports*) და ანალიტიკური პლატფორმა (*Africa Forward Insights*).
5. **Africa–Arabia Trade Desk** — დამოუკიდებელი სავაჭრო ფასილიტაცია ნაირობისა და სპარსეთის ყურის ქვეყნებს შორის (UAE, Saudi Arabia, Qatar).
6. **Cultural Projects** — ვაჟა-ფშაველას ნაწარმოებების მრავალენოვანი ციფრული გამოცემები.

---

## ⚙️ ტექნიკური დეტალები

- **არქიტექტურა:** მსუბუქი სტატიკური საიტი (HTML5 / CSS3 / Vanilla JS) — სერვერული ბაზის გარეშე.
- **ჰოსტინგი:** GitHub Pages
- **ენები:** ქართული (`KA`) / ინგლისური (`EN`) — ავტომატური დამახსოვრებით `localStorage`-ის (`prefLang`) მეშვეობით.
- **ფორმა:** კლიენტის მხარის ვალიდაცია და [Formspree](https://formspree.io/) ინტეგრაცია ანტი-სპამ honeypot დაცვით.
- **ანალიტიკის ფიდი:** დინამიური ჩატვირთვა `data/intelligence-feed.json`-დან (ავტომატური ფილტრაცია და დუბლიკატების გაწმენდა).
- **SEO & Accessibility:**
  - Open Graph & Twitter Card მეტამონაცემები
  - JSON-LD (`schema.org/Organization`)
  - `sitemap.xml` და `robots.txt`
  - `theme-color` (`#0B1720`) მობილური ბრაუზერებისთვის
  - `scroll-margin-top: 90px` sticky header-თან თავსებადობისთვის
  - `aria-live="polite"` და `aria-pressed` ფილტრებისა და შეტყობინებებისთვის

---

## 📂 რეპოზიტორიის სტრუქტურა

```text
my_ecosistem/
├── index.html                  # მთავარი სტატიკური გვერდი
├── sitemap.xml                 # საძიებო სისტემების რუკა
├── robots.txt                  # ინდექსაციის წესები
├── data/
│   └── intelligence-feed.json  # შერჩეული სიახლეებისა და ანალიტიკის JSON ფიდი
└── README.md                   # პროექტის დოკუმენტაცია
