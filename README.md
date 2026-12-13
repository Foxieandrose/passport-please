# Passport, please · Port of Entry

Przeglądarkowa gra, która symuluje kontrolę paszportową na lotnisku w USA, w stylu popularnych nagrań z mediów społecznościowych. Grasz jako podróżny albo jako oficer CBP.

## Jak zagrać

**W sieci (GitHub Pages).** W ustawieniach repozytorium otwórz *Settings → Pages*, wybierz *Deploy from a branch*, gałąź `main` i katalog `/ (root)`. Po chwili gra będzie dostępna pod adresem `https://foxieandrose.github.io/passport-please/`.

**Lokalnie.** Gra wczytuje nagrania głosów przez `fetch`, więc potrzebuje serwera HTTP. Otwarcie `index.html` prosto z dysku pokaże grę bez głosów.

```
python -m http.server 8000
```

Potem otwórz `http://localhost:8000`.

## Co jest w grze

- **Podróżny.** Siedem postaci z różnym statusem (ESTA, B-2, B-1, F-1, J-1, zielona karta oraz Meksykanka z wizą B1/B2, z którą oficer rozmawia po hiszpańsku). Cztery typy oficera, wskaźnik wpuszczenia, secondary inspection, punkty i gwiazdki.
- **Oficer.** Cztery rodzaje zmiany, 14 podróżnych z własnymi życiorysami, 18 pytań, biometria, rentgen bagażu, „Dociśnij”, decyzja ADMIT albo SECONDARY z powodem. Punkty ze zmian dają awans w stopniach CBP Office of Field Operations.
- **Języki.** Rozmowy są po angielsku z polskim tłumaczeniem. Z podróżnymi z krajów hiszpańskojęzycznych oficer może przejść na hiszpański, a część z nich słabo zna angielski.
- **Dźwięk.** Nagrane głosy postaci, odgłosy hali przylotów, pogłos pomieszczeń. W opcjach są suwaki głośności, tempa mowy i pogłosu oraz przełącznik akcentu postaci (brak albo lekki).
- **Urządzenia.** Układ dopasowuje się do komputera, tabletu i telefonu, pionowo i poziomo.

## Pliki

| Ścieżka | Zawartość |
| --- | --- |
| `index.html` | Cała gra: HTML, CSS i JavaScript w jednym pliku |
| `audio/index.json` | Spis nagrań: paczka → skrót tekstu → położenie w pliku MP3 |
| `audio/en_*.mp3`, `audio/es_*.mp3` | Paczki nagrań głosów (angielski, hiszpański) |
| `audio/amb_*.mp3` | Zapętlone tło: hala przylotów i pokój secondary |

## Skąd pochodzi dźwięk

Głosy zostały wygenerowane modelem Kokoro TTS (licencja Apache 2.0). Tło lotniska jest wygenerowane programowo. Czcionki Barlow, Barlow Condensed i B612 Mono pochodzą z Google Fonts.

## Zastrzeżenie

To fikcja i zabawa. Gra nie jest poradą prawną ani imigracyjną i nie jest powiązana z CBP ani z kanałami, które ją zainspirowały. Prawdziwe przepisy bywają bardziej złożone i mniej życzliwe.
