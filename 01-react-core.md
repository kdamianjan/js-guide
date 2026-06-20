# React Core — Hooks, Rendering, Performance

> Najważniejszy plik. Opanuj go w 100%.
> 
> Format każdej odpowiedzi: KOD → co zwróci/co robi → **MECHANIZM** (dlaczego tak działa).

---

## 1. HOOKS — Głęboka Analiza

---

### 1.1 useState

#### Q: Jak działa `useState` i czym różni się update funkcyjny od bezpośredniego?

**Odpowiedź:**
```tsx
// ❌ Bezpośredni update — problem przy wielu wywołaniach
const [count, setCount] = useState(0);
setCount(count + 1); // stale closure!
setCount(count + 1); // count jest wciąż 0!
// Wynik: count = 1, nie 2

// ✅ Funkcyjny update — zawsze działa na aktualnej wartości
setCount(prev => prev + 1);
setCount(prev => prev + 1);
// Wynik: count = 2 ✓
```

> **Mechanizm:** React trzyma stan w kolejce aktualizacji (update queue). Bezpośredni `setCount(count + 1)` odczytuje `count` z chwili renderowania (closure) — jeśli wywołasz go 3 razy w jednym event handlerze, za każdym razem czyta tę samą zamrożoną wartość `0`. Funkcyjny update `setCount(prev => prev + 1)` dostaje aktualną wartość z kolejki, nie z closure — React aplikuje funkcje jedna po drugiej.
>
> **Dlaczego tak:** JavaScript closures zamrażają wartości w momencie tworzenia funkcji. React nie może tego zmienić — dlatego zaprojektował funkcyjny wariant settera, który omija ten problem przez dostęp do wewnętrznej kolejki.

**Kiedy MUSISZ używać funkcyjnego update?**
- Gdy nowy stan zależy od poprzedniego
- W event handlerach async
- W useCallback / useEffect (unikasz stale closure)

---

#### Q: Co to jest lazy initialization w useState?

```tsx
// ❌ Kosztowna operacja wywołuje się przy każdym renderze!
const [data, setData] = useState(expensiveComputation());

// ✅ Lazy init — funkcja wywołana TYLKO raz (przy mount)
const [data, setData] = useState(() => expensiveComputation());
```

> **Mechanizm:** `useState(value)` — React zapisuje `value` jako stan początkowy, ale JavaScript NAJPIERW ewaluuje argument zanim wywoła funkcję. Oznacza to, że `expensiveComputation()` wykonuje się przy KAŻDYM wywołaniu `useState`, choć React używa jej tylko przy pierwszym montowaniu. `useState(() => fn)` — React widzi funkcję i wywołuje ją sam, tylko jeśli to pierwszy render (gdy `state === undefined`).
>
> **Dlaczego tak:** To JavaScript semantics, nie React — funkcje są "lazy" z natury, wartości są "eager". Lazy init to sposób na postponowanie obliczenia do momentu gdy jest faktycznie potrzebne.

---

#### "Co zwróci ten kod?" — useState batching

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    console.log(count); // Co tu zostanie wylogowane?
  };

  return <button onClick={handleClick}>{count}</button>;
}
```

**Odpowiedź:** `console.log(count)` wyloguje `0` (stare value — closure).
Komponent wykona się raz (React batches updates), `count` będzie `1`.

> **Mechanizm:** React 18 automatycznie grupuje (batch) wszystkie settery wywołane w jednym event handlerze w JEDEN re-render. Ale `count` w closure to zdjęcie wartości z momentu renderowania — zero. `setCount(count + 1)` trzykrotnie ustawia wartość na `0 + 1 = 1` (nie na 3!). `console.log` też działa w tej samej closure, więc loguje `0`. Re-render następuje po zakończeniu callbacku, nie w środku.
>
> **Dlaczego tak:** Batching istnieje dla wydajności — bez niego 3 settery = 3 re-rendery. React "odkłada" aktualizacje do końca event handlera i aplikuje je razem.

**W React 18** — automatic batching działa nawet w `setTimeout`, `fetch`, `addEventListener`.

```tsx
// React 17 — dwa rendery
setTimeout(() => {
  setCount(c => c + 1); // render
  setFlag(f => !f);     // render
}, 1000);

// React 18 — jeden render (automatic batching)
setTimeout(() => {
  setCount(c => c + 1); // \
  setFlag(f => !f);     //  > jeden render
}, 1000);               // /
```

> **Mechanizm:** W React 17 batching działał tylko w event handlerach Reacta (syntetyczne zdarzenia). W React 18 React opakowuje WSZYSTKO w scheduler, który grupuje wszystkie zmiany przed oddaniem kontroli do przeglądarki. Żeby wyłączyć batching (rzadko potrzebne): `flushSync(() => setState(...))`.

---

### 1.2 useEffect

#### Q: Wyjaśnij tablicę zależności i kiedy wywołuje się cleanup?

```tsx
useEffect(() => {
  // Uruchamia się:
  // [] — tylko przy mount
  // [dep] — przy mount i gdy dep się zmieni
  // brak tablicy — przy każdym renderze (rzadko chcesz tego!)

  const subscription = subscribe(id);

  return () => {
    // Cleanup — uruchamia się:
    // 1. Przed kolejnym efektem (gdy dep się zmieni)
    // 2. Przy unmount komponentu
    subscription.unsubscribe();
  };
}, [id]);
```

> **Mechanizm:** React po każdym renderze porównuje deps array z poprzednim używając `Object.is`. Jeśli którakolwiek wartość się różni — uruchamia cleanup poprzedniego efektu, potem nowy efekt. `useEffect` zawsze uruchamia się PO tym jak przeglądarka namaluje ekran (asynchronicznie) — dlatego użytkownik nie widzi migotania.
>
> **Dlaczego cleanup przed kolejnym efektem:** Bez tego mielibyśmy np. dwa aktywne subscription na dwa różne `id`. Wzorzec setup→cleanup→setup→cleanup zapewnia że zawsze jest aktywna tylko jedna instancja.

---

#### Q: Co to jest race condition w useEffect i jak to naprawić?

```tsx
// ❌ Race condition — jeśli id zmieni się szybko, stary fetch
// może przyjść po nowym
useEffect(() => {
  fetchUser(id).then(user => setUser(user));
}, [id]);
```

> **Mechanizm race condition:** Wyobraź sobie: `id=1` → fetch zaczyna się. `id=2` → drugi fetch zaczyna się. Fetch dla `id=2` kończy się pierwszy, `setUser(user2)`. Potem fetch dla `id=1` kończy się, `setUser(user1)` — wyświetlamy STARE dane dla nowego id!

```tsx
// ✅ Rozwiązanie 1: AbortController
useEffect(() => {
  const controller = new AbortController();

  fetchUser(id, { signal: controller.signal })
    .then(user => setUser(user))
    .catch(err => {
      if (err.name !== 'AbortError') setError(err);
    });

  return () => controller.abort();
}, [id]);

// ✅ Rozwiązanie 2: Ignore flag
useEffect(() => {
  let ignore = false;

  fetchUser(id).then(user => {
    if (!ignore) setUser(user); // ignoruj jeśli efekt już przestał być aktualny
  });

  return () => { ignore = true; };
}, [id]);

// ✅ Rozwiązanie 3 (BEST): Użyj React Query — obsługuje to automatycznie
```

> **Mechanizm naprawienia:** Cleanup uruchamia się gdy `id` się zmienia (przed nowym efektem). `AbortController.abort()` anuluje pending fetch — przeglądarka nie dostarcza odpowiedzi. `ignore = true` to "flaga tombstone" — callback `.then()` sprawdza ją zanim wywoła `setUser`. React Query implementuje to wewnętrznie + dodaje cancelQueries przy unmount.

---

#### "Co jest nie tak?" — brakujące zależności

```tsx
// ❌ Problem: eslint-plugin-react-hooks krzyczy
function Component({ onUserChange }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetchUser().then(u => {
      setUser(u);
      onUserChange(u); // onUserChange nie jest w deps!
    });
  }, []); // brakuje onUserChange
}

// ✅ Rozwiązanie
useEffect(() => {
  fetchUser().then(u => {
    setUser(u);
    onUserChange(u);
  });
}, [onUserChange]); // ale uwaga! onUserChange musi być stable (useCallback)
```

> **Mechanizm:** Jeśli pominiesz deps, useEffect używa stale closure — `onUserChange` z pierwszego renderu. Jeśli rodzic zmieni callbacka (np. nowa instancja przy każdym renderze), efekt tego nie zobaczy. Ale dodanie `onUserChange` do deps wymaga żeby callback był stabilny (useCallback w rodzicu), bo inaczej efekt odpala się przy każdym renderze rodzica.
>
> **Dlaczego ESLint to wymusza:** Stale closure jest jednym z najtrudniejszych bugów do debugowania — działa "przez chwilę", psuje się losowo. Lint rule `exhaustive-deps` to zabezpieczenie.

---

### 1.3 useCallback i useMemo

#### Q: Czym się różnią i kiedy ich używać?

```tsx
// useMemo — memoizuje WARTOŚĆ (wynik funkcji)
const sortedList = useMemo(
  () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
  [items]
);

// useCallback — memoizuje FUNKCJĘ (referencję)
const handleDelete = useCallback(
  (id: string) => {
    dispatch({ type: 'DELETE', id });
  },
  [dispatch]
);
```

> **Mechanizm:** `useCallback(fn, deps)` to dokładnie `useMemo(() => fn, deps)` — ta sama implementacja, inny syntax. Oba trzymają w pamięci referencję z poprzedniego renderu i zwracają ją zamiast tworzyć nowej, o ile deps się nie zmieniły. Porównanie deps przez `Object.is`.
>
> **Dlaczego dwa hooki, skoro to samo?** Semantyczna klarowność — `useMemo` komunikuje "memoizuję wynik obliczeń", `useCallback` — "memoizuję funkcję by była stabilna". To ułatwia czytanie kodu.

**Kiedy używać?**

| Sytuacja | Rozwiązanie |
|----------|-------------|
| Kosztowna kalkulacja | `useMemo` |
| Funkcja przekazywana do `React.memo` child | `useCallback` |
| Funkcja w deps tablicy useEffect | `useCallback` |
| Stabilna referencja obiektu/tablicy | `useMemo` |

**Kiedy NIE używać (przedwczesna optymalizacja)?**
- Prosta kalkulacja (koszt memoizacji > koszt kalkulacji)
- Komponent nie jest memoizowany — useCallback nie pomoże
- "Może kiedyś się przyda" — nie bez profilerowania!

> **Mechanizm kosztu memoizacji:** useCallback/useMemo nie są "darmowe" — React musi porównywać deps przy każdym renderze i trzymać poprzednią wartość w pamięci. Dla prostych operacji (dodawanie liczb, concat stringa) memoizacja jest DROŻSZA niż przeliczenie od nowa. Używaj gdy profilowanie potwierdza problem.

---

#### "Co zwróci ten kod?"

```tsx
function Parent() {
  const [count, setCount] = useState(0);

  const onClick = useCallback(() => {
    console.log('clicked', count);
  }, []); // ← pusta tablica!

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>+</button>
      <Child onClick={onClick} />
    </>
  );
}
```

**Odpowiedź:** `onClick` zawsze loguje `0` — stale closure! Deps array jest pusty, więc `onClick` został stworzony raz z `count = 0`.

> **Mechanizm:** `useCallback` z `[]` deps tworzy funkcję RAZ przy montowaniu i nigdy jej nie zastępuje. Funkcja zamknęła (closure) wartość `count = 0` w momencie tworzenia. Przy każdym kliknięciu uruchamia się ta SAMA zamrożona funkcja.

**Naprawienie:**
```tsx
const onClick = useCallback(() => {
  console.log('clicked', count);
}, [count]); // ← dodaj count do deps

// Lub: useRef pattern (stabilna funkcja, zawsze aktualna wartość)
const countRef = useRef(count);
useEffect(() => { countRef.current = count; }, [count]);
const onClick = useCallback(() => {
  console.log('clicked', countRef.current); // nie closure — odczyt z ref
}, []); // stabilna referencja!
```

---

### 1.4 useRef

#### Q: Do czego służy useRef? Czym różni się od useState?

```tsx
// useRef — zmiana NIE wywołuje re-renderu
const countRef = useRef(0);
countRef.current = 5; // komponent się nie re-renderuje

// useState — zmiana WYWOŁUJE re-render
const [count, setCount] = useState(0);
setCount(5); // re-render!
```

> **Mechanizm:** `useRef` zwraca zwykły obiekt JavaScript `{ current: initialValue }` — ten sam obiekt przy każdym renderze. Mutowanie `.current` to zwykła mutacja obiektu JS, React w ogóle tego nie obserwuje. `useState` przechowuje wartość w wewnętrznej strukturze Reacta (fiber node) — setter sygnalizuje Reactowi że potrzebny jest re-render.
>
> **Dlaczego useRef istnieje:** Czasem potrzebujesz "zapamiętać coś" bez wywoływania re-renderu — np. ID timera, poprzednią wartość, referencję do DOM elementu. Stan musi być widoczny w UI → useState. Stan pomocniczy, imperativo, niewidoczny w UI → useRef.

**Typowe użycia:**
```tsx
// 1. Dostęp do elementu DOM
const inputRef = useRef<HTMLInputElement>(null);
const focusInput = () => inputRef.current?.focus();

// 2. Przechowywanie poprzedniej wartości
function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T>();
  useEffect(() => {
    ref.current = value; // aktualizacja PO renderze
  });
  return ref.current; // zwraca wartość z POPRZEDNIEGO renderu
}
// Mechanizm: useEffect bez deps uruchamia się po każdym renderze,
// ale ref.current zwracamy PRZED useEffect, więc mamy poprzednią wartość.

// 3. Stabilna referencja do funkcji/wartości w useEffect
const callbackRef = useRef(callback);
useEffect(() => {
  callbackRef.current = callback; // synchronizacja po każdym renderze
});
useEffect(() => {
  const timer = setInterval(() => callbackRef.current(), 1000);
  return () => clearInterval(timer);
}, []); // nie potrzeba callback w deps! Ref zawsze aktualny.
```

---

### 1.5 useReducer

#### Q: Kiedy `useReducer` zamiast `useState`?

```tsx
type State = {
  status: 'idle' | 'loading' | 'success' | 'error';
  data: User[] | null;
  error: string | null;
};

type Action =
  | { type: 'FETCH_START' }
  | { type: 'FETCH_SUCCESS'; payload: User[] }
  | { type: 'FETCH_ERROR'; payload: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'FETCH_START':
      return { ...state, status: 'loading', error: null };
    case 'FETCH_SUCCESS':
      return { status: 'success', data: action.payload, error: null };
    case 'FETCH_ERROR':
      return { ...state, status: 'error', error: action.payload };
    default:
      return state;
  }
}

const [state, dispatch] = useReducer(reducer, {
  status: 'idle',
  data: null,
  error: null,
});
```

> **Mechanizm:** `useReducer` to `useState` z zewnętrzną funkcją przejścia stanów. Zamiast setter który bezpośrednio ustawia wartość, dispatchujesz "event" (action), a reducer decyduje co zrobić. Redux Pattern — stan jest read-only, zmieniany tylko przez czyste funkcje.
>
> **Dlaczego useReducer lepszy dla złożonego stanu:** Z trzema powiązanymi `useState` możesz mieć "impossible state" — np. `loading: true` i `error: 'failed'` jednocześnie. Reducer wymusza że każda akcja aktualizuje WSZYSTKIE powiązane pola atomowo. Ponadto: łatwiejsze testowanie (reducer to czysta funkcja, testujesz bez Reacta) i łatwiejsza historia zmian.

**Zasada:** `useState` dla prostych, niezależnych wartości. `useReducer` gdy stan jest jak "maszyna stanów" — przejścia między `idle/loading/success/error`.

---

### 1.6 useContext

#### Q: Jak Context API wpływa na wydajność?

```tsx
// ❌ Problem: Każda zmiana w kontekście re-renderuje WSZYSTKICH konsumentów
const ThemeContext = createContext({ theme: 'light', setTheme: () => {} });

// ✅ Rozwiązanie 1: Rozdziel konteksty (osobno wartość, osobno setter)
const ThemeValueContext = createContext<'light' | 'dark'>('light');
const ThemeSetterContext = createContext<(t: 'light' | 'dark') => void>(() => {});
// ThemeSetterContext nigdy się nie zmienia → komponenty które tylko wywołują
// setTheme nie re-renderują się gdy zmienia się theme

// ✅ Rozwiązanie 2: useMemo dla wartości kontekstu
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');

  const value = useMemo(() => ({ theme, setTheme }), [theme]);

  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}
```

> **Mechanizm:** Context działa jak "broadcast" — gdy wartość `Provider.value` się zmienia (`Object.is` porównanie), React szuka WSZYSTKICH konsumentów (`useContext`) w całym drzewie i zaznacza ich do re-renderu. Nie pomaga tu `React.memo` — kontekst omija optymalizację memo.
>
> **Dlaczego `{theme, setTheme}` bez useMemo jest problemem:** Przy każdym re-renderze `ThemeProvider` tworzy nowy obiekt literał `{}`. Nowy obiekt !== stary obiekt (referential equality). Context widzi zmianę i re-renderuje wszystkich konsumentów, nawet gdy `theme` się nie zmieniło!
>
> **Dlaczego rozdzielenie kontekstów pomaga:** Jeśli setTheme jest w osobnym kontekście, ta wartość nigdy się nie zmienia (settery z useState są stabilne). Komponenty które tylko wywołują setter (przycisk toggle) używają `ThemeSetterContext` i nigdy nie są re-renderowane gdy zmienia się theme.

**Zasada:** Context jest świetny dla rzadko zmieniających się danych (auth, theme, locale). Dla częstych zmian — rozważ Zustand/Jotai.

---

### 1.7 Custom Hooks

#### Q: Co to jest custom hook i jak go zaprojektować?

```tsx
// Custom hook — funkcja zaczynająca się od "use", może używać innych hooków
// Enkapsuluje logikę i stan, umożliwia reużycie

// ✅ Przykład: useDebounce
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer); // cleanup — anuluj stary timer gdy value się zmieni
  }, [value, delay]);

  return debouncedValue;
}

// Użycie:
const debouncedSearch = useDebounce(searchQuery, 300);
```

> **Mechanizm debounce:** Przy każdej zmianie `value` — useEffect cleanup anuluje poprzedni timeout, a nowy effect tworzy nowy. Efekt: `setDebouncedValue` wywołuje się TYLKO jeśli `value` nie zmieni się przez `delay` milisekund. To klasyczny debounce — "odczekaj X ms po ostatniej zmianie".
>
> **Dlaczego prefix "use" jest obowiązkowy:** React Hooks rules są egzekwowane przez lint plugin, który identyfikuje hook po nazwie zaczynającej się od "use". Bez prefixu możesz łamać Rules of Hooks (np. wywołać wewnątrz if) i lint tego nie złapie.

```tsx
// ✅ Przykład: useLocalStorage
function useLocalStorage<T>(key: string, initialValue: T) {
  const [storedValue, setStoredValue] = useState<T>(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  const setValue = useCallback((value: T | ((val: T) => T)) => {
    setStoredValue(prev => {
      const newValue = value instanceof Function ? value(prev) : value;
      window.localStorage.setItem(key, JSON.stringify(newValue));
      return newValue;
    });
  }, [key]);

  return [storedValue, setValue] as const;
}
```

> **Mechanizm:** Lazy init (arrow function w useState) odczytuje localStorage raz przy montowaniu. `setStoredValue` w środku `setValue` gwarantuje atomowe zaktualizowanie stanu i localStorage jednocześnie — nie ma stanu gdzie React state i localStorage są niezsynchronizowane. `as const` mówi TypeScriptowi że to tuple `[T, setter]` nie `Array<T | setter>`.

---

## 2. RENDERING — Mechanizm Reakcji

---

### Q: Kiedy komponent się re-renderuje?

**Komponent re-renderuje się gdy:**
1. Zmienił się jego `state` (useState, useReducer)
2. Zmienił się `props` przekazywany do komponentu
3. Re-renderuje się komponent nadrzędny (nawet jeśli props się nie zmienił!)
4. Zmienił się kontekst (useContext)

```tsx
function Parent() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>+</button>
      <Child /> {/* Re-renderuje się przy każdym kliknięciu! */}
    </>
  );
}

// ✅ Naprawienie: React.memo
const Child = React.memo(() => {
  console.log('Child rendered');
  return <div>Child</div>;
});
```

> **Mechanizm:** React domyślnie re-renderuje całe poddrzewo gdy rodzic się renderuje. To jest "safe default" — React nie zakłada że Child nie zależy od Parent. `React.memo` dodaje warstwę cache — przed re-renderem porównuje poprzednie i nowe props przez `Object.is`. Jeśli identyczne — zwraca poprzedni wynik renderowania. Jeśli różne — renderuje od nowa.
>
> **Dlaczego domyślnie bez optymalizacji:** Re-render to tanie wywołanie funkcji — Virtual DOM diffing jest szybki. Prematura optymalizacja (memo wszędzie) jest droższa niż re-render dla większości komponentów. Profiluj, potem optymalizuj.

---

### Q: Jak działa reconciliation i co to są klucze (keys)?

```tsx
// React porównuje Virtual DOM (diffing) i aplikuje minimalne zmiany do DOM

// ❌ Zły key — React niszczy i tworzy komponenty zamiast je aktualizować
{items.map((item, index) => (
  <Item key={index} data={item} />
))}
// Problem: gdy usuniesz element ze środka, wszystkie kolejne
// dostaną nowe klucze → utrata state, niepotrzebne unmount/mount

// ✅ Stabilny, unikalny key
{items.map((item) => (
  <Item key={item.id} data={item} />
))}
```

> **Mechanizm:** React utożsamia komponenty przez ich POZYCJĘ w drzewie + KEY. Bez kluczy — komponent na pozycji 2 jest "tym samym co poprzednio". Z kluczami — komponent z `key="abc"` jest "tym samym co ten z `key="abc"`", niezależnie od pozycji. Przy usunięciu środkowego elementu z `key={index}`: React widzi że komponent z key=1 teraz ma inne props — UPDATE. Zamiast tego powinno być: komponent z key=1 (który był środkowym) zniknął — UNMOUNT.
>
> **Dlaczego index jako key jest zły:** Tylko gdy lista jest statyczna (nigdy nie zmieniamy kolejności ani nie usuwamy). Przy sortowaniu/filtrowaniu React "myśli" że te same komponenty zmieniły dane, zamiast że nowe komponenty zajęły miejsce usuniętych — skutek: animacje się mylą, formularze pokazują stare dane.

**Kiedy key poza listami?**
```tsx
// Używasz key do wymuszenia reset komponentu
<UserProfile key={userId} userId={userId} />
// Zmiana userId → React unmountuje stary, mountuje nowy komponent
// (reset całego state'u komponentu)
```

> **Mechanizm resetu przez key:** Gdy key się zmienia, React traktuje element jako NOWY — unmount + mount. To obejście na sytuację gdy chcesz zresetować cały stan komponentu bez napisania logiki reset. Alternatywa: `useEffect` z reset logika, ale key jest prostsze.

---

## 3. PERFORMANCE

---

### Q: Jak zoptymalizować React aplikację?

**Hierarchia optymalizacji (od najprostszej):**

```
1. React.memo — zapobiega re-renderom przy tych samych props
2. useCallback — stabilne referencje funkcji dla React.memo
3. useMemo — memoizacja kosztownych kalkulacji
4. Virtualizacja list — react-window / react-virtual
5. Code splitting — React.lazy + Suspense
6. useTransition — nie blokuj UI podczas ciężkich aktualizacji
```

---

#### React.memo

```tsx
// React.memo przeprowadza shallow comparison props
const ExpensiveList = React.memo(({ items, onDelete }: Props) => {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id} onClick={() => onDelete(item.id)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
});

// Custom comparator gdy potrzebujesz głębokiego porównania
const MemoComponent = React.memo(Component, (prevProps, nextProps) => {
  return prevProps.data.id === nextProps.data.id; // true = NIE renderuj
});
```

> **Mechanizm shallow comparison:** React.memo porównuje każdy prop przez `Object.is`. Prymitywy (string, number, boolean) — porównanie wartości. Obiekty i funkcje — porównanie referencji. Dlatego `<Memo onClick={() => doSomething()} />` ZAWSZE re-renderuje — lambda tworzy nową referencję przy każdym renderze rodzica. Potrzebujesz `useCallback` w rodzicu.
>
> **Dlaczego nie zawsze używać React.memo:** Porównanie props ma koszt. Dla małych komponentów z prostymi propsami — samo React.memo jest droższe niż re-render. Używaj gdy: komponent jest kosztowny w renderowaniu, renderuje się często, props rzadko się zmieniają.

---

#### React.lazy + Suspense (Code Splitting)

```tsx
const Dashboard = React.lazy(() => import('./Dashboard'));
const Settings = React.lazy(() => import('./Settings'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

> **Mechanizm:** `React.lazy` oczekuje funkcji zwracającej Promise z `{ default: Component }`. Podczas renderowania — jeśli Promise nie jest jeszcze resolved — React rzuca wyjątek (nie error, ale specjalny "suspend"). Najbliższy `Suspense` łapie go i pokazuje fallback. Gdy Promise się resolve — Suspense remountuje dzieci z załadowanym komponentem.
>
> **Dlaczego dynamic import:** Bundler (Webpack/Vite) widzi `import()` i tworzy osobny chunk pliku JS. Ten chunk ładuje się dopiero gdy użytkownik odwiedza daną stronę, nie przy starcie aplikacji. Efekt: mniejszy bundle initial = szybszy LCP.

---

#### useTransition — React 18

```tsx
function Search() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setQuery(e.target.value); // URGENT — natychmiast aktualizuj input

    startTransition(() => {
      setResults(heavyFilter(allData, e.target.value)); // NIEURGENTNE
    });
  };

  return (
    <>
      <input value={query} onChange={handleChange} />
      {isPending ? <Spinner /> : <ResultsList results={results} />}
    </>
  );
}
```

> **Mechanizm:** React Concurrent Mode ma scheduler priorytetów. Domyślne aktualizacje: priorytet "normal" — blokują rendering do zakończenia. `startTransition`: priorytet "transition" — React może przerywać renderowanie jeśli nadejdzie ważniejsza aktualizacja (np. kolejne wpisanie znaku). Input jest responsywny (URGENT), wyniki mogą się "dogonić" (NIEURGENTNE).
>
> **Dlaczego nie setTimeout:** setTimeout to hack — odkłada aktualizację, ale nie integruje się ze schedulem Reacta. useTransition jest częścią systemu priorytetów, React wie że to "transition" i może ją przerwać. `isPending` jest zsynchronizowane z procesem renderowania.

---

#### useDeferredValue — React 18

```tsx
// Alternatywa dla useTransition gdy nie kontrolujesz state settera
function Component({ searchQuery }) {
  const deferredQuery = useDeferredValue(searchQuery);
  // deferredQuery "opóźnia się" za searchQuery
  // UI nie blokuje się podczas kalkulacji

  const results = useMemo(
    () => heavyFilter(data, deferredQuery),
    [deferredQuery]
  );

  return <Results data={results} />;
}
```

> **Mechanizm:** `useDeferredValue` zwraca "opóźnioną" kopię wartości. Podczas gdy `searchQuery` jest aktualne, `deferredQuery` "dogania" asynchronicznie — React renderuje z nową wartością o niskim priorytecie, nie blokując renderowania z aktualną wartością.
>
> **useTransition vs useDeferredValue:** Gdy POSIADASZ setter — `useTransition` (owijasz `setState`). Gdy props przychodzi z zewnątrz — `useDeferredValue` (owijasz wartość). `useDeferredValue` jest bardziej elastyczne gdy nie kontrolujesz skąd pochodzi wartość.

---

## 4. ERROR HANDLING

---

### Q: Co to są Error Boundaries i kiedy je używasz?

```tsx
// Error Boundary — klasowy komponent łapiący błędy w drzewie dzieci
// (nie obsługuje błędów async, event handlerów)

class ErrorBoundary extends React.Component<
  { children: React.ReactNode; fallback: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    logErrorToService(error, info);
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}
```

> **Mechanizm:** Gdy komponent w drzewie rzuca błąd podczas renderowania (lub w lifecycle methods), React propaguje go do góry szukając Error Boundary. `getDerivedStateFromError` — statyczna metoda, wywołana synchronicznie, zwraca nowy state (tutaj `{ hasError: true }`). Dzięki temu EB rerenderuje się z fallback. `componentDidCatch` — wywołane po, służy do side effects (logowanie).
>
> **Dlaczego tylko class component:** Error Boundaries wymagają `getDerivedStateFromError` i `componentDidCatch` — lifecycle methods dostępne tylko w klasach (do React 18). W React 19 planowane są Error Boundary jako hook. Na razie — biblioteka `react-error-boundary` ukrywa klasę za wygodnym API.
>
> **Czego Error Boundary NIE łapie:**
> - Błędy w event handlerach (onClick, onChange) — użyj try/catch
> - Błędy w async code (setTimeout, fetch) — użyj try/catch
> - Błędy w samym Error Boundary

```tsx
// ✅ Biblioteka react-error-boundary — lepsza alternatywa
import { ErrorBoundary } from 'react-error-boundary';

<ErrorBoundary
  FallbackComponent={ErrorFallback}
  onError={(error, info) => logError(error, info)}
  onReset={() => window.location.reload()}
>
  <App />
</ErrorBoundary>
```

---

## 5. "CO ZWRÓCI TEN KOD?" — Klasyczne Pułapki

---

### Pułapka 1: Closure w setTimeout

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const timer = setTimeout(() => {
      console.log(count); // Co tu się wyświetli po 3s, jeśli kliknąłeś +3?
    }, 3000);
    return () => clearTimeout(timer);
  }, []); // ← pusta deps!

  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  );
}
```

**Odpowiedź:** `0` — stale closure. `setTimeout` zamknął wartość `count = 0` przy mount.

> **Mechanizm:** `useEffect` z `[]` uruchamia się raz — przy mount. W tym momencie `count = 0`. Callback `() => console.log(count)` jest funkcją JavaScript — zamknął wartość `count = 0` z tego renderowania. Kliknięcia tworzą NOWE rendery z nowymi wartościami count, ale stary setTimeout trzyma referencję do STAREGO `count = 0`. To jest definicja stale closure.

**Naprawienie:** Użyj `useRef` do przechowywania aktualnej wartości:
```tsx
const countRef = useRef(count);
useEffect(() => { countRef.current = count; }, [count]); // synchronizuj po każdym renderze

useEffect(() => {
  const timer = setTimeout(() => {
    console.log(countRef.current); // zawsze aktualna wartość — ref, nie closure
  }, 3000);
  return () => clearTimeout(timer);
}, []);
```

> **Dlaczego ref działa:** `countRef` to ten sam obiekt przez cały czas życia komponentu. Mutujemy `.current` po każdym renderze. Callback setTimeout nie używa closure na `count` — odczytuje `.current` z żywego obiektu w momencie wywołania.

---

### Pułapka 2: Nieskończona pętla w useEffect

```tsx
// ❌ Infinite loop!
function Component() {
  const [data, setData] = useState([]);

  useEffect(() => {
    setData([...data, 'new item']); // zmiana state → re-render → efekt → zmiana state...
  }, [data]); // data w deps = infinite loop
}

// ❌ Inny wariant
function Component({ options }) {
  useEffect(() => {
    doSomething(options);
  }, [options]); // jeśli options to {} z komponentu nadrzędnego = infinite loop
  // Bo {} !== {} (nowa referencja przy każdym renderze)
}
```

> **Mechanizm:** Przypadek 1: `data` w deps → efekt uruchamia się gdy `data` się zmieni → efekt zmienia `data` → nowy render → `data` różna od poprzedniej → efekt uruchamia się znowu → ... Przypadek 2: Rodzic tworzy `options = {}` przy każdym renderze. Nowy obiekt = nowa referencja. `Object.is({}, {}) === false`. Efekt widzi "zmienione" deps → uruchamia się → może triggerować re-render rodzica → rodzic tworzy nowe `{}` → ...
>
> **Jak wykryć:** React DevTools pokazuje ciągłe re-rendery. W terminalu: uncaught error jeśli renderujesz zbyt szybko. Zasada: NIGDY nie umieszczaj w deps wartości którą ten sam efekt modyfikuje.

```tsx
// ✅ Naprawienie: useMemo w parent lub zmiana struktury
const options = useMemo(() => ({ timeout: 5000 }), []); // stabilna referencja
```

---

### Pułapka 3: Render order

```tsx
function App() {
  const [show, setShow] = useState(false);

  console.log('App render');

  return (
    <div>
      {show && <Child />}
      <button onClick={() => setShow(s => !s)}>Toggle</button>
    </div>
  );
}

function Child() {
  console.log('Child render');
  useEffect(() => {
    console.log('Child effect');
    return () => console.log('Child cleanup');
  }, []);
  return <div>Child</div>;
}
```

**Kolejność po kliknięciu "Toggle" (show: false → true):**
```
App render
Child render
Child effect
```

**Po kolejnym kliknięciu (show: true → false):**
```
App render
Child cleanup
```

> **Mechanizm:** Renderowanie (render phase) idzie TOP-DOWN: najpierw App, potem Child. Effects (commit phase) idą BOTTOM-UP: najpierw Child effect, potem efekty rodziców. To gwarantuje że podczas uruchamiania efektu dziecka, DOM jest już w pełni wyrenderowany. Cleanup przy unmount: Child cleanup uruchamia się synchronicznie podczas unmount, zanim DOM zostanie zaktualizowany.

---

### Pułapka 4: Obiekt w useState

```tsx
function Form() {
  const [user, setUser] = useState({ name: '', email: '' });

  const handleNameChange = (e) => {
    setUser({ name: e.target.value }); // ❌ Usuwa email!
  };

  const handleNameChangeFixed = (e) => {
    setUser(prev => ({ ...prev, name: e.target.value })); // ✅
  };
}
```

> **Mechanizm:** `useState` zastępuje CAŁĄ wartość, nie merguje jak `setState` w class components. `setUser({ name: 'Jan' })` ustawia stan na `{ name: 'Jan' }` — `email` znika. Spread operator `{ ...prev, name: ... }` kopiuje wszystkie pola poprzedniego obiektu i nadpisuje tylko `name`. Class components `this.setState({ name: 'Jan' })` automatycznie merguje — to jeden z powodów dla których hooks zachowują się inaczej niż klasy.

---

## 6. "CO BYŚ POPRAWIŁ?" — Code Review

---

### Przykład 1: Zły pattern komponentu

```tsx
// ❌ Do poprawy — co tu jest nie tak?
function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    setLoading(true);
    fetch('/api/users')
      .then(res => res.json())
      .then(data => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  const sortedUsers = users.sort((a, b) => a.name.localeCompare(b.name));

  const handleDelete = async (id) => {
    await fetch(`/api/users/${id}`, { method: 'DELETE' });
    setUsers(users.filter(u => u.id !== id));
  };

  if (loading) return <div>Loading...</div>;

  return (
    <ul>
      {sortedUsers.map((user, index) => (
        <li key={index}>
          {user.name}
          <button onClick={() => handleDelete(user.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

**Problemy i poprawki:**

| Problem | Dlaczego zły | Rozwiązanie |
|---------|-------------|-------------|
| Brak obsługi błędów | fetch rzuca, setLoading(false) nigdy nie wywoła się | `try/catch` + error state |
| Brak race condition protection | szybka zmiana deps = stare dane | AbortController lub React Query |
| `sort` mutuje oryginalną tablicę | array.sort() modyfikuje in-place, breaking immutability | `[...users].sort(...)` lub `useMemo` |
| `key={index}` | przy usunięciu elementu — złe identity | `key={user.id}` |
| Logika fetch w komponencie | nie reużywalna, nie testowalna w izolacji | Custom hook lub React Query |
| `handleDelete` zakłada sukces | jeśli DELETE rzuci — state i serwer nie zsynchronizowane | try/catch + rollback |
| Niespójne loading state | możliwe impossible states (loading+error) | useReducer lub React Query |

> **Mechanizm `sort` mutation bug:** `Array.prototype.sort()` modyfikuje ORYGINALNĄ tablicę i zwraca referencję do niej. React używa referencji do wykrycia zmian. Jeśli zmutowałeś istniejącą tablicę i ustawiłeś ten sam obiekt — React może nie wykryć zmiany. Poza tym, mutowanie state bezpośrednio łamie zasadę immutability.

**Rozwiązanie wzorcowe:**
```tsx
function UserList() {
  const { data: users = [], isLoading, isError } = useQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(r => r.json()),
  });

  const deleteMutation = useMutation({
    mutationFn: (id: string) =>
      fetch(`/api/users/${id}`, { method: 'DELETE' }),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['users'] }),
  });

  const sortedUsers = useMemo(
    () => [...users].sort((a, b) => a.name.localeCompare(b.name)),
    [users]
  );

  if (isLoading) return <LoadingSpinner />;
  if (isError) return <ErrorMessage />;

  return (
    <ul>
      {sortedUsers.map(user => (
        <li key={user.id}>
          {user.name}
          <button
            onClick={() => deleteMutation.mutate(user.id)}
            disabled={deleteMutation.isPending}
          >
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```

> **Dlaczego React Query rozwiązuje wszystkie problemy:** React Query wbudował race condition handling (anuluje pending queries przy nowym fetchu), error/loading states (niemożliwe impossible states bo zarządza nimi wewnętrznie), cache invalidation, retry logic. Zastępuje ~50 linii własnej logiki jedną konfiguracją.

---

## SZYBKA ŚCIĄGA — Hooks

```
useState    → lokalny stan, wywołuje re-render; funkcyjny update dla powiązanych callów
useEffect   → efekty po renderze; cleanup przed kolejnym efektem lub unmount
useCallback → memoizacja funkcji przez Object.is deps; potrzebny dla React.memo / useEffect deps
useMemo     → memoizacja wartości; unikaj dla prostych kalkulacji
useRef      → mutable .current bez re-renderu; dostęp do DOM; stabilna wartość w closures
useReducer  → złożona logika stanów; niemożliwe stany niemożliwe; pure reducer = łatwe testy
useContext  → broadcast do konsumentów; memo NIE chroni; rozdzielaj konteksty dla perf
useId       → unikalny ID dla accessibility; bezpieczny SSR (React 18)
useTransition  → nieurgentne aktualizacje; scheduler priority; isPending indicator
useDeferredValue → opóźniona wartość; jak useTransition ale na wartości, nie setterze
```
