# Live Coding — Ćwiczenia, Pułapki, Code Review

> Ten plik to SERCE przygotowania. Rozwiąż każde ćwiczenie SAM przed sprawdzeniem odpowiedzi.

---

## SEKCJA A: "CO ZWRÓCI TEN KOD?"

---

### A1 — Stan po kliknięciach

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
  };

  return <button onClick={handleClick}>{count}</button>;
}
```

> **Po jednym kliknięciu jaka będzie wartość count?**

<details>
<summary>ODPOWIEDŹ</summary>

**1, nie 3.**

Wszystkie trzy `setCount(count + 1)` używają tej samej wartości `count` (stare closure = 0).
React batch'uje updates, więc to jak: `setCount(0 + 1)`, `setCount(0 + 1)`, `setCount(0 + 1)` → wynik: 1.

**Naprawienie:**
```tsx
const handleClick = () => {
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
  setCount(prev => prev + 1);
};
// Teraz: count = 3 ✓
```

> **Mechanizm:** React trzyma stan w "kolejce aktualizacji". `setCount(count + 1)` czyta `count` z closure aktualnego renderu — wszystkie 3 wywołania czytają tę samą wartość 0 → wynik 1. `setCount(prev => prev + 1)` dostaje `prev` z kolejki (najnowsza wartość po poprzednich updatach) — każde wywołanie dostaje wynik poprzedniego: 0→1→2→3.
> **Dlaczego:** "Functional update" jest odporny na stale closure — nie odwołuje się do żadnej zmiennej z zewnętrznego scope, tylko do aktualnej wartości kolejki.
</details>

---

### A2 — useEffect i cleanup

```tsx
function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      setSeconds(seconds + 1); // ← UWAGA
    }, 1000);

    return () => clearInterval(interval);
  }, []);

  return <div>{seconds}</div>;
}
```

> **Co wyświetli ten komponent po 5 sekundach?**

<details>
<summary>ODPOWIEDŹ</summary>

**1** (nie 5).

`seconds` w callbacku `setInterval` jest zamknięty na wartości `0` (stale closure, bo `[]` deps).
Interval zawsze oblicza `0 + 1 = 1` i ustawia `1`.

**Naprawienie:**
```tsx
useEffect(() => {
  const interval = setInterval(() => {
    setSeconds(prev => prev + 1); // Functional update!
  }, 1000);
  return () => clearInterval(interval);
}, []); // Teraz [] jest OK bo nie używamy seconds
```

> **Mechanizm:** `setInterval` tworzy callback przy pierwszym renderze (gdy `[]` deps). Ten callback ma zamknięcie (closure) na wartości zmiennych Z TEGO RENDERU. `seconds` w closure = 0 na zawsze. Functional update `prev => prev + 1` nie zamraża żadnej wartości — otrzymuje aktualny stan z React'owej kolejki przy każdym wywołaniu.
> **Dlaczego:** ESLint `react-hooks/exhaustive-deps` by zaalarmował o braku `seconds` w deps. Z functional update deps są puste `[]` i to jest POPRAWNE — callback nigdy nie odwołuje się do `seconds` bezpośrednio.
</details>

---

### A3 — Kolejność renderowania

```tsx
function Parent() {
  const [show, setShow] = useState(false);

  useEffect(() => {
    console.log('Parent effect');
  }, []);

  return (
    <div>
      <button onClick={() => setShow(true)}>Show</button>
      {show && <Child />}
    </div>
  );
}

function Child() {
  useEffect(() => {
    console.log('Child effect');
    return () => console.log('Child cleanup');
  }, []);

  return <div>Child</div>;
}
```

> **Jaka jest kolejność logów po mount i po kliknięciu "Show"?**

<details>
<summary>ODPOWIEDŹ</summary>

**Przy mount (initial render):**
```
Parent effect
```
(Child nie istnieje przy mount)

**Po kliknięciu "Show":**
```
Child effect
```
(Parent effect nie odpala bo jego deps `[]` już się wykonał)

**Jeśli klikniesz Show → Hide:**
```
Child cleanup
```

> **Mechanizm:** React renderuje od góry w dół (top-down), ale uruchamia efekty od dołu w górę (bottom-up). Przy initial mount: React renderuje Parent → renderuje (lub nie) Child → commituje do DOM → uruchamia efekty od najgłębszego w górę. Child nie istnieje przy mount, więc Parent effect odpala pierwszy. Przy Show: Child mountuje → Child effect. Przy Hide: Child unmount → cleanup Child.
> **Dlaczego bottom-up effects?** Dzieci mogą mierzyć DOM (useLayoutEffect) — muszą działać przed rodzicem, który mógłby polegać na dzieciach.
</details>

---

### A4 — useMemo referencja

```tsx
function Parent() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState('');

  const data = useMemo(() => ({ value: count }), [count]);

  return (
    <>
      <input value={text} onChange={e => setText(e.target.value)} />
      <button onClick={() => setCount(c => c + 1)}>+</button>
      <Child data={data} />
    </>
  );
}

const Child = React.memo(({ data }: { data: { value: number } }) => {
  console.log('Child rendered');
  return <div>{data.value}</div>;
});
```

> **Czy Child re-renderuje się gdy zmieniamy tekst w input?**

<details>
<summary>ODPOWIEDŹ</summary>

**NIE** — to jest poprawny pattern.

`useMemo` tworzy stabilną referencję obiektu `data` — zmienia ją tylko gdy `count` się zmieni.
`React.memo` robi shallow comparison props — jeśli `data` ma tę samą referencję, Child nie re-renderuje się.

Wpisywanie w input re-renderuje Parent, ale `data` ma tę samą referencję (useMemo) → Child nie re-renderuje.

> **Mechanizm:** `useMemo(() => ({ value: count }), [count])` — React przechowuje referencję obiektu i zwraca TĘ SAMĄ referencję jeśli `count` się nie zmieniło. `React.memo` porównuje props shallow — widzi że `data` (referencja) jest identyczna → skip render. Bez `useMemo`: każdy render Parent tworzy NOWY obiekt `{}` → nowa referencja → React.memo widzi zmianę → re-render Child.
> **Dlaczego shallow comparison?** Deep comparison (rekurencja po wartościach) byłoby drogie dla dużych obiektów. Shallow comparison jest O(n) gdzie n = liczba kluczy na poziomie 1 — szybkie.
</details>

---

### A5 — TypeScript typ

```tsx
type A = { x: string; y: number };
type B = { y: string; z: boolean };
type C = A & B; // Intersection

declare const c: C;
// Jakie pola ma c? Jaki typ mają?
```

<details>
<summary>ODPOWIEDŹ</summary>

```tsx
// c ma wszystkie pola: x, y, z
// c.x: string
// c.y: string & number = never  ← PUŁAPKA! Oba muszą być spełnione
// c.z: boolean

// W praktyce: obiekt typu C nie może być stworzony
// bo c.y musi być jednocześnie string i number
```

> **Mechanizm:** Intersection type `A & B` wymaga spełnienia OBIE definicje jednocześnie. Dla `y`: typ z A to `number`, z B to `string`. Wartość musiałaby być jednocześnie `string` i `number` — co jest niemożliwe w JavaScript. `string & number = never` (pusta unia — żadna wartość). W runtime taki obiekt nie może istnieć, ale TypeScript pozwala zadeklarować ten typ (przez `declare const c`).
> **Dlaczego TypeScript to dopuszcza?** Bo intersection typów jest operacją na poziomie typów — TypeScript oblicza `never` dla `y` ale nie zabrania deklaracji samego typu. Zabroni tylko stworzenia wartości tego typu.
</details>

---

## SEKCJA B: "CO JEST NIE TAK?" — Code Review

---

### B1 — Klasyczne błędy

```tsx
// Co jest nie tak z tym kodem? Ile błędów znajdziesz?
function ProductList() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    fetch('/api/products')
      .then(res => res.json())
      .then(data => setProducts(data));
  });

  const expensiveFilter = products.filter(p => {
    return heavyComputation(p);
  });

  const handleAdd = (product) => {
    setProducts([...products, product]);
    saveToServer(product);
  };

  return (
    <div>
      {expensiveFilter.map((p, i) => (
        <div key={i} onClick={() => handleAdd(p)}>
          {p.name}
        </div>
      ))}
    </div>
  );
}
```

<details>
<summary>ODPOWIEDŹ — 6 błędów</summary>

```tsx
// Błąd 1: useEffect bez deps tablicy
// → fetch wykonuje się przy KAŻDYM renderze = infinite loop
useEffect(() => { ... }); // Brakuje []

// Błąd 2: Brak obsługi błędów fetch
// → network error nie jest obsługiwany

// Błąd 3: Brak cleanup / race condition
// → jeśli komponent unmountuje się przed fetch → memory leak

// Błąd 4: heavyComputation() w każdym renderze
// → powinna być w useMemo
const expensiveFilter = useMemo(
  () => products.filter(p => heavyComputation(p)),
  [products]
);

// Błąd 5: key={i} — index jako klucz
// → przy dodawaniu/usuwaniu błędne re-rendery
key={product.id} // ✓

// Błąd 6: handleAdd nie obsługuje błędu saveToServer
// → jeśli server fail, UI pokazuje nowy item ale nie jest zapisany

// ✅ Wzorcowe rozwiązanie: React Query
const { data: products = [] } = useQuery({
  queryKey: ['products'],
  queryFn: () => fetch('/api/products').then(r => r.json()),
});

const addProduct = useMutation({
  mutationFn: (product) => saveToServer(product),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['products'] }),
});
```

> **Mechanizm błędów:**
> 1. Brak `[]` w deps → `useEffect` odpala przy każdym renderze → fetch → setState → re-render → fetch → nieskończona pętla.
> 2. Brak cleanup/AbortController → po unmount, `setProducts` wywoływane na nie-zamontowanym komponencie → warning "Can't perform state update on unmounted component".
> 3. `index` jako `key` → przy usunięciu elementu ze środka listy, React mapuje starą pozycję na nowy element (po przesunięciu indeksów) → błędne animacje i state.
> 4. `heavyComputation` bez `useMemo` → odpala przy każdym renderze (np. przy wpisywaniu w input) → laggy UI.
> **Dlaczego React Query rozwiązuje większość?** Zarządza fetchowaniem, cachem, cleanup, race conditions, refetching — to jest "co zrobić z danymi z serwera" out-of-the-box.
</details>

---

### B2 — useCallback pułapka

```tsx
function SearchComponent({ onSearch }: { onSearch: (q: string) => void }) {
  const [query, setQuery] = useState('');

  const debouncedSearch = useCallback(
    debounce((q: string) => {
      onSearch(q);
    }, 300),
    [] // ← Co jest nie tak?
  );

  return (
    <input
      value={query}
      onChange={e => {
        setQuery(e.target.value);
        debouncedSearch(e.target.value);
      }}
    />
  );
}
```

<details>
<summary>ODPOWIEDŹ</summary>

**Problem 1:** `onSearch` nie jest w deps array → stale closure. Jeśli `onSearch` się zmieni (np. parent re-render), `debouncedSearch` używa starej wersji.

**Problem 2:** `debounce` tworzy nową funkcję przy każdym wywołaniu `useCallback`. Przy pustych deps to OK, ale gdy `onSearch` trafi do deps → nowa `debounce` instancja przy każdym renderze = tracisz debounce effect.

**Rozwiązanie:**
```tsx
// Opcja 1: useRef dla stable callback
const onSearchRef = useRef(onSearch);
useEffect(() => { onSearchRef.current = onSearch; }, [onSearch]);

const debouncedSearch = useCallback(
  debounce((q: string) => onSearchRef.current(q), 300),
  [] // Stable przez ref
);

// Opcja 2: Custom useDebounce hook
const debouncedQuery = useDebounce(query, 300);
useEffect(() => {
  if (debouncedQuery) onSearch(debouncedQuery);
}, [debouncedQuery, onSearch]);
```

> **Mechanizm problemu:** `useCallback(debounce(...), [])` — pusty deps array означaczа "stwórz callback raz". Debounce z pustym deps zawiera `onSearch` z pierwszego renderu (stale closure). Gdy parent zmieni `onSearch` (np. nowe dane w closure), `debouncedSearch` wciąż używa starej wersji. Nowy debounce przy każdym renderze = tracisz efekt debounce.
> **Mechanizm rozwiązania (ref):** `useRef` trzyma mutable wartość. W `useEffect` aktualizujesz `onSearchRef.current = onSearch` przy każdym renderze. Debounced callback zamknięty na `onSearchRef` (stabilny obiekt) zawsze wołuje `onSearchRef.current` (aktualna wartość). Ref jako "most" między stable callback a zmieniającą się wartością.
</details>

---

### B3 — Context performance

```tsx
const AppContext = createContext({});

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [cart, setCart] = useState([]);
  const [theme, setTheme] = useState('light');

  return (
    <AppContext.Provider value={{ user, setUser, cart, setCart, theme, setTheme }}>
      {children}
    </AppContext.Provider>
  );
}
```

> **Jaki jest problem i jak to naprawić?**

<details>
<summary>ODPOWIEDŹ</summary>

**Problem:** Jeden mega-kontekst. Dodanie produktu do koszyka (`cart`) re-renderuje wszystkie komponenty używające `AppContext` — nawet te które potrzebują tylko `theme`.

**Naprawienie — rozdziel konteksty:**
```tsx
const UserContext = createContext<UserContextType | null>(null);
const CartContext = createContext<CartContextType | null>(null);
const ThemeContext = createContext<ThemeContextType | null>(null);

function AppProvider({ children }) {
  return (
    <UserProvider>
      <CartProvider>
        <ThemeProvider>
          {children}
        </ThemeProvider>
      </CartProvider>
    </UserProvider>
  );
}
// Teraz zmiana koszyka → tylko CartContext konsumenci re-renderują
```

> **Mechanizm:** Context "broadcastuje" do WSZYSTKICH konsumentów gdy wartość się zmienia. Jeden mega-kontekst z `{ user, cart, theme }` → zmiana `cart` tworzy NOWY obiekt (nowa referencja) → broadcast do WSZYSTKICH → re-render komponentów subskrybowanych na user i theme nawet jeśli one się nie zmieniły. Rozdzielenie kontekstów: zmiana `cart` broadcastuje tylko do CartContext subskrybentów.
> **Dlaczego nie useMemo na value?** `useMemo({ user, cart, theme }, [user, cart, theme])` — nadal nowy obiekt gdy cart się zmienia → nadal broadcast do wszystkich. Rozdzielenie kontekstów to jedyne prawdziwe rozwiązanie.
</details>

---

## SEKCJA C: IMPLEMENTACJA — Live Coding Zadania

---

### C1 — useDebounce (15 minut)

> **Zadanie:** Zaimplementuj hook `useDebounce<T>(value: T, delay: number): T`

```tsx
// Twój kod tutaj...
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Test użycia
function SearchInput() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  const { data: results } = useQuery({
    queryKey: ['search', debouncedQuery],
    queryFn: () => search(debouncedQuery),
    enabled: debouncedQuery.length > 2,
  });

  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <ResultsList results={results} />
    </>
  );
}
```

> **Mechanizm:** `useDebounce` opóźnia aktualizację wartości. Przy każdej zmianie `value`: cleanup poprzedniego timera (`clearTimeout`), utwórz nowy timer (`setTimeout`). Gdy user nie pisze przez `delay` ms, timer odpala → `setDebouncedValue` → React Query re-fetches z nowym `queryKey`. `enabled: debouncedQuery.length > 2` zapobiega fetchowaniu przy pustym/krótkim zapytaniu.
> **Dlaczego `clearTimeout` w cleanup useEffect?** Bez cleanup: wpisasz "a" → timer A. Wpisasz "ab" → timer B. Timer A odpala z "a", timer B z "ab" — dwa fetche. Z cleanup: wpisanie "ab" anuluje timer A zanim odpali.
</details>

---

### C2 — usePagination (20 minut)

> **Zadanie:** Zaimplementuj hook do paginacji z React Query

```tsx
// Interface
interface UsePaginationOptions {
  queryKey: string;
  queryFn: (page: number, pageSize: number) => Promise<{
    data: unknown[];
    total: number;
  }>;
  pageSize?: number;
}

// Zaimplementuj hook...
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
function usePagination<T>({
  queryKey,
  queryFn,
  pageSize = 10,
}: {
  queryKey: string;
  queryFn: (page: number, pageSize: number) => Promise<{ data: T[]; total: number }>;
  pageSize?: number;
}) {
  const [page, setPage] = useState(1);

  const { data, isLoading, isFetching, isPlaceholderData } = useQuery({
    queryKey: [queryKey, page, pageSize],
    queryFn: () => queryFn(page, pageSize),
    placeholderData: keepPreviousData, // Zachowaj stare dane podczas ładowania nowej strony
  });

  const totalPages = data ? Math.ceil(data.total / pageSize) : 0;

  // Prefetch następnej strony
  const queryClient = useQueryClient();
  useEffect(() => {
    if (page < totalPages) {
      queryClient.prefetchQuery({
        queryKey: [queryKey, page + 1, pageSize],
        queryFn: () => queryFn(page + 1, pageSize),
      });
    }
  }, [page, totalPages]);

  return {
    data: data?.data ?? [],
    total: data?.total ?? 0,
    page,
    pageSize,
    totalPages,
    isLoading,
    isFetching,
    isPlaceholderData,
    goToPage: (p: number) => setPage(Math.max(1, Math.min(p, totalPages))),
    nextPage: () => setPage(p => Math.min(p + 1, totalPages)),
    prevPage: () => setPage(p => Math.max(p - 1, 1)),
    hasNextPage: page < totalPages,
    hasPrevPage: page > 1,
  };
}

> **Mechanizm:** `placeholderData: keepPreviousData` — gdy strona się zmienia, React Query zachowuje dane z poprzedniej strony jako placeholder (zamiast pokazywać loading spinner). `isPlaceholderData: true` gdy wyświetlane są stare dane. Prefetch następnej strony w `useEffect` — dane są gotowe w cache zanim user kliknie "Next".
> **Dlaczego `queryKey: [queryKey, page, pageSize]`?** React Query cache'uje per queryKey. Każda strona ma osobny klucz → osobny cache. Nawigacja między stronami = instant z cache (nie trzeba czekać).

// Użycie
function UserList() {
  const { data: users, page, totalPages, nextPage, prevPage, hasNextPage } =
    usePagination({
      queryKey: 'users',
      queryFn: (page, pageSize) => fetchUsers({ page, pageSize }),
      pageSize: 20,
    });

  return (
    <>
      <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
      <div>
        <button onClick={prevPage} disabled={page === 1}>Previous</button>
        <span>{page} / {totalPages}</span>
        <button onClick={nextPage} disabled={!hasNextPage}>Next</button>
      </div>
    </>
  );
}
```
</details>

---

### C3 — Optimistic Update (20 minut)

> **Zadanie:** Zaimplementuj listę todo z optimistic toggle (zaznacz/odznacz bez czekania na API)

```tsx
interface Todo {
  id: string;
  text: string;
  done: boolean;
}

// Zaimplementuj TodoList z optimistic toggle...
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
function TodoList() {
  const queryClient = useQueryClient();

  const { data: todos = [], isLoading } = useQuery({
    queryKey: ['todos'],
    queryFn: (): Promise<Todo[]> => fetch('/api/todos').then(r => r.json()),
  });

  const toggleTodo = useMutation({
    mutationFn: ({ id, done }: { id: string; done: boolean }) =>
      fetch(`/api/todos/${id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ done }),
      }),

    // 1. Optimistically update cache
    onMutate: async ({ id, done }) => {
      await queryClient.cancelQueries({ queryKey: ['todos'] });
      const previousTodos = queryClient.getQueryData<Todo[]>(['todos']);

      queryClient.setQueryData<Todo[]>(['todos'], old =>
        (old ?? []).map(todo =>
          todo.id === id ? { ...todo, done } : todo
        )
      );

      return { previousTodos };
    },

    // 2. Rollback on error
    onError: (err, variables, context) => {
      if (context?.previousTodos) {
        queryClient.setQueryData(['todos'], context.previousTodos);
      }
      toast.error('Failed to update todo');
    },

    // 3. Always invalidate (sync with server)
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });

  // Mechanizm optimistic update:
  // onMutate: snapshot → cancelQueries (anuluj in-flight) → setQueryData (UI update)
  // onError: rollback do snapshotu
  // onSettled: invalidate → refetch z serwera (sync stan)

  if (isLoading) return <div>Loading...</div>;

  return (
    <ul>
      {todos.map(todo => (
        <li
          key={todo.id}
          style={{ textDecoration: todo.done ? 'line-through' : 'none' }}
        >
          <input
            type="checkbox"
            checked={todo.done}
            onChange={() => toggleTodo.mutate({ id: todo.id, done: !todo.done })}
          />
          {todo.text}
        </li>
      ))}
    </ul>
  );
}
```

> **Mechanizm optimistic update:** `await queryClient.cancelQueries` — KLUCZOWE `await`. Bez await: cancelQueries wysyłamy ale in-flight fetch może zakończyć się i nadpisać nasz optimistic update ZANIM zaktualizujemy cache. Z await: React Query czeka na anulowanie → POTEM setQueryData → UI aktualizuje się przed odpowiedzią serwera. Context z `onMutate` jest przekazywany do `onError` przez argument `context`.
</details>

---

### C4 — Generic Table Component (25 minut)

> **Zadanie:** Stwórz w pełni typowany generyczny komponent tabeli

```tsx
// Wymagania:
// - Generyczny — działa dla dowolnego typu danych
// - Konfigurowalny — kolumny przekazywane jako prop
// - Sortowalny — klik w nagłówek sortuje
// - TypeScript — pełne typowanie

interface Column<T> {
  key: keyof T;
  header: string;
  render?: (value: T[keyof T], row: T) => React.ReactNode;
  sortable?: boolean;
}

interface TableProps<T> {
  data: T[];
  columns: Column<T>[];
  keyExtractor: (row: T) => string;
}
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
function Table<T>({ data, columns, keyExtractor }: TableProps<T>) {
  const [sortConfig, setSortConfig] = useState<{
    key: keyof T;
    direction: 'asc' | 'desc';
  } | null>(null);

  const sortedData = useMemo(() => {
    if (!sortConfig) return data;

    return [...data].sort((a, b) => {
      const aVal = a[sortConfig.key];
      const bVal = b[sortConfig.key];

      if (aVal < bVal) return sortConfig.direction === 'asc' ? -1 : 1;
      if (aVal > bVal) return sortConfig.direction === 'asc' ? 1 : -1;
      return 0;
    });
  }, [data, sortConfig]);

  const handleSort = (key: keyof T) => {
    setSortConfig(prev => {
      if (prev?.key === key) {
        return { key, direction: prev.direction === 'asc' ? 'desc' : 'asc' };
      }
      return { key, direction: 'asc' };
    });
  };

  return (
    <table>
      <thead>
        <tr>
          {columns.map(col => (
            <th
              key={String(col.key)}
              onClick={() => col.sortable && handleSort(col.key)}
              style={{ cursor: col.sortable ? 'pointer' : 'default' }}
              aria-sort={
                sortConfig?.key === col.key
                  ? sortConfig.direction === 'asc' ? 'ascending' : 'descending'
                  : 'none'
              }
            >
              {col.header}
              {sortConfig?.key === col.key && (
                <span>{sortConfig.direction === 'asc' ? ' ↑' : ' ↓'}</span>
              )}
            </th>
          ))}
        </tr>
      </thead>
      <tbody>
        {sortedData.map(row => (
          <tr key={keyExtractor(row)}>
            {columns.map(col => (
              <td key={String(col.key)}>
                {col.render
                  ? col.render(row[col.key], row)
                  : String(row[col.key])}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}

// Użycie — TypeScript inferuje typy automatycznie
<Table
  data={users}
  keyExtractor={u => u.id}
  columns={[
    { key: 'name', header: 'Name', sortable: true },
    { key: 'email', header: 'Email', sortable: true },
    {
      key: 'role',
      header: 'Role',
      render: (role) => <Badge variant={role === 'admin' ? 'danger' : 'info'}>{role}</Badge>,
    },
    {
      key: 'id',
      header: 'Actions',
      render: (_, user) => (
        <button onClick={() => deleteUser(user.id)}>Delete</button>
      ),
    },
  ]}
/>
```

> **Mechanizm:** `Table<T>` — TypeScript inferuje T z `data` (array of T). `Column<T>` używa `keyof T` — TypeScript odrzuci kolumnę z nieistniejącym kluczem. `render?: (value: T[keyof T], row: T) => ReactNode` — pozwala na custom rendering z dostępem do pełnego row. `useMemo([data, sortConfig])` — re-sortuj tylko gdy dane lub config się zmienią, nie przy każdym re-renderze.
> **Dlaczego `aria-sort`?** Atrybuty ARIA komunikują stan sortowania do czytników ekranowych. Ważne dla accessibility.
</details>

---

### C5 — Form z walidacją i submit (20 minut)

> **Zadanie:** Formularz rejestracji użytkownika z RHF + React Query

```tsx
// Wymagania:
// - Pola: name, email, password, confirmPassword, role (select)
// - Walidacja: wszystkie wymagane, email format, hasło min 8 znaków, confirm == password
// - Submit: mutacja API, loading state, błąd serwera
// - Po sukcesie: reset + redirect
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
import { useForm } from 'react-hook-form';
import { useMutation } from '@tanstack/react-query';
import { useNavigate } from 'react-router-dom';

interface RegisterFormValues {
  name: string;
  email: string;
  password: string;
  confirmPassword: string;
  role: 'user' | 'admin';
}

function RegisterForm() {
  const navigate = useNavigate();
  const queryClient = useQueryClient();

  const {
    register,
    handleSubmit,
    watch,
    reset,
    setError,
    formState: { errors, isSubmitting },
  } = useForm<RegisterFormValues>({
    defaultValues: { role: 'user' },
  });

  const password = watch('password');

  const createUser = useMutation({
    mutationFn: (data: Omit<RegisterFormValues, 'confirmPassword'>) =>
      fetch('/api/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data),
      }).then(async r => {
        if (!r.ok) throw await r.json();
        return r.json();
      }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
      reset();
      navigate('/users');
    },
    onError: (error: { field?: string; message: string }) => {
      if (error.field) {
        setError(error.field as keyof RegisterFormValues, {
          message: error.message,
        });
      } else {
        setError('root.serverError', { message: error.message });
      }
    },
  });

  const onSubmit = ({ confirmPassword, ...data }: RegisterFormValues) => {
    createUser.mutate(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      {errors.root?.serverError && (
        <div role="alert">{errors.root.serverError.message}</div>
      )}

      <label>
        Name
        <input {...register('name', { required: 'Name is required' })} />
        {errors.name && <span role="alert">{errors.name.message}</span>}
      </label>

      <label>
        Email
        <input
          type="email"
          {...register('email', {
            required: 'Email is required',
            pattern: {
              value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
              message: 'Invalid email address',
            },
          })}
        />
        {errors.email && <span role="alert">{errors.email.message}</span>}
      </label>

      <label>
        Password
        <input
          type="password"
          {...register('password', {
            required: 'Password is required',
            minLength: { value: 8, message: 'Minimum 8 characters' },
          })}
        />
        {errors.password && <span role="alert">{errors.password.message}</span>}
      </label>

      <label>
        Confirm Password
        <input
          type="password"
          {...register('confirmPassword', {
            required: 'Please confirm password',
            validate: value => value === password || 'Passwords do not match',
          })}
        />
        {errors.confirmPassword && (
          <span role="alert">{errors.confirmPassword.message}</span>
        )}
      </label>

      <label>
        Role
        <select {...register('role', { required: true })}>
          <option value="user">User</option>
          <option value="admin">Admin</option>
        </select>
      </label>

      <button type="submit" disabled={isSubmitting || createUser.isPending}>
        {createUser.isPending ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

> **Mechanizm:** RHF przechowuje wartości pól w `useRef` (nie `useState`) — zero re-renderów podczas wpisywania. `handleSubmit` wywołuje `onSubmit` tylko po przejściu walidacji. `watch('password')` MUSI być wywołany bo `confirmPassword.validate` potrzebuje bieżącej wartości — to wyjątek (watch powoduje re-render). `setError('root.serverError')` — błędy serwera trafiają do `errors.root`, nie do konkretnego pola.
> **Dlaczego `isSubmitting || createUser.isPending`?** `isSubmitting` = RHF wie że submit trwa. `createUser.isPending` = mutacja trwa. Oba mogą być true w różnych momentach — OR zapewnia button disabled przez cały czas.
</details>

---

## SEKCJA D: PYTANIA ARCHITEKTONICZNE (Odpowiedz słownie)

---

### D1 — Jak zaprojetujesz state management dla tej aplikacji?

> Aplikacja: e-commerce z koszykiem, autentykacją, listą produktów, filtrowaniem, zamówieniami.

<details>
<summary>WZORCOWA ODPOWIEDŹ</summary>

```
Server State (React Query):
  - Produkty, zamówienia, kategorie → useQuery
  - Tworzenie zamówień → useMutation
  - Cache: produkty 5 min, zamówienia 1 min

Client State (Zustand lub Context):
  - Koszyk → persisted w localStorage, Zustand
  - Preferencje UI (sidebar open, view mode) → useState lokalnie
  - Filtry → URL search params (useSearchParams)

Authentication:
  - Token → HttpOnly cookie (nie localStorage!) 
  - User data → React Query (useQuery z refetchOnMount)
  - Auth state → Context lub Zustand
```

> **Mechanizm decyzji:** "Server state vs Client state" to kluczowy podział. Server state (dane z API) = React Query — ma built-in caching, synchronizację, stale-while-revalidate. Client state (UI, preferencje) = lokalny useState/Zustand. URL jako state = `useSearchParams` — bo filtry powinny być sharable przez URL. HttpOnly cookie dla tokenów — JS nie może odczytać → bezpieczniejsze niż localStorage (XSS safe).
</details>

---

### D2 — Co byś zrobił gdy aplikacja React jest wolna?

<details>
<summary>WZORCOWA ODPOWIEDŹ</summary>

```
1. MIERZĘ — nie zgaduję
   - React DevTools Profiler → które komponenty są wolne?
   - Performance tab Chrome → JS execution time
   - Lighthouse → Web Vitals

2. Initial Load Speed
   - Code splitting (React.lazy) — lazy load routes
   - Tree shaking — usuń nieużywany kod
   - Bundle analyzer — co zajmuje miejsce?
   - Image optimization

3. Runtime Performance
   - Profiler → co trwa długo?
   - Niepotrzebne re-rendery → React.memo, useCallback
   - Kosztowne kalkulacje → useMemo
   - Długie listy → react-window (virtualizacja)
   - Zbyt dużo kontekstów → rozdziel

4. Network
   - React Query staleTime → mniej refetchów
   - Prefetching → dane gotowe przed kliknięciem
   - Optimistic updates → nie czekaj na server

5. Weryfikuję — measure po każdej zmianie
```

> **Mechanizm podejścia:** "Measure first" — bez pomiaru możesz optymalizować coś co nie jest bottleneck (pre-mature optimization). React DevTools Profiler pokazuje "why did this render" — identyfikujesz konkretne komponenty. React.memo + useCallback rozwiązują nadmiarowe re-rendery. Virtualizacja rozwiązuje problem "renderuję 10,000 elementów". Code splitting rozwiązuje "zbyt duży initial bundle". Każda technika ma inny problem który rozwiązuje.
</details>

---

## SEKCJA E: SZYBKIE PYTANIA — Flash Cards

---

**Q: Różnica React.memo vs useMemo?**
> A: `React.memo` memoizuje KOMPONENT — React nie re-renderuje go jeśli props są identyczne (shallow compare). `useMemo` memoizuje WARTOŚĆ (wynik funkcji) wewnątrz komponentu.
> **Mechanizm:** `React.memo` owija komponent i porównuje poprzednie vs nowe props przed każdym re-renderem rodzica. `useMemo` przechowuje wynik i re-oblicza tylko gdy deps się zmieniły. Oba "zapamiętują" ale na różnych poziomach: komponent vs wartość.

**Q: Co to jest "lifting state up"?**
> A: Przeniesienie stanu do wspólnego rodzica gdy dwa child components muszą go współdzielić.
> **Mechanizm:** React dane płyną w dół (props), eventy w górę (callbacks). Gdy dwa siblings muszą widzieć ten sam stan, jedynym miejscem które obie mogą czytać jest wspólny rodzic. Rodzic trzyma stan i przekazuje go przez props + callback do obu dzieci.

**Q: Jak uniknąć prop drilling?**
> A: Context API (dla rzadko zmieniających się danych), Composition (`children` props), stan globalny (Zustand), URL params (`useSearchParams`).
> **Mechanizm:** Prop drilling = przekazywanie props przez komponenty które ich nie używają, tylko "przepuszczają". Każde rozwiązanie ma inny koszt: Context re-renderuje wszystkich subscribers, Zustand izoluje re-rendery, URL dodaje do historii przeglądarki.

**Q: Co robi React.StrictMode?**
> A: W trybie dev: dwukrotnie wywołuje render i efekty (by wykryć side effects w render phase), sprawdza deprecated API.
> **Mechanizm:** Render phase ma być "czysta" (pure function). Double invoke ujawnia side effects — jeśli funkcja jest idempotentna, dwukrotne wywołanie = ten sam wynik. Jeśli nie (np. fetch w render) — widoczny błąd. W produkcji StrictMode jest wyłączany — zero overhead.

**Q: Czym jest hydration?**
> A: Proces w SSR gdy React "ożywia" statyczny HTML — przyczepia event handlers i tworzy Virtual DOM pasujący do istniejącego HTML.
> **Mechanizm:** SSR: serwer renderuje do HTML string → przeglądarka wyświetla HTML (fast!). Hydration: React parsuje istniejący DOM zamiast tworzyć od zera → przyczepia eventy → synchronizuje VDOM z DOM. Mismatch między serwerowym a klienckim renderem = hydration error.

**Q: Co to jest Suspense?**
> A: Komponent który pokazuje `fallback` podczas gdy child "czeka" (lazy loading, data fetching przez `use()`/`useSuspenseQuery`).
> **Mechanizm:** Child "rzuca" Promise (throw Promise) gdy dane nie są gotowe. React łapie Promise (jak Error Boundary łapie Error) → renderuje fallback. Gdy Promise resolve → React próbuje ponownie renderować child.

**Q: Różnica między controlled a uncontrolled component?**
> A: Controlled → React jest "source of truth" (input `value` + `onChange`). Uncontrolled → DOM jest "source of truth" (useRef do odczytu gdy potrzeba).
> **Mechanizm:** Controlled: React "kontroluje" co jest w DOM — przy każdym render ustawia `value` na state. Uncontrolled: DOM sam zarządza wartością, React tylko ją czyta (przez ref). React Hook Form używa uncontrolled → zero re-renderów podczas wpisywania.

**Q: Co robi key w liście?**
> A: Pomaga React identyfikować elementy przy reconciliation. Zmiana key → unmount + remount. Stabilny key → update (zachowanie stanu).
> **Mechanizm:** React porównuje drzewa VDOM — key pozwala dopasować "stary" element z "nowym". Bez key (lub z index): React guesses na podstawie pozycji → błędne dopasowania przy reorder/delete. Z stable key (ID): React wie dokładnie który element przetrwał.

**Q: Kiedy useEffect a kiedy useLayoutEffect?**
> A: `useEffect` → asynchronicznie po renderze (po malowaniu przez przeglądarkę) — 99% przypadków. `useLayoutEffect` → synchronicznie po DOM update, PRZED malowaniem — gdy widzisz migotanie UI.
> **Mechanizm:** `useLayoutEffect` blokuje browser paint — gwarantuje że DOM jest zmierzony/zmieniony zanim użytkownik zobaczy render. Używaj dla: czytania DOM (getBoundingClientRect), animacji które muszą startować ze zmierzonej pozycji. Uwaga: blokuje → laggy UI jeśli wolny.

**Q: Co to jest ErrorBoundary?**
> A: Klasowy komponent (tylko class, nie function) który łapie błędy renderowania w drzewie dzieci i wyświetla fallback UI zamiast crash całej aplikacji.
> **Mechanizm:** `componentDidCatch(error, info)` i `getDerivedStateFromError(error)` — lifecycle metody dostępne tylko w class components (dlatego brak function equivalent). Error Boundaries NIE łapią błędów w: event handlerach, async code, SSR, samym Error Boundary.

**Q: Różnica między staleTime a gcTime?**
> A: `staleTime` → jak długo dane są "świeże" (zero refetch). `gcTime` (dawniej cacheTime) → jak długo NIEUŻYWANE dane są w cache przed garbage collection.
> **Mechanizm:** Dane mogą być "stale" ale nadal w cache. Gdy robisz nowy useQuery: dostają stare dane natychmiast (z cache) + background refetch. `gcTime` liczy się od momentu gdy ostatni subscriber odmontuje — po tym czasie dane są usuwane z cache.

**Q: Co to jest optimistic update?**
> A: Aktualizacja UI PRZED otrzymaniem odpowiedzi z serwera, rollback przy błędzie.
> **Mechanizm:** `onMutate` → snapshot + setQueryData (UI update). Request do serwera. `onSuccess` → invalidate (sync). `onError` → rollback do snapshotu. Użytkownik widzi natychmiastową odpowiedź (good UX) zamiast czekać na network round-trip.

**Q: Jak testować asynchroniczne operacje z RTL?**
> A: `findBy*` (zwraca Promise, czeka na element), `waitFor` (czeka na asercję, polling co 50ms), `waitForElementToBeRemoved` (czeka na zniknięcie).
> **Mechanizm:** `getBy*` — synchroniczne, rzuca natychmiast jeśli nie ma. `findBy*` — asynchroniczne, czeka max 1000ms. `waitFor` — powtarza asercję aż przejdzie lub timeout. Użyj `findBy*` dla "element pojawi się", `waitFor` dla bardziej złożonych asercji.

**Q: Co to jest MSW?**
> A: Mock Service Worker — interceptuje requesty HTTP na poziomie Service Worker (w przeglądarce) lub Node.js interceptora, bez mockowania `fetch`/`axios`.
> **Mechanizm:** W testach (Node): MSW instaluje interceptor na poziomie node — `fetch()` trafia do MSW zamiast sieci. W dev (browser): Service Worker przechwytuje requesty zanim dotrą do sieci. Twój kod wywołuje prawdziwe `fetch()` — zero mockowania implementacji.

**Q: Jak działa reconciliation?**
> A: React porównuje poprzednie i nowe Virtual DOM (diffing algorytm), aplikuje minimalne zmiany do prawdziwego DOM.
> **Mechanizm:** React diff: (1) różne typy elementów → destroy + create. (2) Ten sam typ → update attrs. (3) Listy → matching po `key`. Kompeksowość: O(n) dzięki heurystykom (zamiast O(n³) dla pełnego diff drzew).

**Q: Czym jest Fiber?**
> A: Reimplementacja core React (od v16) — każdy element drzewa = Fiber node. Pozwala przerywać i wznawiać rendering (concurrent features: Suspense, useTransition).
> **Mechanizm:** Fiber = linked list (nie drzewo rekurencyjne). React może "zatrzymać" pracę po dowolnym fiber node i wrócić do głównej pętli przeglądarki. Stare rendering: synchroniczne call stack (nie można przerwać). Fiber: cooperative multitasking.

**Q: Co to jest trunk-based development?**
> A: Wszyscy commitują do jednej gałęzi (main/trunk), feature branche żyją max 1-2 dni, feature flags ukrywają niedokończone funkcje.
> **Mechanizm:** Eliminuje "merge hell" (im dłużej branch żyje, tym więcej conflictów). Ciągła integracja → ciągłe wykrywanie problemów. Feature flags = deploy bez release — możesz mergować niedokończony kod.

**Q: Kiedy użyjesz useReducer?**
> A: Gdy state jest złożony/powiązany (wiele zmiennych które zmieniają się razem), gdy logika aktualizacji jest skomplikowana (maszyna stanów), gdy chcesz testowalnej logiki.
> **Mechanizm:** Reducer to czysta funkcja (state, action) → newState. Łatwa do testowania (unit test bez React). Atomowe aktualizacje: jedna akcja może zmienić kilka pól state jednocześnie (zamiast kilku `setState` → kilka re-renderów w React 17).
