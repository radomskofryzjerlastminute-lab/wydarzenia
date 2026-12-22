# Wydarzenia – Słupsk, Ustka i okolice

Strona, którą można zainstalować na telefonie: **https://wydarzenia.naszlastminute.pl**. Bez bazy danych i logowania. Wszystkie wydarzenia są w pliku `events.json`.

## Dodawanie wydarzeń (najlepiej raz w tygodniu)

1. W repozytorium kliknij `events.json`, potem ikonę ołówka (**Edit this file**).
2. Skopiuj jeden blok `{ ... }`, wklej go obok i zmień dane. Między blokami musi być przecinek, po ostatnim nie.
3. U góry zmień `"updated"` na dzisiejszą datę.
4. Kliknij **Commit changes…** i jeszcze raz **Commit changes**. Strona zmieni się po 1–2 minutach.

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

Gdy strona pokazuje „Nie udało się wczytać wydarzeń”, w pliku jest błąd. Wklej go na https://jsonlint.com, a zobaczysz numer linii.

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

## Zmiana kodu lub wyglądu

Po zmianie `index.html`, `app.js` albo `styles.css` podnieś numer w `sw.js` (`VERSION`), przy `?v=` w `index.html` i `sw.js` oraz w stopce. Przy zmianie samego `events.json` nie trzeba.

Wszystkie pliki muszą leżeć w katalogu głównym. Nie usuwaj `CNAME` ani `.nojekyll`.
