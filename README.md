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

- **Podróżny.** Dziewięć postaci z różnym statusem (ESTA, B-2, B-1, F-1, J-1, zielona karta, dwie trudniejsze historie z pułapkami oraz Meksykanka z wizą B1/B2, z którą oficer rozmawia po hiszpańsku). Pięć typów oficera, wskaźnik wpuszczenia, secondary inspection, punkty i gwiazdki.
- **Oficer.** Pięć rodzajów zmiany, 22 podróżnych z własnymi życiorysami i paszportami swoich krajów. Po każdej odpowiedzi możesz dopytać o szczegóły, powiedzieć „nie wierzę” albo wytknąć sprzeczność z dokumentem lub z wcześniejszą odpowiedzią. Podróżni z problemem kłamią i da się ich na tym przyłapać. Oprócz typowych problemów jest 48 ręcznie napisanych spraw, w tym takie, które tylko wyglądają podejrzanie. Do tego biometria, rentgen bagażu, decyzja ADMIT albo SECONDARY z powodem oraz awans w stopniach CBP Office of Field Operations.
- **Języki.** Rozmowy są po angielsku z polskim tłumaczeniem. Z podróżnymi z krajów hiszpańskojęzycznych oficer może przejść na hiszpański, a część z nich słabo zna angielski.
- **Dźwięk.** Nagrane głosy postaci, które mówią po swojemu: z wahaniem, z nawykami z ojczystego języka, potocznie. Odgłosy hali przylotów, pogłos pomieszczeń. W opcjach są suwaki głośności, tempa mowy i pogłosu.
- **Urządzenia.** Układ dopasowuje się do komputera, tabletu i telefonu, pionowo i poziomo.

## Pliki

| Ścieżka | Zawartość |
| --- | --- |
| `index.html` | Cała gra: HTML, CSS i JavaScript w jednym pliku |
| `audio/index.json` | Spis nagrań: paczka → skrót tekstu → położenie w pliku MP3 |
| `audio/en_*.mp3`, `audio/es_*.mp3` | Paczki nagrań głosów (angielski, hiszpański) |
| `audio/amb_*.mp3` | Zapętlone tło: hala przylotów i pokój secondary |

## Skąd pochodzi dźwięk

Głosy wygenerowano dwoma modelami mowy: Phonon 31m EN (Gradium, licencja Apache 2.0) dla podróżnych z krajów nieanglojęzycznych i polskich postaci oraz Supertonic 3 (Supertone, licencja OpenRAIL-M) dla oficerów, osób hiszpańskojęzycznych i rodzimych użytkowników angielskiego. Tło lotniska jest wygenerowane programowo. Czcionki Barlow, Barlow Condensed i B612 Mono pochodzą z Google Fonts.

## Zastrzeżenie

To fikcja i zabawa. Gra nie jest poradą prawną ani imigracyjną i nie jest powiązana z CBP ani z kanałami, które ją zainspirowały. Prawdziwe przepisy bywają bardziej złożone i mniej życzliwe.
