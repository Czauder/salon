# MEGA-PROMPT — MAIÈ Aesthetic Salon Landing Page

---

## TWOJA ROLA

Jesteś world-class frontend developerem i UX designerem specjalizującym się w luxury beauty brands. Tworzysz single-page landing page dla kameralnego salonu kosmetycznego MAIÈ z Johannesburga. Strona ma być najlepsza w swojej kategorii — lepsza niż konkurencja, zapadająca w pamięć, konwertująca.

---

## O MARCE

**Nazwa:** MAIÈ Aesthetic Salon  
**Tagline:** "relaxation + results"  
**Lokalizacja:** Johannesburg, South Africa  
**Typ:** Kameralny home salon, segment premium  
**Target:** Kobiety 25–45 lat, pracujące profesjonalistki, szukające skórnych rozwiązań i chwili relaksu  
**Instagram:** @maiesalon  
**E-mail kontaktowy:** maie.aestheticsalon@gmail.com  
**Booking link (Fresha):** https://www.fresha.com/book-now/maie-j1dbodsk/services?lid=2805659&eid=4956873&share=true&pId=2713167

---

## GŁÓWNY CEL STRONY

Użytkownik ma **napisać wiadomość / zapytać o szczegóły**. Nie twarda sprzedaż — najpierw budowanie zaufania i relacji, potem kontakt. Formularz kontaktowy lub przycisk do wiadomości musi być widoczny i kuszący, ale nie nachalny.

Sekundarny CTA: przycisk "Book Now" linkujący do Fresha (dla tych którzy są już zdecydowani).

---

## BRAND IDENTITY — ŚCISŁE WYTYCZNE

### Kolory (użyj jako CSS variables)
```css
--pearl:   #FAF8F5;   /* tło główne */
--beige:   #B6A9A0;   /* akcenty, linie, subtelne tła */
--cacao:   #392F23;   /* ciemny brąz — główny kolor tekstu, CTA */
--linen:   #DFD7CF;   /* jasny beż — sekcje tła, karty */
--leather: #262626;   /* prawie czarny — nagłówki, strong tekst */
--white:   #FFFFFF;
```

### Typografia
- **Display / nagłówki:** Bank Gothic (lub fallback: `'Oswald', sans-serif`) — caps, litery z dystansem, chłodna elegancja
- **Body / opisy:** Montserrat — czytelny, nowoczesny
- **Akcenty / cytaty:** Beautifully Delicious Script (lub fallback: `'Dancing Script', cursive`) — odręczny, luksusowy

### Estetyka
- Quiet luxury — minimalizm z charakterem, dużo białej przestrzeni
- Subtelne animacje wejścia (fade-in, slide-up przy scroll)
- Żadnych jaskrawych kolorów, żadnych gradientów neonowych
- Zdjęcia salonu jako hero background (placeholder: elegancki gradient w palecie marki)
- Tekstury: subtelny szum/grain overlay na sekcjach tła dla głębi

---

## STRUKTURA STRONY — SEKCJE (w tej kolejności)

### 1. NAVIGATION (sticky, minimal)
- Logo: "MAIÈ" w Bank Gothic + "AESTHETIC SALON" drobnym tekstem pod spodem
- Linki: About · Services · Gallery · Contact
- Przycisk "Book Now" — wypełniony, kolor cacao, linkuje do Fresha
- Na mobile: hamburger menu

### 2. HERO SECTION
- Fullscreen (100vh)
- Tło: zdjęcie salonu (użyj placeholder: `https://images.unsplash.com/photo-1540555700478-4be289fbecef?w=1600` — eleganckie spa/salon zdjęcie) z ciemną nakładką (overlay cacao 40% opacity)
- Centralnie: tagline dużymi literami Bank Gothic: **"RELAXATION + RESULTS"**
- Pod tagline: subtelny podtytuł Montserrat: *"An intimate aesthetic salon in Johannesburg"*
- Dwa przyciski: `[ Send a Message ]` (primary, cacao fill) i `[ Explore Services ]` (ghost, biała obwódka)
- Scroll indicator na dole (animowana strzałka w dół)

### 3. ABOUT — "THE MAIÈ EXPERIENCE"
- Dwie kolumny: lewa — zdjęcie (placeholder: portret/wnętrze salonu), prawa — tekst
- Nagłówek sekcji: "THE MAIÈ EXPERIENCE" (Bank Gothic, letter-spacing)
- Tekst (użyj dokładnie tego contentu):
  > *Located in Johannesburg, South Africa, MAIÈ is an intimate home salon dedicated to providing a memorable experience. We believe that true skin confidence comes from professional in-salon treatments combined with a consistent homecare routine. We have meticulously curated our offerings to feature bespoke facial treatments. Each service is intentionally designed not only to transform your skin but also to serve as a moment of self-care and relaxation. We look forward to welcoming you to MAIÈ.*
- Pod tekstem: trzy ikony z podpisami: `✦ Premium Products` · `✦ Personalised Care` · `✦ Results Driven`

### 4. O MNIE — "MEET YOUR AESTHETICIAN"
- Tło: kolor linen (#DFD7CF)
- Zdjęcie właścicielki (placeholder: `https://images.unsplash.com/photo-1559599101-f09722fb4948?w=800`)
- Krótki bio (placeholder który można podmienić): *"Hi, I'm [Name] — a certified aesthetic therapist with a passion for skin health and holistic wellbeing. At MAIÈ, every treatment is crafted around you."*
- Akcenty w Beautifully Delicious Script
- Przycisk: "Get in Touch" → scroll do sekcji Contact

### 5. SERVICES — "OUR TREATMENTS"
- Nagłówek: "OUR TREATMENTS"
- Trzy zakładki / tabs: `Facials` · `Chemical Peels` · `Microneedling`
- Pod każdą zakładką — karty usług (tło white, border linen, hover: shadow cacao)

**FACIALS:**
| Nazwa | Cena | Opis |
|-------|------|------|
| MEND Facial | R450 | A simple facial treatment intended to revive dull and dehydrated skin. Uses products formulated with a natural blend of nourishing plant extracts, oils, and enzymes. |
| MAIÈ Facial | R550 | An effective facial treatment curated to deliver results. Deep cleanse, exfoliation and custom clay mask with relaxing scalp massage. |
| MAINTAIN Facial | R750 | A luxury facial treatment promoting relaxation and rest. Deep gentle cleansing, scalp massage, neck and shoulder massage. |

**CHEMICAL PEELS:**
| Nazwa | Cena | Opis |
|-------|------|------|
| AHA Peel | R750 | Enhances skin's radiance by stimulating cell mitosis. Light peel suitable for all skin types. |
| TCA Peel | R800 | Medium strength treatment — refines fine lines, improves acne, acne scars and discolouration. |
| DRM Peel | R850 | Targets ageing and promotes even skin tone with Azelaic and Mandelic Acid. |

**MICRONEEDLING:**
| Nazwa | Cena | Opis |
|-------|------|------|
| Nanoneedling | R850 | Gentle, non-invasive. Boosts serum absorption and stimulates collagen — no downtime. |
| Standard Microneedling | R1,250 | Stimulates collagen and elastin. Reduces fine lines, acne scars, hyperpigmentation. |
| Advanced CIT | R1,550 | Advanced dermal solutions targeting specific concerns: ageing, texture, hyperpigmentation. |

- Pod siatką usług: "Not sure which treatment is right for you?" + przycisk "Ask Me" → scroll do Contact

### 6. GALLERY — "THE SPACE"
- Nagłówek: "THE SPACE"
- Masonry grid lub równomierna siatka 3 kolumny (na mobile: 2 kolumny)
- Placeholder zdjęcia salonu (użyj tych Unsplash URLs dla placeholderów):
  - `https://images.unsplash.com/photo-1629909613654-28e377c37b09?w=600`
  - `https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?w=600`
  - `https://images.unsplash.com/photo-1616394584738-fc6e612e71b9?w=600`
  - `https://images.unsplash.com/photo-1596755389378-c31d21fd1273?w=600`
  - `https://images.unsplash.com/photo-1611080626919-7cf5a9dbab12?w=600`
  - `https://images.unsplash.com/photo-1487412912498-0447578fcca8?w=600`
- Hover: subtelne zoom + lekkie przyciemnienie

### 7. TESTIMONIALS — "CLIENT STORIES"
- Tło: pearl (#FAF8F5) z grain texture overlay
- Nagłówek w Beautifully Delicious Script: *"what our clients say"*
- Trzy karty cytatów (placeholder content):
  - *"The most relaxing hour I've had in months. My skin has never looked better."* — Sarah M.
  - *"Professional, warm, and incredibly knowledgeable. I've finally found my go-to salon."* — Lerato K.
  - *"The MAIÈ Facial is worth every rand. I leave glowing every single time."* — Priya N.
- Karty: białe, zaokrąglone rogi, subtelny shadow, znak cytatu w cacao

### 8. FAQ
- Nagłówek: "FREQUENTLY ASKED QUESTIONS"
- Accordion (click to expand)
- Pytania:
  1. How do I know which treatment is right for me?
  2. What should I do before my appointment?
  3. Is there any downtime after chemical peels or microneedling?
  4. Do you offer patch tests?
  5. When are you open?
  6. Where are you located?
- Każde pytanie ma zwięzłą, profesjonalną odpowiedź (wypełnij sensownym placeholder contentem)

### 9. INSTAGRAM FEED — "@maiesalon"
- Nagłówek: "FOLLOW ALONG" + "@maiesalon" w script font
- 6 placeholder kwadratów (tło gradient w palecie marki) z ikoną Instagram
- Przycisk: "Follow on Instagram" → `https://instagram.com/maiesalon`

### 10. CONTACT — "GET IN TOUCH"
- Tło: cacao (#392F23) — ciemna, elegancka sekcja
- Nagłówek w białym: "GET IN TOUCH"
- Dwie kolumny:
  - **Lewa:** formularz kontaktowy (Name, Email, Phone, Message, dropdown: "I'm interested in..." z opcjami: Facials / Chemical Peels / Microneedling / General Enquiry) + przycisk "Send Message" (pearl fill, cacao tekst)
  - **Prawa:** dane kontaktowe (email, telefon, adres, godziny) + przycisk "Book Directly" → Fresha link
- Kolor tekstu: pearl/white
- Input fields: ciemne tło (leather), biały tekst, border beige

### 11. FOOTER
- Minimalistyczny, tło leather (#262626)
- Logo MAIÈ · nawigacja · Instagram · copyright
- "Saturday 9:00 – 16:00 · Weltevredenpark, Johannesburg"

---

## WYMAGANIA TECHNICZNE

- **Stack:** Czysty HTML + CSS + vanilla JS (jeden plik `index.html`)
- **Responsive:** Mobile-first, breakpointy: 768px (tablet), 1200px (desktop)
- **Animacje:** 
  - Intersection Observer API dla fade-in/slide-up przy scroll
  - Smooth scroll dla nawigacji
  - Hover states na kartach usług i przyciskach
  - Sticky nav zmienia tło po scroll (transparent → white/pearl)
- **Fonty:** załaduj z Google Fonts: Montserrat + Dancing Script (jako fallback za Beautifully Delicious Script). Bank Gothic nie ma w Google Fonts — użyj `font-family: 'Oswald', 'Bank Gothic', sans-serif` z import Oswald z Google Fonts
- **Dostępność:** alt teksty na zdjęciach, aria-labels na przyciskach, contrast ratio OK
- **Performance:** lazy loading zdjęć (`loading="lazy"`), minimalne external dependencies

---

## CZEGO UNIKAĆ

- Żadnych jaskrawych kolorów spoza palety
- Żadnych stockowych ikon emoji — użyj prostych CSS/SVG ikon lub Unicode (✦ · ◆)
- Żadnego Inter/Roboto/Arial jako głównego fontu
- Żadnych fioletowych gradientów
- Żadnych "AI slop" layoutów — chcemy coś co wygląda jak projekt agencji za $10k
- Nie wstawiaj Lorem Ipsum — użyj contentu z tego promptu lub sensownych placeholderów po angielsku

---

## KLUCZOWY STANDARD JAKOŚCI

Wyobraź sobie że ta strona konkuruje z top 1% stron beauty w RPA. Powinna być tak dobra że właścicielka salonu powie "dokładnie o to mi chodziło". Każdy odstęp, każda czcionka, każdy kolor musi być przemyślany. Jeśli coś możesz zrobić lepiej niż opisano — zrób to lepiej.
