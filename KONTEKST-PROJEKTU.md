# Wydarzenia – Słupsk, Ustka i okolice · kontekst projektu

> **Dla AI / nowej sesji:** przeczytaj cały plik przed zmianami, a po zmianie go zaktualizuj. Repo jest publiczne: żadnych haseł, kluczy ani danych prywatnych.

Stan: 2026-12-23, wersja 3.

## Współpraca

- Po polsku, na „Pan”, krótko, krok po kroku, z nazwami przycisków. Właściciel nie jest programistą i często pisze z telefonu.
- Pliki wgrywa przez stronę GitHuba. Oddawać ZIP ze zmienionymi plikami i pełny ZIP.
- Nie zagracać ekranu głównego.

## Zasady

1. Tylko wydarzenia z oficjalnych stron organizatorów, instytucji i miast. Serwisy biletowe wyłącznie jako podpowiedź. Pole `source.url` jest obowiązkowe.
2. Nie wymyślać dat, godzin ani cen. Brak w źródle = `null`.
3. Opisy krótkie, własnymi słowami.
4. Wszystkie pliki w katalogu głównym, bez podfolderów. Nie usuwać `CNAME` i `.nojekyll`.
5. Nie zmieniać `id` opublikowanych wydarzeń.
6. W aplikacji nie ma linków do innych aplikacji ani wyboru regionu (decyzja właściciela).
7. Nazwa: „Słupsk, Ustka i okolice”, „w Słupsku, Ustce i okolicach”, „ze Słupska, Ustki i okolic”. Marka: Nasz Last Minute.

## Infrastruktura

- Adres: https://wydarzenia.naszlastminute.pl. Domena w OVH, rekord CNAME `wydarzenia` → adres GitHub Pages konta właściciela.
- GitHub Pages, repo `wydarzenia`, gałąź `main`, katalog główny.
- E-mail: kontakt@naszlastminute.pl. Zgłoszenia przez `mailto:`, zatwierdzane ręcznie.

## Budowa

- `index.html`: zakładki Start, Odkrywaj, Zapisane, Poleć, Dodaj.
- `app.js`: cała logika. Listy `CAT`, `CITIES`, `THEMES`, `BGS`; teksty udostępniania w `APP_TEXT` i `weekendText()`.
- `styles.css`: motywy `[data-theme]` i tła `[data-bg]`.
- `sw.js`: tryb offline; `events.json` najpierw z sieci.
- `status-wydarzenia.jpg` (1080×1920), `post-wydarzenia.jpg` (1080×1080, podgląd linku), `qr-aplikacja.png`.
- Pamięć telefonu: `wr_saved_v1`, `wr_look`, `wr_city`, `wr_origin`, `wr_visits`, `wr_inst_x`.
- Nowe miasto: wpis w `CITIES` w `app.js`, opis w README i w tym pliku, podniesienie wersji.

## Format wydarzenia

```json
{
  "id": "ustka-2027-01-27-spotkanie-z-podroznikiem",
  "city": "ustka",
  "title": "Tytuł",
  "date": "2027-01-27",
  "time": "17:00",
  "category": "spotkanie",
  "place": "Biblioteka Miejska w Ustce",
  "address": "ul. Kopernika 22, Ustka",
  "organizer": "Biblioteka Miejska w Ustce",
  "price": "Wstęp wolny",
  "description": "1–2 zdania własnymi słowami.",
  "source": { "name": "Miasto Ustka", "url": "https://www.ustka.pl/..." }
}
```

- `id`: miasto, data i nazwa, bez polskich znaków i spacji. **Nie zmieniać po publikacji**, bo zależą od niego zapisane gwiazdki.
- `city`: `slupsk` albo `ustka`.
- `category`: `koncert`, `teatr`, `wystawa`, `kino`, `sport`, `dzieci`, `spotkanie`, `warsztaty`, `inne`.
- `time` i `price`: gdy organizator ich nie podał, wpisać `null`. Godziny w czasie polskim.
- `endDate` (wydarzenia kilkudniowe), `endTime`, `lat`, `lng`: opcjonalnie. Wystawa bez daty otwarcia: `"date": null` i `endDate`.
- Kilka godzin jednego dnia: pierwsza w `time`, następne w opisie.

## Oficjalne źródła

**Słupsk**
- Polska Filharmonia Sinfonia Baltica: https://www.filharmonia.sinfoniabaltica.pl/repertuar/
- Nowy Teatr im. Witkacego: https://nowyteatr.pl/repertuar-3-2/ (wybrać miesiąc; ceny: https://nowyteatr.pl/cennik/)
- Słupski Ośrodek Kultury, Teatr Rondo i kino Rejs: https://www.sok.slupsk.pl/index.php/kalendarium
- Bałtycka Galeria Sztuki Współczesnej (Słupsk i Ustka): https://bgsw.pl/category/kalendarium-pl/
- Muzeum Pomorza Środkowego: https://muzeum.slupsk.pl/dla-zwiedzajacych/wystawy-czasowe/

**Ustka**
- Kalendarz miasta: https://www.ustka.pl/pl/calendar/list/1/10 i aktualności na https://www.ustka.pl/
- Dom Kultury: https://dk.ustka.pl/wydarzenia/
- Galeria BGSW Ustka: jak wyżej

## Testy

Playwright, telefon 390×844, strefa Europe/Warsaw, bez błędów JS i bez 404. Inna data: `?dzis=RRRR-MM-DD`. Kody QR sprawdzać dekoderem.

## Historia

- 2026-12-22 (v1): pierwsza wersja, 97 wydarzeń, miasta Słupsk i Ustka.
- 2026-12-23 (v2): nowa ikonka – bilet na tle zachodu słońca i fale.
- 2026-12-23 (v3): karta „Postaw kawę” na Odkrywaj i Zapisane (`kawa-qr.png`, buycoffee.to/kawadlalastminute).

## Otwarte sprawy

- Wystawa „Bałtyckie Rewizje Soniczne”: na liście galerii koniec 24.01.2027, na stronie wystawy 7.02.2027. Przyjęto 7.02, bo program sięga lutego. Potwierdzić.
- Muzeum: „Mundury z kolekcji Zdzisława Michała Dróbki” i „Witkacy w fotografii” nie mają podanej daty końca, więc ich nie ma na liście.
- Nowy Teatr: poranne spektakle w dni robocze pominięte. Repertuar od marca do sprawdzenia.
- Filharmonia: poranne „Lekcje z filharmonią” dla szkół pominięte.
- Do sprawdzenia: strona miasta Słupsk, biblioteki, ośrodki sportu. Przed sezonem letnim aktualizować Ustkę częściej.
