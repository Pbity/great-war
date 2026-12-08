# SECRET HITLER // SYSTEM STACJI QR I SKLEPU WPŁYWÓW (v16)

Aplikacja webowa rozszerzająca grę planszową *Secret Hitler* o fizyczne stacje QR rozmieszczone w domu, ekonomię Punktów Wpływu, tajny sklep, głosowanie na telefonach oraz telemetrię do analizy balansu.

---

## 1. Tryby uruchomienia i połączenia

* **Tryb Testowy (Lokalny):** symulacja 7 graczy na jednym ekranie z przełącznikiem podglądu gracza i symulacją skanowania QR.
* **Pokój Online (HTTPS / PeerJS):** gra przez internet (np. GitHub Pages / Netlify) z kodem pokoju i działającym wbudowanym skanerem kamery.
* **Serwer Wi-Fi LAN (`server.py`):** gra w sieci lokalnej bez internetu (wymaga wyłącznie standardowego Pythona 3).
  * Domyślny port HTTP: `8001` (`python server.py`).
  * Tryb HTTPS dla kamery w aplikacji: port `8443` (`python server.py --https`, generuje lokalny certyfikat przez `openssl`).
* **Szybkie dołączanie i stabilność sesji:**
  * Kod QR na ekranie laptopa do natychmiastowego dołączenia z telefonu.
  * Automatyczne logowanie po odświeżeniu strony (`F5`) dla graczy (LAN/Online) oraz przywracanie stanu partii dla hosta LAN.
  * Przycisk **WYLOGUJ** do zmiany nicku lub sesji.
  * Natychmiastowa synchronizacja po powrocie na kartę lub odblokowaniu ekranu (`visibilitychange` / `focus`).

---

## 2. Ekran Główny (Laptop / Host)

* **Zegar rundy i fazy:** naprzemienne odliczanie fazy **Prac Domowych** (skanowanie QR i Sklep) oraz **Dyskusji** (skanowanie i zakupy zablokowane, dozwolone tylko przelewy) z sygnałem dźwiękowym.
* **Interaktywna plansza ustaw:** warianty dla **5–6**, **7–8** i **9–10 graczy** z odpowiednimi mocami prezydenckimi oraz licznikiem odrzuconych rządów (`0/3`).
* **Tajne głosowanie:** otwieranie i podsumowywanie głosów `JA / NEIN` z telefonów (uwzględnia ukryte modyfikatory ze Sklepu).
* **Zarządzanie graczami i eliminacjami:** losowanie ról, ręczna egzekucja i przywracanie graczy, automatyczny bufor tajnych eliminacji z opóźnieniem oraz przycisk awaryjnego rozliczenia bufora.
* **Dziennik Publiczny i podsumowanie Sklepu:** podgląd pozostałej puli przedmiotów ogólnych, log zdarzeń publicznych oraz wyniki zakładów wyeliminowanych graczy na końcu partii.

---

## 3. Telefon Gracza

* **Akta:** odsłaniana/ukrywana tajna rola (*Liberał*, *Faszysta*, *Hitler*) wraz z informacją o wspólnikach zgodną z rozmiarem planszy.
* **Zadanie QR:** wylosowana stacja na bieżącą rundę, wbudowany skaner z kamery oraz obsługa natywnego aparatu telefonu (`?scan=TOKEN`).
* **Sklep i Tajne Przelewy:** zakup przedmiotów ze wspólnej puli oraz tajne przelewy po 1 PKT między żywymi graczami.
* **Głos / Notes:** przyciski głosowania `JA / NEIN`, prywatny dziennik raportów wywiadu oraz własne notatki zapisywane lokalnie w przeglądarce.
* **Ekran wyeliminowanego gracza:** powiadomienie dźwiękowe/wibracyjne o śmierci, panel **Wsparcia zza grobu** oraz panel **Zakładów** (typowanie Hitlera i Faszystów).

---

## 4. Opcje konfiguracji (Ustawienia / QR / Sklep)

Dostęp do ustawień można zabezpieczyć **PIN-em hosta** (opcjonalnie przy zakładaniu pokoju).

### Parametry i reguły rozgrywki
* **Rozmiar planszy:** `5-6`, `7-8` lub `9-10` graczy.
* **Czas trwania faz:** konfigurowalny czas *Prac Domowych* (domyślnie 120 s) i *Dyskusji* (domyślnie 300 s).
* **Auto-bufor eliminacji:** losowe opóźnienie ogłoszenia tajnej eliminacji w zadanym przedziale (domyślnie 30–60 s).
* **Bazowy adres URL dla kodów QR:** ustawienie domeny lub lokalnego IP wpisywanego w kody QR.
* **Czas skanowania w Śladzie Faszysty:**
  * *Wyłączony* (tylko stacja),
  * *Przybliżony* (1. lub 2. połowa rundy — domyślne),
  * *Dokładny czas na zegarze*.
* **Przełączniki zasad (Włącz / Wyłącz):**
  * Automatyczna nowa runda po zakończeniu zegara Dyskusji.
  * Przelewy punktów (max 1 wysłany i 1 odebrany PKT/rundę, odblokowane od 2. rundy, tajne).
  * Limit zakupów (maksymalnie 1 przedmiot w Sklepie na rundę na gracza).
  * Swobodny wybór Faszystów + premia `+2 PKT` za powtórzenie tej samej stacji w kolejnej rundzie (interfejs na telefonie Faszysty jest zamaskowany, aby nie zdradzać roli przy podglądaniu).
  * Ukryta broń QR (1 losowa stacja zawiera jednorazową tajną eliminację; znalazca może jej użyć lub ją zniszczyć).
  * Ogłaszanie zniszczenia ukrytej broni w Dzienniku Publicznym.
  * Wsparcie zza grobu (wyeliminowani skanują przydzielone QR w Pracach Domowych; 2 skany = 1 PKT do przekazania żywemu graczowi).
  * Zakłady wyeliminowanych graczy na role.
  * Kapitał startowy (`+1 PKT` na początek gry dla każdego).
  * Wyrównanie dla Liberałów (`+1 PKT` dla każdego żywego Liberała po uchwaleniu ustawy faszystowskiej).
  * Ukrywanie opisów lokalizacji stacji (widoczny tylko numer stacji) — osobno dla Liberałów i dla Faszystów.

### Stacje QR i Sklep
* **Edytor stacji QR:** od `3` do `30` stacji, edycja nazw lokalizacji na żywo, automatyczny zapis tokenów w `localStorage`, generowanie nowych tokenów oraz gotowy arkusz do druku (`Ctrl+P`).
* **Edytor Sklepu Wpływów:** włączanie/wyłączanie każdego przedmiotu, edycja ceny (1–10 PKT) i wspólnej puli sztuk (0–10), generator **Losuj Sklep (zbalansowany)** oraz przywracanie ustawień domyślnych.

---

## 5. Katalog przedmiotów w Sklepie Wpływów

### Ogólne (dla wszystkich graczy)
* **Ślad Faszysty: Zawężenie** — 1 punktowana stacja Faszysty/Hitlera + 2 inne stacje (bez kolejności).
* **Ślad Faszysty: Opóźniony** — 1 dokładna punktowana stacja Faszysty/Hitlera z poprzedniej rundy.
* **Ślad Faszysty: Gorące Stacje** — do 3 ostatnich punktowanych stacji Faszystów/Hitlera z całej gry (losowa kolejność).
* **Tajny +1 Głos** — podwójna waga najbliższego głosu.
* **Blokada Głosu (Cenzura)** — anuluje głos wybranego gracza w najbliższym głosowaniu.
* **Tarcza Ochronna** — chroni wybranego gracza (lub siebie) przed tajną eliminacją w tej rundzie.
* **Sabotaż Stacji** — wyłącza wybraną stację QR do końca rundy.
* **Podsłuch Stacji** — ujawnia imię osoby skanującej wybraną stację w tej lub następnej rundzie.
* **Raport Aktywności** — lista żywych graczy bez żadnego skanu QR w poprzedniej rundzie.
* **Raport Kontrwywiadu** — lista kupionych przedmiotów i liczba przelewów w poprzedniej rundzie (bez imion).
* **Porównanie Frakcji** — sprawdza, czy 2 wybranych graczy należy do tej samej frakcji (raz na grę na gracza).
* **Skrócenie Debaty** — anonimowo ucina 2 minuty z zegara dyskusji.
* **Fałszywy Trop** — zwraca fałszywe dane w raportach wywiadu w tej rundzie.

### Wyłącznie dla Faszystów (i Hitlera)
* **Tajny Zamach** — zleca tajną eliminację wybranego gracza do bufora.
* **Zatarcie Śladów** — usuwa ostatni punktowany ślad Faszysty/Hitlera z historii.
* **Dezinformacja Wywiadu** — fałszuje raporty Śladu Faszysty kupione przez Liberałów w tej rundzie.
* **Przekupienie Wyborcy** — po cichu odwraca głos wybranego gracza (`JA <-> NEIN`).
* **Kontakt z Hitlerem** *(tylko zwykli Faszyści, plansze 7–10)* — wysyła Hitlerowi imię wspólnika.

---

## 6. Telemetria i eksport raportu (.JSON)

* **Panel `RAPORT PARTII I EKSPORT (.JSON)` na Ekranie Głównym:** działa bez zdradzania ról w trakcie gry.
* **Komentarz i ręczny wynik:** pole na notatkę ze stołu oraz opcjonalny wybór wyniku (np. gdy Hitler został wybrany Kanclerzem przy stole).
* **Zawartość pliku `.json`:** podsumowanie balansu per frakcja (`LIBERAL`, `FASCIST`, `HITLER`: punkty, skany, zakupy, przelewy), użyte ustawienia (bez PIN-u), oś czasu zdarzeń (`telemetryEvents`) oraz logi błędów JavaScript z laptopa i telefonów (`errorLogs`).
