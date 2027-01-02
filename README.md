# IMERLISHVILI & PARTNERS

**კავკასიიდან სავანამდე** · Trade · Travel · Culture · Investment · Georgia · East Africa · The Middle East

დამოუკიდებელი სტატიკური ვებპორტფელი (GitHub Pages), რომელიც აერთიანებს ბიზნესის, საერთაშორისო ვაჭრობის, საკონსულტაციო მომსახურების, ტურიზმის, კულტურული გამოცემებისა და შერჩეული ანალიტიკის მიმართულებებს.

- **საჯარო URL:** `https://mediterraneanco-sketch.github.io/my_ecosistem/`
- **დამფუძნებელი:** ვახტანგ იმერლიშვილი (Vakhtang Imerlishvili)
- **ენები:** ქართული (`KA`), ინგლისური (`EN`)

---

## პორტფელის სტრუქტურა

1. **Chargali Legacy (`#chargali`)** — ფშავის ბუნებრივი და კულტურული მემკვიდრეობის, სტუმარმასპინძლობისა და ბლოგ-ჟურნალის პლატფორმა.
2. **Chargali Select (`#chargali-select`)** — ქართული ღვინისა და სპირტიანი სასმელების B2B ექსპორტის მიმართულება.
3. **TWO ROOTS — Travel & Advisory (`#travel`)** — საერთაშორისო კონსულტაცია და კოორდინაცია (საქართველო, აღმოსავლეთ აფრიკა, ახლო აღმოსავლეთი), კერძო ავიაციის მიმოხილვა, მობილობა/ტრანსფერები, მცხეთის კაფე და ნატახტარის პროექტი.
4. **Africa Projects (`#africa`)** — Nandi Crest Coffee, Kenya RiftBloom Exports და Africa Forward Insights.
5. **Africa–Arabia Trade Desk (`#africa-arabia-trade-desk`)** — დამოუკიდებელი სავაჭრო სერვისებისა და ბიზნესფასილიტაციის პლატფორმა (აღმოსავლეთ აფრიკა: კენია, უგანდა, ტანზანია, რუანდა, სამხრეთ სუდანი, კონგო-ბრაზავილი ↔ UAE, საუდის არაბეთი, კატარი).
6. **Cultural Projects (`#culture`)** — ვაჟა-ფშაველას ნაწარმოებების მრავალენოვანი ციფრული ადაპტაციები (*„სტუმარ-მასპინძელი“*, *„შვლის ნუკრის ნაამბობი“*, *„ხმელი წიფელი“*, *„არწივი ვნახე დაჭრილი“*, *„ჩხიკვთა ქორწილი“*).
7. **Profiles (`#profiles`)** — დამფუძნებლის პროფილები და ეკოსისტემის სოციალური არხები.
8. **Intelligence (`#intelligence`)** — დინამიკურად ჩატვირთული დამტკიცებული მიმოხილვები (`data/intelligence-feed.json`) თემატური ფილტრებით.
9. **Contact & Partnerships (`#contact-partnerships`)** — საკონტაქტო ფორმა (Formspree) პროექტის მიხედვით მარშრუტიზაციითა და honeypot დაცვით.

---

## ფაილები და მონაცემთა წყაროები

- `index.html` — სრული სტატიკური აპლიკაცია (სტილები, მარკაპი, `KA`/`EN` გადართვა, ძიება, ფილტრები და ფორმის დამუშავება).
- `data/intelligence-feed.json` — დამტკიცებული ანალიტიკური ჩანაწერების JSON ფიდი. მოსალოდნელი სქემა:

```json
{
  "items": [
    {
      "id": "unique-id",
      "status": "approved",
      "categories": ["economy", "regional"],
      "categoryLabel_ka": "ეკონომიკა",
      "categoryLabel_en": "Economy",
      "source_name": "Official Source",
      "source_url": "[https://example.org/report](https://example.org/report)",
      "published_at": "2027-01-02",
      "title_ka": "სათაური ქართულად",
      "title_en": "Title in English",
      "summary_ka": "მოკლე შეჯამება ქართულად.",
      "summary_en": "Short summary in English.",
      "archived": false
    }
  ]
}
