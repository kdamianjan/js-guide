# React Router v6 + React Hook Form

> Format: odpowiedź → **MECHANIZM** (co się dzieje pod spodem i dlaczego tak).

---

## CZĘŚĆ 1: React Router v6

---

### 1.1 Podstawowa Konfiguracja

```tsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    errorElement: <ErrorPage />,
    children: [
      { index: true, element: <Home /> },
      {
        path: 'users',
        element: <UsersLayout />,
        children: [
          { index: true, element: <UsersList /> },
          { path: ':userId', element: <UserDetail /> },
          { path: ':userId/edit', element: <UserEdit /> },
        ],
      },
    ],
  },
]);

function App() {
  return <RouterProvider router={router} />;
}
```

> **Mechanizm createBrowserRouter:** Tworzy router oparty na `window.history.pushState` — zmiana URL nie przeładowuje strony. React Router v6.4+ Data API: każdy route może mieć `loader` (fetch danych przed renderem) i `action` (obsługa form submit). `RouterProvider` zamiast `<BrowserRouter>` jest nowszym API — wymagany dla Data API.
>
> **Dlaczego nested routes:** Hierarchia routów = hierarchia layoutów. `UsersLayout` renderuje sidebar + `<Outlet>` (slot dla child route). Gdy przechodzisz między `/users` a `/users/123`, `UsersLayout` NIE jest re-montowany — tylko `<Outlet>` zmienia zawartość. Wydajność + zachowany scroll pozycji sidebar.
>
> **`errorElement`:** Gdy loader, action lub komponent rzuci błąd, React Router renderuje `errorElement` zamiast normalnego komponentu. `useRouteError()` wewnątrz pozwala odczytać błąd. Działa jak Error Boundary ale zintegrowany z routerem.

---

### 1.2 Kluczowe Hooks

```tsx
// useNavigate — programatyczna nawigacja
function LoginForm() {
  const navigate = useNavigate();

  const handleSuccess = () => {
    navigate('/dashboard');                          // Push — dodaj do historii
    navigate('/dashboard', { replace: true });      // Replace — nie dodawaj do historii
    navigate(-1);                                   // Cofnij (jak window.history.back())
    navigate('/users', { state: { from: 'login' } }); // State — dane niewidoczne w URL
  };
}
```

> **Mechanizm navigate(-1):** Pod spodem to `window.history.go(-1)` — przeglądarka cofa się o jeden krok w history stack. `navigate('/path')` to `window.history.pushState(...)`. `replace: true` to `window.history.replaceState(...)` — zastępuje bieżący wpis zamiast dodawać nowy. Efekt: "wstecz" nie wraca do poprzedniej strony.
>
> **state w navigate:** State jest przechowywany w `window.history.state` — persystuje po nawigacji ale nie jest widoczny w URL. Użytkownik nie może go skopiować z URL. Dostępny przez `useLocation().state`.

```tsx
// useParams — parametry URL
function UserDetail() {
  const { userId } = useParams<{ userId: string }>();
  // URL: /users/123 → userId = '123'
}
```

> **Mechanizm useParams:** React Router parsuje URL według zdefiniowanego path pattern. `:userId` to "segment parameter" — przechwytuje wszystko między `/` w tym miejscu. `useParams()` zwraca obiekt ze wszystkimi params bieżącego i parent routów. TypeScript generic `<{ userId: string }>` — params są zawsze stringami (URL to string).

```tsx
// useLocation — aktualny URL + state
function Breadcrumb() {
  const location = useLocation();
  // { pathname: '/users/123', search: '?tab=posts', hash: '', state: null }
  const from = location.state?.from;
}

// useSearchParams — query string
function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();
  const page = searchParams.get('page') ?? '1';

  const setPage = (newPage: number) => {
    setSearchParams(prev => {
      prev.set('page', String(newPage));
      return prev; // Zachowaj pozostałe params!
    });
  };
}
```

> **Mechanizm useSearchParams:** `URLSearchParams` API pod spodem. `searchParams.get('page')` czyta `?page=1`. `setSearchParams(prev => ...)` — funkcyjny update jak w useState. Kluczowe: użyj funkcyjnej formy żeby zachować inne params (np. `?page=2&filter=active` gdy zmieniasz tylko page). Bez tego: `setSearchParams({ page: '2' })` usuwa `filter`!
>
> **Dlaczego URL zamiast useState dla filtrów:** URL = shareably state. Użytkownik może skopiować link z filtrami, odświeżyć stronę, otworzyć w nowej zakładce — stan jest zachowany. useState ginie po odświeżeniu. Standardowa praktyka dla search/filter/pagination.

---

### 1.3 Protected Routes

```tsx
function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { user, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) return <LoadingScreen />;

  if (!user) {
    // Redirect do login, zapamiętaj skąd przyszedł
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <>{children}</>;
}

// Po zalogowaniu — powrót do poprzedniej strony
function LoginPage() {
  const navigate = useNavigate();
  const location = useLocation();
  const from = location.state?.from?.pathname ?? '/dashboard';

  const handleLogin = async (credentials) => {
    await login(credentials);
    navigate(from, { replace: true }); // replace — login strona nie powinna być w historii
  };
}
```

> **Mechanizm `<Navigate replace>`:** `<Navigate>` to "komponent który robi redirect" — renderuje się i natychmiast zmienia URL. `replace: true` — login nie zostanie w history stack (user nie może kliknąć "wstecz" do protected route po wylogowaniu).
>
> **Dlaczego `state={{ from: location }}` a nie query param:** Chcemy przekazać pełną lokalizację (pathname + search + hash) bez ujawniania jej w URL. State jest dostępny tylko przez React Router — nie pojawia się w URL. To czystsze niż `?redirect=/users/123` w URL.
>
> **Obsługa isLoading:** Bez tego: hook useAuth może na chwilę zwrócić `user: null` (zanim fetch tokenu się skończy) → redirect do login → fetch kończy się → ponowny redirect do dashboard. Migotanie. `isLoading` blokuje decyzję do momentu gdy wiemy na pewno czy user jest zalogowany.

---

### 1.4 Lazy Loading Routes

```tsx
const Dashboard = React.lazy(() => import('./pages/Dashboard'));
const Settings = React.lazy(() => import('./pages/Settings'));

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      {
        path: 'dashboard',
        element: (
          <Suspense fallback={<PageLoader />}>
            <Dashboard />
          </Suspense>
        ),
      },
    ],
  },
]);
```

> **Mechanizm:** `React.lazy(() => import('./Dashboard'))` mówi bundlerowi (Webpack/Vite) żeby stworzył osobny chunk dla Dashboard. Ten chunk ładuje się DOPIERO gdy użytkownik nawiguje do `/dashboard`. Przed ładowaniem React rzuca "suspend" — Suspense łapie i pokazuje PageLoader. Po załadowaniu — Dashboard renderuje się.
>
> **Efekt dla użytkownika:** Initial bundle jest mniejszy → szybszy LCP pierwszej strony. Każda strona ładuje tylko swój kod, nie kod wszystkich innych stron.

---

### 1.5 Outlet — Nested Routes

```tsx
function UsersLayout() {
  return (
    <div>
      <UsersNavigation /> {/* Wspólny sidebar — renderuje się raz */}
      <main>
        <Outlet /> {/* Tu renderuje się aktualny child route */}
      </main>
    </div>
  );
}
```

> **Mechanizm `<Outlet>`:** Placeholder który React Router zastępuje komponentem aktualnego child route. Gdy URL zmienia się z `/users` na `/users/123`, `<Outlet>` zmienia zawartość z `<UsersList>` na `<UserDetail>` — bez remountowania `UsersLayout`. Odpowiednik "named slots" z Vue/Angular.
>
> **Dlaczego nie osobne komponenty dla każdej strony:** Bez nested routes: każda strona musi sama zawierać sidebar. Duplikacja kodu, sidebar jest remontowany przy każdej nawigacji (scroll reset, state reset). Nested routes: sidebar żyje w parent layoucie, nie remontuje się przy nawigacji między `/users` a `/users/123`.

---

## CZĘŚĆ 2: React Hook Form

---

### 2.1 Podstawy

```tsx
interface LoginFormValues {
  email: string;
  password: string;
  rememberMe: boolean;
}

function LoginForm() {
  const {
    register,      // Rejestruje pole — podłącza ref + event handlers
    handleSubmit,  // Wrapper — walidacja przed wywołaniem onSubmit
    formState: { errors, isSubmitting, isDirty, isValid },
    watch,         // Obserwuje wartość pola (reaktywna subskrypcja)
    setValue,      // Ustaw wartość programatycznie
    reset,         // Reset do defaultValues
    setError,      // Ręczne ustawianie błędów (np. z serwera)
  } = useForm<LoginFormValues>({
    defaultValues: { email: '', password: '', rememberMe: false },
    mode: 'onBlur', // 'onChange' | 'onBlur' | 'onSubmit' | 'onTouched' | 'all'
  });

  const onSubmit = async (data: LoginFormValues) => {
    try {
      await loginApi(data);
      reset();
    } catch (error) {
      setError('root.serverError', { type: 'server', message: 'Invalid credentials' });
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email', {
        required: 'Email is required',
        pattern: { value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i, message: 'Invalid email' },
      })} />
      {errors.email && <span>{errors.email.message}</span>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
}
```

> **Mechanizm RHF (uncontrolled inputs):** React Hook Form NIE używa `useState` dla każdego pola. Zamiast tego używa `useRef` do trzymania wartości — stąd "uncontrolled". `register('email')` zwraca `{ ref, onChange, onBlur, name }`. Pola zmieniają wartości bez re-renderu komponentu. Re-render następuje tylko przy: błędzie walidacji, submit, wywołaniu `watch()`.
>
> **Dlaczego to jest szybsze od Formik / ręcznego useState:** Controlled input (value + onChange) re-renderuje komponent przy KAŻDYM naciśnięciu klawisza. Formularz z 10 polami = potencjalnie 10 × N re-renderów podczas wypełniania. RHF: 0 re-renderów podczas wpisywania, re-render tylko gdy trzeba zaktualizować UI (błędy, submit state).
>
> **Mechanizm `mode`:** Determinuje KIEDY walidacja jest uruchamiana: `onSubmit` — tylko przy kliknięciu submit (default, najlepsze UX dla nowych formularzy). `onBlur` — po opuszczeniu pola. `onChange` — przy każdym wpisaniu (najszybszy feedback, ale może irytować przy niepełnym wpisie).

---

### 2.2 Controller — Komponenty Zewnętrzne

```tsx
import { Controller, useForm } from 'react-hook-form';
import Select from 'react-select'; // Zewnętrzna biblioteka — nie ma natywnego ref

function FilterForm() {
  const { control, handleSubmit } = useForm();

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Controller
        name="category"
        control={control}
        rules={{ required: 'Category is required' }}
        render={({ field, fieldState }) => (
          <Select
            {...field}           // value, onChange, onBlur
            options={categoryOptions}
            isInvalid={!!fieldState.error}
          />
        )}
      />
    </form>
  );
}
```

> **Mechanizm Controller:** `register()` działa przez `ref` — natywne input i textarea obsługują refs. Zewnętrzne biblioteki (React Select, DatePicker, Slider) mogą nie akceptować `ref` lub mają własne API dla wartości. `Controller` tworzy "bridge" — `field.onChange` wywołuje RHF setter, `field.value` to wartość z RHF store, `field.onBlur` triggeruje walidację. `control` to obiekt RHF który Controller może subskrybować.
>
> **render prop w Controller:** Dostaje `field` (value, onChange, onBlur, ref) i `fieldState` (error, isDirty, isTouched). Możesz spreadzić `{...field}` na custom komponent jeśli ma kompatybilne API, lub ręcznie podać wartości.

---

### 2.3 Watch i Zależne Pola

```tsx
function ConditionalForm() {
  const { register, watch } = useForm();

  const hasDelivery = watch('hasDelivery'); // Subskrybuje na wartość tego pola
  const password = watch('password');

  return (
    <form>
      <input type="checkbox" {...register('hasDelivery')} />

      {hasDelivery && (
        <input {...register('address', { required: 'Address required' })} />
      )}

      <input type="password" {...register('password')} />
      <input
        type="password"
        {...register('confirmPassword', {
          validate: value => value === password || 'Passwords do not match',
        })}
      />
    </form>
  );
}
```

> **Mechanizm `watch()`:** Subskrybuje na konkretne pole i powoduje re-render gdy jego wartość się zmienia. To jedyny przypadek gdzie RHF re-renderuje na zmianę wartości. Ważne: `watch()` zwiększa liczbę re-renderów — używaj tylko gdy potrzebujesz wartości w JSX lub do walidacji zależnej.
>
> **Mechanizm `validate` callback:** Wywoływany podczas walidacji. Otrzymuje wartość pola. Zwróć `true` (lub nic) = OK. Zwróć string = error message. Możesz też `async validate: async (value) => await checkUnique(value)` — RHF poczeka na Promise. `password` w closure to wartość z momentu wywołania `watch()` — działa bo `watch` powoduje re-render gdy password się zmienia.

---

### 2.4 useFieldArray — Dynamiczne Listy

```tsx
interface FormValues {
  users: { name: string; email: string }[];
}

function DynamicForm() {
  const { register, control, handleSubmit } = useForm<FormValues>({
    defaultValues: { users: [{ name: '', email: '' }] },
  });

  const { fields, append, remove, move } = useFieldArray({
    control,
    name: 'users',
  });

  return (
    <form onSubmit={handleSubmit(console.log)}>
      {fields.map((field, index) => (
        <div key={field.id}> {/* field.id — unikalny ID generowany przez RHF */}
          <input {...register(`users.${index}.name`)} />
          <input {...register(`users.${index}.email`)} />
          <button type="button" onClick={() => remove(index)}>Remove</button>
        </div>
      ))}

      <button type="button" onClick={() => append({ name: '', email: '' })}>
        Add User
      </button>
    </form>
  );
}
```

> **Mechanizm `field.id` jako key:** RHF generuje unikalny `id` dla każdego elementu przy `append`. Gdy usuwasz element ze środka: `fields[0].id = 'abc'`, `fields[1].id = 'xyz'`. Po usunięciu fields[0]: `fields[0].id = 'xyz'`. React widzi że `key='xyz'` przesunął się na pozycję 0 — UPDATE (nie UNMOUNT + MOUNT). State inputu jest zachowany.
>
> **Dlaczego nie `key={index}`:** Gdybyś użył `key={index}` i usunął pierwszy element: React widzi że `key=0` ma nowe dane (np. imię z drugiego) — UPDATE ze starym stanem. RHF traci track który element to który. `field.id` jako klucz = stabilna tożsamość.
>
> **append vs push:** `append` nie mutuje — wywołuje RHF's internal state update. RHF re-renderuje z nowym `fields`. Template literal `users.${index}.name` — RHF parsuje to jako nested path: `formValues.users[0].name`.

---

### 2.5 useFormContext — Głęboko Zagnieżdżone Pola

```tsx
// Komponent potomny — dostęp do formy bez prop drilling
function AddressSection() {
  const { register, formState: { errors } } = useFormContext();

  return (
    <section>
      <input {...register('address.street')} />
      <input {...register('address.city')} />
    </section>
  );
}

// Komponent rodzic
function CheckoutForm() {
  const methods = useForm<CheckoutFormValues>();

  return (
    <FormProvider {...methods}>
      <form onSubmit={methods.handleSubmit(onSubmit)}>
        <PersonalInfo />
        <AddressSection />  {/* Dostęp do form bez props */}
        <PaymentSection />
      </form>
    </FormProvider>
  );
}
```

> **Mechanizm FormProvider + useFormContext:** `FormProvider` to Context Provider — udostępnia wszystkie metody (register, formState, watch, setValue...) przez Context. `useFormContext()` to `useContext(HookFormContext)`. Żaden re-render przez Context: RHF wewnętrznie zarządza subskrypcjami — `useFormContext` nie powoduje re-renderów po każdej zmianie pola, tylko gdy subskrybujesz konkretne pola przez `watch()`.
>
> **Dlaczego nie prop drilling:** Rozbudowany formularz checkoutu może mieć 5 sekcji × 5 poziomów zagnieżdżenia. Przekazywanie `{ register, errors, setValue, ... }` przez props do każdego komponentu = verboseness + coupling. FormProvider ukrywa tę zależność w Context.

---

### 2.6 Walidacja z Zod

```tsx
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

// Schema Zod — jedna definicja dla typów i walidacji
const loginSchema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Min 8 characters'),
  rememberMe: z.boolean().optional(),
});

type LoginFormValues = z.infer<typeof loginSchema>; // Automatyczny typ!

function LoginForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<LoginFormValues>({
    resolver: zodResolver(loginSchema),
  });
}
```

> **Mechanizm zodResolver:** `resolver` to bridge między RHF a zewnętrzną biblioteką walidacyjną. `zodResolver(schema)` zwraca funkcję która: przy submit → wywołuje `schema.safeParse(values)` → konwertuje błędy Zod na format RHF `{ fieldName: { message: '...' } }`. RHF dostaje błędy w swoim formacie bez wiedzy o Zod.
>
> **Dlaczego `z.infer<typeof schema>` zamiast ręcznego type:** Pojedyncze źródło prawdy. Schema definiuje kształt danych. `z.infer` wyciąga TypeScript typ ze schematu. Gdy zmienisz schemat (np. dodasz pole), typ automatycznie się aktualizuje. Bez Zod: musisz synchronizować interface TypeScript i walidację ręcznie.

---

### 2.7 Integracja z React Query

```tsx
function CreateUserForm() {
  const queryClient = useQueryClient();
  const { register, handleSubmit, reset, setError } = useForm<UserFormValues>();

  const createUser = useMutation({
    mutationFn: (data: UserFormValues) => api.createUser(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] });
      reset(); // Reset formularza po sukcesie
      toast.success('User created!');
    },
    onError: (error: ApiError) => {
      // Błędy walidacji serwera → pola formularza
      if (error.fieldErrors) {
        Object.entries(error.fieldErrors).forEach(([field, message]) => {
          setError(field as keyof UserFormValues, { message });
        });
      } else {
        setError('root.serverError', { message: error.message });
      }
    },
  });

  return (
    <form onSubmit={handleSubmit(data => createUser.mutate(data))}>
      <input {...register('name', { required: true })} />
      <button type="submit" disabled={createUser.isPending}>
        {createUser.isPending ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

> **Mechanizm integracji:** `handleSubmit(fn)` → walidacja po stronie klienta → jeśli OK → wywołuje `fn(data)` → `createUser.mutate(data)` → wysyła request. `onError` z RHF's `setError` pozwala pokazać błędy z serwera w kontekście konkretnych pól. `createUser.isPending` blokuje button podczas requestu.
>
> **Dlaczego `disabled={createUser.isPending}` a nie `formState.isSubmitting`:** `isSubmitting` jest true tylko podczas wywołania `handleSubmit` — do czasu gdy await w onSubmit się skończy. `createUser.isPending` śledzi stan mutacji — true dopóki request jest w locie, nawet po ponownym renderze. Przy re-renderze komponentu `isSubmitting` może się zresetować.

---

## SZYBKA ŚCIĄGA

### React Router v6
```
createBrowserRouter  → konfiguracja routera; Data API (loader/action)
useNavigate()        → programatyczna nawigacja; replace — nie dodaje do history
useParams()          → /users/:id → { id: string }; zawsze string
useLocation()        → pathname + search + hash + state
useSearchParams()    → query string; zawsze użyj formy funkcyjnej żeby nie stracić innych params
<Outlet />           → slot dla child route; parent nie remontuje się
<Navigate replace /> → redirect komponent; replace = brak "wstecz"
state: { from: location } → przekaż lokalizację przez state (nie URL) dla protected routes
```

### React Hook Form
```
register(name, rules) → uncontrolled ref + event handlers; 0 re-renderów przy wpisywaniu
Controller            → dla custom/library components które nie mają natywnego ref
handleSubmit(fn)      → walidacja → fn(data) tylko przy sukcesie
formState.errors      → błędy po walidacji
formState.isSubmitting → true podczas await w onSubmit
watch(field)          → reactive read; powoduje re-render przy zmianie wartości
setValue / reset      → programatyczne zmiany
setError              → błędy serwera w kontekście pól
useFieldArray         → dynamiczne listy; zawsze key={field.id} nie index
useFormContext        → FormProvider + Context; bez prop drilling
zodResolver           → z.infer<typeof schema> = automatyczny TypeScript typ
```
