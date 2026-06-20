# Rozmowa Senior — Soft Skills, Behavioral, Decyzje Techniczne

> Senior nie jest mierzony tylko przez wiedzę techniczną. Jest mierzony przez MYŚLENIE,
> KOMUNIKACJĘ i ODPOWIEDZIALNOŚĆ. Ten plik przygotowuje Cię na "miękką" część rozmowy.

---

## 1. WZORZEC STAR — Jak Odpowiadać

```
S — Situation   → Kontekst: jaki projekt, jaki team, jaki moment
T — Task        → Twoje zadanie / odpowiedzialność
A — Action      → Co KONKRETNIE zrobiłeś (nie "my", tylko "ja")
R — Result      → Mierzalny wynik + czego się nauczyłeś

Reguły:
✓ Mów "ja", nie "my"
✓ Podaj liczby (o 30% szybciej, 5 developerów, 3 miesiące)
✓ Zakończ wnioskiem ("nauczyłem się że...")
✓ Trzymaj się 2-3 minut na odpowiedź
```

> **Mechanizm:** STAR zmusza do konkretności. "Pracowałem nad projektem e-commerce" = nic. "Byłem lead frontendu 4-osobowego teamu przy migracji z AngularJS na React, która musiała być bezprzestojowa" = konkret. Rekruter ocenia: jak myślisz (Situation), co rozumiesz jako swoje zadanie (Task), jak działasz (Action), jak mierzysz sukces (Result).
> **Dlaczego liczby?** Liczby są weryfikowalne i niezapomniane. "Szybsze" vs "o 40% szybsze ładowanie (z 3s do 1.8s)" — drugie zostaje w pamięci rekrutera i pokazuje że MIERZYSZ.

---

## 2. 30 PYTAŃ Z MODELOWYMI ODPOWIEDZIAMI

---

### KATEGORIA A: Decyzje Techniczne

**Q: Jak wybierasz bibliotekę lub technologię do projektu?**

> **Model odpowiedzi:**
> "Oceniam kilka wymiarów: po pierwsze, czy rozwiązuje problem który mamy — nie szukam najmodniejszej technologii, ale właściwej. Po drugie, bundle size i performance impact. Po trzecie, aktywność maintainerów — sprawdzam liczbę open issues, częstotliwość commitów, datę ostatniego release. Po czwarte, compatibility z naszym stackiem. Po piąte, koszt migracji jeśli za rok okaże się że to zły wybór.
>
> Konkretny przykład: gdy wybierałem bibliotekę do zarządzania formularzami, porównałem Formik vs React Hook Form. RHF wygrał ze względu na brak controlled inputs (zero re-renderów podczas wpisywania), mniejszy bundle (8KB vs 15KB gzipped), i lepsza integracja z TypeScript. Zrobiłem też proof of concept — napisałem ten sam formularz w obu i zmierzyłem performance."

> **Mechanizm odpowiedzi:** Rekruter nie pyta "jakiej biblioteki użyłeś" — pyta "czy masz FRAMEWORK DECYZYJNY". Wymiary (problem, performance, maintainers, compatibility, koszt migracji) + proof of concept = data-driven decision. Pokazuje myślenie seniora, nie śledzenie trendów.

---

**Q: Jak podejmujesz decyzję: refactor czy przepisanie od nowa?**

> **Model odpowiedzi:**
> "Domyślnie refactor — przepisanie jest dużo droższe niż myślimy. Klasyczny błąd: developer myśli że rozumie jak zbudować to lepiej, ale nie docenia ukrytej wiedzy domenowej zakodowanej w starym kodzie.
>
> Przepisanie rozważam gdy: architektura jest fundamentalnie zepsuta i refactor jest droższy niż przepisanie, albo gdy zmieniamy technologię (np. JS → TS).
>
> W praktyce używam 'strangler fig' pattern: nowe funkcje piszę w nowym stylu, stary kod stopniowo zastępuję. W jednym projekcie przez 6 miesięcy migralizowaliśmy z class components na hooks + TypeScript, feature by feature, bez blokowania developmentu."

> **Mechanizm:** "Strangler fig" = nie zatrzymujesz wszystkiego i nie przepisujesz od zera. Jak roślina która owinęła się wokół drzewa i stopniowo je zastępuje. Kluczowe: "bez blokowania developmentu" — business musi działać dalej. To myślenie o kosztach i ryzyku, nie tylko techniczne.

---

**Q: Jak decydujesz między useState, useReducer, Context, a zewnętrznym state managerem?**

> **Model odpowiedzi:**
> "Zaczynam od najprostszego i dodaję złożoność tylko gdy jest potrzebna.
>
> useState — lokalny stan UI, niezależne wartości. useReducer — gdy mam powiązane wartości które zmieniają się razem, lub gdy logika aktualizacji jest złożona (jak maszyna stanów). Context — gdy dane potrzebne głęboko w drzewie i rzadko się zmieniają: auth, theme, locale. Zewnętrzny manager (Zustand) — gdy mam globalny stan który CZĘSTO się zmienia i Context powoduje za dużo re-renderów, albo gdy potrzebuję łatwego dostępu poza React tree (np. z interceptora axios).
>
> React Query — wszystko co pochodzi z serwera. To nie jest 'state' sensu stricto — to synchronizacja z server state."

> **Mechanizm:** "Zaczynam od najprostszego" = progressive complexity. To pokazuje że nie over-engineerujesz. "React Query — synchronizacja z server state, nie state" = rozumiesz fundamentalną różnicę. Rekruter ocenia czy wiesz KIEDY każde narzędzie jest właściwe, nie tylko czy znasz każde.

---

### KATEGORIA B: Praca Zespołowa

**Q: Jak onboardujesz nowego developera do projektu?**

> **Model odpowiedzi:**
> "Mam checklist którego przestrzegam. Dzień 1: konto i dostępy (git, Jira, Slack, VPN, środowiska) gotowe ZANIM developer przyjdzie — to podstawa szacunku dla jego czasu. Pierwsze 2 godziny: pair programming przy setup środowiska lokalnego — to moment kiedy wykrywam problemy w dokumentacji.
>
> Tydzień 1: zadania celowo małe — napraw buga, dodaj test, zmień tekst. Nie po to żeby go 'sprawdzać', tylko żeby przeszedł przez cały cycle: branch → PR → review → merge → deploy.
>
> Tydzień 2-3: zadania z rosnącą złożonością. Zawsze jestem dostępny na pytania. Principle: 'głupie pytania' to znak złej dokumentacji, nie słabości pytającego.
>
> Po miesiącu: retrospektywa — co było niejasne, co można ulepszyć w onboarding."

> **Mechanizm:** "Dostępy gotowe zanim developer przyjdzie" — konkretny przykład że rozumiesz cost of friction. "Pytania to znak złej dokumentacji" — empatia, nie ocenianie. "Przeszedł przez cały cycle" — rozumiesz że wiedza przez doświadczenie jest trwalsza. To demonstruje dojrzałość mentorską, ważną dla seniora.

---

**Q: Jak prowadzisz code review?**

> **Model odpowiedzi:**
> "Mam dwie role w review: szukam bugów i dzielę się wiedzą.
>
> Zaczynam od wysokiego poziomu: czy PR rozwiązuje właściwy problem? Czy jest za duży (> 400 linii to sign że trzeba podzielić)? Potem: czy są testy? Czy TypeScript typy są precyzyjne?
>
> W komentarzach jestem precyzyjny i wskazuję linię, nie całą funkcję. Staram się zrozumieć kontekst autora zanim ocenię. Piszę 'nit:' dla drobnych preferencji, 'suggestion:' dla ulepszeń, 'blocker:' dla rzeczy których nie można zmergować.
>
> Czego NIE robię: nie zwracam uwagi na styl (ESLint to ogarnia), nie piszę 'dlaczego to tak napisałeś' (bo to brzmi jak atak). Zamiast 'dlaczego X', piszę 'X może powodować Y w przypadku Z, rozważyłeś W?'"

> **Mechanizm:** "nit: / suggestion: / blocker:" — to triage. Autor wie które komentarze blokują merge a które są opcjonalne. Bez kategorii: author traci czas odpowiadając na wszystko. "X może powodować Y w Z, rozważyłeś W?" = edukacja + pytanie (nie osąd). Code review jako "transfer wiedzy" to wyróżnik seniora.

---

**Q: Co robisz gdy się nie zgadzasz z decyzją techniczną team leada?**

> **Model odpowiedzi:**
> "Pierwsza reakcja: założyć że mam niepełny kontekst. Pytam o powody, słucham.
>
> Jeśli po wysłuchaniu wciąż się nie zgadzam, prezentuję alternatywę z konkretami: 'Rozumiem podejście X, ale martwi mnie Y. Alternatywa Z rozwiązuje Y, z trade-off że W. Mogę zrobić proof of concept w 2 dni, żebyśmy mieli dane do decyzji?'
>
> Konkretna sytuacja: team lead chciał Redux do prostego projektu. Zaproponowałem Zustand, pokazałem że bundle jest 5x mniejszy, API prostsze, boilerplate zerowy. Team lead dał mi zielone światło na PoC. Po tygodniu zaczęliśmy migrować. Kluczem było nie mówienie 'Redux jest zły', a 'dla NASZEGO przypadku Zustand jest lepszy bo...'"

> **Mechanizm:** "Zakładam niepełny kontekst" — bezpieczny default. Prosi o info zamiast atakować. "PoC w 2 dni" — obniża ryzyko decyzji. "Dla NASZEGO przypadku" — nie ogólna ocena technologii, ale specific fit. To "collaborative disagreement" — zmiana decyzji przez dane, nie przez politykę.

---

### KATEGORIA C: Failure i Nauka

**Q: Opisz największy błąd techniczny który popełniłeś.**

> **Model odpowiedzi (wzorzec — dostosuj do swojej historii):**
> "Przy migracji bazy danych w projekcie X nie zauważyłem że migration script nie ma rollback. Deployment poszedł, okazało się że nowy schemat łamie edge case dla ~2% userów. Nie mogliśmy cofnąć bo rollback nie był napisany.
>
> Musieliśmy napisać hotfix pod presją, w środku nocy.
>
> Czego się nauczyłem: migration script bez rollback nie przechodzi review — dodałem to do naszego PR template. Teraz każda migracja ma 'migration up' i 'migration down'. Też nauczyłem się że deployment w piątek po 15:00 to zły pomysł."

> **Mechanizm:** Pytanie "opisz błąd" ma jeden jedyny cel: sprawdzić czy uczysz się na błędach i bierzesz odpowiedzialność. Niebezpieczne odpowiedzi: brak błędów (kłamstwo lub brak self-awareness) lub wina kogoś innego (brak odpowiedzialności). Dobra odpowiedź: konkretna sytuacja + co poszło nie tak + co zmieniłeś = growth mindset.

---

**Q: Jak zarządzasz technical debt?**

> **Model odpowiedzi:**
> "Technical debt jest normalny — zero debt oznacza zbyt wolny delivery. Problem to debt który nie jest widoczny ani zarządzany.
>
> W praktyce: trzymam listę 'debt items' z szacowanym kosztem (w dniach) i szacowanym kosztem NIE naprawienia (narasta). Regularne 'debt sprints' — 20% sprintu na debt. Zamiast sprzedawać to jako 'refactor' (biznes tego nie rozumie), sprzedaję jako 'zmniejszenie ryzyka' i 'przyspieszenie kolejnych featur'.
>
> Konkretny przykład: mieliśmy komponent z 1500 liniami który każdy bał się dotykać. Zaproponowałem podzielenie go na tydzień pracy. Argument biznesowy: 'za każdym razem gdy edytujemy ten komponent ryzykujemy regresję i tracimy 2-3 dni na debugging. Tydzień teraz = oszczędność miesiąca w ciągu roku.'"

> **Mechanizm:** "Nie mamy czasu na debt" to odpowiedź która nakręca spiralę. Senior rozumie że debt to "odsetki" — rośnie z czasem. "Koszt NIE naprawienia" to kluczowy argument dla biznesu. Przekształcenie "refactor" na "zmniejszenie ryzyka biznesowego" = business case. Rekruter chce zobaczyć że rozumiesz debt jako business problem, nie tylko techniczny.

---

**Q: Jak reagujesz gdy jesteś w tyle z zadaniem?**

> **Model odpowiedzi:**
> "Jak tylko widzę że nie zdążę, mówię WCZEŚNIEJ — nie w dniu deadline'u. Minimum dwa dni wcześniej, żeby team mógł zareagować.
>
> Komunikuję konkretnie: 'Oryginalnie szacowałem 3 dni, ale napotkałem X. Teraz potrzebuję 5 dni. Mogę dostarczyć wersję minimalną (bez feature Y) w 3 dni, lub pełną w 5.' Daję wybór.
>
> Czego nie robię: nie obiecuję że się wyrobię 'jakoś'. Nie przemilczam problemu. Przejrzystość kosztuje trochę 'twarzy' na chwilę, ale buduje zaufanie długoterminowe."

> **Mechanizm:** "Komunikuję WCZEŚNIEJ" = zarządzanie oczekiwaniami (expectation management). Dwa dni przed deadline = czas na reakcję. "Daję wybór" = szanujesz autonomię managera i przekazujesz mu dane do decyzji. Milczenie do ostatniej chwili = failure to communicate = jeden z największych anti-patterns dla seniora.

---

### KATEGORIA D: Myślenie Architektoniczne

**Q: Jak zaprojektowałbyś system notyfikacji w aplikacji React?**

> **Model odpowiedzi:**
> "Najpierw zadałbym pytania o wymagania: jaki typ notyfikacji (toasty w UI / email / push)? Jak długo żyją? Max na raz? Czy persystują po odświeżeniu?
>
> Dla in-app toastów: Context + useReducer (bo rzadko się zmienia, nie potrzeba Zustand). Portal do `document.body` (żeby overflow: hidden rodziców nie ukrywał). Auto-dismiss z configurowalnym timeoutem. Max N naraz (stack). Accessibility: role='alert' dla ważnych, role='status' dla info.
>
> Stack technologiczny: własna implementacja dla prostych przypadków. Biblioteka (react-hot-toast) dla bogatszych potrzeb.
>
> Dla real-time z serwera: WebSocket + React Query invalidateQueries przy każdej notyfikacji. Lub Server-Sent Events jeśli only one-way.
>
> Czy chcesz żebym napisał implementację na żywo?"

> **Mechanizm:** "Najpierw pytania o wymagania" — to klucz do projektowania. Bez wymagań: over-engineer lub under-engineer. Rekruter sprawdza czy zaczynasz od PROBLEMU (wymagania) a nie od ROZWIĄZANIA (technologii). "Czy chcesz żebym napisał implementację?" — inicjatywa + pokora = idealny balans.

---

**Q: Jak rozmawiasz z biznesem o decyzjach technicznych?**

> **Model odpowiedzi:**
> "Tłumaczę w kategoriach które rozumie: czas, pieniądze, ryzyko.
>
> Zamiast: 'Musimy przepisać to na TypeScript' →
> 'Bez TypeScript każda zmiana w tym module zajmuje 2 dni zamiast 0.5 bo debugging. Miesiąc pracy kosztuje X więcej. TypeScript wyeliminuje tę klasę bugów.'
>
> Zamiast: 'Potrzebujemy testy E2E' →
> 'Ostatni deployment złamał checkout flow na 4 godziny. Kosztowało nas Y w straconej sprzedaży. Testy E2E wykryłyby ten bug przed deploymentem.'
>
> Zawsze wiążę decyzję techniczną z konkretnym business outcome. Nigdy nie mówię 'bo tak się robi' lub 'bo clean code'."

> **Mechanizm:** Biznes myśli w kategoriach: $$$, czas, ryzyko. "TypeScript eliminuje klasę bugów" = mniej debugowania = szybszy development = niższy koszt. "Testy E2E" = ubezpieczenie od strat (konkretna kwota). Rekruter ocenia czy jesteś "business-aware developer" czy "technically brilliant but siloed".

---

### KATEGORIA E: Kontekst Biznesowy

**Q: Jak upewniasz się że Twoja implementacja spełnia potrzeby użytkownika?**

> **Model odpowiedzi:**
> "Zanim zacznę kodować, pytam 'dlaczego' zamiast 'co'. Ticket mówi 'dodaj pole X do formularza' — ja pytam 'jakie potrzeby użytkownika to rozwiązuje?'. Czasem okazuje się że lepszym rozwiązaniem jest autocompletowanie, nie pole.
>
> Jak mogę: testy user acceptance z prawdziwymi użytkownikami. Jeśli nie: sesja z product ownerem + personas. Feature flags: release do 5% użytkowników, zbierz feedback, potem rollout.
>
> Konkretny przykład: miałem zadanie 'dodaj sortowanie tabeli'. Zapytałem PM dlaczego. Okazało się że użytkownicy narzekali na znalezienie konkretnego rekordu. Zaproponowałem search zamiast sort — user potrzebował znaleźć rekord, nie posortować. Search był szybszy w implementacji i lepiej rozwiązał problem."

> **Mechanizm:** "Pytam dlaczego zamiast co" — to 5 Whys technika. Zadanie (ticket) = rozwiązanie proponowane przez PM. Prawdziwy problem jest głębiej. Senior developer jest "problem solver", nie "ticket executor". Rekruter sprawdza czy wnosisz wartość przez myślenie, nie tylko implementację.

---

**Q: Co to jest dla Ciebie 'dobry kod'?**

> **Model odpowiedzi:**
> "Dobry kod to taki który za rok możesz edytować bez strachu.
>
> Konkretnie: czytelny bez komentarzy (nazwy mówią co robią). Testowalny — modularny, bez tight coupling. Przewidywalny — nie robi nieoczekiwanych rzeczy. Usuwanie go jest proste — minimalne zależności.
>
> Ale też: dobry kod jest WYSTARCZAJĄCO dobry dla kontekstu. Jednorazowy skrypt nie potrzebuje pełnej architektury. Prototype ma inne standardy niż production code. Senior rozumie te trade-offy.
>
> Złoty standard: jeśli developer który nie zna projektu może zrozumieć co robi funkcja w 30 sekund — to dobry kod."

> **Mechanizm:** "Dobry kod to taki który za rok możesz edytować bez strachu" — temporal perspective. Kod jest czytany wielokrotnie, pisany raz. "Wystarczająco dobry dla kontekstu" — senior rozumie trade-offy, nie ma one-size-fits-all. Rekruter ocenia pragmatyzm vs puryzm. Zbyt purystyczna odpowiedź ("zawsze czyste, zawsze pełna architektura") = red flag.

---

**Q: Jak priorytujesz zadania gdy masz dużo do zrobienia?**

> **Model odpowiedzi:**
> "Używam prostej matrycy: impact × wysiłek. Zaczynam od high impact, low effort — szybkie wygrane.
>
> Przy konflikcie: pytam PM o business priority. Moja intuicja techniczna nie jest lepsza niż ich wiedza o potrzebach biznesu.
>
> Jedno czego nie robię: nie zaczynam od 'ciekawych' zadań technicznych. Priorytet = customer impact, nie personal interest.
>
> Komunikuję explicitly: 'Mam zadania A, B, C. Mogę zrobić A i B do piątku, C wchodzi w przyszły sprint. Jeśli C jest pilne, przesuniemy B.' Nie decyduję sam o priorytetach."

> **Mechanizm:** "Impact × wysiłek" = simple 2x2 matrix. High impact, low effort = "quick wins" → najpierw. "Nie decyduję sam o priorytetach" = respect dla domain knowledge PM. Niebezpieczne: zakładasz że znasz priorytet biznesowy bez pytania. Rekruter ocenia czy rozumiesz swoją rolę vs rolę PM.

---

### KATEGORIA F: Specyficzne dla Tej Roli

**Q: Co to jest Trunk-Based Development i jakie widzisz wyzwania?**

> **Model odpowiedzi:**
> "TBD = wszyscy commitują do jednej gałęzi (main) lub tworzą branche max na 1-2 dni. Efekt: ciągła integracja, bez długo żyjących feature branchy.
>
> Wyzwania które widzę:
> 1. Duże featury — rozwiązanie: feature flags. Kod deployowany, funkcja wyłączona. Stopniowy rollout.
> 2. Kultura CI — każdy commit musi budować się i przechodzić testy. Wymaga dobrego pipeline'u.
> 3. Komunikacja — team musi wiedzieć co inni robią, żeby nie kolidować.
> 4. Mniejsze PR — zmiana kultury. Developerzy przyzwyczajeni do dużych PR muszą 'myśleć inkrementalnie'.
>
> Zalety: brak merge hell, szybszy feedback, zawsze deployable main."

> **Mechanizm:** "Merge hell" = im dłużej branch żyje, tym więcej konfliktów przy merge. TBD wymusza: małe, częste commity → małe konflikty → szybka integracja → szybki feedback loop. Feature flags = "decouple deployment from release" — możesz deployować kod bez "releasowania" feature. To jest fundament CD (Continuous Delivery).

---

**Q: Jak testujesz swój kod? Jaka jest Twoja filozofia testowania?**

> **Model odpowiedzi:**
> "Testing Pyramid: dużo unit, mniej integration, najmniej E2E.
>
> Filozofia: testuję ZACHOWANIE, nie implementację. 'Użytkownik widzi listę userów' — nie 'komponent wywołuje fetchUsers przy mount'. Dzięki temu mogę refactorować swobodnie bez przepisywania testów.
>
> Praktycznie: Testing Library + Vitest dla komponentów (renderuję + symululuję interakcje). MSW dla mockowania API — mock na poziomie sieci, nie implementacji. React Query testuje się z prawdziwą QueryClient instance (nie mockami biblioteki).
>
> Czego nie testuję: implementacji internali komponentu, styled-components CSS-a.
>
> E2E (Selenium): krytyczne user flows — login, checkout, signup. Nie każdy klik. E2E są drogie w utrzymaniu — używam ich jak 'smoke tests' dla najważniejszych ścieżek."

> **Mechanizm:** "Testuję ZACHOWANIE, nie implementację" — to jest fundamentalna zasada Testing Library. `getByRole('button', { name: /submit/i })` = zachowanie (user widzi button). `wrapper.find('SubmitButton')` = implementacja (zmiana nazwy komponentu = naprawiony test). "MSW na poziomie sieci" = Twój kod wywołuje prawdziwe fetch → MSW przechwytuje → test jest maksymalnie realistyczny.

---

## 3. PYTANIA KTÓRE TY POWINIENEŚ ZADAĆ

```
TECHNICZNE:
"Jak wygląda Wasz current stack? Co planujecie zmienić?"
"Jak wygląda typowy sprint? Ile czasu na dług techniczny?"
"Jak wygląda process code review? Średni czas na review?"
"Jakie są największe problemy techniczne które teraz rozwiązujecie?"
"Jak wygląda monitoring produkcji? Jak dowiadujecie się o bugach?"

TEAM:
"Jak wygląda struktura zespołu? Kto jest moim bezpośrednim przełożonym?"
"Jak onboardujecie nowych developerów?"
"Jak często robicie retrospektywy?"

PRODUKT:
"Jak wygląda dostęp developerów do user research?"
"Jak priorityzujecie backlog?"
"Jak wygląda release process?"

RED FLAGS (pytania które odsłaniają problemy):
"Kiedy był ostatni deployment na produkcję?"
→ Odpowiedź "dawno" = zły CI/CD

"Jak radzicie sobie z technical debt?"
→ "Nie mamy czasu" = accumulation bez planu

"Jak wygląda on-call? Czy jest płatny?"
→ Brak odpowiedzi = niejasna polityka
```

---

## 4. BŁĘDY KTÓRE ELIMINUJĄ KANDYDATA

```
❌ "Nie wiem" bez "ale..." — zawsze pokaż jak szukasz wiedzy
❌ Krytykowanie poprzedniego pracodawcy — zawsze neutralnie
❌ "Robiłem to razem z teamem" — na "co TY zrobiłeś?" mów tylko o sobie
❌ Brak pytań na koniec — sygnał braku zainteresowania
❌ Mówienie o technologiach których nie używałeś jak o własnym doświadczeniu
❌ Przesadne pewność siebie bez dowodów — "mam 6 lat doświadczenia" → POKAŻ co robisz
❌ Ignorowanie business context — "czy to spełnia potrzeby użytkownika?"
❌ Myślenie o roli jako "implementator ticketów" zamiast "problem solver"
```

---

## 5. OPENING I CLOSING — Jak Zacząć i Zakończyć

### Prezentacja (pierwsze 2-3 minuty)

```
Struktura:
1. Kim jesteś zawodowo (1 zdanie)
2. Gdzie pracowałeś i co budowałeś (2-3 zdania — najważniejsze)
3. Twoja specjalizacja / mocne strony (1-2 zdania)
4. Dlaczego ta rola/firma Cię interesuje (1 zdanie — przygotuj to!)

Przykład:
"Jestem senior frontend developerem z 7 latami doświadczenia,
przez ostatnie 3 lata pracowałem w [Firma X] gdzie budowałem
platformę e-commerce obsługującą 500k użytkowników dziennie —
głównie React, TypeScript i pełna własność nad architekturą frontendową.
Specjalizuję się w optymalizacji wydajności i tworzeniu komponentów
które skalują się z teamem. Wasza rola mnie interesuje bo widzę
w ogłoszeniu Trunk-Based Development — to podejście które
stosuję i cenię, a chcę rozwinąć je w praktyce w większym produkcie."
```

### Zamknięcie rozmowy

```
"Czy jest coś w moim profilu co Was niepokoi i mogę rozwiać?"
→ Otwiera przestrzeń na obiekcje które możesz zaadresować

"Co są następne kroki w Waszym procesie?"
→ Pokazuje zainteresowanie i daje timing

"Bardzo Wam dziękuję za rozmowę — to był świetny insight
w Wasz stack i kulturę. Mam nadzieję że będę mógł kontrybuować."
→ Ciepłe, konkretne zamknięcie
```

---

## SZYBKA ŚCIĄGA — Soft Skills

```
STAR         → Situation, Task, Action (ja!), Result + nauka
Decyzje      → context → dane → trade-offy → rekomendacja → PoC
Tech debt    → widoczny, mierzony, sprzedawany jako ryzyko biznesowe
Code review  → 'nit:', 'suggestion:', 'blocker:' — precyzyjny, szanujący
Opóźnienie   → komunikuj 2+ dni wcześniej, daj opcje
Disagree     → słuchaj → alternatywa z konkretami → PoC jeśli możliwe
Biznes       → impact (czas/pieniądze/ryzyko) — nie "clean code"
User needs   → pytaj "dlaczego" przed "co"; feature flags; metrics
Testy        → zachowanie nie implementacja; MSW; TestingLibrary
TBD          → feature flags dla dużych featur; CI obowiązkowy
Zamknięcie   → "co niepokoi?" + "następne kroki?" + podziękowanie
```
