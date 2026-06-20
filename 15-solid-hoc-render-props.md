# SOLID w React + HOC + Render Props — Wzorce Projektowe

---

## 1. SOLID — Zasady W Praktyce React

---

### S — Single Responsibility Principle

> **Zasada:** Komponent / hook robi JEDNĄ rzecz i ma jeden powód do zmiany.

```tsx
// ❌ Łamie SRP — jeden komponent: fetch + filtrowanie + render + logika delete
function UserDashboard() {
  const [users, setUsers] = useState<User[]>([]);
  const [filter, setFilter] = useState('');
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('/api/users').then(r => r.json()).then(data => {
      setUsers(data);
      setLoading(false);
    });
  }, []);

  const filtered = users.filter(u => u.name.includes(filter));

  const handleDelete = async (id: string) => {
    await fetch(`/api/users/${id}`, { method: 'DELETE' });
    setUsers(users.filter(u => u.id !== id));
  };

  if (loading) return <div>Loading...</div>;
  return (
    <div>
      <input value={filter} onChange={e => setFilter(e.target.value)} />
      {filtered.map(u => (
        <div key={u.id}>{u.name} <button onClick={() => handleDelete(u.id)}>X</button></div>
      ))}
    </div>
  );
}

// ✅ SRP — każda jednostka ma jeden cel
// 1. Dane — React Query hook
function useUsers() {
  return useQuery({ queryKey: ['users'], queryFn: fetchUsers });
}

// 2. Filtrowanie — custom hook
function useFilteredUsers(users: User[], filter: string) {
  return useMemo(
    () => users.filter(u => u.name.toLowerCase().includes(filter.toLowerCase())),
    [users, filter]
  );
}

// 3. Delete — mutation hook
function useDeleteUser() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (id: string) => deleteUser(id),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['users'] }),
  });
}

// 4. UI — tylko renderowanie (czysty presenter)
function UserList({ users, onDelete }: { users: User[]; onDelete: (id: string) => void }) {
  return (
    <ul>
      {users.map(u => (
        <li key={u.id}>{u.name} <button onClick={() => onDelete(u.id)}>X</button></li>
      ))}
    </ul>
  );
}

// 5. Container — skleja wszystko
function UserDashboard() {
  const [filter, setFilter] = useState('');
  const { data: users = [], isLoading } = useUsers();
  const filteredUsers = useFilteredUsers(users, filter);
  const deleteMutation = useDeleteUser();

  if (isLoading) return <Spinner />;
  return (
    <div>
      <input value={filter} onChange={e => setFilter(e.target.value)} placeholder="Filter..." />
      <UserList users={filteredUsers} onDelete={id => deleteMutation.mutate(id)} />
    </div>
  );
}
```

**Dlaczego to ważne dla rozmowy?**
> "SRP pozwala nam zmieniać logikę fetchowania (np. przejście z useEffect na React Query) bez dotykania logiki renderowania. To właśnie znaczy 'maintainable' — każda część zmienia się niezależnie."

> **Mechanizm SRP:** "Jeden powód do zmiany" — jeśli zmienia się sposób pobierania danych (hook), nie zmieniasz komponentu wyświetlającego (UserList). Jeśli zmienia się UI (UserList), nie dotykasz hooka. Każda zmiana biznesowa dotyka dokładnie jednego miejsca. Bez SRP: zmiana API może wymagać edycji komponentu UI.

---

### O — Open/Closed Principle

> **Zasada:** Komponenty otwarte na ROZSZERZENIE (przez props/composition), zamknięte na MODYFIKACJĘ (nie zmieniaj internali).

```tsx
// ❌ Łamie OCP — aby dodać nowy wariant, musisz modyfikować komponent
function Button({ type }: { type: 'primary' | 'secondary' | 'danger' }) {
  if (type === 'primary') return <button className="btn-primary">...</button>;
  if (type === 'secondary') return <button className="btn-secondary">...</button>;
  if (type === 'danger') return <button className="btn-danger">...</button>;
  // Każdy nowy wariant = modyfikacja tego komponentu
}

// ✅ OCP — rozszerzaj przez props, nie przez modyfikację
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;
  isLoading?: boolean;
}

function Button({ variant = 'primary', size = 'md', leftIcon, rightIcon, isLoading, children, ...props }: ButtonProps) {
  return (
    <button
      className={`btn btn-${variant} btn-${size}`}
      disabled={isLoading || props.disabled}
      {...props} // Otwarte na WSZYSTKIE HTML button props
    >
      {leftIcon && <span className="btn-icon-left">{leftIcon}</span>}
      {isLoading ? <Spinner size="sm" /> : children}
      {rightIcon && <span className="btn-icon-right">{rightIcon}</span>}
    </button>
  );
}

// Rozszerzanie przez composition bez modyfikacji Button
const IconButton = ({ icon, label, ...props }: { icon: React.ReactNode; label: string } & ButtonProps) => (
  <Button {...props} leftIcon={icon} aria-label={label} />
);

const AsyncButton = ({ onClick, ...props }: ButtonProps & { onClick: () => Promise<void> }) => {
  const [loading, setLoading] = useState(false);
  const handleClick = async () => {
    setLoading(true);
    await onClick();
    setLoading(false);
  };
  return <Button {...props} onClick={handleClick} isLoading={loading} />;
};

> **Mechanizm OCP:** `{...props}` (spread HTML button attrs) + variant/size props = "otwarte na rozszerzenie". Dodanie `IconButton` lub `AsyncButton` NIE wymaga modyfikacji `Button`. Zamknięte na modyfikację = nie musisz dotykać `Button.tsx` żeby dodać nowy wariant. Nowe funkcje przez composition (owrapowanie), nie przez if/else wewnątrz.
> **Dlaczego ważne:** Każda modyfikacja istniejącego kodu to ryzyko regresu. OCP minimalizuje to ryzyko — nowe zachowania przez nowe pliki, nie przez edycję starych.
```

---

### L — Liskov Substitution Principle

> **Zasada:** Komponenty potomne (specialized) mogą zastąpić bazowe bez "psucia" konsumenta.

```tsx
// Bazowy interfejs
interface InputProps {
  value: string;
  onChange: (value: string) => void;
  label: string;
  error?: string;
}

// Bazowy komponent
function TextInput({ value, onChange, label, error }: InputProps) {
  const id = useId();
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} value={value} onChange={e => onChange(e.target.value)} />
      {error && <span role="alert">{error}</span>}
    </div>
  );
}

// ✅ Specjalizowane komponenty — zastępują TextInput bez łamania konsumenta
function EmailInput(props: InputProps) {
  return (
    <TextInput
      {...props}
      // Dodaje behavior, nie zmienia kontraktu
      onChange={value => props.onChange(value.toLowerCase().trim())}
    />
  );
}

function PasswordInput(props: InputProps) {
  const [show, setShow] = useState(false);
  // Rozszerza UI ale kontrakt (value, onChange, label, error) jest zachowany
  return (
    <div>
      <TextInput {...props} />
      <button type="button" onClick={() => setShow(s => !s)}>
        {show ? 'Hide' : 'Show'}
      </button>
    </div>
  );
}

// Konsument — działa z KAŻDYM z powyższych zamiennie
function FormField({ component: Input, ...props }: { component: React.ComponentType<InputProps> } & InputProps) {
  return <Input {...props} />;
}

// ✅ Wszystkie działają
<FormField component={TextInput} value={name} onChange={setName} label="Name" />
<FormField component={EmailInput} value={email} onChange={setEmail} label="Email" />
<FormField component={PasswordInput} value={pwd} onChange={setPwd} label="Password" />

> **Mechanizm LSP:** `EmailInput` i `PasswordInput` zachowują ten sam kontrakt (InputProps) co `TextInput`. `FormField` nie wie z jakim konkretnym komponentem pracuje — tylko że to `ComponentType<InputProps>`. To "behavioral subtyping": specjalizowane komponenty rozszerzają zachowanie, nie zmieniają kontraktu. Łamanie LSP: gdy `EmailInput` nie wywołuje `onChange` przy zmianie (konsument przestaje działać).
> **Dlaczego ważne:** Pozwala na polimorfizm — kod który działa z `TextInput` działa automatycznie z każdą jej "podklasą".
```

---

### I — Interface Segregation Principle

> **Zasada:** Nie zmuszaj komponentów do zależności od props których nie używają. Małe, skupione interfejsy.

```tsx
// ❌ Łamie ISP — jeden wielki interfejs, komponent bierze co chce
interface UserCardProps {
  user: User;
  onEdit?: () => void;
  onDelete?: () => void;
  onShare?: () => void;
  onReport?: () => void;
  showAvatar?: boolean;
  showBadge?: boolean;
  compact?: boolean;
  highlighted?: boolean;
  // ... 20 opcji których większość komponentów nie używa
}

// ✅ ISP — małe interfejsy, kompozycja
interface UserAvatarProps {
  avatarUrl: string;
  name: string;
  size?: 'sm' | 'md' | 'lg';
}

interface UserActionsProps {
  onEdit?: () => void;
  onDelete?: () => void;
}

interface UserMetaProps {
  role: string;
  joinedAt: Date;
}

// Kompozycja — każdy komponent bierze tylko to czego potrzebuje
function UserCard({ user }: { user: User }) {
  return (
    <div>
      <UserAvatar avatarUrl={user.avatarUrl} name={user.name} />
      <UserMeta role={user.role} joinedAt={user.joinedAt} />
      <UserActions onEdit={() => editUser(user.id)} onDelete={() => deleteUser(user.id)} />
    </div>
  );
}

> **Mechanizm ISP:** Duże interfaces = "fat interfaces". Każdy konsument bierze tylko te props których potrzebuje. `UserAvatar` nie wie o `onEdit`. `UserActions` nie wie o `avatarUrl`. Zmiana `UserAvatarProps` nie wpływa na `UserActions`. Małe interfejsy = małe zależności = mniejsze coupling.
> **Dlaczego ważne w React:** TypeScript wymaga że przekazane props pasują do interface. Duży interface = TypeScript narzeka o brak wielu props przy każdym użyciu. Małe interfejsy = każde użycie przekazuje tylko co potrzeba.
```

---

### D — Dependency Inversion Principle

> **Zasada:** Komponenty zależą od ABSTRAKCJI (hooks, interfejsów), nie od konkretnych implementacji (fetch, localStorage).

```tsx
// ❌ Łamie DIP — komponent jest bezpośrednio zależny od fetch API
function UserProfile({ id }: { id: string }) {
  const [user, setUser] = useState(null);
  useEffect(() => {
    fetch(`/api/users/${id}`).then(r => r.json()).then(setUser);
  }, [id]);
  return <div>{user?.name}</div>;
}
// Problem: nie można przetestować bez mockowania fetch globalnie
// Problem: nie można zmienić sposobu pobierania bez modyfikacji komponentu

// ✅ DIP — zależ od abstrakcji (hook)
interface UserRepository {
  getUser: (id: string) => Promise<User>;
}

// Abstrakcja przez hook — komponent nie wie jak dane są pobierane
function useUserData(id: string) {
  return useQuery({
    queryKey: ['users', id],
    queryFn: () => userApi.getUser(id), // userApi = abstrakcja nad fetch
  });
}

function UserProfile({ id }: { id: string }) {
  const { data: user, isLoading } = useUserData(id); // Zależy od hooka, nie fetch
  if (isLoading) return <Spinner />;
  return <div>{user?.name}</div>;
}

// W testach: mock hooka, nie fetch
vi.mock('./useUserData', () => ({
  useUserData: () => ({ data: mockUser, isLoading: false }),
}));

> **Mechanizm DIP:** "Zależności wskazują w górę, nie w dół". `UserProfile` zależy od abstrakcji `useUserData` (hook interface) — nie od `fetch`. Implementacja `useUserData` może się zmienić (z fetch na axios, z REST na GraphQL) bez dotykania `UserProfile`. W testach: mockujesz hook zamiast fetch → test jest izolowany od implementacji pobierania.
> **Dlaczego ważne:** Testability = mierzalny benefit DIP. Komponent który bezpośrednio wywołuje `fetch` wymaga global fetch mock. Komponent zależny od hooka: vi.mock('./useUserData') — czysty, szybki.
```

---

## 2. HOC — Higher Order Components (Kompletnie)

### Czym jest HOC?

```
HOC = funkcja która:
  - Przyjmuje komponent jako argument
  - Zwraca NOWY komponent z rozszerzonym zachowaniem
  - Nie modyfikuje oryginalnego komponentu

Wzorzec: const EnhancedComponent = hoc(BaseComponent)
```

### HOC #1 — withLoading

```tsx
// Generyczny HOC — typowany prawidłowo w TypeScript
function withLoading<P extends object>(
  WrappedComponent: React.ComponentType<P>
) {
  // displayName dla DevTools
  const displayName = WrappedComponent.displayName || WrappedComponent.name;

  function WithLoading({ isLoading, ...props }: P & { isLoading: boolean }) {
    if (isLoading) return <div role="status" aria-label="Loading..."><Spinner /></div>;
    return <WrappedComponent {...(props as P)} />;
  }

  WithLoading.displayName = `withLoading(${displayName})`;
  return WithLoading;
}

// Użycie
const UserListWithLoading = withLoading(UserList);

<UserListWithLoading isLoading={isLoading} users={users} onDelete={handleDelete} />

> **Mechanizm HOC:** HOC to "factory function" — przyjmuje komponent, zwraca nowy komponent. `P extends object` — generyczny constraint zachowuje TypeScript types komponentu. `{ isLoading, ...props }: P & { isLoading: boolean }` — "wyciąga" `isLoading` z props, reszta (`...props`) trafia do `WrappedComponent`. `displayName` → React DevTools pokazuje `withLoading(UserList)` zamiast `WithLoading`.
> **Dlaczego displayName?** Bez displayName DevTools pokazuje anonimowe `Component` — trudne do debugowania. `displayName` = czytelny identyfikator w DevTools.
```

### HOC #2 — withAuth (Role-based)

```tsx
type Role = 'admin' | 'user' | 'guest';

function withAuth<P extends object>(
  WrappedComponent: React.ComponentType<P>,
  requiredRole: Role = 'user'
) {
  function WithAuth(props: P) {
    const { user, isLoading } = useAuth();

    if (isLoading) return <Spinner />;

    if (!user) {
      return <Navigate to="/login" replace />;
    }

    const roleHierarchy: Record<Role, number> = { guest: 0, user: 1, admin: 2 };
    if (roleHierarchy[user.role] < roleHierarchy[requiredRole]) {
      return <div role="alert">You don't have permission to view this page.</div>;
    }

    return <WrappedComponent {...props} />;
  }

  WithAuth.displayName = `withAuth(${WrappedComponent.displayName || WrappedComponent.name})`;
  return WithAuth;
}

// Użycie
const AdminDashboard = withAuth(Dashboard, 'admin');
const UserSettings = withAuth(Settings, 'user');
```

### HOC #3 — withErrorBoundary

```tsx
function withErrorBoundary<P extends object>(
  WrappedComponent: React.ComponentType<P>,
  FallbackComponent: React.ComponentType<{ error: Error; reset: () => void }>
) {
  function WithErrorBoundary(props: P) {
    return (
      <ErrorBoundary
        FallbackComponent={({ error, resetErrorBoundary }) => (
          <FallbackComponent error={error} reset={resetErrorBoundary} />
        )}
        onError={(error, info) => logError(error, info)}
      >
        <WrappedComponent {...props} />
      </ErrorBoundary>
    );
  }

  WithErrorBoundary.displayName = `withErrorBoundary(${WrappedComponent.displayName || WrappedComponent.name})`;
  return WithErrorBoundary;
}

const SafeChart = withErrorBoundary(Chart, ({ error, reset }) => (
  <div>
    <p>Chart failed: {error.message}</p>
    <button onClick={reset}>Retry</button>
  </div>
));
```

### HOC Composition

```tsx
// Składanie wielu HOC — czytaj od wewnątrz na zewnątrz
const EnhancedDashboard = withAuth(
  withErrorBoundary(
    withLoading(Dashboard),
    ErrorFallback
  ),
  'admin'
);

// Elegantsze z compose (lodash lub własna implementacja)
function compose<T>(...fns: Array<(arg: T) => T>) {
  return (x: T) => fns.reduceRight((acc, fn) => fn(acc), x);
}

const enhance = compose(
  (C: React.ComponentType) => withAuth(C, 'admin'),
  (C: React.ComponentType) => withErrorBoundary(C, ErrorFallback),
  (C: React.ComponentType) => withLoading(C),
);

const EnhancedDashboard2 = enhance(Dashboard);
```

### Kiedy HOC, kiedy Custom Hook?

```
HOC → gdy chcesz zmodyfikować RENDEROWANIE (dodać wrapper, conditional render)
Custom Hook → gdy chcesz dodać LOGIKĘ (data fetching, side effects, state)

✅ HOC: withAuth (conditional render), withLoading (conditional render), withErrorBoundary
✅ Custom Hook: useAuth, useLoading, useForm, useFetch

Nowoczesne podejście (2024): HOC jest rzadszy, Custom Hooks pokrywają większość use-casów.
HOC nadal wartościowy dla: wrappowania z ErrorBoundary, integracji z Context, animacji.
```

> **Mechanizm HOC vs Hook:** HOC modyfikuje RENDEROWANIE — może zwrócić inny komponent (`<Spinner />`, `<Navigate />`). Hook może tylko zwracać wartości i wywoływać inne hooki — nie może warunkowo renderować. `withAuth` musi być HOC bo zwraca `<Navigate>` jeśli niezalogowany. `useAuth` może być hookiem bo tylko udostępnia dane.
> **Kompozycja HOC:** `compose(withAuth, withErrorBoundary, withLoading)(Dashboard)` — aplikuje od prawej do lewej. Każdy HOC owija wynik poprzedniego. Kolejność ma znaczenie: `withAuth` powinien być zewnętrzny (sprawdza auth zanim renderuje cokolwiek innego).

---

## 3. Render Props — Kompletnie

### Klasyczny wzorzec

```tsx
// Render Props = komponent który przyjmuje FUNKCJĘ jako prop
// Funkcja dostaje dane/stan i zwraca JSX

interface MouseProps {
  render: (position: { x: number; y: number }) => React.ReactNode;
  // lub: children: (position: { x: number; y: number }) => React.ReactNode;
}

function MouseTracker({ render }: MouseProps) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    const handleMove = (e: MouseEvent) => setPosition({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', handleMove);
    return () => window.removeEventListener('mousemove', handleMove);
  }, []);

  return <>{render(position)}</>; // Wywołaj render prop z danymi
}

> **Mechanizm Render Props:** Komponent zarządza STANEM i LOGIKĄ, ale deleguje RENDEROWANIE do callera. `render(position)` — wywołanie funkcji jako prop przekazanej od zewnątrz. Caller decyduje jak wyświetlić `{ x, y }`. Logika trackowania myszy jest enkapsulowana w `MouseTracker`, UI jest elastyczne.
> **Dlaczego Render Props?** Przed React Hooks (< 16.8) był to główny sposób na reużywanie logiki bez HOC. Nadal użyteczny gdy biblioteka tego wymaga lub gdy logika + renderowanie są ściśle sprzężone.

// Użycie
<MouseTracker
  render={({ x, y }) => (
    <div>Mouse: {x}, {y}</div>
  )}
/>

// Alternatywa: children as function
<MouseTracker>
  {({ x, y }) => <div>Mouse: {x}, {y}</div>}
</MouseTracker>
```

### Render Props w bibliotekach (gdzie je widzisz)

```tsx
// React Final Form, Formik, Downshift używają render props
// React Query (stary pattern):
<Query queryKey={['users']} queryFn={fetchUsers}>
  {({ data, isLoading }) => (
    isLoading ? <Spinner /> : <UserList users={data} />
  )}
</Query>

// react-error-boundary:
<QueryErrorResetBoundary>
  {({ reset }) => (
    <ErrorBoundary onReset={reset} ...>
      <SomeComponent />
    </ErrorBoundary>
  )}
</QueryErrorResetBoundary>

// React Router (v5 style):
<Route path="/users/:id" render={({ match }) => <UserDetail id={match.params.id} />} />
```

### Render Props → Custom Hook (migracja)

```tsx
// Render Props → Custom Hook (nowoczesne podejście)
// Render Props wymaga zmiany struktury JSX
// Custom Hook = logika bez JSX constraints

// Stary pattern (render props):
<DataFetcher url="/api/users" render={({ data, loading }) => <UserList ... />} />

// ✅ Nowoczesny (custom hook):
function useUsers() { return useQuery({ queryKey: ['users'], queryFn: fetchUsers }); }

function UserSection() {
  const { data, isLoading } = useUsers(); // Identyczna logika, czystszy JSX
  return isLoading ? <Spinner /> : <UserList users={data} />;
}

// Kiedy render props NADAL warto:
// 1. Gdy biblioteka zewnętrzna tego wymaga
// 2. Gdy chcesz dzielić się renderowaniem (list/grid view)
// 3. react-error-boundary pattern (reset)

> **Mechanizm migracji Render Props → Hook:** Render Props = "odwrócona kontrola renderowania" przez propsy. Custom Hook = "wyciągnięcie logiki" do reużywalnej funkcji. Hook jest czystszy bo nie zmienia struktury JSX. Render Props wymaga owinięcia w `<MouseTracker>` — Hook po prostu `const pos = useMousePosition()`. Hooks wygrały jako domyślny pattern reużywalności logiki.
```

---

## 4. useDebugValue — Dla Własnych Hooków

```tsx
// useDebugValue — wyświetla informację w React DevTools dla custom hooka
// Użytkownik hooka widzi status w panelu "Hooks"

function useUserStatus(userId: string) {
  const { data: user } = useQuery({ queryKey: ['users', userId], queryFn: () => fetchUser(userId) });

  // W DevTools: "UserStatus: Alice (active)"
  useDebugValue(user ? `${user.name} (${user.status})` : 'Loading...');

  // Lazy format (nie obliczaj ciężkiej wartości jeśli DevTools nie otwarte)
  useDebugValue(user, u => u ? `${u.name} - last seen: ${formatDate(u.lastSeen)}` : 'N/A');

  return user;
}

// Przydatne dla:
// - Hooków które eksportujesz do biblioteki
// - Debugowania złożonych hooków w DevTools
// - Nigdy nie rób expensive obliczeń bez lazy format (drugi argument)
```

---

## SZYBKA ŚCIĄGA

```
SOLID:
S → jeden komponent/hook = jeden cel = jeden powód do zmiany
O → rozszerzaj przez props/composition, nie modyfikuj internali
L → specialized components zachowują kontrakt bazowego
I → małe skupione interfejsy, nie jeden wielki "God props"
D → zależ od abstrakcji (hook, context), nie fetch/localStorage bezpośrednio

HOC → modyfikuje RENDEROWANIE, zwraca nowy komponent
HOC w TS → <P extends object>(Comp: ComponentType<P>) => ComponentType<P & NewProps>
HOC composition → compose() lub zagnieżdżanie; czytaj od wewnątrz
HOC displayName → ZAWSZE ustaw dla DevTools

Render Props → function as prop; biblioteki nadal używają
Render Props → Custom Hook gdy możesz (logika bez JSX constraints)

useDebugValue → etykieta w DevTools dla custom hooków; lazy format dla expensive values
```
