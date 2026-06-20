# React Query — Kompletny Przewodnik

> React Query to NAJWAŻNIEJSZA biblioteka w tym stack'u. Musisz ją znać doskonale.
>
> Format: odpowiedź → **MECHANIZM** (co się dzieje pod spodem i dlaczego tak).

---

## 1. CORE CONCEPTS — Fundament

### Co to jest React Query?

React Query to biblioteka do **zarządzania stanem serwera** (server state management).
Obsługuje: fetching, caching, synchronizację, retry, background refetch, optimistic updates.

**Klucz mentalny:** React Query NIE jest data fetching library — jest zarządzaniem stanem asynchronicznym.

> **Mechanizm:** React Query trzyma QueryClient (globalny cache) jako singleton. Każdy `useQuery` to subscriber na konkretny klucz w tym cache. Gdy dane się zmieniają — wszyscy subskrybenci są powiadamiani i re-renderują się. Fetching jest tylko jednym z zachowań; główna wartość to synchronizacja między wieloma komponentami i UI.
>
> **Dlaczego nie useState + useEffect dla danych z serwera:** Musisz samodzielnie implementować: loading/error states, cache, deduplication (dwa komponenty = dwa fetche), refetch przy focus, retry przy błędzie, race condition handling, background sync. React Query robi to wszystko z jedną konfiguracją.

---

### staleTime vs gcTime (dawniej cacheTime)

```
staleTime — jak długo dane są "świeże" (fresh)
           Podczas tego czasu: brak automatycznego refetch
           Default: 0 (dane są natychmiast "stale")

gcTime    — jak długo NIEUŻYWANE dane są trzymane w cache
           (garbage collection time)
           Default: 5 minut
           Jeśli brak subscriberów przez gcTime → dane usunięte z cache
```

```tsx
useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
  staleTime: 1000 * 60 * 5,  // 5 minut — nie refetchuj przez 5 min
  gcTime: 1000 * 60 * 10,    // 10 minut — trzymaj cache przez 10 min
});
```

**Na osi czasu:**
```
Mount → fetch → data ("fresh" przez staleTime)
         ↓
       staleTime mija → data "stale"
         ↓
       refocus okna / remount → RQ refetchuje (bo stale)
         ↓
       Unmount → gcTime zaczyna odliczać
         ↓
       gcTime mija → dane usunięte z cache
```

> **Mechanizm staleTime:** "Stale" nie znaczy "błędne" — to sygnał dla React Query że MOŻE refetchować. Przy `staleTime: 0` (default) dane są stale natychmiast po fetchu. Przy refocus okna React Query sprawdza: "czy dane są stale?" — jeśli tak, refetchuje w tle. Użytkownik widzi stare dane NATYCHMIAST (z cache), a po chwili — nowe (z serwera). To właśnie "stale-while-revalidate" pattern.
>
> **Dlaczego default staleTime = 0:** Pesymistyczne założenie — dane mogły się zmienić. Bezpieczny default dla aplikacji gdzie świeżość danych jest krytyczna (dashboard, ceny, inventory). Ustaw wyższy staleTime gdy dane zmieniają się rzadko (konfiguracja, profil usera).
>
> **Mechanizm gcTime:** Cache żyje niezależnie od komponentów. Gdy ostatni subscriber (useQuery) odmontowuje się, cache entry zaczyna odliczać gcTime. Jeśli żaden nowy subscriber nie pojawi się w tym czasie — dane usuwane. Jeśli ktoś zamontuje komponent z tym samym kluczem przed upływem gcTime — dostaje dane z cache natychmiast (szybkie nawigacje między stronami).

---

### Query Key — Klucz Zapytania

```tsx
// Query key to IDENTYFIKATOR cache'u
// Array of stable, serializable values
// ZMIANA KLUCZA = nowe zapytanie!

// Hierarchia kluczy — dobra praktyka
queryKey: ['users']                    // lista userów
queryKey: ['users', userId]            // konkretny user
queryKey: ['users', userId, 'posts']   // posty usera
queryKey: ['users', { status: 'active', page: 1 }] // z filtrami

// W projekcie — centralne definicje kluczy
export const queryKeys = {
  users: {
    all: ['users'] as const,
    byId: (id: string) => ['users', id] as const,
    posts: (id: string) => ['users', id, 'posts'] as const,
  },
  products: {
    all: ['products'] as const,
    filtered: (filters: Filters) => ['products', filters] as const,
  },
};
```

> **Mechanizm:** React Query serializuje query key do stringa (JSON.stringify) i używa go jako klucza w cache (obiekt Map). Gdy klucz się zmienia — to NOWY wpis w cache. Stary wpis żyje przez gcTime (przydatne przy np. paginacji — stara strona jest w cache gdy wracasz). Hierarchiczna struktura `['users', userId]` pozwala na `invalidateQueries({ queryKey: ['users'] })` który invaliduje WSZYSTKO z prefiksem 'users' (lista, pojedynczy user, jego posty).
>
> **Dlaczego centralne definicje kluczy:** Literówki w stringu `'usres'` vs `'users'` = osobny cache entry, stare dane nigdy nie są inwalidowane. Centralna definicja eliminuje ten problem. Jako bonus: TypeScript pomaga z autouzupełnianiem.

---

## 2. useQuery — Anatomia

```tsx
const {
  data,           // dane (undefined jeśli brak)
  error,          // błąd (null jeśli brak)
  isLoading,      // true: brak danych + pierwszy fetch (loading state)
  isFetching,     // true: JAKIKOLWIEK fetch (background też!)
  isError,        // true: zapytanie zwróciło błąd
  isSuccess,      // true: dane są dostępne
  isPending,      // true: brak danych (jak isLoading, ale bez fetch check)
  status,         // 'pending' | 'error' | 'success'
  fetchStatus,    // 'fetching' | 'paused' | 'idle'
  refetch,        // funkcja do ręcznego refetch
} = useQuery({
  queryKey: ['users'],
  queryFn: () => fetch('/api/users').then(r => r.json()),

  staleTime: 1000 * 60 * 5,    // 5 min świeżości
  gcTime: 1000 * 60 * 10,      // 10 min cache
  refetchOnWindowFocus: true,   // refetch przy focus (default: true)
  refetchOnReconnect: true,     // refetch przy reconnect
  refetchInterval: 1000 * 30,   // polling co 30s
  retry: 3,                     // ile razy retry przy błędzie
  retryDelay: attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30000),
  enabled: !!userId,            // warunkowe query
  select: (data) => data.users, // transformacja danych
  placeholderData: keepPreviousData, // zachowaj stare dane przy nowym query
});
```

> **Mechanizm returnowanych wartości:** React Query oblicza `isLoading`, `isFetching`, `isError`, `isSuccess` z kombinacji `status` i `fetchStatus`. Są to **wyliczone flagi** — nie osobne stany. Dzięki temu niemożliwy jest stan `{ isLoading: true, isError: true }` (impossible states).

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

### 🆕 initialData vs placeholderData — Kluczowa Różnica (Uzupełnienie)

> **Bardzo często mylone i pytane na rozmowach. Obie opcje wyświetlają dane "od razu" — ale mechanizm i konsekwencje są zupełnie inne.**

```tsx
// placeholderData — dane TYMCZASOWE, nie trafią do cache
const { data, isPlaceholderData } = useQuery({
  queryKey: ['users', page],
  queryFn: () => fetchUsers(page),
  placeholderData: keepPreviousData, // ← Najczęstsze użycie: zachowaj poprzednie dane
  // lub: placeholderData: [{ id: 'placeholder', name: 'Loading...' }]
});

// isPlaceholderData = true gdy wyświetlamy placeholder (nie prawdziwe dane)
// → Możesz pokazać "stale" indicator

// initialData — dane PRAWDZIWE, TRAFIAJĄ do cache, traktowane jak fetched
const { data } = useQuery({
  queryKey: ['users', userId],
  queryFn: () => fetchUser(userId),
  initialData: () => {
    // Znajdź usera w istniejącym cache listy
    const usersQuery = queryClient.getQueryData<User[]>(['users']);
    return usersQuery?.find(u => u.id === userId);
  },
  // initialData traktowane jak "stale" natychmiast (staleTime nie dotyczy initialData!)
  initialDataUpdatedAt: queryClient.getQueryState(['users'])?.dataUpdatedAt,
  // ↑ Powiedz React Query kiedy initialData była "aktualna" → decyduje czy refetchować
});
```

| Cecha | `initialData` | `placeholderData` |
|-------|--------------|-------------------|
| Trafia do cache | ✅ Tak | ❌ Nie |
| Typ w zwracanym data | `T` (zawsze defined) | `T \| undefined` |
| `isPlaceholderData` | nie dotyczy | `true` gdy aktywne |
| Wpływ na `status` | `'success'` od razu | `'pending'` dla nowego query |
| Kiedy używać | Dane z listy → szczegóły (seeding cache) | Paginacja, zachowanie poprzedniej strony |

```tsx
// Klasyczny przykład: paginacja z keepPreviousData
function ProductList() {
  const [page, setPage] = useState(1);

  const { data, isPlaceholderData } = useQuery({
    queryKey: ['products', page],
    queryFn: () => fetchProducts(page),
    placeholderData: keepPreviousData, // Pokazuj poprzednią stronę podczas ładowania nowej
  });

  return (
    <div>
      <div style={{ opacity: isPlaceholderData ? 0.5 : 1 }}>
        {data?.products.map(p => <ProductCard key={p.id} product={p} />)}
      </div>
      <button onClick={() => setPage(p => p - 1)} disabled={page === 1}>Previous</button>
      <button
        onClick={() => setPage(p => p + 1)}
        disabled={isPlaceholderData || !data?.hasMore}
      >
        Next
      </button>
    </div>
  );
}
```

> **Mechanizm `keepPreviousData`:** Gdy `queryKey` się zmienia (page 1 → page 2), zamiast pokazywać `undefined` (loading skeleton) React Query zwraca dane z POPRZEDNIEGO klucza jako placeholder. Gdy nowe dane przyjdą — automatycznie je zastępuje. Użytkownik widzi ciągłość — stara strona podczas ładowania nowej.
>
> **Mechanizm `initialData` dla seeding:** `queryClient.getQueryData(['users'])` odczytuje cache listy. Jeśli lista jest załadowana — możemy wyciągnąć konkretnego usera bez dodatkowego fetchu. `initialDataUpdatedAt` mówi React Query "te dane mają X timestamp" — RQ decyduje czy są stale i czy refetchować. Bez `initialDataUpdatedAt` — initialData jest zawsze stale → natychmiastowy refetch.

</div>

---

### isLoading vs isFetching — kluczowa różnica

```tsx
// isLoading = isPending && isFetching
// true TYLKO gdy: brak danych w cache + trwa fetch
// → użyj dla "skeleton screen" / initial loading

// isFetching
// true przy każdym fetch (background, refocus, manual refetch)
// → użyj dla subtelnego "refreshing" indicator

function UserList() {
  const { data, isLoading, isFetching } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  });

  if (isLoading) return <SkeletonList />;  // Tylko przy pierwszym ładowaniu

  return (
    <div>
      {isFetching && <RefreshingIndicator />} {/* Subtelny spinner w tle */}
      <ul>
        {data.map(user => <UserItem key={user.id} user={user} />)}
      </ul>
    </div>
  );
}
```

> **Mechanizm:** `isLoading` = brak danych + fetch w toku. Gdy masz dane w cache (nawet stale) i triggerujesz background refetch — `isLoading = false`, `isFetching = true`. To celowe — nie chcesz pokazywać skeleton gdy masz już dane do wyświetlenia. Skeleton służy tylko do "pierwszego ładowania". Refreshing indicator jest subtelny — użytkownik widzi dane i subtelny sygnał że są odświeżane.
>
> **Praktyczna zasada:** `isLoading` → skeleton/placeholder. `isFetching && !isLoading` → spinner w rogu / "Refreshing...". `isError` → komunikat błędu z przyciskiem retry.

---

### Select — Transformacja Danych

```tsx
// select filtruje/transformuje dane BEZ wpływu na cache
const { data: activeUsers } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
  select: (users) => users.filter(u => u.status === 'active'),
  // Cache nadal trzyma WSZYSTKICH userów
  // Ten komponent dostaje tylko aktywnych
});

// Stabilny selector (memoizacja)
const selectActiveUsers = (users: User[]) =>
  users.filter(u => u.status === 'active');

const { data: activeUsers } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
  select: selectActiveUsers, // ta sama referencja = brak niepotrzebnych re-renderów
});
```

> **Mechanizm:** `select` jest wywoływany po każdym udanym fetchu i po każdym re-renderze gdzie dane się zmieniają. React Query memoizuje wynik `select` — jeśli dane nie zmieniły się, `select` nie jest wywoływany ponownie. Ważne: jeśli `select` to inline lambda `(data) => data.filter(...)`, tworzy nową referencję funkcji przy każdym renderze — React Query musi ponownie wykonać selekcję. Wyciągnięcie do stałej zapobiega temu.
>
> **Dlaczego select zamiast transformacji po stronie queryFn:** Cache trzyma surowe dane serwera. Wiele komponentów może używać tego samego klucza z różnymi `select` — np. jeden chce aktywnych userów, inny wszystkich. Jeden fetch, dwa widoki. Bez `select` musiałbyś mieć osobne query keys dla każdej transformacji.

---

## 3. useMutation — Modyfikacja Danych

```tsx
const mutation = useMutation({
  mutationFn: (newUser: CreateUserDto) =>
    fetch('/api/users', {
      method: 'POST',
      body: JSON.stringify(newUser),
    }).then(r => r.json()),

  onMutate: async (newUser) => {
    // Wywołany PRZED mutacją (optimistic update tutaj)
    await queryClient.cancelQueries({ queryKey: ['users'] });
    const previousUsers = queryClient.getQueryData(['users']);
    queryClient.setQueryData(['users'], (old: User[]) => [...old, newUser]);
    return { previousUsers }; // context dla onError
  },

  onError: (error, newUser, context) => {
    // Rollback
    queryClient.setQueryData(['users'], context?.previousUsers);
  },

  onSuccess: (data, variables, context) => {
    queryClient.invalidateQueries({ queryKey: ['users'] });
    toast.success('User created!');
  },

  onSettled: () => {
    // Wywołany zawsze (success i error)
    queryClient.invalidateQueries({ queryKey: ['users'] });
  },
});

mutation.mutate({ name: 'Alice', email: 'alice@example.com' });
```

> **Mechanizm callback kolejności:** `onMutate` → (sieć) → `onSuccess` LUB `onError` → `onSettled`. `onMutate` jest synchroniczny (przed wysłaniem). `onSettled` to "finally" odpowiednik — wywołuje się zawsze, niezależnie od wyniku. Używaj `onSettled` do invalidacji żeby zawsze mieć świeże dane, nawet po błędzie.
>
> **Dlaczego cancelQueries w onMutate:** Wyobraź sobie: klikasz "toggle todo" → optimistic update zmienia cache. Jednocześnie trwa background refetch. Refetch kończy się i nadpisuje cache STARYMI danymi (serwer jeszcze nie widzi mutacji). Efekt: UI się "cofa". `cancelQueries` przed optimistic update zapobiega temu race condition.
>
> **mutate vs mutateAsync:** `mutate` — ogień i zapomnij, obsługa przez callbacki. `mutateAsync` — zwraca Promise, pozwala na `await` i `try/catch` w kodzie wywołującym. Używaj `mutateAsync` gdy musisz poczekać na wynik (np. po mutacji nawiguj do nowej strony).

---

## 4. OPTIMISTIC UPDATES — Najważniejszy Pattern

```tsx
function TodoList() {
  const queryClient = useQueryClient();

  const toggleTodo = useMutation({
    mutationFn: ({ id, done }: { id: string; done: boolean }) =>
      fetch(`/api/todos/${id}`, {
        method: 'PATCH',
        body: JSON.stringify({ done }),
      }),

    onMutate: async ({ id, done }) => {
      // KROK 1: Anuluj in-flight queries
      await queryClient.cancelQueries({ queryKey: ['todos'] });

      // KROK 2: Snapshot poprzedniego stanu (dla rollback)
      const previousTodos = queryClient.getQueryData<Todo[]>(['todos']);

      // KROK 3: Optimistycznie zaktualizuj cache
      queryClient.setQueryData<Todo[]>(['todos'], (old = []) =>
        old.map(todo =>
          todo.id === id ? { ...todo, done } : todo
        )
      );

      // KROK 4: Zwróć snapshot (dostępny w onError)
      return { previousTodos };
    },

    onError: (error, variables, context) => {
      // ROLLBACK — przywróć poprzedni state
      if (context?.previousTodos) {
        queryClient.setQueryData(['todos'], context.previousTodos);
      }
      toast.error('Failed to update todo');
    },

    onSettled: () => {
      // Sync ze serverem niezależnie od wyniku
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });
}
```

> **Mechanizm optimistic update:** Zamiast czekać na odpowiedź serwera (200-500ms), natychmiast aktualizujemy cache (0ms) — UI reaguje natychmiast. Równolegle wysyłamy request do serwera. Jeśli server odpowie OK → `onSettled` invaliduje i pobiera potwierdzone dane. Jeśli server odpowie błędem → `onError` przywraca snapshot.
>
> **Dlaczego await cancelQueries:** `cancelQueries` to `await` — czekamy na ZAKOŃCZENIE anulowania. Bez `await` mogłoby się zdarzyć: cancelQueries wysyłamy → natychmiast robimy setQueryData → stary in-flight fetch kończy się i nadpisuje nasz optimistic update. Z `await` najpierw upewniamy się że nie ma aktywnych fetchów.
>
> **Dlaczego onSettled invaliduje (nie onSuccess):** Jeśli serwer zwróci błąd i robimy rollback — dane w cache to stary snapshot. Serwer może być w różnym stanie. `onSettled` gwarantuje że po każdej mutacji (success lub error) synchronizujemy z serwerem.

---

## 5. QUERY INVALIDATION — Inwalidacja Cache

```tsx
const queryClient = useQueryClient();

// Invaliduj konkretny query (i wszystkie z tym prefiksem)
queryClient.invalidateQueries({ queryKey: ['users'] });
// Invaliduje: ['users'], ['users', '1'], ['users', '1', 'posts']

// Invaliduj tylko dokładne dopasowanie
queryClient.invalidateQueries({ queryKey: ['users'], exact: true });
// Invaliduje TYLKO: ['users']

// Invaliduj konkretny element
queryClient.invalidateQueries({ queryKey: ['users', userId] });

// Przykład: po dodaniu posta invaliduj powiązane queries
const createPost = useMutation({
  mutationFn: (post: CreatePostDto) => api.createPost(post),
  onSuccess: (data, variables) => {
    queryClient.invalidateQueries({
      queryKey: ['users', variables.userId, 'posts'],
    });
    queryClient.invalidateQueries({ queryKey: ['posts'] });
  },
});
```

> **Mechanizm invalidacji:** `invalidateQueries` oznacza wpis cache jako `stale` i (jeśli są aktywni subskrybenci) triggeruje refetch w tle. Komponenty które używają tych danych zostaną re-renderowane gdy przyjdą nowe dane. Jeśli brak subskrybentów — dane są tylko oznaczone jako stale, refetch nastąpi gdy ktoś się zasubskrybuje.
>
> **Dlaczego prefixowe invalidowanie:** Hierarchia kluczy `['users', id, 'posts']` pozwala na `invalidateQueries({ queryKey: ['users'] })` który invaliduje WSZYSTKO związane z userami — zarówno listę jak i poszczególne profile. Po usunięciu usera możesz jednym wywołaniem odświeżyć cały "namespace". To celowy design — klucze jako drzewo, nie przypadkowe stringi.

---

## 6. Dependent Queries — Zależne Zapytania

```tsx
function UserPosts({ userId }: { userId: string }) {
  // Query 1: pobierz usera
  const { data: user } = useQuery({
    queryKey: ['users', userId],
    queryFn: () => fetchUser(userId),
  });

  // Query 2: pobierz posty TYLKO gdy mamy usera
  const { data: posts } = useQuery({
    queryKey: ['users', userId, 'posts'],
    queryFn: () => fetchUserPosts(user!.id),
    enabled: !!user, // ← kluczowe! Nie fetch bez user
  });

  // Bardziej realistyczny przykład
  const teamPostsQuery = useQuery({
    queryKey: ['posts', { authorId: user?.teamId }],
    queryFn: () => fetchTeamPosts(user!.teamId),
    enabled: user?.teamId !== undefined,
  });
}
```

> **Mechanizm `enabled`:** Gdy `enabled: false` — query jest w stanie `pending` (nie `loading`!) i nie wysyła żadnego fetchu. Gdy warunek stanie się `true` — React Query automatycznie triggeruje fetch. To czyste podejście do "poczekaj na X zanim zaczniesz Y" bez potrzeby orkiestracji.
>
> **Dlaczego nie `if (user) fetchPosts()`:** W React hooks nie możesz warunkowo wywoływać hooków. `enabled` to React-way na warunkowe query — hook zawsze jest wywoływany, ale warunek kontroluje czy jest aktywny. Alternatywa (i anty-pattern): dwa komponenty z if-em na zewnątrz — to poprawne ale mniej eleganckie.
>
> **Uwaga `user!.id` vs `user?.id`:** Gdy `enabled: !!user`, TypeScript nie wie że w `queryFn` user jest na pewno defined. Non-null assertion `user!` jest OK — wiemy że queryFn zostanie wywołane tylko gdy `enabled = true = !!user = user jest defined`. Alternatywnie: `queryFn: () => fetchUserPosts(user?.id ?? '')` ale to mniej czyste.

---

## 7. Parallel i Kombinowane Queries

```tsx
// useQueries — dynamiczna liczba zapytań równolegle
function UsersDetails({ userIds }: { userIds: string[] }) {
  const userQueries = useQueries({
    queries: userIds.map(id => ({
      queryKey: ['users', id],
      queryFn: () => fetchUser(id),
    })),
  });

  const isLoading = userQueries.some(q => q.isLoading);
  const users = userQueries.map(q => q.data).filter(Boolean);

  if (isLoading) return <Spinner />;
  return <UserGrid users={users} />;
}

// Równoległe niezależne queries (React Query robi to automatycznie)
function Dashboard() {
  const usersQuery = useQuery({ queryKey: ['users'], queryFn: fetchUsers });
  const statsQuery = useQuery({ queryKey: ['stats'], queryFn: fetchStats });
  // Oba fetche wykonają się RÓWNOLEGLE ✓
}
```

> **Mechanizm równoległości:** Każdy `useQuery` to niezależny subscriber. React Query nie czeka na jeden żeby zacząć drugi — oba startu`ją jednocześnie. Przeglądarka obsługuje wiele fetch requestów równolegle (HTTP/1.1: max 6 jednocześnie per domain, HTTP/2: bez limitu). Nie musisz robić nic specjalnego — po prostu użyj dwóch `useQuery`.
>
> **Mechanizm useQueries:** Gdy liczba queries zależy od danych (np. lista ID), nie możesz użyć `useQuery` w pętli (Rules of Hooks). `useQueries` przyjmuje tablicę konfiguracji i zwraca tablicę wyników. Tablica queries może zmieniać długość — `useQueries` obsługuje to bezpiecznie.

---

## 8. Infinite Queries — Paginacja / Infinite Scroll

```tsx
function InfinitePostList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isLoading,
  } = useInfiniteQuery({
    queryKey: ['posts'],
    queryFn: ({ pageParam }) =>
      fetchPosts({ page: pageParam, limit: 10 }),
    initialPageParam: 1,
    getNextPageParam: (lastPage, allPages) => {
      // Zwróć undefined jeśli nie ma więcej stron
      return lastPage.hasMore ? allPages.length + 1 : undefined;
    },
  });

  // data.pages = tablica stron
  const allPosts = data?.pages.flatMap(page => page.posts) ?? [];

  return (
    <>
      {allPosts.map(post => <PostCard key={post.id} post={post} />)}
      {hasNextPage && (
        <button
          onClick={() => fetchNextPage()}
          disabled={isFetchingNextPage}
        >
          {isFetchingNextPage ? 'Loading...' : 'Load More'}
        </button>
      )}
    </>
  );
}
```

> **Mechanizm:** `useInfiniteQuery` przechowuje dane jako `{ pages: Page[], pageParams: Param[] }`. Każde `fetchNextPage()` wywołuje `queryFn` z nowym `pageParam` (zwróconym przez `getNextPageParam`). Wyniki są AKUMULOWANE — nie zastępowane. `data.pages.flatMap(...)` łączy wszystkie strony w jedną tablicę.
>
> **getNextPageParam:** Wywołana po każdym udanym fetchu. Dostaje ostatnią stronę i listę wszystkich stron. Jeśli zwróci `undefined` — `hasNextPage = false`. To miejsce gdzie dekodujesz paginację serwera — może być offset, cursor, numer strony — cokolwiek pasuje do API.
>
> **Refetch przy infinite query:** React Query refetchuje WSZYSTKIE strony jednocześnie przy background refetch. Może to być kosztowne — rozważ `maxPages` option żeby ograniczyć ile stron trzymasz w cache.

---

## 9. Konfiguracja QueryClient

```tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,
      retry: (failureCount, error) => {
        // Nie retry dla 4xx errors — to błędy klienta, retry nie pomoże
        if (error instanceof ApiError && error.status < 500) return false;
        return failureCount < 3;
      },
      refetchOnWindowFocus: false, // Wyłącz dla dev experience
    },
    mutations: {
      onError: (error) => {
        toast.error('Something went wrong');
      },
    },
  },
});
```

> **Mechanizm retry:** Default retry: 3 razy z exponential backoff. Ale retry na 401/403/404 to anty-pattern — te błędy nie znikną po retry (serwer celowo odrzucił request). Customowa funkcja retry pozwala na inteligentne decyzje: retry tylko dla 5xx (błędy serwera tymczasowe), nie dla 4xx (błędy klienta permanentne).
>
> **refetchOnWindowFocus:** Default `true` — gdy wracasz do zakładki, React Query refetchuje stale queries. Świetne dla produkcji (świeże dane). Irytujące w development (ciągłe fetche gdy przełączasz między edytorem a przeglądarką). Dobrą praktyką jest wyłączenie w dev: `refetchOnWindowFocus: process.env.NODE_ENV === 'production'`.

---

## 10. Prefetching

```tsx
// Prefetch na hover — załaduj dane zanim użytkownik kliknie
function UserCard({ userId }: { userId: string }) {
  const queryClient = useQueryClient();

  const prefetchUser = () => {
    queryClient.prefetchQuery({
      queryKey: ['users', userId],
      queryFn: () => fetchUser(userId),
    });
  };

  return (
    <div onMouseEnter={prefetchUser}>
      <UserPreview userId={userId} />
    </div>
  );
}

// Prefetch w route loader (React Router v6.4+)
async function userLoader({ params }) {
  await queryClient.prefetchQuery({
    queryKey: ['users', params.id],
    queryFn: () => fetchUser(params.id),
  });
  return null;
}
```

> **Mechanizm prefetch:** `prefetchQuery` zapisuje dane do cache pod danym kluczem zanim jakikolwiek komponent zrobi `useQuery` z tym kluczem. Gdy komponent się zamontuje i zrobi `useQuery` — dane są już w cache (fresh lub stale zależy od staleTime). Użytkownik widzi dane NATYCHMIAST, bez oczekiwania.
>
> **Dlaczego na hover:** Użytkownik przesuwa mysz nad link → 200-500ms zanim kliknie. To okno na prefetch. Hover to heurystyka intencji — "zamierzam w to kliknąć". Na mobile (brak hover) trzeba innej strategii (prefetch przy scroll, prefetch widocznych elementów przez IntersectionObserver).
>
> **prefetchQuery vs setQueryData:** `prefetchQuery` wywołuje queryFn jeśli danych nie ma lub są stale. `setQueryData` bezpośrednio wstrzykuje dane do cache (przydatne gdy już masz dane z innego źródła — np. szczegółowy item z listy która była prefetchowana).

---

## 11. Error Handling — Strategie

```tsx
// Poziom 1: Lokalna obsługa w komponencie
function UserProfile({ id }: { id: string }) {
  const { data, error, isError } = useQuery({
    queryKey: ['users', id],
    queryFn: () => fetchUser(id),
  });

  if (isError) return <ErrorMessage message={error.message} />;
}

// Poziom 2: Error Boundary dla sekcji
function UserSection() {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          FallbackComponent={({ resetErrorBoundary }) => (
            <div>
              <p>Something went wrong</p>
              <button onClick={resetErrorBoundary}>Try again</button>
            </div>
          )}
        >
          <UserProfile id="1" />
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}

// Poziom 3: Globalny handler w QueryClient
const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error) => {
      if (error instanceof UnauthorizedError) redirect('/login');
    },
  }),
  mutationCache: new MutationCache({
    onError: (error) => {
      toast.error('Operation failed');
    },
  }),
});
```

> **Mechanizm QueryErrorResetBoundary:** Normalny Error Boundary po złapaniu błędu pozostaje w stanie "hasError" — reset wymaga ingerencji. `QueryErrorResetBoundary` + `onReset={reset}` informuje React Query żeby zresetował stan błędu w cache i spróbował ponownie przy następnym renderze po resecie EB.
>
> **Hierarchia obsługi błędów:** Myśl o tym jak o try/catch layers. Globalny handler (QueryCache.onError) to "catch-all" — logowanie, redirect na login. ErrorBoundary to "sekcja" — łapie błędy widoczne w UI, pokazuje fallback. Lokalna obsługa (`isError`) to "komponent" — pełna kontrola nad wyglądem błędu w kontekście.
>
> **throwOnError option:** `useQuery({ throwOnError: true })` sprawia że błąd jest rzucany do Error Boundary zamiast zwracanego przez `isError`. Wzorzec Suspense-first: wszystkie błędy obsługują EB, nie musisz pisać `if (isError)` w każdym komponencie.

---

## 12. Testowanie z React Query

```tsx
// Test helper — wrapper z QueryClient
function createWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,       // Brak retry w testach — natychmiastowy błąd
        gcTime: Infinity,   // Brak GC w testach — dane żyją przez cały test
      },
    },
  });

  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={queryClient}>
      {children}
    </QueryClientProvider>
  );
}

// Test z MSW (Mock Service Worker)
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('/api/users', () => {
    return HttpResponse.json([{ id: '1', name: 'Alice' }]);
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('displays users', async () => {
  render(<UserList />, { wrapper: createWrapper() });

  expect(screen.getByRole('status')).toBeInTheDocument(); // loading
  await waitForElementToBeRemoved(() => screen.queryByRole('status'));

  expect(screen.getByText('Alice')).toBeInTheDocument();
});

// Test błędu
test('handles error', async () => {
  server.use(
    http.get('/api/users', () => {
      return new HttpResponse(null, { status: 500 });
    })
  );

  render(<UserList />, { wrapper: createWrapper() });
  await waitFor(() => {
    expect(screen.getByText(/something went wrong/i)).toBeInTheDocument();
  });
});
```

> **Mechanizm MSW:** MSW v2 przechwytuje requesty na poziomie Service Worker (w przeglądarce) lub `@mspw/node` (w Node.js / Vitest). Twój kod wywołuje prawdziwe `fetch()` — MSW go przechwytuje i zwraca mock response. Nie mocujesz żadnej implementacji React Query — testujesz prawdziwe zachowanie z mockowanym API.
>
> **Dlaczego retry: false w testach:** Default retry = 3, z exponential backoff. W teście błędu czekałbyś 1s + 2s + 4s = 7 sekund zanim test przejdzie do asercji błędu. `retry: false` = natychmiastowy błąd.
>
> **Dlaczego nowy QueryClient per test:** QueryClient trzyma cache globalnie. Gdybyś reużywał tego samego, dane z poprzedniego testu byłyby w cache dla następnego. Nowy QueryClient = czysty stan per test.
>
> **server.resetHandlers() po każdym teście:** Usuwa overrides dodane przez `server.use()` wewnątrz testów — żeby "error handler" z jednego testu nie wpłynął na następny.

---

## 13. "Co zwróci?" — React Query Pułapki

### Pułapka 1: staleTime = 0

```tsx
// Przy domyślnym staleTime: 0
// Każde refocus okna = nowy fetch nawet jeśli dane są "właśnie" pobrane
const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 1000 * 60 } } // 1 minuta globalnie
});
```

> **Dlaczego to pułapka:** Otwierasz aplikację → fetch → przełączasz na inną zakładkę → wracasz → natychmiast refetch. Przy `staleTime: 0` każdy powrót do aplikacji = request. Dla dashboardu z 10 queries = 10 requestów przy każdym focus. Ustaw sensowny staleTime globalnie.

---

### Pułapka 2: Mutacja bez invalidacji

```tsx
// ❌ Brak invalidacji = stare dane w UI (phantom data)
const mutation = useMutation({
  mutationFn: (data) => api.createUser(data),
  // Brak onSuccess / onSettled!
});

// ✅
const mutation = useMutation({
  mutationFn: (data) => api.createUser(data),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['users'] });
  },
});
```

> **Dlaczego to pułapka:** Po mutacji serwer ma nowe dane. Cache Reacta ma stare. Bez invalidacji użytkownik nie zobaczy dodanego usera — lista nie zostanie odświeżona. Cache jest "phantom" — istnieje tylko w UI, nie synchronizuje się z rzeczywistością.

---

### Pułapka 3: queryFn bez typed error

```tsx
// ❌ error jest `unknown` w v5
const { error } = useQuery({ queryKey: ['x'], queryFn: fn });
error.message; // TypeScript error! error może być cokolwiek

// ✅ Opcja 1: Type narrowing
if (error instanceof Error) error.message; // OK

// ✅ Opcja 2: throwOnError — błąd trafia do Error Boundary
useQuery({
  queryKey: ['x'],
  queryFn: fn,
  throwOnError: true,
});
```

> **Dlaczego error jest unknown:** W React Query v5 zmieniono typ `error` z `Error` na `unknown`. Serwer może rzucić cokolwiek — string, obiekt, null. TypeScript wymusza sprawdzenie typu zanim użyjesz właściwości. To breaking change z v4 ale poprawne zachowanie TypeScript.

---

## SZYBKA ŚCIĄGA — React Query

```
QueryKey     → identyfikator cache (JSON.stringify); zmiana = nowe query; prefixowe invalidowanie
staleTime    → jak długo "świeże" — brak refetch; default 0 (pessimistic); ustaw globalnie
gcTime       → jak długo nieużywane dane w cache; default 5min; po tym GC usuwa
isLoading    → brak danych + fetch = skeleton screen
isFetching   → dowolny fetch = subtelny refreshing indicator
enabled      → warunkowe query; false = pending (nie loading), brak fetch
select       → transformacja danych; memoizowana; nie wpływa na cache
cancelQueries → PRZED optimistic update (await!) — zapobiega nadpisaniu przez in-flight fetch
onMutate     → optimistic update; zwróć snapshot dla rollback
onError      → rollback; przywróć snapshot
onSettled    → zawsze invaliduj po mutacji (success i error)
invalidateQueries → stale + triggeruje refetch aktywnych; prefixowe = wszystkie podklucze
prefetchQuery → cache przed mountem komponentu; 0ms loading dla użytkownika
```
