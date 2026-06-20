# React Advanced — Fazy, Memory Leaks, Fiber, React 19

> Format: każda odpowiedź → **MECHANIZM** (co się dzieje pod spodem i dlaczego tak).

---

## 1. RENDER PHASE vs COMMIT PHASE

### Q: Jak działa React wewnętrznie? Opisz fazy.

```
┌─────────────────────────────────────────────────────┐
│  RENDER PHASE (może być przerywana/powtarzana)       │
│  - React wywołuje funkcje komponentów                │
│  - Oblicza Virtual DOM (co BĘDZIE)                   │
│  - Porównuje stary vs nowy VDOM (diffing)            │
│  - Planuje zmiany DOM                                │
│  - CZYSTA — brak efektów ubocznych!                  │
│  - Concurrent Mode: może być przerwana               │
└─────────────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│  COMMIT PHASE (synchroniczna, nie może być przerwana)│
│  1. beforeMutation  → useLayoutEffect cleanup        │
│  2. mutation        → aktualizacja DOM               │
│  3. layout          → useLayoutEffect callbacks      │
│  (przeglądarka maluje)                               │
│  4. passive effects → useEffect cleanup + callbacks  │
└─────────────────────────────────────────────────────┘
```

> **Mechanizm render phase:** React wywołuje funkcje komponentów — to czyste obliczenia. Nie ma żadnych side effects (na ekranie nic się nie zmienia). W Concurrent Mode React może przerwać rendering w środku i zacząć od nowa (jeśli przyszedł ważniejszy update). Dlatego ciało komponentu musi być CZYSTE — React może je wywołać wielokrotnie.
>
> **Mechanizm commit phase:** Synchroniczna — React nie może być przerwany w trakcie aplikowania zmian do DOM. Gdyby mógł — DOM byłby w niespójnym stanie (część aktualizacji zaaplikowana, część nie). useLayoutEffect jest w commit phase (po DOM update, przed paint) — możesz mierzyć DOM. useEffect jest PO paint — nie blokuje renderowania dla użytkownika.
>
> **Konsekwencja czystości render phase:** `fetch('/api')` w body komponentu = katastrofa przy Concurrent Mode — React może wywołać funkcję wielokrotnie = wielokrotny fetch. `console.log` w body = loguje dwa razy w StrictMode. Side effects TYLKO w useEffect lub useLayoutEffect.

---

## 2. useLayoutEffect vs useEffect

### Q: Kiedy używać useLayoutEffect zamiast useEffect?

```
Diagram czasowy:
useEffect:       Render → DOM update → PAINT → useEffect
useLayoutEffect: Render → DOM update → useLayoutEffect → PAINT
```

```tsx
// useEffect — ASYNCHRONICZNY po malowaniu (nie blokuje)
useEffect(() => {
  document.title = 'New Title'; // OK — nie potrzeba przed paint
}, [title]);

// useLayoutEffect — SYNCHRONICZNY przed malowaniem (blokuje paint)
useLayoutEffect(() => {
  // Mierzenie DOM — element już jest w DOM
  const rect = ref.current.getBoundingClientRect();
  setPosition({ top: rect.top, left: rect.left });
}, []); // Pozycja znana zanim user zobaczy element

// 1. Zapobieganie "flash of wrong position" dla tooltipów
useLayoutEffect(() => {
  if (tooltipRef.current) {
    const rect = tooltipRef.current.getBoundingClientRect();
    // Jeśli tooltip wychodzi poza ekran → przesuń przed renderem
    if (rect.right > window.innerWidth) {
      setPosition('left');
    }
  }
}, [isVisible]);

// 2. Scroll restoration bez skoku
useLayoutEffect(() => {
  window.scrollTo(0, savedScrollPosition); // przed paint = bez widocznego skoku
}, [pathname]);
```

> **Mechanizm blokowania paint:** `useLayoutEffect` uruchamia się synchronicznie po mutacji DOM, przed tym jak przeglądarka "namaluje" piksel na ekranie. Użytkownik nie widzi stanu "między" — widzi od razu finalny stan. Jeśli zrobisz setState w `useLayoutEffect`, React rerenderuje synchronicznie przed paint.
>
> **Dlaczego useEffect jest defaultem:** `useLayoutEffect` blokuje browser paint — jeśli wykonuje się wolno (np. ciężkie obliczenia), user widzi "frozen" UI. `useEffect` nie blokuje — user widzi render, a efekt się dzieje w tle. Zasada: `useEffect` domyślnie, `useLayoutEffect` gdy widzisz migotanie/flash.
>
> **Uwaga SSR:** `useLayoutEffect` nie istnieje na serwerze (brak DOM). Next.js wywoła warning. Rozwiązanie: `useIsomorphicLayoutEffect = typeof window !== 'undefined' ? useLayoutEffect : useEffect`.

---

## 3. FIBER — Architektura React

### Q: Co to jest React Fiber?

```
Fiber = reimplementacja core silnika React (od v16)
Poprzedni stack reconciler: synchroniczny, nie można przerwać
Fiber: asynchroniczny, przerywalny, priorytetowy

Każdy komponent = jeden "fiber node" w drzewie
Fiber node zawiera:
  - type (komponent lub HTML element)
  - props (aktualne)
  - stateNode (instancja lub DOM node)
  - effecty (jakie zmiany muszą być zaaplikowane)
  - pointer do: parent, child, sibling

Fiber umożliwia:
  - Concurrent Mode (przerywanie renderowania)
  - Time Slicing (podział pracy w ~5ms chunki)
  - Priorities (pilne input vs nieodlegające animacje)
  - Error Boundaries, Suspense, useTransition
```

> **Mechanizm "double buffering":** React pracuje na dwóch drzewach fiber. "current" — aktualnie widoczne na ekranie. "work in progress" — nowy render (klon current z modyfikacjami). Gdy work in progress jest gotowy → swap (pointer flip). Stare current staje się work in progress dla następnego renderu. Jak double buffering w grafice.
>
> **Dlaczego Fiber rozwiązuje "janky animations":** Stary stack reconciler: raz zaczął renderować — nie mógł się zatrzymać. 1000 komponentów = 100ms na jednym callbacku = zablokowany main thread = dropped frames. Fiber: 5ms pracy → "czy jest coś pilniejszego?" → jeśli tak, przerwij i zajmij się tym → wróć do renderowania. Time slicing.

---

## 4. forwardRef i useImperativeHandle

### Q: Kiedy i jak używać forwardRef?

```tsx
// forwardRef — przekaż ref od parent do wewnętrznego DOM elementu child
const FancyInput = React.forwardRef<HTMLInputElement, InputProps>(
  ({ label, className, ...props }, ref) => {
    return (
      <label>
        {label}
        <input ref={ref} className={`fancy-input ${className}`} {...props} />
      </label>
    );
  }
);
FancyInput.displayName = 'FancyInput'; // Ważne dla DevTools!

// Parent kontroluje focus
function Form() {
  const inputRef = useRef<HTMLInputElement>(null);
  useEffect(() => { inputRef.current?.focus(); }, []);
  return <FancyInput ref={inputRef} label="Name" />;
}
```

> **Mechanizm:** Normalnie `ref` na custom komponencie nie działa — React nie wie do którego elementu DOM go podpiąć (komponent może renderować cokolwiek). `forwardRef` mówi Reactowi: "ten komponent akceptuje ref i sam decyduje gdzie go podpiąć". Drugi argument funkcji (`ref`) to `RefObject` lub callback ref.
>
> **Dlaczego forwardRef nie jest potrzebny w React 19:** W React 19 `ref` jest zwykłym propem — możesz pisać `function Input({ ref, ...props }) { return <input ref={ref} {...props} />; }`. forwardRef jest still supported ale nie wymagany.

---

### useImperativeHandle — Kontroluj co jest eksponowane przez ref

```tsx
interface DialogRef {
  open: () => void;
  close: () => void;
  isOpen: boolean;
}

const Dialog = React.forwardRef<DialogRef, DialogProps>(
  ({ title, children }, ref) => {
    const [isOpen, setIsOpen] = useState(false);

    // Zamiast eksponować cały DOM node — ekspony tylko wybraną API
    useImperativeHandle(ref, () => ({
      open: () => setIsOpen(true),
      close: () => setIsOpen(false),
      isOpen,
    }), [isOpen]);

    if (!isOpen) return null;
    return <div role="dialog"><h2>{title}</h2>{children}</div>;
  }
);

// Parent
function App() {
  const dialogRef = useRef<DialogRef>(null);
  return (
    <>
      <button onClick={() => dialogRef.current?.open()}>Open</button>
      <Dialog ref={dialogRef} title="Confirm">Are you sure?</Dialog>
    </>
  );
}
```

> **Mechanizm:** Bez `useImperativeHandle` — `ref.current` byłoby DOM elementem (div dialog). Parent mógłby mutować dowolny DOM attr. `useImperativeHandle` zastępuje to OBIEKT z custom API. Parent dostaje tylko `{ open, close, isOpen }` — nie może "dosięgnąć" do wnętrzności komponentu. Enkapsulacja na poziomie imperatywnego API.
>
> **Dlaczego `[isOpen]` w deps:** `isOpen` jest w closure. Gdy `isOpen` się zmienia, `useImperativeHandle` musi zaktualizować eksponowany obiekt żeby `ref.current.isOpen` zwracało aktualną wartość.

---

## 5. PORTALS

### Q: Co to są Portals i kiedy ich używasz?

```tsx
import { createPortal } from 'react-dom';

function Modal({ isOpen, onClose, children }: ModalProps) {
  if (!isOpen) return null;

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div className="modal-content" onClick={e => e.stopPropagation()}>
        {children}
      </div>
    </div>,
    document.body // DOM node — cel portalowania
  );
}
```

> **Mechanizm:** `createPortal(children, domNode)` renderuje React dzieci POZA normalną hierarchią DOM, ale wciąż jako część React tree. Wynik: DOM jest w `document.body`, ale React events bąbelkują przez REACT tree (nie DOM tree). Context jest dostępny. Error Boundaries działają.
>
> **Dlaczego `document.body` dla modali:** Aplikacja może mieć `overflow: hidden` na swoim root divie (scroll lock). Modal z `position: fixed` musi uciec poza ten kontekst — w DOM powinien być bezpośrednio w body. Bez portalu: modal jest renderowany wewnątrz root div → ograniczony przez overflow konteksty rodziców → może być zasłonięty lub przycinany.
>
> **Event bubbling przez React tree:** Klikasz w modal → event bąbelkuje do `<div onClick={onClose}>` (overlay). Ale jeśli parent ma onClick: `<Page onClick={doSomething}><Modal /></Page>` — klik w modal bąbelkuje do Page mimo że w DOM modal jest w body. To często zaskakuje! `stopPropagation()` działa w kontekście React tree.

**Typowe użycia:** Modals, tooltips, popovers, dropdown menus, notyfikacje/toasty.

---

## 6. MEMORY LEAKS — TOP 5 Przyczyn i Naprawienia

### Q: Jakie są typowe memory leaki w React i jak je naprawić?

#### Leak 1: Event listener bez cleanup

```tsx
// ❌ Memory leak — event listener żyje nawet po unmount komponentu
useEffect(() => {
  window.addEventListener('resize', handleResize);
  // Brak cleanup!
}, []);

// ✅ Cleanup
useEffect(() => {
  window.addEventListener('resize', handleResize);
  return () => window.removeEventListener('resize', handleResize);
}, []);
```

> **Mechanizm:** `window.addEventListener` rejestruje handler w globalnym obiekcie `window`. Gdy komponent unmountuje się, handler wciąż żyje — trzyma referencję do komponentu (closure). Garbage collector nie może zbierać komponentu. Przy każdym resize: handler wywołuje się na niemontowanym komponencie.

---

#### Leak 2: setState po unmount

```tsx
// ❌ Leak — fetch kończy się po unmount
useEffect(() => {
  fetchUser(id).then(user => setUser(user)); // "Can't update unmounted component"
}, [id]);

// ✅ AbortController
useEffect(() => {
  const controller = new AbortController();
  fetchUser(id, { signal: controller.signal })
    .then(user => setUser(user))
    .catch(err => { if (err.name !== 'AbortError') setError(err); });
  return () => controller.abort();
}, [id]);
```

> **Mechanizm AbortController:** `controller.signal` jest przekazany do fetch. `controller.abort()` (w cleanup) anuluje pending request — przeglądarka nie dostarcza odpowiedzi, `.then()` nie jest wywoływany. `AbortError` jest rzucany — ignorujemy go (to oczekiwane zachowanie). Leak wyeliminowany.

---

#### Leak 3: setTimeout/setInterval bez cleanup

```tsx
// ❌
useEffect(() => {
  const timer = setInterval(updateData, 5000);
  // Brak clearInterval!
}, []);

// ✅
useEffect(() => {
  const timer = setInterval(updateData, 5000);
  return () => clearInterval(timer);
}, []);
```

> **Mechanizm:** `setInterval` zwraca ID. `clearInterval(id)` usuwa interwał z kolejki JS event loop. Bez cleanup: interwał kontynuuje wywoływanie `updateData` który może wywołać setState na unmountowanym komponencie. Timer trzyma referencję do closure (potencjalnie dużo danych).

---

#### Leak 4: WebSocket bez close

```tsx
// ❌
useEffect(() => {
  const ws = new WebSocket('ws://...');
  ws.onmessage = (e) => setMessages(m => [...m, e.data]);
}, []);

// ✅
useEffect(() => {
  const ws = new WebSocket('ws://...');
  ws.onmessage = (e) => setMessages(m => [...m, e.data]);
  return () => ws.close();
}, []);
```

> **Mechanizm:** Otwarty WebSocket = aktywne połączenie z serwerem = zasoby sieciowe. `onmessage` handler trzyma referencję do komponentu (przez closure setState). `ws.close()` zamyka połączenie i usuwa handler.

---

#### Leak 5: Subscription bez unsubscribe (RxJS, Observable)

```tsx
// ✅
useEffect(() => {
  const subscription = dataStream$.subscribe(data => setData(data));
  return () => subscription.unsubscribe(); // Cleanup subskrypcji
}, []);
```

### Jak wykryć memory leaki?

```
Chrome DevTools → Memory tab:
1. Take Heap Snapshot (przed operacją)
2. Wykonaj podejrzaną operację (mount/unmount wiele razy)
3. Take Heap Snapshot (po operacji)
4. Compare snapshots → obiekty które rosną mimo "zwolnienia"

React 18 StrictMode:
  - Montuje → odmontowuje → montuje ponownie (DEV only)
  - Leak pojawi się w podwójnym mountowaniu → łatwiej wykryć
  - Jeśli cleanup jest poprawny → brak objawów
```

> **Dlaczego StrictMode pomaga wykryć leaki:** Symuluje mount→unmount→mount w DEV. Jeśli cleanup (return z useEffect) jest poprawny, drugi mount działa identycznie. Jeśli jest leak — możesz zobaczyć podwójne event listenery, podwójne API calls, duplikaty w stanie.

---

## 7. Suspense — Głęboka Analiza

### Q: Jak Suspense działa dla data fetching?

```tsx
// useSuspenseQuery — React Query v5
import { useSuspenseQuery } from '@tanstack/react-query';

function UserList() {
  // Nie ma isLoading, isPending — ZAWSZE mamy data!
  // Jeśli dane nie są gotowe — hook rzuca Promise (throw to suspend)
  const { data: users } = useSuspenseQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  });

  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}

// Wrapper z Suspense + ErrorBoundary
function UsersSection() {
  return (
    <Suspense fallback={<UserListSkeleton />}>
      <ErrorBoundary fallback={<ErrorMessage />}>
        <UserList /> {/* rzuca Promise podczas loading, Error podczas błędu */}
      </ErrorBoundary>
    </Suspense>
  );
}

// Zagnieżdżony Suspense — granularne fallbacks
function Dashboard() {
  return (
    <Suspense fallback={<DashboardSkeleton />}>
      <DashboardHeader />  {/* Szybki */}
      <Suspense fallback={<ChartSkeleton />}>
        <AnalyticsChart />  {/* Wolniejszy — nie blokuje Header */}
      </Suspense>
    </Suspense>
  );
}
```

> **Mechanizm "throw to suspend":** Gdy `useSuspenseQuery` nie ma danych, rzuca Promise (specjalny "suspend signal"). React łapie go jak Error Boundary łapie Error — szuka najbliższego `<Suspense>` w górę drzewa i pokazuje jego fallback. Gdy Promise się resolve — React rerenderuje komponent. Użytkownik widzi: skeleton → dane, bez żadnego `if (isLoading)`.
>
> **Dlaczego to lepsze od isLoading pattern:** `useSuspenseQuery` gwarantuje że `data` jest zawsze dostępna gdy komponent się renderuje — TypeScript nie musi obsługiwać `undefined`. Kod jest czystszy: `users.map(...)` zamiast `data?.map(...)`. Logika ładowania jest wyciągnięta do `<Suspense>` — separacja concerns.
>
> **Zagnieżdżone Suspense — równoległe ładowanie:** `DashboardHeader` i `AnalyticsChart` ładują się RÓWNOLEGLE. Gdy Header jest gotowy — pokazuje się natychmiast. Chart ma własny skeleton — nie blokuje całości. Bez zagnieżdżenia: zewnętrzny Suspense czeka na WSZYSTKICH → użytkownik dłużej widzi skeleton.

---

## 8. REACT 19 — Co Nowego

### Q: Co wnosi React 19?

```tsx
// 1. use() hook — czytaj zasoby w render, warunkowe wywołanie dozwolone!
import { use } from 'react';

function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise); // rzuca jeśli Promise pending → Suspense
  return <div>{user.name}</div>;
}

// use() może być warunkowy (w przeciwieństwie do innych hooks):
function Component({ showUser, userPromise }) {
  if (showUser) {
    const user = use(userPromise); // ✅ warunkowe use() jest dozwolone!
  }
}

// 2. Server Components — renderowane na serwerze, zero JS na kliencie
async function UserList() {          // async!
  const users = await db.users.findMany(); // bezpośredni dostęp do DB
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
// Brak useState, useEffect, event handlers — to "server-only" kod
```

> **Mechanizm Server Components:** Renderują się na serwerze i wysyłają do klienta gotowy HTML + React tree (specjalny serialized format). Zero JS bundle dla Server Components — kod nie trafia do przeglądarki. Mogą wykonywać `await db.query()` bo działają w Node.js. Client Components (z "use client") mogą być dziećmi Server Components — hybrydowe podejście.

```tsx
// 3. useOptimistic — wbudowany optimistic update
import { useOptimistic } from 'react';

function TodoList({ todos }: { todos: Todo[] }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (currentTodos, newTodo: Todo) => [...currentTodos, newTodo]
  );

  const handleAdd = async (text: string) => {
    addOptimisticTodo({ id: 'temp-' + Date.now(), text, done: false }); // Natychmiast
    await saveTodo(text); // Async w tle — UI już zaktualizowany
  };
}

// 4. ref jako prop — nie potrzeba forwardRef w React 19!
function Input({ ref, ...props }: InputProps & { ref?: React.Ref<HTMLInputElement> }) {
  return <input ref={ref} {...props} />;
}
```

> **Mechanizm useOptimistic:** Trzyma dwa stany: "real" (todos z props) i "optimistic" (todos + nowy element). Podczas pending action: `optimisticTodos` zawiera optimistic state — UI pokazuje nowy element. Gdy Server Action się skończy: optimistic state jest odrzucany, UI re-renderuje z prawdziwymi danymi. Wbudowana obsługa rollbacku przy błędzie.

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

### 🆕 React 19 — useActionState + Form Actions (Uzupełnienie)

> **`useActionState` to nowy hook React 19 zastępujący `useFormState` z React DOM. Bardzo często pytany bo zmienia sposób obsługi formularzy.**

```tsx
// 5. useActionState — zarządzanie stanem akcji (formularze, async operations)
import { useActionState } from 'react';

// Server Action (Next.js App Router) lub async function
async function createUserAction(
  prevState: { error: string | null; success: boolean },
  formData: FormData
): Promise<{ error: string | null; success: boolean }> {
  const name  = formData.get('name') as string;
  const email = formData.get('email') as string;

  if (!email.includes('@')) {
    return { error: 'Invalid email', success: false };
  }

  try {
    await createUser({ name, email });
    return { error: null, success: true };
  } catch (err) {
    return { error: 'Failed to create user', success: false };
  }
}

// Komponent z useActionState
function CreateUserForm() {
  const [state, formAction, isPending] = useActionState(
    createUserAction,
    { error: null, success: false } // Stan początkowy
  );

  return (
    <form action={formAction}>  {/* form action = async function! */}
      <input name="name"  type="text"  required />
      <input name="email" type="email" required />

      <button type="submit" disabled={isPending}>
        {isPending ? 'Creating...' : 'Create User'}
      </button>

      {state.error   && <p role="alert" style={{ color: 'red' }}>{state.error}</p>}
      {state.success && <p>User created successfully!</p>}
    </form>
  );
}

// useActionState vs useMutation (React Query):
// useActionState: nativo React 19; działa z Server Actions (Next.js); bez zewnętrznych deps
// useMutation:    React Query; cache invalidation; optimistic updates; retry; bardziej rozbudowane
// → Na projekcie z Next.js + Server Actions: useActionState
// → Na projekcie z REST API + React Query: useMutation
```

```tsx
// 6. useFormStatus — hook dla stanu PARENT formularza
import { useFormStatus } from 'react-dom';

// Działa tylko wewnątrz elementu <form> — odczytuje stan rodzica
function SubmitButton() {
  const { pending } = useFormStatus(); // pending = formularz w trakcie submitu

  return (
    <button type="submit" disabled={pending} aria-disabled={pending}>
      {pending ? 'Saving...' : 'Save'}
    </button>
  );
}

// Dlaczego osobny hook zamiast isPending z useActionState?
// SubmitButton może być zagnieżdżony głęboko — nie chcesz prop-drillować isPending.
// useFormStatus czyta stan z Context formularza automatycznie — jak useContext ale dla form.

function UserForm() {
  const [state, formAction] = useActionState(updateUserAction, null);
  return (
    <form action={formAction}>
      <input name="name" />
      <div className="deep-nesting">
        <SubmitButton /> {/* Ma dostęp do pending bez props */}
      </div>
    </form>
  );
}
```

> **Mechanizm `form action` w React 19:** W HTML5, `action` to URL. React 19 rozszerza to — `action` może być **async function**. React tworzy handler który wywołuje funkcję z `FormData`, zarządza stanem `isPending`, i aktualizuje state po zakończeniu. To natywna integracja z Web Platform — działa bez JavaScript disabled (progressive enhancement).
>
> **Mechanizm `useFormStatus`:** React 19 przechowuje stan formularza w wewnętrznym Context. `useFormStatus` subskrybuje go bez prop-drillowania. Ale musi być wewnątrz elementu `<form>` który ma `action` — inaczej zwraca `{ pending: false }`. Świetny pattern dla shared `SubmitButton` komponentu w design systemie.

</div>

---

## 9. STRICT MODE — Co Naprawdę Robi

```tsx
// React.StrictMode w DEV ONLY:
// 1. Dwukrotnie wywołuje funkcje komponentów → wykrywa side effects w render
// 2. Dwukrotnie wywołuje useEffect (mount → cleanup → mount)
// 3. Sprawdza deprecated API
// 4. Ostrzega przed findDOMNode, legacy context
```

> **Mechanizm podwójnego mount:** React mountuje komponent, wywołuje effects, potem unmountuje i mountuje ponownie. To symuluje "fast refresh" w React Native i sprawdza że cleanup jest poprawny. Jeśli useEffect nie ma cleanup albo cleanup jest błędny — problem pojawi się przy pierwszym unmount. Cel: znaleźć bugi w DEV, zanim trafią na produkcję.
>
> **Dlaczego niektóre biblioteki "psują się" w StrictMode:** Biblioteki które trzymają globalny state i nie obsługują podwójnego mount. Np. stara wersja biblioteki animacji która rejestruje się dwa razy do globalnego store. Rozwiązanie: zaktualizuj bibliotekę, nie wyłączaj StrictMode.

---

## 10. "CO ZWRÓCI?" — Advanced Examples

### A: useLayoutEffect vs useEffect order

```tsx
function App() {
  useEffect(() => console.log('useEffect'));
  useLayoutEffect(() => console.log('useLayoutEffect'));
  console.log('render');
  return <div>App</div>;
}
```

**Odpowiedź:** `render` → `useLayoutEffect` → `useEffect`

> **Dlaczego:** Render phase = `console.log('render')`. Commit phase: DOM update → `useLayoutEffect` (synchroniczny, przed paint). Po paint: `useEffect` (asynchroniczny, passive).

---

### B: StrictMode double effect

```tsx
// DEV + StrictMode
function Component() {
  useEffect(() => {
    console.log('mount');
    return () => console.log('cleanup');
  }, []);
  return <div />;
}
```

**Odpowiedź w DEV (StrictMode):**
```
mount
cleanup
mount
```
**W PRODUKCJI:** tylko `mount`.

> **Dlaczego:** StrictMode symuluje mount → unmount → mount żeby sprawdzić cleanup. W prod nie ma podwójnego mount.

---

### C: forwardRef i displayName

```tsx
const Input = React.forwardRef((props, ref) => <input ref={ref} {...props} />);
console.log(Input.displayName);
```

**Odpowiedź:** `undefined` (chyba że ręcznie `Input.displayName = 'Input'`).

> **Dlaczego:** `forwardRef` nie ustawia `displayName` automatycznie. W React DevTools komponent pojawi się jako "ForwardRef" bez nazwy. Zawsze ręcznie ustawiaj `displayName` dla komponentów z forwardRef — ułatwia debugging.

---

### D: useSyncExternalStore

```tsx
import { useSyncExternalStore } from 'react';

function useOnlineStatus() {
  return useSyncExternalStore(
    (callback) => {
      window.addEventListener('online', callback);
      window.addEventListener('offline', callback);
      return () => {
        window.removeEventListener('online', callback);
        window.removeEventListener('offline', callback);
      };
    },
    () => navigator.onLine,  // getSnapshot (client)
    () => true               // getServerSnapshot (SSR)
  );
}
```

> **Mechanizm useSyncExternalStore:** API do subskrybowania zewnętrznych store'ów (wszystko poza React state: Redux, Zustand, browser APIs). Trzy argumenty: `subscribe` (rejestruj callback na zmianę), `getSnapshot` (pobierz aktualną wartość), `getServerSnapshot` (wartość na SSR). React subskrybuje i re-renderuje komponent gdy snapshot się zmienia. Zustand i Redux używają tego pod spodem.
>
> **Dlaczego nie zwykłe useEffect + useState:** Concurrent Mode może renderować komponent z "stale" wartością ze store. `useSyncExternalStore` gwarantuje że snapshot jest zawsze aktualny — React synchronizuje renderowanie z zewnętrznym store.

---

## SZYBKA ŚCIĄGA — Advanced React

```
Render phase     → czysta (pure); może być przerwana; NIE wolno side effects
Commit phase     → synchroniczna; useLayoutEffect → DOM update → useEffect (passive)
useLayoutEffect  → synchroniczny przed paint; mierzenie DOM; scroll bez skoku
useEffect        → po paint; async; subskrypcje, fetch (ale lepiej React Query)
Fiber            → double buffering; przerywalny; priorytety; Time Slicing
forwardRef       → przekaż ref do DOM elementu w child (nie potrzebny w React 19)
useImperativeHandle → enkapsuluj imperatywne API; nie eksponuj całego DOM
Portal           → poza hierarchią DOM; React events bąbelkują przez React tree
Memory leaks     → zawsze cleanup: removeEventListener, clearInterval, abort, ws.close, unsubscribe
Suspense         → fallback podczas pending Promise; useSuspenseQuery = no isLoading check
StrictMode       → mount→cleanup→mount w DEV; wykrywa brakujące cleanups
React 19 use()   → warunkowe wywołanie; throw to suspend; usable w render
Server Components → async; zero JS bundle; bezpośredni DB access; brak hooks
useOptimistic    → wbudowany optimistic update z auto rollback
useSyncExternalStore → subskrypcja zewnętrznych store; Redux/Zustand pod spodem
```
