# Postmortem: <krótki tytuł incydentu>
- Data incydentu:
- Czas trwania degradacji:
- Autor dokumentu:
- Status: szkic / zatwierdzony
## 1. Podsumowanie dla niecierpliwych
Trzy zdania: co przestało działać, kogo to dotknęło, jak zostało naprawione.
## 2. Wpływ
- Dotknięci użytkownicy:
- Dotknięte funkcje:
- Skutki mierzalne (np. odrzucone zamówienia, czas niedostępności):
## 3. Oś czasu (fakty, godziny, bez ocen)
| Godzina | Zdarzenie | Źródło informacji |
|---|---|---|
| 22:35 | Aplikacja nie startuje po wdrożeniu 2.4.0 | log usługi |
| 22:41 | Zgłoszenie od pierwszego użytkownika | kanał wsparcia |
## 4. Co umożliwiło powstanie problemu
Opis mechanizmów, nie osób. Każdy punkt zaczyna się od rzeczownika
opisującego brak w systemie, np. "brak testu sprawdzającego X".
## 5. Co zadziałało dobrze
Te mechanizmy chcemy wzmacniać.
## 6. Działania naprawcze
| Działanie | Właściciel | Termin | Status |
|---|---|---|---|
| Dodać test obecności biblioteki w pipeline | | | |
| Przećwiczyć wycofanie wdrożenia na środowisku testowym | | | |
## 7. Czego się nauczyliśmy
Jedno-dwa zdania do przekazania innym zespołom.
