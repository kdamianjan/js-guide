# Live Coding Extra — 10 Dodatkowych Ćwiczeń

> Rozwiązuj każde ćwiczenie samodzielnie (ustaw timer!). Sprawdź rozwiązanie dopiero po próbie.

---

## C6 — useLocalStorage Hook (15 min)

> **Zadanie:** Zaimplementuj hook `useLocalStorage<T>(key, initialValue)` który:
> - Czyta z localStorage przy inicjalizacji (lazy init)
> - Zapisuje do localStorage przy każdej zmianie
> - Synchronizuje między zakładkami (storage event)
> - Jest typowany generycznie

```tsx
// Twój kod tutaj...
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
function useLocalStorage<T>(key: string, initialValue: T) {
  // Lazy init — czyta z localStorage tylko raz
  const [storedValue, setStoredValue] = useState<T>(() => {
    if (typeof window === 'undefined') return initialValue;
    try {
      const item = window.localStorage.getItem(key);
      return item !== null ? (JSON.parse(item) as T) : initialValue;
    } catch {
      return initialValue;
    }
  });

  // Zapis do localStorage przy zmianie
  const setValue = useCallback((value: T | ((val: T) => T)) => {
    try {
      setStoredValue(prev => {
        const newValue = value instanceof Function ? value(prev) : value;
        window.localStorage.setItem(key, JSON.stringify(newValue));
        return newValue;
      });
    } catch (error) {
      console.error(`Error setting localStorage key "${key}":`, error);
    }
  }, [key]);

  // Usuń wartość
  const removeValue = useCallback(() => {
    try {
      window.localStorage.removeItem(key);
      setStoredValue(initialValue);
    } catch {
      // ignore
    }
  }, [key, initialValue]);

  // Synchronizacja między zakładkami
  useEffect(() => {
    const handleStorageChange = (e: StorageEvent) => {
      if (e.key !== key || e.storageArea !== window.localStorage) return;
      try {
        setStoredValue(e.newValue ? JSON.parse(e.newValue) : initialValue);
      } catch {
        // ignore
      }
    };

    window.addEventListener('storage', handleStorageChange);
    return () => window.removeEventListener('storage', handleStorageChange);
  }, [key, initialValue]);

  return [storedValue, setValue, removeValue] as const;
}

> **Mechanizm useLocalStorage:** Lazy init `useState(() => ...)` — czyta localStorage TYLKO przy pierwszym renderze. Synchronizacja przy `setValue`: `setStoredValue` + `localStorage.setItem` w jednej operacji (wewnątrz setState callback dla atomic update). `StorageEvent` = event który odpala gdy localStorage zmieni się w INNEJ zakładce (nie tej samej). `as const` w return → TypeScript inferuje tuple `[T, Setter, Remover]` zamiast `Array<T | Setter | Remover>`.
> **Dlaczego `typeof window !== 'undefined'` w lazy init?** SSR (Next.js): `window` nie istnieje po stronie serwera → ReferenceError. Guard chroni przed tym. Zwróci `initialValue` dla SSR.

// Użycie
function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage<'light' | 'dark'>('theme', 'light');

  return (
    <button onClick={() => setTheme(t => t === 'light' ? 'dark' : 'light')}>
      Current theme: {theme}
    </button>
  );
}
```
</details>

---

## C7 — Recursive Tree Component (20 min)

> **Zadanie:** Zaimplementuj komponent drzewa który:
> - Renderuje zagnieżdżoną strukturę danych (drzewo kategorii)
> - Pozwala rozwijać/zwijać węzły
> - Pozwala "zaznaczyć" liść (leaf node)
> - Fully typed TypeScript

```tsx
interface TreeNode {
  id: string;
  label: string;
  children?: TreeNode[];
}

const data: TreeNode[] = [
  {
    id: '1', label: 'Electronics',
    children: [
      { id: '1-1', label: 'Phones', children: [
        { id: '1-1-1', label: 'iPhone' },
        { id: '1-1-2', label: 'Android' },
      ]},
      { id: '1-2', label: 'Laptops' },
    ]
  },
  { id: '2', label: 'Books' },
];

// Zaimplementuj <Tree data={data} onSelect={id => console.log(id)} />
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
interface TreeNodeProps {
  node: TreeNode;
  depth?: number;
  selectedId?: string;
  onSelect: (id: string) => void;
}

function TreeNodeItem({ node, depth = 0, selectedId, onSelect }: TreeNodeProps) {
  const [isExpanded, setIsExpanded] = useState(false);
  const hasChildren = node.children && node.children.length > 0;
  const isLeaf = !hasChildren;
  const isSelected = node.id === selectedId;

  const handleClick = () => {
    if (hasChildren) {
      setIsExpanded(e => !e);
    } else {
      onSelect(node.id);
    }
  };

  return (
    <li>
      <button
        onClick={handleClick}
        style={{
          paddingLeft: `${depth * 20}px`,
          fontWeight: isSelected ? 'bold' : 'normal',
          background: isSelected ? '#e0f0ff' : 'transparent',
          border: 'none',
          cursor: 'pointer',
          width: '100%',
          textAlign: 'left',
          padding: `4px ${4 + depth * 20}px`,
        }}
        aria-expanded={hasChildren ? isExpanded : undefined}
      >
        {hasChildren && (
          <span aria-hidden>{isExpanded ? '▾ ' : '▸ '}</span>
        )}
        {isLeaf && <span aria-hidden>• </span>}
        {node.label}
      </button>

      {hasChildren && isExpanded && (
        <ul role="group">
          {node.children!.map(child => (
            <TreeNodeItem
              key={child.id}
              node={child}
              depth={depth + 1}
              selectedId={selectedId}
              onSelect={onSelect}
            />
          ))}
        </ul>
      )}
    </li>
  );
}

> **Mechanizm rekurencyjnego drzewa:** `TreeNodeItem` renderuje siebie samego dla każdego dziecka (`TreeNodeItem` wywołuje `TreeNodeItem`). `depth + 1` śledzi zagnieżdżenie. `isExpanded` state lokalny dla każdego węzła — każdy węzeł zarządza własnym "czy rozwinięty". `aria-expanded` dla accessibility — czytniki ekranowe wiedzą że element ma dzieci i czy są widoczne.

interface TreeProps {
  data: TreeNode[];
  onSelect?: (id: string) => void;
}

function Tree({ data, onSelect }: TreeProps) {
  const [selectedId, setSelectedId] = useState<string>();

  const handleSelect = (id: string) => {
    setSelectedId(id);
    onSelect?.(id);
  };

  return (
    <ul role="tree" style={{ listStyle: 'none', padding: 0 }}>
      {data.map(node => (
        <TreeNodeItem
          key={node.id}
          node={node}
          selectedId={selectedId}
          onSelect={handleSelect}
        />
      ))}
    </ul>
  );
}
```
</details>

---

## C8 — Multi-Step Form Wizard (25 min)

> **Zadanie:** Zaimplementuj 3-krokowy wizard rejestracji:
> - Krok 1: Dane osobowe (name, email)
> - Krok 2: Adres (street, city, zip)
> - Krok 3: Potwierdzenie + submit
> - Stan persystuje między krokami
> - Walidacja per krok

```tsx
// Zaimplementuj Wizard...
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
interface PersonalData { name: string; email: string }
interface AddressData { street: string; city: string; zip: string }
interface WizardData extends PersonalData, AddressData {}

// Hook do zarządzania stanem wizarda
function useWizard(totalSteps: number) {
  const [step, setStep] = useState(0);

  return {
    step,
    isFirst: step === 0,
    isLast: step === totalSteps - 1,
    next: () => setStep(s => Math.min(s + 1, totalSteps - 1)),
    prev: () => setStep(s => Math.max(s - 1, 0)),
    goTo: (s: number) => setStep(s),
    progress: ((step + 1) / totalSteps) * 100,
  };
}

// Krok 1 — Dane osobowe
function Step1Personal({
  defaultValues,
  onNext,
}: {
  defaultValues: Partial<PersonalData>;
  onNext: (data: PersonalData) => void;
}) {
  const { register, handleSubmit, formState: { errors } } = useForm<PersonalData>({
    defaultValues,
  });

  return (
    <form onSubmit={handleSubmit(onNext)}>
      <h2>Step 1: Personal Info</h2>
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
            required: 'Email required',
            pattern: { value: /\S+@\S+\.\S+/, message: 'Invalid email' },
          })}
        />
        {errors.email && <span role="alert">{errors.email.message}</span>}
      </label>
      <button type="submit">Next →</button>
    </form>
  );
}

// Krok 2 — Adres
function Step2Address({
  defaultValues,
  onNext,
  onBack,
}: {
  defaultValues: Partial<AddressData>;
  onNext: (data: AddressData) => void;
  onBack: () => void;
}) {
  const { register, handleSubmit, formState: { errors } } = useForm<AddressData>({
    defaultValues,
  });

  return (
    <form onSubmit={handleSubmit(onNext)}>
      <h2>Step 2: Address</h2>
      <label>
        Street
        <input {...register('street', { required: 'Street is required' })} />
        {errors.street && <span role="alert">{errors.street.message}</span>}
      </label>
      <label>
        City
        <input {...register('city', { required: 'City is required' })} />
        {errors.city && <span role="alert">{errors.city.message}</span>}
      </label>
      <label>
        ZIP
        <input
          {...register('zip', {
            required: 'ZIP required',
            pattern: { value: /^\d{2}-\d{3}$/, message: 'Format: XX-XXX' },
          })}
          placeholder="00-000"
        />
        {errors.zip && <span role="alert">{errors.zip.message}</span>}
      </label>
      <button type="button" onClick={onBack}>← Back</button>
      <button type="submit">Next →</button>
    </form>
  );
}

// Krok 3 — Potwierdzenie
function Step3Confirm({
  data,
  onBack,
  onSubmit,
  isLoading,
}: {
  data: WizardData;
  onBack: () => void;
  onSubmit: () => void;
  isLoading: boolean;
}) {
  return (
    <div>
      <h2>Step 3: Confirm</h2>
      <dl>
        <dt>Name</dt><dd>{data.name}</dd>
        <dt>Email</dt><dd>{data.email}</dd>
        <dt>Address</dt><dd>{data.street}, {data.city} {data.zip}</dd>
      </dl>
      <button onClick={onBack} disabled={isLoading}>← Back</button>
      <button onClick={onSubmit} disabled={isLoading}>
        {isLoading ? 'Submitting...' : 'Submit ✓'}
      </button>
    </div>
  );
}

// Główny Wizard
function RegistrationWizard() {
  const { step, next, prev, progress } = useWizard(3);
  const [formData, setFormData] = useState<Partial<WizardData>>({});

  const submitMutation = useMutation({
    mutationFn: (data: WizardData) =>
      fetch('/api/register', {
        method: 'POST',
        body: JSON.stringify(data),
      }),
    onSuccess: () => toast.success('Registered successfully!'),
  });

  const handleStep1 = (data: PersonalData) => {
    setFormData(prev => ({ ...prev, ...data }));
    next();
  };

  const handleStep2 = (data: AddressData) => {
    setFormData(prev => ({ ...prev, ...data }));
    next();
  };

  return (
    <div>
      <progress value={progress} max={100} />
      <p>Step {step + 1} of 3</p>

      {step === 0 && (
        <Step1Personal defaultValues={formData} onNext={handleStep1} />
      )}
      {step === 1 && (
        <Step2Address defaultValues={formData} onNext={handleStep2} onBack={prev} />
      )}
      {step === 2 && (
        <Step3Confirm
          data={formData as WizardData}
          onBack={prev}
          onSubmit={() => submitMutation.mutate(formData as WizardData)}
          isLoading={submitMutation.isPending}
        />
      )}
    </div>
  );
}
```

> **Mechanizm Multi-Step Wizard:** `useWizard` enkapsuluje logikę nawigacji — `step`, `next`, `prev`, `progress`. Każdy krok (Step1, Step2) ma własną instancję `useForm` z `defaultValues` z globalnego `formData`. Przy przejściu dalej: `handleSubmit` waliduje, potem `setFormData(prev => ({ ...prev, ...data }))` scala dane. Dane persystują w `formData` (state rodzica), nie w każdym step oddzielnie.
> **Dlaczego oddzielny `useForm` per krok?** Każdy krok waliduje swoje pola niezależnie. Gdyby jeden `useForm` zarządzał wszystkim, `handleSubmit` walidowałby WSZYSTKIE pola od razu — niemożliwe gdy krok 3 jeszcze nie był wypełniony.

---

## C9 — Notification System z Context (20 min)

> **Zadanie:** Zaimplementuj globalny system notyfikacji:
> - `toast.success('Message')`, `toast.error('Message')`, `toast.info('Message')`
> - Auto-znikają po 5 sekundach
> - Można je ręcznie zamknąć
> - Maksymalnie 3 na raz
> - Typed API

```tsx
// Zaimplementuj NotificationProvider + useToast hook
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
interface Notification {
  id: string;
  type: 'success' | 'error' | 'info';
  message: string;
}

interface ToastContextValue {
  success: (message: string) => void;
  error: (message: string) => void;
  info: (message: string) => void;
}

const ToastContext = createContext<ToastContextValue | null>(null);

export function useToast(): ToastContextValue {
  const ctx = useContext(ToastContext);
  if (!ctx) throw new Error('useToast must be used within ToastProvider');
  return ctx;
}

export function ToastProvider({ children }: { children: React.ReactNode }) {
  const [notifications, setNotifications] = useState<Notification[]>([]);
  const MAX_NOTIFICATIONS = 3;

  const add = useCallback((type: Notification['type'], message: string) => {
    const id = crypto.randomUUID();
    setNotifications(prev => {
      const next = [...prev, { id, type, message }];
      return next.slice(-MAX_NOTIFICATIONS); // Zachowaj max 3
    });

    // Auto-remove po 5 sekundach
    setTimeout(() => {
      setNotifications(prev => prev.filter(n => n.id !== id));
    }, 5000);
  }, []);

  const remove = useCallback((id: string) => {
    setNotifications(prev => prev.filter(n => n.id !== id));
  }, []);

  const value = useMemo(() => ({
    success: (msg: string) => add('success', msg),
    error: (msg: string) => add('error', msg),
    info: (msg: string) => add('info', msg),
  }), [add]);

  const colors = {
    success: '#4caf50',
    error: '#f44336',
    info: '#2196f3',
  };

  return (
    <ToastContext.Provider value={value}>
      {children}

      {/* Toast Container — Portal do body */}
      {createPortal(
        <div
          role="region"
          aria-label="Notifications"
          style={{
            position: 'fixed',
            top: 16,
            right: 16,
            zIndex: 9999,
            display: 'flex',
            flexDirection: 'column',
            gap: 8,
          }}
        >
          {notifications.map(n => (
            <div
              key={n.id}
              role="alert"
              style={{
                background: colors[n.type],
                color: 'white',
                padding: '12px 16px',
                borderRadius: 4,
                display: 'flex',
                alignItems: 'center',
                gap: 8,
                minWidth: 250,
              }}
            >
              <span>{n.message}</span>
              <button
                onClick={() => remove(n.id)}
                aria-label="Close notification"
                style={{ background: 'none', border: 'none', color: 'white', cursor: 'pointer' }}
              >
                ×
              </button>
            </div>
          ))}
        </div>,
        document.body
      )}
    </ToastContext.Provider>
  );
}

// Użycie
function SomeComponent() {
  const toast = useToast();

  return (
    <button onClick={() => toast.success('User created!')}>
      Create User
    </button>
  );
}
```

> **Mechanizm Toast System:** `crypto.randomUUID()` = stable, unique ID dla każdego toast (potrzebne dla `key` i dla usuwania). `slice(-MAX_NOTIFICATIONS)` = zachowaj ostatnie 3 (starsze wypadają). `setTimeout` dla auto-dismiss: zamknięcie na `id` przez closure → filter usuwa konkretny toast. `createPortal(jsx, document.body)` = toast renderuje się w `document.body`, nie w drzewie aplikacji → `overflow: hidden` rodziców nie ukrywa. `role="alert"` = screen reader ogłosi treść natychmiast po dodaniu.
> **Dlaczego dwa konteksty dla state vs actions?** Notyfikacje (state) i add/remove (actions) — komponenty które tylko dodają toast (`useToast`) nie re-renderują gdy lista się zmienia. Oddzielenie zmniejsza re-rendery.

---

## C10 — Wyszukiwarka z Debounce + React Query (20 min)

> **Zadanie:** Wyszukiwarka produktów która:
> - Debounce 300ms — nie wysyła requestu przy każdym klawiszu
> - Minimum 2 znaki — nie szuka dla 0-1 znaków
> - Pokazuje loading, error, empty state
> - Wyświetla "Searching for: [query]"
> - Zapamiętuje ostatnie 5 wyszukiwań (localStorage)

```tsx
// Zaimplementuj SearchProducts...
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
// useDebounce — z poprzednich ćwiczeń
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debouncedValue;
}

// useRecentSearches
function useRecentSearches(maxItems = 5) {
  const [searches, setSearches] = useLocalStorage<string[]>('recent-searches', []);

  const addSearch = useCallback((query: string) => {
    setSearches(prev => {
      const filtered = prev.filter(s => s !== query);
      return [query, ...filtered].slice(0, maxItems);
    });
  }, [maxItems, setSearches]);

  const clearSearches = useCallback(() => setSearches([]), [setSearches]);

  return { searches, addSearch, clearSearches };
}

// Główny komponent
function SearchProducts() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);
  const { searches, addSearch } = useRecentSearches();

  const { data: products, isLoading, isError, isFetching } = useQuery({
    queryKey: ['products', 'search', debouncedQuery],
    queryFn: () =>
      fetch(`/api/products?search=${encodeURIComponent(debouncedQuery)}`)
        .then(r => r.json()),
    enabled: debouncedQuery.length >= 2, // Minimum 2 znaki
    staleTime: 1000 * 60, // 1 minuta
  });

  // Dodaj do historii gdy zapytanie daje wyniki
  useEffect(() => {
    if (products?.length > 0 && debouncedQuery) {
      addSearch(debouncedQuery);
    }
  }, [products, debouncedQuery]);

  const showResults = debouncedQuery.length >= 2;
  const isEmpty = showResults && !isLoading && products?.length === 0;

  return (
    <div>
      <div style={{ position: 'relative' }}>
        <input
          type="search"
          value={query}
          onChange={e => setQuery(e.target.value)}
          placeholder="Search products... (min 2 chars)"
          aria-label="Search products"
        />
        {isFetching && <span aria-label="Searching...">⏳</span>}
      </div>

      {/* Recent searches */}
      {!query && searches.length > 0 && (
        <div>
          <p>Recent searches:</p>
          <ul>
            {searches.map(s => (
              <li key={s}>
                <button onClick={() => setQuery(s)}>{s}</button>
              </li>
            ))}
          </ul>
        </div>
      )}

      {/* Min chars hint */}
      {query.length === 1 && (
        <p>Type at least 2 characters to search</p>
      )}

      {/* Loading state */}
      {isLoading && showResults && (
        <p role="status">Searching for "{debouncedQuery}"...</p>
      )}

      {/* Error */}
      {isError && (
        <p role="alert">Search failed. Please try again.</p>
      )}

      {/* Empty */}
      {isEmpty && (
        <p>No results found for "{debouncedQuery}"</p>
      )}

      {/* Results */}
      {products && products.length > 0 && (
        <div>
          <p>Found {products.length} results for "{debouncedQuery}"</p>
          <ul>
            {products.map((p: Product) => (
              <li key={p.id}>
                <strong>{p.name}</strong> — {p.price} PLN
              </li>
            ))}
          </ul>
        </div>
      )}
    </div>
  );
}
```
</details>

---

## C11 — Permission System (HOC + Hook) (20 min)

> **Zadanie:** Zaimplementuj system uprawnień:
> - `usePermission(permission)` → `boolean`
> - `withPermission(Component, permission)` → HOC
> - `<PermissionGuard permission="admin">` → komponent
> - Uprawnienia pobierane z kontekstu auth

```tsx
type Permission = 'read' | 'write' | 'delete' | 'admin';

interface User {
  id: string;
  name: string;
  permissions: Permission[];
}
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
type Permission = 'read' | 'write' | 'delete' | 'admin';

// Auth Context (simplified)
interface AuthContextValue {
  user: User | null;
}
const AuthContext = createContext<AuthContextValue>({ user: null });

// 1. Hook
function usePermission(permission: Permission): boolean {
  const { user } = useContext(AuthContext);
  if (!user) return false;
  // Admin ma wszystkie uprawnienia
  if (user.permissions.includes('admin')) return true;
  return user.permissions.includes(permission);
}

// Dla wielu uprawnień
function usePermissions(permissions: Permission[]): Record<Permission, boolean> {
  const { user } = useContext(AuthContext);
  return permissions.reduce((acc, perm) => {
    acc[perm] = user
      ? user.permissions.includes('admin') || user.permissions.includes(perm)
      : false;
    return acc;
  }, {} as Record<Permission, boolean>);
}

// 2. Komponent
interface PermissionGuardProps {
  permission: Permission;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

function PermissionGuard({ permission, children, fallback = null }: PermissionGuardProps) {
  const hasPermission = usePermission(permission);
  return hasPermission ? <>{children}</> : <>{fallback}</>;
}

// 3. HOC
function withPermission<P extends object>(
  Component: React.ComponentType<P>,
  permission: Permission,
  FallbackComponent?: React.ComponentType
) {
  const displayName = Component.displayName || Component.name;

  function WithPermission(props: P) {
    const hasPermission = usePermission(permission);
    if (!hasPermission) {
      return FallbackComponent ? <FallbackComponent /> : null;
    }
    return <Component {...props} />;
  }

  WithPermission.displayName = `withPermission(${displayName})`;
  return WithPermission;
}

// Użycie:
const DeleteButton = withPermission(
  ({ onClick }: { onClick: () => void }) => (
    <button onClick={onClick}>Delete</button>
  ),
  'delete'
);

function UserCard({ user }: { user: User }) {
  const { write, delete: canDelete } = usePermissions(['write', 'delete']);

  return (
    <div>
      <h3>{user.name}</h3>

      <PermissionGuard permission="write">
        <button>Edit</button>
      </PermissionGuard>

      <PermissionGuard
        permission="delete"
        fallback={<span title="No permission">🔒</span>}
      >
        <button>Delete</button>
      </PermissionGuard>

      {/* HOC */}
      <DeleteButton onClick={() => deleteUser(user.id)} />
    </div>
  );
}
```
</details>

---

## C12 — Virtual List (Prosta Wirtualizacja) (25 min)

> **Zadanie:** Zaimplementuj prostą wirtualizację listy:
> - Renderuje tylko widoczne elementy (+ buffer)
> - Działa dla 100 000 elementów
> - Stały height per row (fixedHeight)

```tsx
interface VirtualListProps<T> {
  items: T[];
  itemHeight: number;
  containerHeight: number;
  renderItem: (item: T, index: number) => React.ReactNode;
  overscan?: number; // dodatkowe elementy poza viewport
}
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
function VirtualList<T>({
  items,
  itemHeight,
  containerHeight,
  renderItem,
  overscan = 3,
}: VirtualListProps<T>) {
  const [scrollTop, setScrollTop] = useState(0);
  const containerRef = useRef<HTMLDivElement>(null);

  const totalHeight = items.length * itemHeight;

  // Oblicz widoczny zakres
  const startIndex = Math.max(0, Math.floor(scrollTop / itemHeight) - overscan);
  const endIndex = Math.min(
    items.length - 1,
    Math.ceil((scrollTop + containerHeight) / itemHeight) + overscan
  );

  const visibleItems = items.slice(startIndex, endIndex + 1);

  const handleScroll = useCallback((e: React.UIEvent<HTMLDivElement>) => {
    setScrollTop(e.currentTarget.scrollTop);
  }, []);

  return (
    <div
      ref={containerRef}
      style={{ height: containerHeight, overflow: 'auto', position: 'relative' }}
      onScroll={handleScroll}
    >
      {/* "Phantom" div — nadaje scrollowalną wysokość */}
      <div style={{ height: totalHeight, position: 'relative' }}>
        {/* Kontener dla widocznych elementów */}
        <div
          style={{
            position: 'absolute',
            top: startIndex * itemHeight,
            left: 0,
            right: 0,
          }}
        >
          {visibleItems.map((item, relativeIndex) => {
            const absoluteIndex = startIndex + relativeIndex;
            return (
              <div
                key={absoluteIndex}
                style={{ height: itemHeight, overflow: 'hidden' }}
              >
                {renderItem(item, absoluteIndex)}
              </div>
            );
          })}
        </div>
      </div>
    </div>
  );
}

// Użycie z 100k elementów
const bigList = Array.from({ length: 100000 }, (_, i) => ({
  id: i,
  name: `Item ${i}`,
}));

function App() {
  return (
    <VirtualList
      items={bigList}
      itemHeight={40}
      containerHeight={400}
      renderItem={(item) => (
        <div style={{ padding: '8px 16px', borderBottom: '1px solid #eee' }}>
          {item.name}
        </div>
      )}
    />
  );
}
```
</details>

---

## C13 — Custom useFetch z Abortowaniem (15 min)

> **Zadanie:** Zaimplementuj `useFetch<T>(url, options?)` który:
> - Automatycznie abortuje poprzedni request przy zmianie URL
> - Obsługuje loading, error, data state
> - Zwraca funkcję `refetch`

```tsx
// Zaimplementuj...
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
interface FetchState<T> {
  data: T | null;
  loading: boolean;
  error: Error | null;
}

function useFetch<T>(url: string, options?: RequestInit) {
  const [state, setState] = useState<FetchState<T>>({
    data: null,
    loading: false,
    error: null,
  });

  const [refetchTrigger, setRefetchTrigger] = useState(0);

  useEffect(() => {
    if (!url) return;

    const controller = new AbortController();
    setState(prev => ({ ...prev, loading: true, error: null }));

    fetch(url, { ...options, signal: controller.signal })
      .then(async res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}: ${res.statusText}`);
        const data: T = await res.json();
        setState({ data, loading: false, error: null });
      })
      .catch(error => {
        if (error.name === 'AbortError') return; // Ignoruj abort
        setState({ data: null, loading: false, error });
      });

    return () => controller.abort(); // Abort przy zmianie url lub unmount
  }, [url, refetchTrigger]); // options pominięte dla prostoty

  const refetch = useCallback(() => setRefetchTrigger(t => t + 1), []);

  return { ...state, refetch };
}

// Użycie
function UserDetail({ userId }: { userId: string }) {
  const { data: user, loading, error, refetch } = useFetch<User>(
    `/api/users/${userId}`
  );

  if (loading) return <Spinner />;
  if (error) return <button onClick={refetch}>Retry: {error.message}</button>;
  if (!user) return null;

  return (
    <div>
      <h1>{user.name}</h1>
      <button onClick={refetch}>Refresh</button>
    </div>
  );
}

// UWAGA: W prawdziwym projekcie ZAWSZE użyj React Query zamiast useFetch!
// useFetch to hook do pokazania w interview — produkcyjnie: useQuery
```
</details>

---

## C14 — TypeScript: Zaimplementuj Select typowany generycznie (20 min)

> **Zadanie:** Zaimplementuj komponent `<Select<T>>` który:
> - Jest w pełni generyczny
> - `value` i `onChange` są typowane do T
> - `options` przyjmuje `{ label: string; value: T }[]`
> - Działa dla `string`, `number`, custom objects

```tsx
// <Select value={selectedUser} onChange={setSelectedUser} options={userOptions} />
// gdzie selectedUser: User i userOptions: { label: string; value: User }[]
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
interface SelectOption<T> {
  label: string;
  value: T;
}

interface SelectProps<T> {
  value: T | undefined;
  onChange: (value: T) => void;
  options: SelectOption<T>[];
  placeholder?: string;
  disabled?: boolean;
  getId?: (value: T) => string; // dla non-primitive T
}

function Select<T>({
  value,
  onChange,
  options,
  placeholder = 'Select...',
  disabled = false,
  getId = (v) => String(v),
}: SelectProps<T>) {
  const selectedId = value !== undefined ? getId(value) : '';

  const handleChange = (e: React.ChangeEvent<HTMLSelectElement>) => {
    const selectedOption = options.find(o => getId(o.value) === e.target.value);
    if (selectedOption) {
      onChange(selectedOption.value);
    }
  };

  return (
    <select
      value={selectedId}
      onChange={handleChange}
      disabled={disabled}
      aria-label="Select option"
    >
      {placeholder && (
        <option value="" disabled>
          {placeholder}
        </option>
      )}
      {options.map(option => (
        <option key={getId(option.value)} value={getId(option.value)}>
          {option.label}
        </option>
      ))}
    </select>
  );
}

// Użycie z różnymi typami

// String
const [status, setStatus] = useState<string>('active');
<Select
  value={status}
  onChange={setStatus}
  options={[
    { label: 'Active', value: 'active' },
    { label: 'Inactive', value: 'inactive' },
  ]}
/>

// Number
const [count, setCount] = useState<number>(1);
<Select
  value={count}
  onChange={setCount}
  options={[1, 2, 3, 5, 10].map(n => ({ label: `${n} items`, value: n }))}
/>

// Object
const [user, setUser] = useState<User | undefined>();
<Select
  value={user}
  onChange={setUser}
  options={users.map(u => ({ label: u.name, value: u }))}
  getId={u => u.id} // Wymagane dla obiektów!
/>
```
</details>

---

## C15 — React Query: Real-time z Polling i WebSocket Fallback (20 min)

> **Zadanie:** Dashboard ze statusem orderów który:
> - Polluje co 30s (refetchInterval)
> - Przy focus okna: natychmiast refetchuje
> - Pokazuje "Last updated: X seconds ago"
> - Opcjonalnie: integruje WebSocket dla real-time update

```tsx
// Zaimplementuj OrderStatusDashboard...
```

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
// Hook do "Last updated X seconds ago"
function useTimeSince(date: Date | undefined): string {
  const [, setTick] = useState(0);

  useEffect(() => {
    const timer = setInterval(() => setTick(t => t + 1), 1000);
    return () => clearInterval(timer);
  }, []);

  if (!date) return 'Never';
  const seconds = Math.floor((Date.now() - date.getTime()) / 1000);
  if (seconds < 60) return `${seconds}s ago`;
  if (seconds < 3600) return `${Math.floor(seconds / 60)}m ago`;
  return `${Math.floor(seconds / 3600)}h ago`;
}

interface Order {
  id: string;
  status: 'pending' | 'processing' | 'shipped' | 'delivered';
  total: number;
}

function OrderStatusDashboard() {
  const queryClient = useQueryClient();
  const [lastUpdated, setLastUpdated] = useState<Date>();
  const timeSince = useTimeSince(lastUpdated);

  const { data: orders, isLoading, isFetching } = useQuery({
    queryKey: ['orders'],
    queryFn: async () => {
      const data = await fetch('/api/orders').then(r => r.json());
      setLastUpdated(new Date());
      return data as Order[];
    },
    refetchInterval: 1000 * 30,         // Poll co 30s
    refetchOnWindowFocus: true,          // Refetch przy focus
    staleTime: 1000 * 25,               // Fresh przez 25s
  });

  // WebSocket dla real-time update (opcjonalne)
  useEffect(() => {
    const ws = new WebSocket('ws://api/orders/live');

    ws.onmessage = (event) => {
      const { orderId, newStatus } = JSON.parse(event.data);

      // Optimistic update cache React Query
      queryClient.setQueryData<Order[]>(['orders'], (old = []) =>
        old.map(order =>
          order.id === orderId ? { ...order, status: newStatus } : order
        )
      );
      setLastUpdated(new Date());
    };

    ws.onerror = () => {
      // WebSocket failed → polegaj na polling
      console.log('WebSocket failed, relying on polling');
    };

    return () => ws.close();
  }, [queryClient]);

  const statusColors: Record<Order['status'], string> = {
    pending: '#ff9800',
    processing: '#2196f3',
    shipped: '#9c27b0',
    delivered: '#4caf50',
  };

  if (isLoading) return <div>Loading orders...</div>;

  return (
    <div>
      <header>
        <h1>Order Status Dashboard</h1>
        <div>
          {isFetching && <span>⏳ Updating...</span>}
          <span>Last updated: {timeSince}</span>
          <button
            onClick={() => queryClient.invalidateQueries({ queryKey: ['orders'] })}
          >
            Refresh Now
          </button>
        </div>
      </header>

      <table>
        <thead>
          <tr>
            <th>Order ID</th>
            <th>Status</th>
            <th>Total</th>
          </tr>
        </thead>
        <tbody>
          {orders?.map(order => (
            <tr key={order.id}>
              <td>{order.id}</td>
              <td>
                <span
                  style={{
                    background: statusColors[order.status],
                    color: 'white',
                    padding: '2px 8px',
                    borderRadius: 12,
                  }}
                >
                  {order.status}
                </span>
              </td>
              <td>{order.total.toFixed(2)} PLN</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```
</details>

---

## SEKCJA F: TypeScript Type Challenges

### F1 — Implement DeepRequired

```tsx
// Zadanie: Stwórz typ DeepRequired<T> który robi Required dla całego drzewa
type DeepRequired<T> = /* Twoje rozwiązanie */
```

<details>
<summary>ODPOWIEDŹ</summary>

```tsx
type DeepRequired<T> = T extends object
  ? { [K in keyof T]-?: DeepRequired<NonNullable<T[K]>> }
  : T;

// Test
interface Config {
  server?: {
    host?: string;
    port?: number;
    tls?: {
      cert?: string;
      key?: string;
    };
  };
  debug?: boolean;
}

type StrictConfig = DeepRequired<Config>;
// {
//   server: {
//     host: string;
//     port: number;
//     tls: { cert: string; key: string; };
//   };
//   debug: boolean;
// }
```
</details>

---

### F2 — Implement ValueOf

```tsx
// Zadanie: Stwórz ValueOf<T> — union wartości obiektu
type ValueOf<T> = /* Twoje rozwiązanie */

const config = { a: 1, b: 'hello', c: true } as const;
type Values = ValueOf<typeof config>; // 1 | 'hello' | true
```

<details>
<summary>ODPOWIEDŹ</summary>

```tsx
type ValueOf<T> = T[keyof T];

// Weryfikacja
const config = { a: 1, b: 'hello', c: true } as const;
type Values = ValueOf<typeof config>; // 1 | 'hello' | true ✓
```
</details>

---

### F3 — Implement Paths (trudne!)

```tsx
// Zadanie: Stwórz Paths<T> — wszystkie ścieżki do liści obiektu
// Użyteczne do typowania formularzy, i18n, itp.

interface User {
  name: string;
  address: {
    street: string;
    city: string;
  };
}

type UserPaths = Paths<User>;
// 'name' | 'address' | 'address.street' | 'address.city'
```

<details>
<summary>ODPOWIEDŹ</summary>

```tsx
type Paths<T, K extends keyof T = keyof T> = K extends string
  ? T[K] extends object
    ? K | `${K}.${Paths<T[K]>}`
    : K
  : never;

// Test
type UserPaths = Paths<User>;
// 'name' | 'address' | 'address.street' | 'address.city' ✓

// Praktyczne użycie z React Hook Form lub i18n
function getValue<T extends object>(obj: T, path: Paths<T>): unknown {
  return path.split('.').reduce((acc: any, key) => acc?.[key], obj);
}
```
</details>
