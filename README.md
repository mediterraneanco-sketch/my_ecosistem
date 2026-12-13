# Rent Car Two Roots Travel

ბიზნესზე ორიენტირებული **3-ენოვანი** (**ქართული / ინგლისური / არაბული**) სტატიკური ვებგვერდი ავტოგაქირავების, 4×4 მთის მარშრუტების, აეროპორტში მიწოდებისა და ტრანსფერების, ასევე პარტნიორი საავიაციო ოპერატორების მეშვეობით კერძო ჩარტერის მოთხოვნების მისაღებად.

## ძირითადი ფუნქციონალი

- **3-ენოვანი გადართვა (`ქარ` / `EN` / `العربية`):** ხელმისაწვდომია სწრაფი ენის ზოლში ჰედერის ქვეშ (მობილურ/ტაბლეტ ეკრანებზე), desktop ნავიგაციის პანელსა და მობილურ ჩამოსაშლელ მენიუში. არაბულ ენაზე (`العربية`) გადართვისას გვერდი ავტომატურად იყენებს `dir="rtl"` მიმართულებას და სინქრონულად თარგმნის ინტერფეისს, კატეგორიებს, საწყის სიახლეებსა (`defaultNews`) და WhatsApp-ის შეტყობინებას.
- **ავტომობილების კატეგორიები:**
  - **სედანი / ჰიბრიდი** — ქალაქისა და რეგიონული გზებისთვის (მძღოლით ან Self-Drive).
  - **4×4 SUV / მთის გზები** — ყაზბეგის, ფშავ-ხევსურეთის (ჩარგალი) და მთის მარშრუტებისთვის.
  - **VIP ავტომობილი / მინივენი** — ოჯახების, დელეგაციებისა და აეროპორტში დახვედრა-გაცილებისთვის.
- **კერძო ჩარტერის ბლოკი:** ცალკე სექცია, სადაც განმარტებულია პარტნიორი საავიაციო ოპერატორების როლი და დანიშნულების ადგილზე სახმელეთო ტრანსფერის კოორდინაცია.
- **სიახლეები და მფლობელის პანელი:** საჯარო სიახლეების სექცია 3-ენოვანი საწყისი ჩანაწერებით (`ka`, `en`, `ar`) და PIN კოდით დაცული პანელი (`ADMIN_PIN`, ნაგულისხმევად `2026`), რომლითაც მხოლოდ მფლობელს შეუძლია სიახლეების დამატება და წაშლა (ინახება ბრაუზერის `localStorage`-ში, `two_roots_news_v2`).
- **მოთხოვნის ფორმა (4 სერვისზე):** მოიცავს სერვისებს — `ავტოგაქირავება`, `4×4 მთის მარშრუტი`, `აეროპორტის / ქალაქის ტრანსფერი` და `კერძო ჩარტერი` — სავალდებულო სერვისისა და ავტომობილის კატეგორიის ველებით, ასევე `Self-Drive` და `აეროპორტში მიწოდების` არჩევანით; შეტყობინება მზადდება WhatsApp-ში გასაგზავნად.
- **ძირითადი პირობები:** მოიცავს ინდივიდუალურ ტარიფებს/შეთანხმებას, ავტომობილების ხელმისაწვდომობას, დაზღვევასა და დეპოზიტს, Self-Drive პირობებს, აეროპორტში მიწოდების შესაძლებლობას და ჯავშნის გაუქმების პირობებს.

## ფაილები რეპოზიტორიაში

- `index.html` — სრული HTML, CSS და JavaScript კოდი[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span)
- `Screenshot_20261130_091925_ChatGPT.jpg` — ზედა ლოგო ჰედერში[span_3](start_span)[span_3](end_span)
- `file_1796756075303.jpg` — მობილური მენიუსა და ჩარტერის სექციის ფოტო[span_4](start_span)[span_4](end_span)
- `file_1796755297349.jpg` — `4×4 SUV / მთის გზები` კატეგორიის ფოტო (ასევე გამოიყენება ეკოსისტემის ბარათის სეგმენტში)[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)
- `README.md` — პროექტის დოკუმენტაცია[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)

## ეკოსისტემის ინტეგრაცია (`my_ecosistem`)

- **Travel Two Roots** ბარათის ქვეშ ემატება `Rent Car Two Roots Travel` სეგმენტი ბმულით [https://two-roots-mtskheta.github.io/Rent-Car-Two-Roots-Travel/](https://two-roots-mtskheta.github.io/Rent-Car-Two-Roots-Travel/) და `file_1796755297349.jpg` ფოტოთი (`my_ecosistem` რეპოზიტორიაშიც განთავსებული იმავე საქაღალდეში, სადაც `index.html`-ია)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).

## კონტაქტი და ბმულები

- **WhatsApp / ტელეფონი:** `+995 599 426 782` ([wa.me/995599426782](https://wa.me/995599426782))
- **Facebook:** [https://www.facebook.com/share/1DpQSXnME1/](https://www.facebook.com/share/1DpQSXnME1/)
- **Two Roots Travel Georgia:** [https://chargalilegacy.github.io/Travel-Two-Roots-Georgia-/](https://chargalilegacy.github.io/Travel-Two-Roots-Georgia-/)
- **GitHub Pages:** [https://two-roots-mtskheta.github.io/Rent-Car-Two-Roots-Travel/](https://two-roots-mtskheta.github.io/Rent-Car-Two-Roots-Travel/)
- **Ecosystem Page:** [https://mediterraneanco-sketch.github.io/my_ecosistem/](https://mediterraneanco-sketch.github.io/my_ecosistem/)
