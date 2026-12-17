# Dane SYGNAŁU: kalendarz 2027, 1,5% podatku dla OPP, nowe firmy w KRS

Otwarte zbiory danych serwisu [SYGNAŁ](https://kamilsiedlikowski.pl/) w formatach CSV, ICS i PNG. Można ich używać bez opłat, z podaniem źródła. Pełna lista zbiorów jest na stronie [Dane do pobrania](https://kamilsiedlikowski.pl/dane/).

## Zawartość

| Folder | Pliki | Opis | Strona źródłowa |
|---|---|---|---|
| `kalendarz-2027/` | `dni-wolne-2027.ics`, `dni-wolne-2027.csv` | 14 dni ustawowo wolnych od pracy w Polsce w 2027 r., z dniem tygodnia i informacją, czy święto obniża wymiar czasu pracy. Plik ICS można zaimportować do Google Calendar, Outlooka i kalendarza w iPhonie. | [Dni wolne od pracy w 2027 roku](https://kamilsiedlikowski.pl/sprawdz/dni-wolne-2027/) |
| `kalendarz-2027/` | `wymiar-czasu-pracy-2027.csv` | Dni i godziny pracy na pełnym etacie w każdym miesiącu 2027 r. (razem 251 dni i 2008 godzin). | [Wymiar czasu pracy 2027](https://kamilsiedlikowski.pl/kalendarz/wymiar-czasu-pracy-2027/) |
| `opp-1-5-procent/` | `opp-1-5-procent-2024-2025.csv`, wykres PNG | 9 667 organizacji pożytku publicznego z wykazu NIW-CRSO na 2026 r.: KRS, nazwa, NIP, miejscowość, województwo, forma prawna oraz kwoty z 1,5% podatku za lata podatkowe 2024 i 2025 według Ministerstwa Finansów. | [Statystyki 2026: 1,5% dla OPP](https://kamilsiedlikowski.pl/dane/statystyki-2026/#opp) |
| `krs-2026/` | `nowe-firmy-krs-2026.csv`, wykres PNG | Nowe spółki i inne firmy w KRS od 1 stycznia do 15 grudnia 2026 r. w 16 województwach i 235 miastach, także liczba firm w likwidacji i upadłości z wpisem w 2026 r. | [Rok 2026 w danych SYGNAŁU](https://kamilsiedlikowski.pl/raporty/podsumowanie-2026.html) |

Pliki CSV są w UTF-8 z przecinkiem jako separatorem. Kwoty w zbiorze OPP podano w złotych, z kropką dziesiętną.

## Jak cytować

> Źródło: SYGNAŁ (kamilsiedlikowski.pl), [nazwa zbioru], stan na [data].

Prosimy o link do strony źródłowej zbioru albo do <https://kamilsiedlikowski.pl/dane/>.

## Licencja i źródła

Opracowanie SYGNAŁU (wybór, połączenie i obliczenia) udostępniamy na licencji [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pl). Dane źródłowe podlegają warunkom swoich wydawców:

- dni wolne: ustawa z 18 stycznia 1951 r. o dniach wolnych od pracy; wymiar czasu pracy: art. 130 Kodeksu pracy (obliczenie SYGNAŁU),
- 1,5% podatku: wykazy Ministerstwa Finansów, wykaz OPP NIW-CRSO,
- nowe firmy: odpisy aktualne z Krajowego Rejestru Sądowego (Ministerstwo Sprawiedliwości).

## Ograniczenia

- Kwoty 1,5% dotyczą tylko organizacji z wykazu na 2026 r., więc ich suma jest niższa niż łączna kwota podawana przez Ministerstwo Finansów.
- Dane KRS nie obejmują firm wykreślonych z rejestru ani jednoosobowych działalności z CEIDG.
- Wymiar czasu pracy dotyczy pełnego etatu w podstawowym systemie (8 godzin dziennie, od poniedziałku do piątku).

Błędy i pytania: <https://kamilsiedlikowski.pl/dla-mediow.html>.


## Kalendarze dni wolnych na inne lata

Pliki .ics i JSON z dniami wolnymi od pracy na lata 2025–2030 (z generatorem i testami) są w repozytorium [dni-wolne-pl](https://github.com/kamilsiedlikowski/dni-wolne-pl). To repozytorium trzyma dane, tamto – kalendarze.
