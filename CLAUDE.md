# Instrukcja dla Claude – repozytorium „testy-online”

Ta strona to stały adres dla syna: https://krystianltc.github.io/testy-online/ (GitHub Pages z gałęzi `main`, folder główny).

- Każdy przedmiot ma swój folder: `informatyka/`, `biologia/`, `historia/`, `niemiecki/`, `e8-angielski/`, `e8-matematyka/`, `e8-polski/`.
- W folderze: zbudowany `index.html` (silnik „Testy online”) + `img/`, `audio/`. Projekt źródłowy (src, build.py) trzymamy w paczce danego wątku, tutaj tylko wynik builda.
- Aktualizacja przedmiotu: zbuduj `index.html`, skopiuj do `<przedmiot>/`, `git add <przedmiot>` , commit, push na `main`. Nie zmieniaj folderów innych przedmiotów.
- Po pierwszym wgraniu przedmiotu w `index.html` (strona główna) zmień jego link z klasą `s off` / „wkrótce” na aktywny (usuń `off`, wpisz krótki opis).
- Każda strona ma `<meta name="robots" content="noindex, nofollow">`.
- Strona jest publiczna – bez danych osobowych syna (imię, nazwisko, szkoła w treści testów są OK tylko ogólnie).
- Wyniki syn wysyła tacie przez WhatsApp (raport z podpisem) – serwer nie jest potrzebny.
