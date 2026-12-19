# Private Ecosystem Hub — Vakhtang Imerlishvili

[![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-10b981?style=flat-square)](https://mediterraneanco-sketch.github.io/my_ecosistem/)
[![Unified Feed Cycle](https://img.shields.io/badge/Feed%20Cycle-Every%206%20Hours-38bdf8?style=flat-square)](#5-ავტომატური-შეგროვება-github-actions)
[![Editorial Policy](https://img.shields.io/badge/Editorial%20Policy-Approved%20Only-d4af37?style=flat-square)](#6-ადმინისტრაციული-დამტკიცება-და-უსაფრთხოება)

**Private Ecosystem Hub** (`https://mediterraneanco-sketch.github.io/my_ecosistem/`) არის ორენოვანი (`KA` / `EN`) ციფრული კატალოგი და საინფორმაციო პლატფორმა, რომელიც აერთიანებს საქართველოსა და აღმოსავლეთ აფრიკის კომერციულ, ტურისტულ, საექსპორტო და კულტურულ პროექტებს, აგრეთვე **Unified Intelligence Feed** სისტემას.

---

## 1. სისტემის არქიტექტურა

პლატფორმა მუშაობს სტატიკურ ჰოსტინგზე (**GitHub Pages**) და იყენებს **GitHub Actions**-ს 6-საათიანი ავტომატური შეგროვებისთვის — მოგონილი სიახლეების, ბრაუზერის ფეიკ-ტაიმერებისა და კლიენტის მხარეს პაროლების გარეშე.

* **Frontend (`index.html`):**
  * კითხულობს პროექტის შედარებით ბმულს `data/intelligence-feed.json`, რომელიც იშლება მისამართზე:
    `https://mediterraneanco-sketch.github.io/my_ecosistem/data/intelligence-feed.json`
  * მკაფიოდ არჩევს **HTTP 404 / ქსელურ შეცდომას** (`Feed Unavailable`) და **ვალიდურ, მაგრამ ცარიელ დამტკიცებულ ფიდს** (`Approved Feed Empty`).
  * საჯარო ხედში აჩენს მხოლოდ `status === "approved"` ჩანაწერებს.
  * შეცდომის შემთხვევაში არ შლის ბოლო ჩატვირთულ ვალიდურ მონაცემებს.
  * იცავს ყველა გარე ბმულს (`target="_blank" rel="noopener noreferrer"`).
* **ავტომატიზაცია (`.github/workflows/intelligence-feed.yml`):**
  * ეშვება ყოველ 6 საათში (`0 */6 * * *`) და ხელით (`workflow_dispatch`).
  * ამოწმებს JSON სქემას და კომიტავს განახლებას მხოლოდ ცვლილების შემთხვევაში.
* **კოლექტორი (`scripts/collect_intelligence.py`):**
  * იღებს პუბლიკაციებს დადასტურებული RSS/Atom/API წყაროებიდან.
  * ახდენს URL-ების ვალიდაციას, დუბლიკატების წაშლას და ორიგინალი თარიღების შენარჩუნებას.
  * ახალ ჩანაწერებს ანიჭებს `pending_review` სტატუსს `data/editorial-queue.json`-ში და არასდროს ამტკიცებს ავტომატურად.
  * ინარჩუნებს არსებულ `data/intelligence-feed.json`-ს, თუ შეგროვება ჩავარდა.

---

## 2. რეპოზიტორიის სტრუქტურა

```text
my_ecosistem/
├── index.html                              # მთავარი საიტი + Unified Feed კლიენტი
├── README.md                               # სრული დოკუმენტაცია
├── .github/
│   └── workflows/
│       └── intelligence-feed.yml           # 6-საათიანი GitHub Actions workflow
├── scripts/
│   └── collect_intelligence.py             # RSS/API შეგროვების და ვალიდაციის სკრიპტი
└── data/
    ├── intelligence-feed.json              # საჯარო Approved ფიდი (GitHub Pages არტეფაქტი)
    └── editorial-queue.json                # სარედაქციო რიგი (pending_review / approved / rejected)
