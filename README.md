# Private Ecosystem Hub (`my_ecosistem`)

დამოუკიდებელი სტატიკური პორტფოლიო და საერთაშორისო ეკოსისტემის ჰაბი, რომელიც აკავშირებს **საქართველოს**, **აღმოსავლეთ აფრიკას**, **ახლო აღმოსავლეთსა** და **გლობალურ ბაზრებს** ბიზნესის, სავაჭრო ფასილიტაციის, ტურიზმის, სტუმარმასპინძლობის, ანალიტიკისა და კულტურული გამოცემების მიმართულებით.

- **Live URL:** `https://mediterraneanco-sketch.github.io/my_ecosistem/`
- **დამფუძნებელი:** ვახტანგ იმერლიშვილი (Vakhtang Imerlishvili)
- **ენები:** ქართული (`KA`) / ინგლისური (`EN`)

---

## სტრუქტურა და ძირითადი სექციები

1. **Header & Navigation** — ემბლემა, სექციების ნავიგაცია, მობილური მენიუ და `KA` / `EN` გადამრთველი.
2. **Hero & Search** — პოზიციონირება, სწრაფი CTA ბმულები და პროექტების ცოცხალი ძიება (`#searchInput`).
3. **Curated Economic, Business & Tourism Intelligence (`#intelligence`)** — ფილტრაცია (`All`, `economy`, `tourism`, `regional`) და JSON ფიდის ჩატვირთვა ფაილიდან `data/intelligence-feed.json`.
4. **01 · Chargali Legacy (`#chargali`)** — ფშავის/ჩარგლის მემკვიდრეობა, ვებსაიტი, Blogger-ჟურნალი და სოციალური არხები.
5. **02 · Chargali Select (`#chargali-select`)** — B2B ექსპორტი (ქართული ღვინო, ბრენდი, ჭაჭა და სპირტიანი სასმელები).
6. **03 · Travel & Two Roots (`#travel`)** — Two Roots Travel Georgia, Private Aviation, Great Times Travel (ვიდეო და პარტნიორის ბმული), Rent a Car & VIP Transfers, ასევე მცხეთის კაფე და ნატახტარის განვითარების პროექტი.
7. **04 · Africa Projects (`#africa`)** — Nandi Crest Coffee, Kenya RiftBloom Exports და Africa Forward Insights.
8. **Business & Trade — Africa–Arabia Trade Desk (`#africa-arabia-trade-desk`)** — დამოუკიდებელი სავაჭრო ფასილიტაციის პლატფორმის აღწერა (ნაირობი ↔ UAE / Saudi Arabia / Qatar), სერვისები, სექტორები, კომერციული მოდელი და scope notice.
9. **05 · Cultural Projects (`#culture`)** — ვაჟა-ფშაველას ნაწარმოებების ციფრული ადაპტაციები (*Host and Guest*, *The Fawn’s Tale*, *ხმელი წიფელი*, *არწივი ვნახე დაჭრილი*).
10. **06 · Personal Profiles & Shared Channels (`#profiles`)** — დამფუძნებლის არხები და Facebook-ის გაზიარებული ბმულები (`rent car`, `two roots travel`, `two Roots Mtskheta`, `AFI`, `transitioni heritage`).
11. **Contact & International Partnerships (`#contact-partnerships`)** — ფორმა honeypot დაცვით, ვალიდაციით, პროექტის მიხედვით მარშრუტირებით (`projectRouting`) და გაგზავნით Formspree-ზე (`https://formspree.io/f/xzegwbrq`).

---

## ფაილები და გარე კონფიგურაცია

- `index.html` — სრული ერთფაილიანი აპლიკაცია (HTML, CSS, Vanilla JS).
- `data/intelligence-feed.json` — საჭირო გარე JSON ფაილი `#intelligence` სექციისთვის. მოლოდინშია `{ "items": [ ... ] }` სქემა; იტვირთება მხოლოდ ის ჩანაწერები, რომლებსაც აქვთ დამტკიცებული სტატუსი (`status: "approved"` ან `approved: true`) და ვალიდური `http`/`https` წყარო.

---

## გაშვება და განახლება

- **ლოკალური გაშვება:** საჭიროა ლოკალური HTTP სერვერი (რათა `fetch("data/intelligence-feed.json")` იმუშაოს; მაგ., `python3 -m http.server 8080`).
- **GitHub Pages დეპლოი:** ატვირთეთ `index.html` და `data/intelligence-feed.json` რეპოზიტორიუმის ძირეულ დირექტორიაში (`main` ბრენჩი) და ჩართეთ GitHub Pages.
- **კონტაქტის ფორმის Endpoint:** განახლდება როგორც `<form action="...">`, ისე `ECOSYSTEM_INTEGRATION.formspreeEndpoint` ობიექტში.

---

## შენიშვნები

- ფიდის მიუწვდომლობისას ან არასწორი JSON სქემისას ინტერფეისი აჩვენებს შეტყობინებას და არ ქმნის მოგონილ სიახლეებს.
- კონტაქტის ფორმას აქვს `websiteTrap` honeypot ველი და სუბმიტის დროებითი ბლოკირება (`isSubmittingInquiry`) დუბლირებული გაგზავნების თავიდან ასაცილებლად.
