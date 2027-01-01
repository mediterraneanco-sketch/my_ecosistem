# IMERLISHVILI & PARTNERS — Boutique Trade & Investment House

**From the Caucasus to the Savanna · Trade · Travel · Heritage**

სამენოვანი (**KA / EN / AR**, `dir="rtl"` მხარდაჭერით არაბულ რეჟიმში) პორტფოლიო და ეკოსისტემის ჰაბი, რომელიც აერთიანებს საქართველოს, აღმოსავლეთ აფრიკისა და ახლო აღმოსავლეთის ბიზნეს, სავაჭრო, ტურისტულ, საკონსულტაციო და კულტურულ ინიციატივებს.

- **Live URL:** `https://mediterraneanco-sketch.github.io/my_ecosistem/`
- **Founder:** Vakhtang Imerlishvili
- **Contact Form Endpoint:** Formspree (`https://formspree.io/f/xzegwbrq`)
- **Intelligence Feed Source:** `data/intelligence-feed.json`

---

## ძირითადი ფუნქციონალი

- **სამენოვანი ინტერფეისი (`KA` / `EN` / `AR`):** გადართვა `setLang()` ფუნქციით, `Noto Sans Georgian`, `Plus Jakarta Sans` და `Noto Sans Arabic` შრიფტებით და `dir="rtl"` ავტომატური ჩართვით არაბულ ენაზე.
- **RTL სტაბილურობა:** გამოყენებულია `overflow-x: clip` (sticky header-ის შესანარჩუნებლად), მობილური მენიუს ავტომატური დახურვა ენის შეცვლისას (`closeMobileMenu()`) და LTR მიმართულება `#searchInput` / `#emailAddress` ველებზე.
- **ძიება და ფილტრაცია:** ცოცხალი ძიება (`filterCards()`) პროექტების ბარათებში.
- **Curated Intelligence Feed:** `data/intelligence-feed.json`-ის ჩატვირთვა, სტატუსის (`approved`) და URL-ის ვალიდაციით, დუბლიკატების მოცილებით და კატეგორიების ფილტრებით (`All`, `A. Global Economy & Business`, `B. Tourism & Travel`, `C. East Africa, Middle East & Georgia`).
- **პარტნიორობისა და ვაჭრობის ფორმა:** Honeypot დაცვა, ელფოსტის ვალიდაცია, `projectRouting` მარშრუტიზაცია და JSON გაგზავნა Formspree-ზე.

---

## სექციები

| # | სექცია | ID | მიმართულება |
| :--- | :--- | :--- | :--- |
| **01** | Chargali Legacy | `#chargali` | ფშავის მემკვიდრეობა, მთავარი საიტი, ბლოგ-ჟურნალი და სოციალური არხები |
| **02** | Chargali Select | `#chargali-select` | B2B ექსპორტი და ქართული სასმელები |
| **03** | Two Roots Advisory, Travel & Aviation | `#travel` | საერთაშორისო კონსულტაცია, ავიაცია, რეგიონული პარტნიორები, მცხეთა და ნატახტარი |
| **04** | Africa Projects | `#africa` | Nandi Crest Coffee, Kenya RiftBloom Exports, Africa Forward Insights |
| **—** | Africa–Arabia Trade Desk | `#africa-arabia-trade-desk` | დამოუკიდებელი სავაჭრო ფასილიტაცია (ნairobi ↔ UAE / Saudi Arabia / Qatar) |
| **05** | Cultural Projects | `#culture` | ვაჟა-ფშაველას ნაწარმოებების ციფრული ადაპტაციები |
| **06** | Founder & Profiles | `#profiles` | დამფუძნებლის არხები და Facebook-ის გაზიარებული ბმულები |
| **07** | Contact & Partnerships | `#contact-partnerships` | სავაჭრო და პარტნიორული მოთხოვნების ფორმა |

---

## ფაილების სტრუქტურა

```text
.
├── index.html                  # მთავარი სამენოვანი გვერდი
├── data/
│   └── intelligence-feed.json  # დამტკიცებული სიახლეების/ანალიტიკის ფიდი
└── README.md                   # დოკუმენტაცია
