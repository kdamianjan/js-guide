# Live Coding Hard — Trudne Zadania Senior Level

> Zadania z tego pliku pojawiają się w rozmowach w Google, Meta, Zalando.
> Każde ma: OPIS → WSKAZÓWKI → ROZWIĄZANIE → DLACZEGO TO DZIAŁA

---

## H1 — Undo/Redo z useReducer (25 min)

> **Zadanie:** Edytor tekstu z funkcją cofania (Ctrl+Z) i ponownego wykonania (Ctrl+Y).
> Historia ostatnich 20 operacji.
>
> **Dlaczego senior:** wymaga myślenia o niezmienności state, historii jako "stosu", czystych reducerów.

**Wskazówka:** `state = { past: T[], present: T, future: T[] }`. Undo: przesuń present do future, poprzedni past → present.

<details>
<summary>ROZWIĄZANIE + WYJAŚNIENIE</summary>

```tsx
// Mechanizm:
// past    = stos poprzednich stanów (LIFO — last in, first out)
// present = aktualny stan
// future  = stos "cofniętych" stanów (dla redo)

// UNDO: past[last] → present → future.push
// REDO: future[last] → present → past.push
// Nowa akcja: wyczyszcza future (nie można redo po nowej akcji)

interface HistoryState<T> {
  past: T[];
  present: T;
  future: T[];
}

type HistoryAction<T> =
  | { type: 'UPDATE'; payload: T }
  | { type: 'UNDO' }
  | { type: 'REDO' };

const MAX_HISTORY = 20;

function historyReducer<T>(
  state: HistoryState<T>,
  action: HistoryAction<T>
): HistoryState<T> {
  switch (action.type) {
    case 'UPDATE': {
      const past = [...state.past, state.present].slice(-MAX_HISTORY);
      return {
        past,
        present: action.payload,
        future: [], // Nowa akcja → wyczyść future
      };
    }
    case 'UNDO': {
      if (state.past.length === 0) return state; // Nic do cofnięcia
      const previous = state.past[state.past.length - 1];
      return {
        past: state.past.slice(0, -1),
        present: previous,
        future: [state.present, ...state.future],
      };
    }
    case 'REDO': {
      if (state.future.length === 0) return state; // Nic do powtórzenia
      const next = state.future[0];
      return {
        past: [...state.past, state.present],
        present: next,
        future: state.future.slice(1),
      };
    }
    default:
      return state;
  }
}

// Generic hook
function useUndoable<T>(initialValue: T) {
  const [{ past, present, future }, dispatch] = useReducer(
    historyReducer<T>,
    { past: [], present: initialValue, future: [] }
  );

  return {
    value: present,
    set: (value: T) => dispatch({ type: 'UPDATE', payload: value }),
    undo: () => dispatch({ type: 'UNDO' }),
    redo: () => dispatch({ type: 'REDO' }),
    canUndo: past.length > 0,
    canRedo: future.length > 0,
    historySize: past.length,
  };
}

// Komponent
function TextEditor() {
  const { value, set, undo, redo, canUndo, canRedo } = useUndoable('');

  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      if ((e.ctrlKey || e.metaKey) && e.key === 'z') {
        e.preventDefault();
        if (e.shiftKey) redo(); // Ctrl+Shift+Z
        else undo();            // Ctrl+Z
      }
      if ((e.ctrlKey || e.metaKey) && e.key === 'y') {
        e.preventDefault();
        redo(); // Ctrl+Y
      }
    };

    window.addEventListener('keydown', handleKeyDown);
    return () => window.removeEventListener('keydown', handleKeyDown);
  }, [undo, redo]);

  return (
    <div>
      <div>
        <button onClick={undo} disabled={!canUndo} title="Ctrl+Z">↩ Undo</button>
        <button onClick={redo} disabled={!canRedo} title="Ctrl+Y">↪ Redo</button>
      </div>
      <textarea
        value={value}
        onChange={e => set(e.target.value)}
        rows={10}
        cols={50}
      />
    </div>
  );
}

// Dlaczego tak działa:
// - Reducer jest CZYSTĄ funkcją → łatwe testowanie
// - Niezmienność: zawsze nowe tablice (slice, spread) → React wykrywa zmiany
// - Debounce dla dużych tekstów → nie zapisuj co każdą literę!
// - W produkcji: debounce dispatch UPDATE lub grupuj zmiany
```

> **Mechanizm Undo/Redo:** `past` = stos (LIFO). `undo` zdejmuje `past.pop()` i staje się nowym `present`, stary `present` trafia do `future`. `redo` odwrotnie. Nowa akcja (`UPDATE`) czyści `future` — nie możesz redo po nowej edycji (jak w każdym edytorze tekstu). `.slice(-MAX_HISTORY)` = ograniczenie pamięci — past rośnie max do 20 elementów.
> **Dlaczego useReducer a nie useState?** Reducer jest czystą funkcją — łatwy w testowaniu unit testami (bez React, bez DOM). Logika `UNDO`/`REDO` jest złożona i powiązana — reducer trzyma ją w jednym miejscu.
</details>

---

## H2 — useIntersectionObserver (15 min)

> **Zadanie:** Hook który używa Intersection Observer API do lazy loadingu i infinite scroll.
>
> **Dlaczego senior:** wymaga wiedzy o Web API, cleanup, useCallback stability.

**Wskazówka:** `IntersectionObserver` obserwuje element. Callback gdy element wchodzi/wychodzi z viewport.

<details>
<summary>ROZWIĄZANIE + WYJAŚNIENIE</summary>

```tsx
// Dlaczego nie scroll event?
// scroll event → setki wywołań przy każdym ruchu → performance problem
// IntersectionObserver → tylko gdy element przekracza próg → efektywne

// > Mechanizm: IO (Intersection Observer) = przeglądarka native API.
// > Wywołuje callback gdy element przekroczy threshold (% widoczności).
// > Jest off-main-thread — nie blokuje JS, efficient nawet dla wielu elementów.

interface UseIntersectionObserverOptions {
  threshold?: number;    // 0 = jakikolwiek piksel, 1 = cały element
  rootMargin?: string;   // "200px" = trigger 200px przed wejściem w viewport
  root?: Element | null; // null = viewport
}

function useIntersectionObserver(
  options: UseIntersectionObserverOptions = {}
): [React.RefCallback<Element>, boolean] {
  const { threshold = 0, rootMargin = '0px', root = null } = options;
  const [isIntersecting, setIsIntersecting] = useState(false);

  // ref callback zamiast useRef — pozwala reagować na podpięcie/odpięcie
  const ref = useCallback((node: Element | null) => {
    if (!node) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        setIsIntersecting(entry.isIntersecting);
      },
      { threshold, rootMargin, root }
    );

    observer.observe(node);

    return () => observer.disconnect(); // Cleanup gdy node się zmienia
  }, [threshold, rootMargin, root]);

  return [ref, isIntersecting];
}

// Użycie 1: Lazy loading image
function LazyImage({ src, alt }: { src: string; alt: string }) {
  const [ref, isVisible] = useIntersectionObserver({ rootMargin: '200px' });
  const [loaded, setLoaded] = useState(false);

  return (
    <div ref={ref} style={{ minHeight: 200 }}>
      {isVisible && (
        <img
          src={src}
          alt={alt}
          onLoad={() => setLoaded(true)}
          style={{ opacity: loaded ? 1 : 0, transition: 'opacity 0.3s' }}
        />
      )}
    </div>
  );
}

// Użycie 2: Infinite scroll
function InfiniteList() {
  const [sentinelRef, isVisible] = useIntersectionObserver({ threshold: 0.1 });

  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteQuery({
    queryKey: ['items'],
    queryFn: ({ pageParam }) => fetchItems({ page: pageParam }),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => lastPage.nextPage,
  });

  // Automatycznie ładuj gdy sentinel jest widoczny
  useEffect(() => {
    if (isVisible && hasNextPage && !isFetchingNextPage) {
      fetchNextPage();
    }
  }, [isVisible, hasNextPage, isFetchingNextPage, fetchNextPage]);

  const allItems = data?.pages.flatMap(page => page.items) ?? [];

  return (
    <ul>
      {allItems.map(item => <li key={item.id}>{item.name}</li>)}

      {/* Sentinel element — gdy wejdzie w viewport → załaduj więcej */}
      <li ref={sentinelRef} aria-hidden>
        {isFetchingNextPage ? <Spinner /> : null}
        {!hasNextPage ? 'No more items' : null}
      </li>
    </ul>
  );
}
```

> **Mechanizm Infinite Scroll z IO:** "Sentinel" = niewidoczny element na końcu listy. Gdy sentinel wejdzie w viewport → IO callback → `fetchNextPage()`. `useInfiniteQuery`: `data.pages` = tablica stron. `flatMap` spłaszcza: `[{items: [a,b]}, {items: [c,d]}]` → `[a,b,c,d]`. `getNextPageParam` = skąd React Query wie jaki pageParam przekazać do następnego fetcha.
> **Mechanizm `ref callback`:** Zamiast `useRef`, używamy ref callback (`useCallback((node) => ...)`). Pozwala to na obserwowanie KIEDY element jest zamontowany. `useRef` + `useEffect` mogłoby przeoczyć sytuację gdy element jest warunkowo renderowany.
</details>

---

## H3 — Auth Flow: Login + Token Refresh + Protected Routes (30 min)

> **Zadanie:** Pełny flow autentykacji:
> - Login (username/password) → access token + refresh token
> - Protected routes sprawdzają token
> - Automatyczny refresh gdy token wygaśnie (401 handler w axios interceptor)
> - Wylogowanie z czyszczeniem stanu
>
> **Dlaczego senior:** kompleksowe, wymaga znajomości interceptorów, React Context, React Router.

<details>
<summary>ROZWIĄZANIE + WYJAŚNIENIE</summary>

```tsx
// Dlaczego access + refresh token?
// Access token: krótki TTL (15 min) — mały wpływ gdy skradziony
// Refresh token: długi TTL (7 dni) — tylko do odświeżania access token
// Nie trzymaj tokenów w localStorage! (XSS) → HttpOnly cookie (serwer ustawia)
// Jeśli musisz client-side → memory (state) dla access, refresh cookie

// > Mechanizm tokenów:
// > localStorage = dostępne przez JS → XSS attack może wykraść token
// > HttpOnly cookie = przeglądarka wysyła automatycznie, JS nie może odczytać → bezpieczne
// > Access token w memory (state) = znika przy odświeżeniu strony → refresh token w cookie restoruje sesję

// 1. Auth Context
interface AuthState {
  user: User | null;
  accessToken: string | null;
  isLoading: boolean;
}

const AuthContext = createContext<{
  state: AuthState;
  login: (credentials: LoginDto) => Promise<void>;
  logout: () => void;
} | null>(null);

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be inside AuthProvider');
  return ctx;
}

// 2. Auth Provider
export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [state, setState] = useState<AuthState>({
    user: null,
    accessToken: null,
    isLoading: true, // Check existing session on mount
  });

  // Przy starcie: sprawdź czy mamy sesję (refresh token w cookie)
  useEffect(() => {
    const restoreSession = async () => {
      try {
        const { accessToken, user } = await api.refreshToken(); // Wywołuje /auth/refresh
        setState({ user, accessToken, isLoading: false });
      } catch {
        setState({ user: null, accessToken: null, isLoading: false });
      }
    };
    restoreSession();
  }, []);

  const login = async (credentials: LoginDto) => {
    const { accessToken, user } = await api.login(credentials);
    setState({ user, accessToken, isLoading: false });
  };

  const logout = useCallback(async () => {
    await api.logout(); // Unieważnij refresh token na serwerze
    setState({ user: null, accessToken: null, isLoading: false });
  }, []);

  return (
    <AuthContext.Provider value={{ state, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// 3. Axios Interceptor — automatyczny refresh
// (Ustaw RAZ przy starcie aplikacji)
function setupAxiosInterceptors(
  getToken: () => string | null,
  onRefresh: (newToken: string) => void,
  onLogout: () => void
) {
  // Request interceptor — dodaj token do każdego requesta
  axios.interceptors.request.use(config => {
    const token = getToken();
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  });

  // Response interceptor — obsłuż 401
  let isRefreshing = false;
  let pendingRequests: Array<(token: string) => void> = [];

  axios.interceptors.response.use(
    response => response, // Success — nic nie rób
    async error => {
      const originalRequest = error.config;

      if (error.response?.status === 401 && !originalRequest._retry) {
        originalRequest._retry = true;

        if (isRefreshing) {
          // Już refreshujemy — czekaj na nowy token
          return new Promise(resolve => {
            pendingRequests.push(token => {
              originalRequest.headers.Authorization = `Bearer ${token}`;
              resolve(axios(originalRequest));
            });
          });
        }

        isRefreshing = true;

        try {
          const { accessToken } = await api.refreshToken();
          onRefresh(accessToken);

          // Wykonaj wszystkie czekające requesty z nowym tokenem
          pendingRequests.forEach(cb => cb(accessToken));
          pendingRequests = [];

          originalRequest.headers.Authorization = `Bearer ${accessToken}`;
          return axios(originalRequest); // Ponów oryginalny request
        } catch (refreshError) {
          onLogout(); // Refresh token wygasł → wyloguj
          return Promise.reject(refreshError);
        } finally {
          isRefreshing = false;
        }
      }

      return Promise.reject(error);
    }
  );
}

// 4. Protected Route
function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { state } = useAuth();
  const location = useLocation();

  if (state.isLoading) {
    return <FullPageLoader />; // Sprawdzamy sesję
  }

  if (!state.user) {
    // Zachowaj dokąd próbował wejść
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <>{children}</>;
}

// 5. Login Page
function LoginPage() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();
  const from = location.state?.from?.pathname ?? '/dashboard';

  const { register, handleSubmit } = useForm<LoginDto>();

  const onSubmit = async (data: LoginDto) => {
    await login(data);
    navigate(from, { replace: true });
  };

  return <form onSubmit={handleSubmit(onSubmit)}>...</form>;
}
```
</details>

---

## H4 — Drag and Drop (bez biblioteki) (25 min)

> **Zadanie:** Sortowalna lista drag&drop używając HTML5 Drag and Drop API.
>
> **Dlaczego senior:** wymaga wiedzy o Drag API, niemiennym state, referencjach do elementów.

<details>
<summary>ROZWIĄZANIE + WYJAŚNIENIE</summary>

```tsx
// HTML5 Drag API events:
// dragstart  → zaczęto przeciągać element
// dragover   → element jest przeciągany nad targetem (musi e.preventDefault()!)
// dragenter  → element wchodzi nad targetem
// dragleave  → element wychodzi z targetu
// drop       → upuszczono element
// dragend    → koniec przeciągania

interface DragItem {
  id: string;
  content: string;
}

function DragDropList() {
  const [items, setItems] = useState<DragItem[]>([
    { id: '1', content: 'Item 1' },
    { id: '2', content: 'Item 2' },
    { id: '3', content: 'Item 3' },
    { id: '4', content: 'Item 4' },
  ]);

  const dragItemRef = useRef<number | null>(null); // Index przeciąganego
  const dragOverItemRef = useRef<number | null>(null); // Index celu

  const handleDragStart = (index: number) => {
    dragItemRef.current = index;
  };

  const handleDragOver = (e: React.DragEvent, index: number) => {
    e.preventDefault(); // KONIECZNE — bez tego drop nie zadziała!
    dragOverItemRef.current = index;
  };

  const handleDrop = (e: React.DragEvent) => {
    e.preventDefault();

    if (
      dragItemRef.current === null ||
      dragOverItemRef.current === null ||
      dragItemRef.current === dragOverItemRef.current
    ) {
      return;
    }

    const newItems = [...items];
    const draggedItem = newItems[dragItemRef.current];

    // Usuń z oryginalnej pozycji
    newItems.splice(dragItemRef.current, 1);
    // Wstaw w nowej pozycji
    newItems.splice(dragOverItemRef.current, 0, draggedItem);

    dragItemRef.current = null;
    dragOverItemRef.current = null;

    setItems(newItems);
  };

  const handleDragEnd = () => {
    dragItemRef.current = null;
    dragOverItemRef.current = null;
  };

  return (
    <ul style={{ listStyle: 'none', padding: 0 }}>
      {items.map((item, index) => (
        <li
          key={item.id}
          draggable
          onDragStart={() => handleDragStart(index)}
          onDragOver={e => handleDragOver(e, index)}
          onDrop={handleDrop}
          onDragEnd={handleDragEnd}
          style={{
            padding: '12px 16px',
            margin: '4px 0',
            background: dragItemRef.current === index ? '#ddd' : '#f5f5f5',
            border: '1px solid #ccc',
            borderRadius: 4,
            cursor: 'grab',
            userSelect: 'none',
          }}
        >
          ≡ {item.content}
        </li>
      ))}
    </ul>
  );
}

// Dlaczego useRef zamiast useState dla dragItemRef?
// Przechowywanie indeksu który przeciągamy NIE wymaga re-renderu
// useState → re-render przy dragStart → miga UI, gorsza UX
// useRef → mutuj bez re-renderu → płynne drag
```
</details>

---

## H5 — useClickOutside Hook (10 min)

> **Zadanie:** Hook który wywołuje callback gdy kliknięto POZA danym elementem.
> Użycie: zamykanie dropdownów, modali.

<details>
<summary>ROZWIĄZANIE + WYJAŚNIENIE</summary>

```tsx
// Dlaczego addEventListener na document, nie na element?
// Klik na ZEWNĄTRZ elementu nie bubbluje do elementu!
// Musimy nasłuchiwać na document i sprawdzić czy kliknięto POZA

function useClickOutside<T extends HTMLElement>(
  callback: () => void
): React.RefObject<T> {
  const ref = useRef<T>(null);

  useEffect(() => {
    const handleClick = (event: MouseEvent) => {
      // Czy kliknięto poza elementem?
      if (ref.current && !ref.current.contains(event.target as Node)) {
        callback();
      }
    };

    // mousedown zamiast click — zamyka PRZED onClickem przycisku "Open"
    // (unikasz race condition: klik na przycisk → otwiera → zaraz zamyka)
    document.addEventListener('mousedown', handleClick);
    return () => document.removeEventListener('mousedown', handleClick);
  }, [callback]);

  return ref;
}

// Użycie
function Dropdown() {
  const [isOpen, setIsOpen] = useState(false);
  const dropdownRef = useClickOutside<HTMLDivElement>(() => setIsOpen(false));

  return (
    <div ref={dropdownRef} style={{ position: 'relative' }}>
      <button onClick={() => setIsOpen(o => !o)}>
        {isOpen ? 'Close' : 'Open'} ▾
      </button>

      {isOpen && (
        <ul
          style={{
            position: 'absolute',
            top: '100%',
            background: 'white',
            border: '1px solid #ccc',
            listStyle: 'none',
            padding: 0,
          }}
        >
          <li><button>Option 1</button></li>
          <li><button>Option 2</button></li>
        </ul>
      )}
    </div>
  );
}

// Problem: callback powinien być stable!
// Jeśli callback to inline arrow w komponencie → nowa referencja co render
// → useEffect re-runs → event listener add/remove co render

// Rozwiązanie: useCallback lub useEvent pattern
function useClickOutside<T extends HTMLElement>(
  callback: () => void
): React.RefObject<T> {
  const ref = useRef<T>(null);
  const callbackRef = useRef(callback);

  useEffect(() => {
    callbackRef.current = callback; // Zawsze aktualna
  });

  useEffect(() => {
    const handler = (event: MouseEvent) => {
      if (ref.current && !ref.current.contains(event.target as Node)) {
        callbackRef.current(); // Wywołaj aktualny callback
      }
    };

    document.addEventListener('mousedown', handler);
    return () => document.removeEventListener('mousedown', handler);
  }, []); // Pusta deps — tylko raz, callback przez ref

  return ref;
}
```
</details>

---

## H6 — Autocomplete z Keyboard Navigation (25 min)

> **Zadanie:** Komponent autocomplete (combobox) który:
> - Pokazuje sugestie podczas wpisywania (debounced)
> - Nawigacja klawiaturą (↑↓ Enter Escape)
> - Dostępny (ARIA combobox pattern)
> - React Query dla sugestii

<details>
<summary>ROZWIĄZANIE + WYJAŚNIENIE</summary>

```tsx
function Autocomplete({
  onSelect,
  placeholder = 'Search...',
}: {
  onSelect: (value: string) => void;
  placeholder?: string;
}) {
  const [inputValue, setInputValue] = useState('');
  const [isOpen, setIsOpen] = useState(false);
  const [activeIndex, setActiveIndex] = useState(-1); // -1 = nic nie zaznaczone
  const listboxId = useId();
  const inputRef = useRef<HTMLInputElement>(null);

  const debouncedQuery = useDebounce(inputValue, 300);

  const { data: suggestions = [] } = useQuery({
    queryKey: ['autocomplete', debouncedQuery],
    queryFn: () => fetchSuggestions(debouncedQuery),
    enabled: debouncedQuery.length >= 2,
    staleTime: 1000 * 60,
  });

  // Zamknij przy zmianie debouncedQuery
  useEffect(() => {
    setActiveIndex(-1);
    setIsOpen(debouncedQuery.length >= 2 && suggestions.length > 0);
  }, [debouncedQuery, suggestions]);

  const handleKeyDown = (e: React.KeyboardEvent) => {
    switch (e.key) {
      case 'ArrowDown':
        e.preventDefault();
        setActiveIndex(i => Math.min(i + 1, suggestions.length - 1));
        break;
      case 'ArrowUp':
        e.preventDefault();
        setActiveIndex(i => Math.max(i - 1, -1));
        break;
      case 'Enter':
        if (activeIndex >= 0 && isOpen) {
          e.preventDefault();
          handleSelect(suggestions[activeIndex]);
        }
        break;
      case 'Escape':
        setIsOpen(false);
        setActiveIndex(-1);
        break;
    }
  };

  const handleSelect = (value: string) => {
    setInputValue(value);
    setIsOpen(false);
    setActiveIndex(-1);
    onSelect(value);
    inputRef.current?.focus();
  };

  // ARIA combobox pattern
  return (
    <div style={{ position: 'relative' }}>
      <input
        ref={inputRef}
        role="combobox"
        aria-expanded={isOpen}
        aria-controls={listboxId}
        aria-activedescendant={activeIndex >= 0 ? `option-${activeIndex}` : undefined}
        aria-autocomplete="list"
        value={inputValue}
        onChange={e => setInputValue(e.target.value)}
        onKeyDown={handleKeyDown}
        onFocus={() => suggestions.length > 0 && setIsOpen(true)}
        placeholder={placeholder}
      />

      {isOpen && (
        <ul
          id={listboxId}
          role="listbox"
          style={{
            position: 'absolute',
            top: '100%',
            left: 0,
            right: 0,
            background: 'white',
            border: '1px solid #ccc',
            listStyle: 'none',
            margin: 0,
            padding: 0,
            maxHeight: 200,
            overflow: 'auto',
            zIndex: 1000,
          }}
        >
          {suggestions.map((suggestion, index) => (
            <li
              key={suggestion}
              id={`option-${index}`}
              role="option"
              aria-selected={index === activeIndex}
              onMouseDown={e => {
                e.preventDefault(); // Zapobiega blur na input
                handleSelect(suggestion);
              }}
              style={{
                padding: '8px 12px',
                background: index === activeIndex ? '#e8f0fe' : 'white',
                cursor: 'pointer',
              }}
            >
              {suggestion}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

// Dlaczego onMouseDown zamiast onClick na opcjach?
// onClick fires AFTER onBlur
// onBlur na input → zamknij listę → onClick nie odpala (lista znikła)
// onMouseDown fires BEFORE onBlur → zaznaczamy opcję zanim lista zniknie
// e.preventDefault() w onMouseDown → input nie traci focusu
```
</details>

---

## H7 — "Co Zwróci?" — Hardkorowe Przykłady

### HQ1 — Closure w Event Listener

```tsx
function Component() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const button = document.getElementById('btn');
    button?.addEventListener('click', () => {
      console.log('count:', count);
    });
  }, []); // ← pusta deps!

  return (
    <>
      <button id="btn">Log count</button>
      <button onClick={() => setCount(c => c + 1)}>+</button>
      <div>{count}</div>
    </>
  );
}

// Po kliknięciu "+" 3 razy, potem "Log count":
// Co wyloguje?
```

**ODPOWIEDŹ:** `count: 0` — stale closure! Event listener dodany przy mount z `count=0`. Mimo że wyświetlany count = 3, listener widzi stare `count`.

**Naprawienie:** Użyj `useRef` lub dodaj count do deps (ale wtedy stary listener nie jest usuwany bez cleanup!).

```tsx
// ✅ Z cleanup
useEffect(() => {
  const handler = () => console.log('count:', count);
  document.getElementById('btn')?.addEventListener('click', handler);
  return () => document.getElementById('btn')?.removeEventListener('click', handler);
}, [count]); // Dodaj count + cleanup
```

---

### HQ2 — Promise + setState + Unmount

```tsx
function UserCard({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [mounted, setMounted] = useState(true);

  useEffect(() => {
    setMounted(true);

    fetch(`/api/users/${userId}`)
      .then(r => r.json())
      .then(data => {
        console.log('mounted:', mounted); // Co tu widać?
        if (mounted) setUser(data);
      });

    return () => {
      setMounted(false);
    };
  }, [userId]);

  return <div>{user?.name}</div>;
}
```

**ODPOWIEDŹ:** `mounted` zawsze będzie `true` w then callback — STALE CLOSURE! `mounted` w closure to wartość z momentu tworzenia funkcji (zawsze `true` na start efektu).

`setMounted(false)` w cleanup zmienia STATE ale closure już "zamroziła" `mounted=true`.

**Naprawienie:** Użyj `ref` zamiast `state` dla flagi:
```tsx
useEffect(() => {
  let isMounted = true; // Lokalna zmienna (nie state!) — closure BEZPIECZNIE ją widzi

  fetch(`/api/users/${userId}`)
    .then(r => r.json())
    .then(data => {
      if (isMounted) setUser(data); // Teraz to działa!
    });

  return () => { isMounted = false; }; // Cleanup mutuje zmienną lokalną
}, [userId]);
```

---

### HQ3 — Context + React.memo

```tsx
const CountContext = createContext(0);

const Child = React.memo(() => {
  const count = useContext(CountContext);
  console.log('Child render');
  return <div>{count}</div>;
});

function Parent() {
  const [count, setCount] = useState(0);
  const [other, setOther] = useState(0);

  return (
    <CountContext.Provider value={count}>
      <button onClick={() => setCount(c => c + 1)}>Count+</button>
      <button onClick={() => setOther(c => c + 1)}>Other+</button>
      <Child />
    </CountContext.Provider>
  );
}

// Co zostanie zalogowane gdy:
// A) Klikniesz "Count+" ?
// B) Klikniesz "Other+" ?
```

**ODPOWIEDŹ:**
- A) "Child render" — count się zmieniło → context się zmienił → Child re-renderuje (nawet z React.memo! Context override'uje memo)
- B) NIE "Child render" — React.memo ZADZIAŁAŁ. `other` się zmieniło, ale props Child się nie zmieniły, CONTEXT się nie zmienił → memo blokuje re-render

**Kluczowy insight:** `React.memo` chroni przed re-renderem z powodu zmiany props rodzica. Ale `useContext` bezpośrednio subskrybuje do kontekstu — zmiana kontekstu → re-render niezależnie od memo.

---

### HQ4 — TypeScript: Jaki jest typ?

```tsx
function merge<T extends object, U extends object>(a: T, b: U): T & U {
  return { ...a, ...b };
}

const result = merge({ name: 'Alice', age: 30 }, { age: '25', city: 'Warsaw' });
// Jaki jest typ result.age?
```

**ODPOWIEDŹ:** `number & string = never`

Intersection: `{ name: string; age: number }` & `{ age: string; city: string }` = `{ name: string; age: number & string; city: string }` = `{ name: string; age: never; city: string }`

W runtime `result.age` = `'25'` (spread nadpisuje) ale TypeScript typuje to jako `never` — typ i runtime się rozchodzą!

---

## SZYBKA ŚCIĄGA — Mechanizmy Hard

```
Undo/Redo     → { past[], present, future[] } — stale/redo przez przesuwanie
IntersectionObserver → Web API, O(1) vs O(n) scroll events, cleanup disconnect()
Auth flow     → access (memory) + refresh (cookie), interceptor retry na 401
Drag & Drop   → dragstart/dragover(preventDefault!)/drop, useRef dla indeksów
useClickOutside → document.addEventListener, mousedown przed blur, zawsze cleanup
Autocomplete  → ARIA combobox, keyboard nav, onMouseDown (nie onClick) dla opcji
Stale listener → event listener closure "zamraża" stan, zawsze cleanup!
isMounted flag → lokalna zmienna (nie state!) bezpieczna w async cleanup
memo + context → memo chroni przed re-renderem przez props, NIE przez context!
T & U age     → number & string = never — typowanie vs runtime mogą się rozchodzić
```
