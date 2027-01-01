# IMERLISHVILI & PARTNERS — Boutique Trade & Investment House

**From the Caucasus to the Savanna · Trade · Travel · Heritage**

სამენოვანი (**KA / EN / AR**, RTL მხარდაჭერით არაბულზე) პორტფოლიო და ეკოსისტემის ჰაბი, რომელიც აერთიანებს საქართველოს, აღმოსავლეთ აფრიკისა და ახლო აღმოსავლეთის ბიზნეს, სავაჭრო, ტურისტულ, საკონსულტაციო და კულტურულ ინიციატივებს.

- **Live URL:** `https://mediterraneanco-sketch.github.io/my_ecosistem/`
- **Founder:** Vakhtang Imerlishvili
- **Contact Form Endpoint:** Formspree (`https://formspree.io/f/xzegwbrq`)
- **Intelligence Feed Source:** `data/intelligence-feed.json`

---

## ძირითადი ფუნქციონალი

- **სამენოვანი ინტერფეისი (`KA` / `EN` / `AR`):** მყისიერი გადართვა `setLang()` ფუნქციით, `Noto Sans Georgian`, `Plus Jakarta Sans` და `Noto Sans Arabic` შრიფტებით, ასევე `dir="rtl"` ავტომატური ჩართვით არაბულ რეჟიმში.
- **პროექტების ძიება და ფილტრაცია:** ცოცხალი ძიება (`filterCards()`) პროექტის, მიმართულების, სექტორის ან ენის მიხედვით.
- **Curated Intelligence Feed:** დინამიკური ჩატვირთვა `data/intelligence-feed.json`-დან, სტატუსის (`approved`) ვალიდაციით, დუბლიკატების ფილტრაციით და კატეგორიების ფილტრით (`All`, `A. Global Economy & Business`, `B. Tourism & Travel`, `C. East Africa, Middle East & Georgia`).
- **პარტნიორობისა და ვაჭრობის ფორმა:** Honeypot დაცვა, ელფოსტის ვალიდაცია, პროექტის მიხედვით მარშრუტიზაცია (`projectRouting`) და JSON API გაგზავნა Formspree-ზე.

---

## სექციები და მიმართულებები

| # | სექცია / ბლოკი | აღწერა |
| :--- | :--- | :--- |
| **01** | **Chargali Legacy** (`#chargali`) | ფშავის მემკვიდრეობა, მთავარი საიტი, ბლოგ-ჟურნალი და სოციალური არხები. |
| **02** | **Chargali Select** (`#chargali-select`) | B2B ექსპორტი და ქართული სასმელების მიმართულება. |
| **03** | **Two Roots Advisory, Travel & Aviation** (`#travel`) | საერთაშორისო კონსულტაცია, კერძო ავიაცია, რეგიონული პარტნიორები, მცხეთის კაფე და ნატახტარის პროექტი. |
| **04** | **Africa Projects** (`#africa`) | Nandi Crest Coffee, Kenya RiftBloom Exports და Africa Forward Insights. |
| **—** | **Africa–Arabia Trade Desk** (`#africa-arabia-trade-desk`) | დამოუკიდებელი სავაჭრო ფასილიტაცია (ნairobi ↔ UAE / Saudi Arabia / Qatar) და სფეროს შეზღუდვის ნოტიფიკაცია. |
| **05** | **Cultural Projects** (`#culture`) | ვაჟა-ფშაველას ნაწარმოებების ციფრული ადაპტაციები (ქართულ, ინგლისურ, არაბულ და სუაჰილი გამოცემებში). |
| **06** | **Founder & Profiles** (`#profiles`) | დამფუძნებლის არხები და ეკოსისტემის გაზიარებული ბმულები. |
| **07** | **Contact & Partnerships** (`#contact-partnerships`) | სავაჭრო და პარტნიორული მოთხოვნების ფორმა. |

---

## რეპოზიტორიის სტრუქტურა

```text
.
├── index.html                  # მთავარი ერთგვერდიანი სამენოვანი აპლიკაცია
├── data/
│   └── intelligence-feed.json  # დამტკიცებული ეკონომიკური და ტურისტული სიახლეების ფიდი
└── README.md                   # დოკუმენტაცია
