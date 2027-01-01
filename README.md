# IMERLISHVILI & PARTNERS — Boutique Trade & Investment House

**From the Caucasus to the Savanna · Trade · Travel · Heritage**

ორენოვანი (**KA / EN**, `dir="ltr"`) პორტფოლიო და ეკოსისტემის ჰაბი, რომელიც აერთიანებს საქართველოს, აღმოსავლეთ აფრიკისა და ახლო აღმოსავლეთის ბიზნეს, სავაჭრო, ტურისტულ, საკონსულტაციო და კულტურულ ინიციატივებს.

- **Live URL:** `https://mediterraneanco-sketch.github.io/my_ecosistem/`
- **Founder:** Vakhtang Imerlishvili
- **Contact Form Endpoint:** Formspree (`https://formspree.io/f/xzegwbrq`)
- **Intelligence Feed Source:** `data/intelligence-feed.json`

---

## ძირითადი ფუნქციონალი

- **ორენოვანი ინტერფეისი (`KA` / `EN`):** გადართვა `setLang()` ფუნქციით (`Noto Sans Georgian` და `Plus Jakarta Sans` შრიფტები, ყოველთვის `dir="ltr"`).
- **რესპონსიული ნავიგაცია:** Sticky Header, მობილური Drawer მენიუ (`toggleMobileMenu()`, `closeMobileMenu()`) და `overflow-x: hidden` `body`-ზე.
- **პროექტების ძიება:** ცოცხალი ფილტრაცია (`filterCards()`) პროექტების ბარათებში.
- **Curated Intelligence Feed:** `data/intelligence-feed.json`-ის ჩატვირთვა `loadApprovedNewsFeed()`-ით, `approved` სტატუსისა და HTTP/HTTPS URL-ის ვალიდაციით, დუბლიკატების ფილტრაციით და კატეგორიების ფილტრებით (`All`, `A. Global Economy & Business`, `B. Tourism & Travel`, `C. East Africa, Middle East & Georgia`).
- **პარტნიორობისა და ვაჭრობის ფორმა:** Honeypot (`websiteTrap`), ელფოსტის ვალიდაცია, `ECOSYSTEM_INTEGRATION.projectRouting` მარშრუტიზაცია და JSON გაგზავნა Formspree-ზე (`handlePartnershipSubmit()`).

---

## სექციები და მიმართულებები

| # | სექცია | Anchor ID | ძირითადი შინაარსი |
| :--- | :--- | :--- | :--- |
| **01** | Chargali Legacy | `#chargali` | ფშავის მემკვიდრეობა, მთავარი საიტი, ბლოგ-ჟურნალი და სოციალური არხები |
| **02** | Chargali Select | `#chargali-select` | B2B ექსპორტი და ქართული სასმელები |
| **03** | Two Roots Advisory, Travel & Aviation | `#travel` | საერთაშორისო კონსულტაცია, ავიაცია, რეგიონული პარტნიორები, მცხეთის კაფე და ნატახტარი |
| **04** | Africa Projects | `#africa` | Nandi Crest Coffee, Kenya RiftBloom Exports, Africa Forward Insights |
| **—** | Africa–Arabia Trade Desk | `#africa-arabia-trade-desk` | დამოუკიდებელი სავაჭრო ფასილიტაცია (ნairobi ↔ UAE / Saudi Arabia / Qatar) |
| **05** | Cultural Projects | `#culture` | ვაჟა-ფშაველას ნაწარმოებების ციფრული ადაპტაციები |
| **06** | Founder & Profiles | `#profiles` | დამფუძნებლის არხები და Facebook-ის გაზიარებული ბმულები |
| **07** | Contact & Partnerships | `#contact-partnerships` | სავაჭრო და პარტნიორული მოთხოვნების ფორმა |

---

## რეპოზიტორიის სტრუქტურა

```text
.
├── index.html                  # მთავარი ერთგვერდიანი KA/EN პორტფოლიო-ჰაბი
├── data/
│   └── intelligence-feed.json  # დამტკიცებული ეკონომიკური და ტურისტული ფიდი
└── README.md                   # დოკუმენტაცია
