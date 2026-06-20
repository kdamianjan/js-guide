# Mechanizmy i "Dlaczego" — Mental Models

> Ten plik to FUNDAMENT rozumienia. Odpowiedź "co" daje 5/10. Odpowiedź "dlaczego" daje 10/10.
> Każde wyjaśnienie ma: MECHANIZM → DLACZEGO → KONSEKWENCJA → PRZYKŁAD

---

## 1. DLACZEGO React re-renderuje?

### Mechanizm
```
React = funkcja: (state, props) → UI
Gdy state lub props się zmienia → React WYWOŁUJE funkcję od nowa
→ Dostaje nowy "snapshot" UI
→ Porównuje z poprzednim (reconciliation)
→ Aplikuje minimalne zmiany do DOM
```

### Dlaczego tak (a nie śledzenie każdej właściwości)?
```
Śledzenie każdej właściwości (jak Vue/MobX) = złożoność + overhead
React: "mów mi kiedy coś się zmieniło, sam się przeliczę"
Prostsze, deterministyczne, łatwiejsze do debugowania
Koszt: czasem za dużo re-renderów → stąd React.memo, useMemo
```

### Konsekwencja
```tsx
// Każde wywołanie setState → nowy render → nowy snapshot
// Dlatego console.log po setState pokazuje STARE wartości:
const [count, setCount] = useState(0);
setCount(5);
console.log(count); // 0 ← stare value! Nowy render jest "w przyszłości"
```

---

## 2. DLACZEGO useState jest "asynchroniczny"?

### Mechanizm
```
setCount(5) NIE aktualizuje wartości natychmiast.
Zamiast tego: dodaje update do kolejki ("schedule an update")
React zbiera WSZYSTKIE sety z jednego event handlera
Wykonuje je razem (batching) → JEDEN re-render
```

### Dlaczego batching?
```
Bez batching: 3x setCount → 3 re-rendery → 3x obliczenia VDOM → 3x DOM update
Z batching: 3x setCount → 1 re-render → lepszy performance

React 17: batch tylko w event handlerach (onClick, onChange...)
React 18: batch WSZĘDZIE (setTimeout, fetch, addEventListener) ← AUTOMATIC BATCHING
```

### Konsekwencja
```tsx
// React 18 — nawet setTimeout jest batched
setTimeout(() => {
  setCount(c => c + 1); // nie renderuje jeszcze
  setFlag(f => !f);     // nie renderuje jeszcze
  // ← tu React wykona 1 render
}, 0);

// Gdy chcesz wymusić natychmiastowy render:
import { flushSync } from 'react-dom';
flushSync(() => setCount(5)); // Natychmiastowy render — UNIKAJ
// (przydatne np. do mierzenia DOM po setState)
```

---

## 3. DLACZEGO stale closure jest problemem?

### Mechanizm
```
JavaScript closure: funkcja "zamraża" wartości zmiennych
z momentu swojego TWORZENIA.

useState zwraca zmienną z AKTUALNEGO renderu.
Ale callback (useEffect, setTimeout, event handler) jest tworzony
w konkretnym renderze i "pamięta" wartości z TAMTEGO renderu.
```

### Dlaczego to "stale" (przestarzałe)?
```
Wyobraź sobie: render #1 z count=0.
useEffect tworzy funkcję z count=0 (closure).
Kliknięcia → count=1, count=2 (nowe rendery).
Ale timer z render #1 wciąż ma count=0 w closure!
```

### Jak rozpoznać problem?
```tsx
// Sygnały stale closure:
// 1. Wartość nie aktualizuje się mimo zmian state
// 2. console.log pokazuje starą wartość
// 3. ESLint: "React Hook useEffect has a missing dependency"

// Rozwiązania:
// A) Dodaj do deps tablicy
useEffect(() => {
  console.log(count); // świeże przy każdym wywołaniu
}, [count]);

// B) Functional update (nie potrzebujesz wartości w closure)
setCount(prev => prev + 1); // prev zawsze aktualne

// C) useRef (mutuj bez tworzenia closure)
const countRef = useRef(count);
useEffect(() => { countRef.current = count; });
```

---

## 4. DLACZEGO useEffect deps array działa tak jak działa?

### Mechanizm
```
useEffect(fn, deps):
- Po KAŻDYM renderze React porównuje deps z poprzednimi deps
- Porównanie: Object.is() (jak ===, ale NaN === NaN i -0 !== +0)
- Jeśli którakolwiek deps się zmieniła → wywołaj fn ponownie
- Brak tablicy → wywołaj przy każdym renderze
- Pusta tablica → wywołaj tylko raz (przy mount)
```

### Dlaczego Object.is(), a nie deep equal?
```
Deep equal jest KOSZTOWNY dla dużych obiektów.
Object.is() jest O(1) — zawsze.
Konsekwencja: {} !== {} (różne referencje) nawet jeśli zawartość ta sama.
Dlatego obiekty/tablice w deps = potencjalny infinite loop.
```

### Konsekwencja — najczęstsze błędy
```tsx
// ❌ Obiekt tworzony przy każdym renderze → nowa referencja → infinite loop
function Component({ userId }) {
  const options = { headers: { Authorization: 'Bearer ...' } }; // nowy obiekt co render!

  useEffect(() => {
    fetch(`/api/${userId}`, options);
  }, [userId, options]); // options zawsze "nowe" → infinite loop
}

// ✅ Naprawienie: przenieś do środka lub useMemo
useEffect(() => {
  const options = { headers: { Authorization: 'Bearer ...' } }; // wewnątrz = OK
  fetch(`/api/${userId}`, options);
}, [userId]);
```

---

## 5. DLACZEGO useEffect cleanup działa kiedy działa?

### Mechanizm
```
Timeline cleanup:

Mount:   [] → wywołaj effect A
Update:  ← cleanup A → wywołaj effect B  
Update:  ← cleanup B → wywołaj effect C
Unmount: ← cleanup C
```

### Dlaczego cleanup PRZED nowym effectem?
```
Gdyby cleanup był PO nowym effectcie:
  - Stara subskrypcja żyje przez chwilę razem z nową
  - Race condition: obie reagują na te same eventy
  - Podwójne callbacki, wycieki

Cleanup przed = gwarancja: tylko jeden effect działa naraz
```

### Praktyczna konsekwencja
```tsx
useEffect(() => {
  // Przy każdej zmianie userId:
  const subscription = subscribeToUser(userId); // 1. Nowa subskrypcja

  return () => {
    subscription.unsubscribe(); // 0. Stara usunięta PRZED nową
    // Kolejność: cleanup(old) → effect(new) — nigdy obie na raz
  };
}, [userId]);
```

---

## 6. DLACZEGO React.memo używa shallow comparison?

### Mechanizm
```
React.memo(Component) opakowuje komponent.
Przed każdym re-renderem sprawdza: czy props się zmieniły?
Shallow comparison: dla każdego klucza props porównuje wartość przez Object.is()
Jeśli wszystkie klucze === → POMIŃ render
```

### Dlaczego shallow, nie deep?
```
Deep comparison = rekurencja przez cały obiekt = O(n) złożoność
Dla dużych drzew danych może być WOLNIEJSZE niż sam re-render!

Shallow = O(k) gdzie k = liczba kluczy props = zawsze szybkie

Konsekwencja: obiekty i funkcje jako props ŁAMIĄ memoizację
```

### Dlaczego funkcja jako prop psuje React.memo?
```tsx
// KAŻDY render Parent tworzy NOWĄ referencję do funkcji
function Parent() {
  const handleClick = () => console.log('click'); // nowa funkcja co render!

  return <MemoChild onClick={handleClick} />;
  // MemoChild dostaje INNĄ referencję co render → re-render!
}

// ✅ useCallback = ta sama referencja = shallow comparison przechodzi
const handleClick = useCallback(() => console.log('click'), []);
```

---

## 7. DLACZEGO useMemo i useCallback to różne hooki?

### Mechanizm
```
Oba memoizują — ale CO memoizują:

useMemo:      zapamiętuje WYNIK funkcji (wartość)
useCallback:  zapamiętuje SAMĄ funkcję (referencję)

useCallback(fn, deps) === useMemo(() => fn, deps)
To syntaktyczny cukier — w środku to to samo!
```

### Dlaczego osobne API?
```
Czytelność i intencja:
  useMemo    → "chcę memoizować wartość (wynik kalkulacji)"
  useCallback → "chcę memoizować funkcję (do przekazania jako prop)"

Mentalna heurystyka:
  Używasz wynik (data, list, object) → useMemo
  Przekazujesz jako prop lub używasz w deps → useCallback
```

### Kiedy NIE używać (ważne!)
```tsx
// ❌ Premature optimization — memoizacja ma swój koszt!
// React musi: zapisać poprzednią wartość, porównać deps, zdecydować

// NIE memoizuj gdy:
const doubled = useMemo(() => count * 2, [count]); // ← bezsens! * 2 jest O(1)
const simple = useMemo(() => items.map(i => i.name), [items]); // ← 10 items? Bezsens

// Memoizuj gdy:
const sorted = useMemo(
  () => [...items].sort(complexSortFn), // O(n log n) — warto
  [items]
);

// Zasada: profiluj PRZED memoizacją. React DevTools Profiler → sprawdź co jest wolne
```

---

## 8. DLACZEGO React Query ma staleTime = 0 domyślnie?

### Mechanizm
```
staleTime = jak długo React Query UWAŻA dane za "świeże"
Podczas "świeżości": brak automatycznego refetchu nawet jeśli:
  - Okno odzyska focus
  - Komponent odmontuje/zamontuje się
  - Minie refetchInterval

Po staleTime dane stają się "stale" (przestarzałe) i React Query
refetchuje przy następnej okazji.
```

### Dlaczego domyślnie 0 (od razu stale)?
```
Założenie konserwatywne: "nie wiem kiedy dane na serwerze się zmieniają"
0 = "zawsze zakładam że dane mogą być nieaktualne"
→ refetch przy każdym: focus okna, mount komponentu, reconnect

To BEZPIECZNE domyślnie (zawsze świeże dane) ale może być zbyt agresywne.
Dla stabilnych danych (katalog produktów, dane konfiguracyjne) ustaw:
staleTime: 1000 * 60 * 5 // 5 minut — nie refetchuj przez 5 min
```

### Konsekwencja — dlaczego isFetching ≠ isLoading?
```
isLoading = "brak danych w cache + trwa fetch" (pierwszy raz)
isFetching = "trwa jakikolwiek fetch" (background update też!)

Przy staleTime: 0:
1. Wchodzisz na stronę → isLoading=true → fetch → dane w cache
2. Przełączasz zakładkę i wracasz → dane STALE → refetch w tle
3. isFetching=true (background), isLoading=false (cache ma dane)
4. Użytkownik widzi stare dane + subtelny spinner → nowe dane
```

---

## 9. DLACZEGO cancelQueries PRZED optimistic update?

### Mechanizm
```
Problem bez cancelQueries:

t=0: Klikasz "Mark as done" → optimistic update (todo.done=true w cache)
t=0: Wysyłasz PATCH /todos/1 { done: true }
t=0: W tle React Query robi BACKGROUND REFETCH GET /todos (bo stale!)
t=1: Background fetch kończy się → nadpisuje cache STARYMI danymi
     todo.done=false ← optimistic update ZNISZCZONY przez background fetch
t=2: Mutacja kończy się → invalidateQueries → kolejny GET
```

### Dlaczego cancelQueries naprawia to?
```tsx
onMutate: async ({ id, done }) => {
  // Zatrzymaj wszystkie in-flight queries dla tego klucza
  await queryClient.cancelQueries({ queryKey: ['todos'] });
  // TERAZ możemy bezpiecznie zaktualizować cache
  queryClient.setQueryData(['todos'], ...);
}
// Sekwencja: cancel in-flight → optimistic update → mutacja → invalidate → fresh fetch
```

---

## 10. DLACZEGO TypeScript używa structural typing (duck typing)?

### Mechanizm
```
Nominal typing (Java, C#):
  Typ X ≠ Typ Y nawet jeśli mają IDENTYCZNE pola
  Musi być explicit "implements" lub "extends"

Structural typing (TypeScript):
  Typ X = Typ Y jeśli mają IDENTYCZNY kształt (shape)
  "If it walks like a duck and quacks like a duck, it's a duck"
```

### Dlaczego TypeScript wybrał structural?
```
TypeScript = JavaScript + typy
JavaScript jest dynamicznie typowany + duck typing jest w jego DNA
Structural typing = naturalny dla JS ekosystemu
Kompatybilność z istniejącymi bibliotekami JS bez refactoringu
```

### Konsekwencja — zaskakujące zachowania
```tsx
interface Point2D { x: number; y: number }
interface Point3D { x: number; y: number; z: number }

// Point3D "extends" Point2D structuralnie (ma wszystkie pola Point2D + więcej)
function distance(p: Point2D) { return Math.sqrt(p.x**2 + p.y**2) }

const p3d: Point3D = { x: 1, y: 2, z: 3 };
distance(p3d); // ✓ — TypeScript OK! p3d "spełnia" interfejs Point2D

// ALE — object literal checking (excess property check)
distance({ x: 1, y: 2, z: 3 }); // ❌ Error! Literal z nadmiarowym polem
// Dlaczego? "Excess property check" tylko dla literałów — sprawdza czy nie masz literówek
```

---

## 11. DLACZEGO `never` jest tym czym jest?

### Mechanizm
```
never = pusta unia = typ bez żadnych wartości
(Mathmatycznie: pusta zbiór)

never extends wszystko (bo z pustego zbioru wynika wszystko)
Nic nie extends never (do pustego zbioru nic nie wchodzi)
```

### Dlaczego `string & number = never`?
```
string & number = "wartość która jest jednocześnie string i number"
Taka wartość NIE ISTNIEJE → pusta zbiór → never
```

### Praktyczne użycia `never`
```tsx
// 1. Exhaustive check (sprawdź czy obsłużyłeś wszystkie przypadki)
type Shape = 'circle' | 'square';
function area(s: Shape) {
  switch(s) {
    case 'circle': return Math.PI;
    case 'square': return 1;
    default:
      const _check: never = s; // ← Error gdy dodasz nowy Shape bez obsługi
  }
}

// 2. Filtrowanie z conditional types
type NonNullable<T> = T extends null | undefined ? never : T;
// "never" w union jest pomijane:
type X = string | never; // = string (never znika)

// 3. Funkcja nigdy nie zwraca
function throwError(msg: string): never {
  throw new Error(msg);
}
```

---

## 12. DLACZEGO `unknown` jest lepsze niż `any`?

### Mechanizm
```
any    = "wyłącz TypeScript" — możesz robić COKOLWIEK, brak sprawdzania
unknown = "wiem że coś tu jest, ale nie wiem co" — WYMAGA narrowing

any: operacje bez sprawdzania
unknown: sprawdź typ ZANIM użyjesz
```

### Dlaczego to ważne przy error handling?
```tsx
// ❌ any — TypeScript ci ufał bezgranicznie
catch (error: any) {
  console.log(error.message.toUpperCase()); // OK dla TS, ale co jeśli error to string?
}

// ✅ unknown — wymusza obsługę różnych typów error
catch (error: unknown) {
  if (error instanceof Error) {
    console.log(error.message); // OK — TS wie że Error ma .message
  } else if (typeof error === 'string') {
    console.log(error);
  } else {
    console.log('Unknown error occurred');
  }
}
```

---

## 13. DLACZEGO reconciliation używa kluczy?

### Mechanizm
```
Bez kluczy React porównuje elementy POZYCJĄ:
  [A, B, C] → [B, C] usunięto A
  React: "pozycja 0: A→B (update), pozycja 1: B→C (update), pozycja 2: C→null (delete)"
  3 operacje! A React NISZCZYŁ I TWORZYŁ komponenty zamiast je usunąć

Z kluczami React śledzi TOŻSAMOŚĆ elementu:
  A:key1, B:key2, C:key3 → B:key2, C:key3
  React: "key1 (A) zniknął — unmount. key2 (B) → pozycja 0, key3 (C) → pozycja 1"
  1 operacja! Props zaktualizowane, state zachowany
```

### Dlaczego `key={index}` jest problemem?
```tsx
// items = ['A', 'B', 'C']
// Render: <li key=0>A</li> <li key=1>B</li> <li key=2>C</li>

// Usuń 'A' z początku listy
// items = ['B', 'C']
// Render: <li key=0>B</li> <li key=1>C</li>

// React widzi: key=0 → był A, teraz B → UPDATE (nie unmount/mount!)
// Jeśli <li> ma swój state (np. isExpanded): stan "A" przechodzi do "B"!
// Bo React myśli że to TEN SAM komponent (key=0) tylko ze zmienionymi props

// Stąd: key powinien być stable unique id z danych (nie index)
```

### Kiedy key poza listą?
```tsx
// Wymuś reset state gdy props się zmienia
<UserProfile key={userId} userId={userId} />
// Zmiana userId → zmiana key → React unmountuje stary, mountuje nowy
// Zeruje CAŁY state komponentu — eleganckie zamiast ręcznego resetu
```

---

## 14. DLACZEGO Context re-renderuje WSZYSTKICH konsumentów?

### Mechanizm
```
Context.Provider ma wartość (value prop).
Gdy value się zmienia (Object.is()) → WSZYSCY useContext konsumenci re-renderują.
Bez względu na to czy używają ZMIENIONEJ części wartości.

Przykład:
value={{ user, cart, theme }}
Zmiana cart → user i theme konsumenci też re-renderują!
```

### Dlaczego React tak to robi?
```
Context to "broadcast channel" — jedna zmiana → wszyscy subskrybenci.
Nie ma wbudowanego "subscribed field" systemu jak w Zustand/Redux (selector).
React nie wie które komponenty używają której części context — zakłada worst case.
```

### Jak temu zapobiec?
```tsx
// Rozwiązanie 1: Podziel context
const UserContext = createContext(null);
const CartContext = createContext(null);
// Zmiana cart → tylko CartContext konsumenci re-renderują

// Rozwiązanie 2: useMemo dla wartości
const value = useMemo(() => ({ user, cart }), [user, cart]);
// Ale to nie pomaga gdy user LUB cart się zmienia — nadal re-render

// Rozwiązanie 3: Context selector (biblioteka use-context-selector)
// Lub: Zustand/Jotai dla często zmieniającego się stanu

// Zasada: Context = dla rzadko zmieniających się danych (auth, theme, locale)
```

---

## 15. DLACZEGO Fiber zmienił React?

### Problem z poprzednim silnikiem
```
Stary "Stack Reconciler" (pre-v16):
- Synchroniczny — zaczął = musi skończyć
- Nie można przerywać
- Długie drzewo (10k elementów) → "freeze" UI na setki ms
- Animacje się zacinają, input laguje
```

### Co to jest Fiber?
```
Fiber = reimplementacja core React jako "linked list" węzłów
Każdy komponent = jeden Fiber node
Węzły wskazują na: parent, child, sibling

Kluczowa właściwość: PRACĘ MOŻNA PODZIELIĆ NA KAWAŁKI
React przetwarza Fibery w małych "jednostkach pracy"
Między jednostkami: sprawdź czy przeglądarka ma coś do zrobienia
Jeśli tak: przerwij React i oddaj kontrolę przeglądarce
```

### Dlaczego to ważne praktycznie?
```tsx
// useTransition — bezpośredni rezultat Fiber możliwości
const [isPending, startTransition] = useTransition();
startTransition(() => {
  // To jest "nieurgentna" aktualizacja
  // React może przerwać rendering jeśli pojawi się pilniejsze zadanie
  setHeavyFilter(newFilter);
});

// Bez Fiber: setHeavyFilter → blokuje UI przez 200ms → input nie odpowiada
// Z Fiber: setHeavyFilter → React przetwarza w kawałkach → input zawsze odpowiada
```

---

## 16. DLACZEGO Server Components?

### Problem który rozwiązują
```
Klasyczny React SPA:
1. Przeglądarka pobiera bundle JS (np. 2MB)
2. React bootstrapuje się
3. Komponenty wywołują fetch()
4. Dane przychodzą
5. UI renderuje
Problem: ogromna ilość JS pobrana/przetworzona przez klienta
```

### Server Components mechanizm
```
Server Component renderuje się NA SERWERZE (Node.js, nie przeglądarka)
→ Wynik: serializowany "React tree" (nie HTML, nie pełny JS)
→ Klient dostaje minimalny JS + dane już wbudowane

Korzyści:
- Bezpośredni dostęp DB / file system (bez API!)
- Zero JS dla komponentu na kliencie (!)
- Duże biblioteki (markdown parser, date-fns) nie trafiają do bundle
- Lepszy DX: async/await bezpośrednio w komponencie
```

### Kiedy Server Component, kiedy Client Component?
```
Server Component (domyślny):
  ✓ Fetch data
  ✓ Dostęp do backend resources
  ✓ Ukrywanie wrażliwych danych (API keys)
  ✗ Event handlers (onClick, onChange)
  ✗ useState, useEffect
  ✗ Browser APIs (localStorage, window)

Client Component ('use client'):
  ✓ Interaktywność
  ✓ useState, useEffect
  ✓ Browser APIs
```

---

## 17. DLACZEGO TypeScript infer działa?

### Mechanizm
```
infer T = "wyodrębnij i nazwij typ z tego miejsca"
Działa TYLKO wewnątrz conditional type (extends)

T extends Promise<infer U>
→ "Jeśli T jest typem Promise, wyodrębnij typ U (co jest wewnątrz Promise)"
→ Jeśli T = Promise<string> → U = string
→ Jeśli T = string (nie Promise) → warunek false, else branch
```

### Dlaczego to jest potężne?
```tsx
// Bez infer: musiałbyś ręcznie pisać typy
// Z infer: TypeScript automatycznie "wypakowuje" zagnieżdżone typy

// Przykłady myślenia o infer:
type UnwrapArray<T> = T extends Array<infer Item> ? Item : T;
// "Jeśli T jest tablicą CZEGOŚ, to to coś nazywamy Item"
type X = UnwrapArray<string[]>;  // string
type Y = UnwrapArray<number>;    // number (nie jest tablicą → itself)

type PromiseReturn<T extends (...args: any) => any> =
  T extends (...args: any) => Promise<infer R> ? R : never;
// "Jeśli funkcja T zwraca Promise<CZEGOŚ>, to to coś nazywamy R"
type ApiResult = PromiseReturn<typeof fetchUser>; // User (nie Promise<User>!)
```

---

## 18. DLACZEGO useReducer zamiast useState?

### Mechanizm
```
useState: prosty state, bezpośrednia zmiana wartości
useReducer: state + akcje + reducer (pure function)

Reducer: (currentState, action) → newState
Akcja = "co się stało" (zdarzenie, nie "jak zmień state")
```

### Dlaczego pattern akcja zamiast bezpośredniej zmiany?
```
useState: "zmień status na loading, data na null, error na null"
  → 3 settery, ryzyko niespójności (aktualizujesz tylko 2 z 3)

useReducer: "dispatch({ type: 'FETCH_START' })"
  → Reducer ATOMOWO aktualizuje CAŁY stan na raz
  → Niemożliwa niespójna kombinacja (np. status=success + data=null)

Jak maszyna stanów:
  IDLE → FETCH_START → LOADING → FETCH_SUCCESS → SUCCESS
                              → FETCH_ERROR → ERROR
```

### Kiedy wybierać co?
```
useState:
  - Prosta, niezależna wartość (boolean, string, number)
  - Jeden setter, prosta logika

useReducer:
  - Powiązane stany (status + data + error)
  - Kilka akcji modyfikujących ten sam state
  - Logika następnego stanu jest złożona
  - Chcesz testować logikę (reducer to czysta funkcja!)
  - "Jeśli wygląda jak maszyna stanów → useReducer"
```

---

## 19. DLACZEGO React Hook Form jest szybszy niż controlled inputs?

### Mechanizm
```
Controlled input: każde wciśnięcie klawisza → onChange → setState → re-render
  100 znaków → 100 re-renderów

React Hook Form: używa uncontrolled inputs + ref
  Wpisywanie nie wywołuje re-renderów!
  React HF bezpośrednio czyta wartości z DOM przez ref

Re-render następuje TYLKO przy:
  - submit (handleSubmit)
  - błędach walidacji (gdy mode: 'onChange')
  - watch() (tylko gdy używasz)
```

### Konsekwencja
```tsx
// Controlled (React way): re-render przy każdym wciśnięciu
const [name, setName] = useState('');
<input value={name} onChange={e => setName(e.target.value)} />

// React Hook Form: brak re-renderów podczas pisania
const { register } = useForm();
<input {...register('name')} />
// register zwraca: { ref, name, onChange, onBlur }
// onChange: tylko walidacja + ewentualny błąd, NIE setState

// Różnica: formularz z 20 polami controlled = 20 re-renderów co wciśnięcie
// RHF: 0 re-renderów (chyba że watch() lub błędy)
```

---

## 20. DLACZEGO Virtual DOM jest szybszy niż bezpośrednia manipulacja DOM?

### Ważna korekta: Virtual DOM NIE jest zawsze szybszy od DOM!
```
Popularny mit: "Virtual DOM = szybkie apps"
Prawda: "Virtual DOM = przewidywalny DX bez ręcznej optymalizacji"

Virtual DOM jest WOLNIEJSZY niż optymalnie napisane bezpośrednie DOM manipulacje.
Ale jest SZYBSZY niż naiwne "render all on every change" (innerHTML = ...)

React jest szybki bo:
1. Batch updates (jeden DOM update zamiast wielu)
2. Minimalne diff (zmień TYLKO co się zmieniło)
3. Zwalnia developera z micro-optymalizacji

Svelte, Solid.js: "compile-time" frameworki — generują bezpośrednie DOM calls
→ Szybsze niż React (brak VDOM overhead) ale inny trade-off
```

### Kiedy Virtual DOM jest wąskim gardłem?
```
- Listy z tysiącami elementów → użyj wirtualizacji (react-window)
- Animacje frame-by-frame → użyj CSS animations lub requestAnimationFrame
- Częste, drobne update'y → useTransition lub useDeferredValue
```

---

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

## 21. 🆕 DLACZEGO `0.1 + 0.2 !== 0.3`? (IEEE 754)

### Mechanizm
```
JavaScript trzyma WSZYSTKIE liczby jako 64-bit floating point (IEEE 754 double).
Liczby zmiennoprzecinkowe są zapisane jako: znak × mantysa × 2^exponent (baza 2).

0.1 w systemie binarnym = 0.0001100110011001100... (NIESKOŃCZONY ułamek okresowy)
0.2 = 0.001100110011...  (też nieskończony)
Tak jak 1/3 = 0.3333... w dziesiętnym — nie da się zapisać dokładnie skończoną liczbą cyfr.

Komputer obcina mantysę do 52 bitów → zaokrąglenie → drobny błąd.
0.1 + 0.2 = 0.30000000000000004 (błąd ~ 1e-17)
```

### Dlaczego baza 2 nie umie zapisać 0.1?
```
Ułamek a/b ma skończoną reprezentację w bazie B
TYLKO gdy mianownik (po skróceniu) dzieli potęgę B.

Baza 10: 0.1 = 1/10 → 10 dzieli 10^1 → skończone ✓
Baza 2:  0.1 = 1/10 = 1/(2·5) → 5 NIE dzieli żadnej potęgi 2 → nieskończone ✗

To samo dla 0.2, 0.3. Ale 0.5 = 1/2 → skończone w bazie 2 → 0.5 + 0.5 === 1 dokładnie.
```

### Konsekwencja i jak naprawić
```javascript
0.1 + 0.2 === 0.3;              // false!
0.1 + 0.2;                      // 0.30000000000000004

// ✅ Porównanie z epsilonem (tolerancja)
Math.abs((0.1 + 0.2) - 0.3) < Number.EPSILON; // true
// Number.EPSILON = 2.22e-16 = najmniejsza różnica między 1 a następną liczbą

// ✅ Zaokrąglenie do N miejsc
(0.1 + 0.2).toFixed(2);        // "0.30" (string!)
Math.round((0.1 + 0.2) * 100) / 100; // 0.3

// ✅ Pieniądze: trzymaj w GROSZACH (integer), nie w złotówkach (float)
const price = 1099; // 10.99 PLN jako 1099 groszy → operacje na integerach = bez błędu
```

> **Dlaczego to ważne na rozmowie:** To NIE jest bug JS — KAŻDY język z IEEE 754 (Java, Python, C++) ma ten sam wynik. Senior wie że problem leży w reprezentacji float, nie w JavaScript. Dla finansów: integer-cents lub biblioteki (decimal.js, dinero.js).

---

## 22. 🆕 DLACZEGO `typeof null === 'object'`? (historyczny bug)

### Mechanizm
```
W pierwszej implementacji JS (1995, Brendan Eich, ~10 dni) wartości były
reprezentowane jako: TAG (3 bity typu) + dane (payload).

Tagi typów:
  000 → object (referencja do obiektu)
  001 → int
  010 → double
  100 → string
  110 → boolean

null był reprezentowany jako NULL pointer = adres 0x00 = same zera.
typeof odczytuje tag z dolnych bitów → 000 → "object".
null ma tag 000 (bo to zerowy pointer) → typeof zwraca "object".
```

### Dlaczego nigdy tego nie naprawiono?
```
Propozycja naprawy (typeof null === 'null') była zgłoszona do ES6.
ODRZUCONA — zbyt dużo istniejącego kodu polega na typeof null === 'object'
(np. typeof x === 'object' && x !== null dla sprawdzenia "czy obiekt").
"Don't break the web" — kompatybilność wstecz ważniejsza niż czystość.
```

### Konsekwencja — jak poprawnie sprawdzać
```javascript
typeof null;          // 'object' ← bug
typeof undefined;     // 'undefined' ← poprawnie

// ❌ Pułapka — to przepuści null!
function isObject(x) { return typeof x === 'object'; }
isObject(null); // true ← błąd!

// ✅ Poprawne sprawdzenie obiektu
function isObject(x) {
  return typeof x === 'object' && x !== null;
}
// lub
function isObject(x) {
  return x !== null && typeof x === 'object' && !Array.isArray(x);
}

// ✅ Sprawdzenie null
value === null;       // jedyna pewna metoda
value == null;        // true dla null I undefined (czasem przydatne)
```

> **Dlaczego senior to docenia:** Pokazuje znajomość historii języka i świadomość że `typeof` nie wystarczy do detekcji null. Trick: `value?.constructor === Object` dla plain object.

---

## 23. 🆕 DLACZEGO `[] + [] === ''` i `[] + {} === '[object Object]'`?

### Mechanizm — operator `+` i ToPrimitive
```
Operator + nie ma wersji dla obiektów. Gdy operand to obiekt:
1. Wywołaj ToPrimitive(obiekt, hint: "default")
2. ToPrimitive próbuje: valueOf() → jeśli zwróci prymityw, użyj go
3. Jeśli valueOf zwraca obiekt → spróbuj toString()
4. Gdy oba operandy są już prymitywami:
   - jeśli któryś to string → konkatenacja stringów
   - inaczej → dodawanie numeryczne
```

### Krok po kroku
```javascript
[] + []
// [].valueOf() → [] (tablica, nie prymityw) → próbuj toString()
// [].toString() → '' (pusta tablica → pusty string)
// '' + '' → '' (oba stringi → konkatenacja)
// WYNIK: ''

[] + {}
// [].toString() → ''
// {}.toString() → '[object Object]'  (domyślny Object.prototype.toString)
// '' + '[object Object]' → '[object Object]'
// WYNIK: '[object Object]'

{} + []
// JAKO WYRAŻENIE (po =, w nawiasie): '[object Object]'
// JAKO STATEMENT (początek linii): {} to PUSTY BLOK KODU!
//   → zostaje +[] → +'' → 0
// WYNIK: 0 (w konsoli na początku linii) lub '[object Object]' (jako wyrażenie)
```

### Dlaczego `Array.toString()` daje string z przecinkami?
```javascript
[1, 2, 3].toString();   // '1,2,3' — Array.prototype.toString wywołuje .join(',')
[1, [2, 3]].toString(); // '1,2,3' — rekurencyjnie
[].toString();          // '' — pusta tablica
[null, undefined].toString(); // ',' — null/undefined → '' w join
```

> **Mechanizm hint:** `+` używa hint `"default"` (→ valueOf najpierw). `Number(obj)` i operatory matematyczne (`-`, `*`) używają hint `"number"`. Template literal `` `${obj}` `` i `String(obj)` używają hint `"string"` (→ toString najpierw). Można to kontrolować przez `Symbol.toPrimitive`.

---

## 24. 🆕 DLACZEGO `NaN !== NaN`? (jedyna wartość nierówna sobie)

### Mechanizm
```
NaN ("Not a Number") = wynik niezdefiniowanej operacji matematycznej:
  0/0, Math.sqrt(-1), parseInt('abc'), Number('xyz'), Infinity - Infinity.

Standard IEEE 754 DEFINIUJE: NaN nie jest równy NICZEMU, włącznie z samym sobą.
To celowa decyzja, nie bug.
```

### Dlaczego tak zdefiniowano?
```
NaN reprezentuje "nieznaną/niepoprawną wartość".
Dwie nieznane wartości NIE powinny być uznane za równe —
nie wiesz czym są, więc nie możesz twierdzić że są takie same.

Analogia: "wynik błędu A" === "wynik błędu B"? Nie wiadomo → false.
Dodatkowo: pozwala wykryć NaN przez x !== x (klasyczny trick przed Number.isNaN).
```

### Konsekwencja — jak wykrywać NaN
```javascript
NaN === NaN;            // false
NaN !== NaN;            // true ← jedyna wartość różna od siebie!

// ❌ Stary, zawodny isNaN — robi coercion!
isNaN('hello');         // true  ← bo Number('hello') = NaN (mylące!)
isNaN(undefined);       // true  ← bo Number(undefined) = NaN

// ✅ Number.isNaN (ES6) — bez coercion, sprawdza CZY to dokładnie NaN
Number.isNaN(NaN);      // true
Number.isNaN('hello');  // false ← 'hello' to string, nie NaN
Number.isNaN(undefined);// false

// ✅ Trick z nierównością (działał przed ES6)
function isNaNCheck(x) { return x !== x; }

// ✅ Object.is rozróżnia NaN i -0
Object.is(NaN, NaN);    // true!  (inaczej niż ===)
Object.is(+0, -0);      // false! (inaczej niż ===, gdzie +0 === -0)
```

> **Dlaczego React używa Object.is:** `useEffect` deps i `useState` bailout porównują przez `Object.is`, nie `===`. Dzięki temu `NaN === NaN` traktowane jako "bez zmiany" (Object.is(NaN,NaN)=true), a `+0`/`-0` jako różne.

---

## 25. 🆕 DLACZEGO `parseInt('08') === 8` (a kiedyś było 0)?

### Mechanizm
```
parseInt(string, radix) parsuje string jako liczbę w danej bazie (radix).
Gdy radix POMINIĘTY, parseInt zgaduje bazę z prefiksu:
  '0x...' → baza 16 (hex)
  '0...'  → ZALEŻY od wersji JS (oto pułapka!)
  inaczej → baza 10
```

### Dlaczego zmieniło się zachowanie?
```
Stary JS (ES3, pre-2009): wiodące '0' → baza 8 (octal)!
  parseInt('08') → '08' jako octal → ale 8 nie jest poprawną cyfrą octal (0-7)
  → parsowanie zatrzymuje się → 0 (lub NaN w niektórych silnikach)
  parseInt('010') → 8 (octal 10 = decimal 8) ← bardzo mylące!

ES5 (2009): USUNIĘTO domyślny octal. Wiodące '0' → baza 10.
  parseInt('08') → 8 (decimal)
  parseInt('010') → 10 (decimal)
```

### Konsekwencja — ZAWSZE podawaj radix
```javascript
// Nowoczesny JS (ES5+)
parseInt('08');        // 8
parseInt('010');       // 10
parseInt('0x10');      // 16 ← hex prefiks nadal działa!

// ✅ BEST PRACTICE — zawsze radix 10 (ESLint: radix rule)
parseInt('08', 10);    // 8 — jednoznaczne, działa w każdej wersji
parseInt('0x10', 10);  // 0 — zatrzymuje się na 'x' (nie cyfra w bazie 10)

// Pułapki parseInt
parseInt('123abc', 10);// 123 — parsuje do pierwszego nie-cyfra znaku
parseInt('abc', 10);   // NaN
parseInt('  42  ', 10);// 42 — ignoruje wiodące spacje
parseInt('3.14', 10);  // 3 — int, ucina część dziesiętną

// Alternatywy
Number('08');          // 8 — ale Number('123abc') = NaN (strict!)
Number('0x10');        // 16
+'08';                 // 8 — unary plus
Math.floor(3.99);      // 3
```

> **Dlaczego Number vs parseInt:** `parseInt` jest "tolerancyjny" — parsuje prefiks i ignoruje resztę (`'123px'` → 123, przydatne dla CSS). `Number` jest "strict" — całość musi być liczbą albo NaN. Wybierz w zależności od potrzeby.

</div>

---

## SZYBKA ŚCIĄGA — Mechanizmy

```
Re-render      → (state,props) → UI snapshot → diff → minimal DOM update
Batching       → wiele setterów → 1 render (React 18: wszędzie!)
Stale closure  → funkcja "zamraża" wartości z momentu tworzenia
deps array     → Object.is() comparison — obiekty/funkcje = nowa referencja
cleanup order  → cleanup(old) → effect(new) — nigdy jednocześnie dwa
shallow compare → O(1) vs O(n) deep — stąd useCallback/useMemo dla memo
staleTime=0    → pesymistyczne założenie: zawsze refetch (bezpieczne domyślnie)
cancelQueries  → zapobiega nadpisaniu optimistic update przez in-flight request
structural     → TypeScript duck typing — kształt, nie nazwa typu
never          → pusta unia — extends wszystko, nic nie extends never
unknown        → "coś jest, ale nie wiem co" — wymaga narrowing (bezpieczniejszy niż any)
key prop       → tożsamość elementu (vs pozycja) — identity tracking w reconciliation
Context        → broadcast: JEDEN change → WSZYSCY re-renderują → dziel konteksty!
Fiber          → lista powiązana, praca w kawałkach → Concurrent Mode możliwy
useReducer     → atomowe aktualizacje stanu → niemożliwa niespójność
RHF            → uncontrolled + ref → 0 re-renderów podczas pisania
infer          → wyodrębnij typ z zagnieżdżonego miejsca w conditional type

— CZYSTY JS (🆕) —
0.1+0.2≠0.3    → IEEE 754: 0.1 nieskończony w bazie 2 → epsilon/grosze
typeof null    → 'object' (tag 000 = pointer 0x00) — bug nie naprawiony (web compat)
[]+[]==''      → ToPrimitive: toString() → '' + '' = ''; {} jako statement = blok
NaN!==NaN      → IEEE 754: nieznane ≠ nieznane → Number.isNaN/Object.is
parseInt('08') → 8 (ES5+); kiedyś octal=0/NaN → ZAWSZE podawaj radix 10
```
