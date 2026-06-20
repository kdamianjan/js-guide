# TypeScript w React — Typy, Generyki, Wzorce

> Format: odpowiedź → **MECHANIZM** (jak TypeScript to widzi i dlaczego tak działa).

---

## 1. interface vs type — Kluczowe Pytanie

```tsx
// Oba mogą opisywać kształt obiektu — ale są różnice!

// interface — rozszerzalny przez declaration merging
interface User {
  id: string;
  name: string;
}
interface User {
  email: string; // ✅ Merge! User teraz ma id, name, email
}

// type — nie może być "mergowany"
type Product = { id: string; name: string };
// type Product = { price: number }; // ❌ Error: Duplicate identifier

// EXTENDS:
interface AdminUser extends User { role: 'admin' }       // interface
type AdminUser = User & { role: 'admin' }                // type intersection
```

> **Mechanizm declaration merging:** TypeScript zbiera WSZYSTKIE deklaracje `interface` o tej samej nazwie w tym samym scope i łączy je w jedną. To feature projektowany dla bibliotek — możesz "dogrzać" typ z zewnętrznej biblioteki bez modyfikowania jej kodu. `type` jest "zamkniętym" aliasem — raz zadeklarowany, nie można dołożyć pól.
>
> **Dlaczego interface dla obiektów domenowych:** Lepsza czytelność błędów TypeScript (pokazuje nazwę interfejsu, nie inline strukturę). Łatwiejsze rozszerzanie przez `extends`. `type` — dla czegoś czego nie możesz wyrazić przez interface: union, tuple, mapped type, conditional type.

### Kiedy co używać?

| Sytuacja | Wybór | Dlaczego |
|----------|-------|---------|
| Publiczne API biblioteki | `interface` | Użytkownicy mogą rozszerzać declaration merging |
| Kształt obiektu domenowego | `interface` | Czytelne błędy, extends |
| Union types | `type` | Nie można zrobić przez interface |
| Tuple types | `type` | Nie można zrobić przez interface |
| String literal union | `type` | `type Status = 'a' \| 'b'` |
| Aliasy primitywów | `type` | `type ID = string` |

```tsx
// type jest jedynym wyborem dla:
type ID = string | number;           // union — interface tego nie umie
type Point = [number, number];       // tuple — interface tego nie umie
type Status = 'idle' | 'loading' | 'success' | 'error';  // string literal union
type Nullable<T> = T | null;         // generic alias z union
```

**Na rozmowie:** "W projektach używam `interface` dla kształtów obiektów i publicznego API, `type` dla unionów i złożonych typów. W praktyce różnica jest niewielka — ważniejsza jest konsekwencja w projekcie."

---

## 2. Generyki — Serce TypeScript

### Podstawy

```tsx
// Bez generyki — nie bezpieczny
function first(arr: any[]): any {
  return arr[0];
}

// ✅ Z generyką — bezpieczny typowo
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

const name = first(['Alice', 'Bob']); // string | undefined ← TypeScript inferuje T = string
const id = first([1, 2, 3]);          // number | undefined ← TypeScript inferuje T = number
```

> **Mechanizm:** `<T>` to "placeholder typu" — zmienna typowa. Gdy wywołujesz `first(['Alice', 'Bob'])`, TypeScript patrzy na argument i inferuje `T = string`. Zamiast `any` (wyłącza type checking) generyczna `T` zachowuje informację o typie przez cały przepływ danych. Return type `T | undefined` jest konkretny dla każdego wywołania.
>
> **Dlaczego nie `any`:** `any` wyłącza TypeScript — tracisz autocomplete, błędy są ciche. `T` zachowuje bezpieczeństwo typów — TypeScript śledzi co wchodzi i co wychodzi, i zgłasza błąd gdy się nie zgadza.

---

### Generyki z ograniczeniami (constraints)

```tsx
// T extends coś — T musi mieć daną właściwość/strukturę
function getById<T extends { id: string }>(items: T[], id: string): T | undefined {
  return items.find(item => item.id === id);
}

// Działa dla User, Product, Order — czegokolwiek z polem id
getById(users, 'user-123');    // T = User
getById(products, 'prod-456'); // T = Product
// getById([1, 2, 3], '1');   // ❌ Error: number nie ma 'id'
```

> **Mechanizm `T extends Constraint`:** TypeScript sprawdza przy każdym wywołaniu czy argument spełnia constraint. Wewnątrz funkcji TypeScript WIE że `T` ma pole `id: string` — możesz bezpiecznie napisać `item.id`. Bez constraint `item.id` byłoby błędem (T może być czymkolwiek).
>
> **Strukturalne typowanie:** TypeScript sprawdza STRUKTURĘ, nie nazwy. `{ id: string; name: string }` spełnia constraint `{ id: string }` mimo że to inna interface. To "duck typing" — jeśli wygląda jak kaczka i kwacze jak kaczka, to kaczka.

---

### Generyczny komponent React

```tsx
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

// UWAGA: W .tsx pliku arrow function z generyką wymaga przecinka lub extends
// Inaczej TSX parser myśli że <T> to JSX tag
function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return (
    <ul>
      {items.map(item => (
        <li key={keyExtractor(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}

// Użycie — TypeScript inferuje typ automatycznie
<List
  items={users}                           // TypeScript inferuje T = User
  keyExtractor={u => u.id}               // u jest User — autocomplete działa!
  renderItem={u => <span>{u.name}</span>} // u jest User
/>
```

> **Mechanizm inferencji w JSX:** TypeScript patrzy na `items={users}` gdzie `users: User[]`, inferuje `T = User`. Od tego momentu `renderItem` i `keyExtractor` MUSZĄ przyjmować `User` — TypeScript sprawdza to i daje błąd jeśli przekażesz string zamiast User.
>
> **Dlaczego przecinek `<T,>` w `.tsx`:** Parser JSX widzi `<T>` i myśli że to tag JSX. Przecinek `<T,>` lub `<T extends unknown>` disambiguuje — "to jest parametr typowy, nie tag".

---

### Generyczny custom hook

```tsx
function useAsync<T, E = Error>(
  asyncFn: () => Promise<T>
): {
  data: T | null;
  error: E | null;
  loading: boolean;
  execute: () => void;
} {
  const [state, setState] = useState<{
    data: T | null;
    error: E | null;
    loading: boolean;
  }>({ data: null, error: null, loading: false });

  const execute = useCallback(async () => {
    setState({ data: null, error: null, loading: true });
    try {
      const data = await asyncFn();
      setState({ data, error: null, loading: false });
    } catch (err) {
      setState({ data: null, error: err as E, loading: false });
    }
  }, [asyncFn]);

  return { ...state, execute };
}

// Użycie:
const { data, loading, execute } = useAsync<User>(() => fetchUser(id));
// data: User | null, loading: boolean — TypeScript inferuje z T = User
```

> **Mechanizm `E = Error` (default generic):** Drugi parametr typowy ma domyślną wartość `Error`. Jeśli nie podasz `E`, hook używa `Error` jako typ błędu. Możesz podać własny: `useAsync<User, ApiError>(fn)`.
>
> **Dlaczego `err as E`:** TypeScript nie pozwala zapisać `catch (err: E)` bo w JS można rzucić cokolwiek. Type assertion `as E` mówi "zaufaj mi, to jest E" — odpowiedzialność spada na wywołującego żeby podał właściwy typ błędu.

---

## 3. Utility Types — Musisz Znać Na Pamięć

```tsx
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
  createdAt: Date;
}

// Partial<T> — wszystkie pola opcjonalne
type UserUpdate = Partial<User>;
// { id?: string; name?: string; email?: string; ... }
// Użycie: DTO do PATCH endpoint, gdzie aktualizujesz tylko część pól

// Required<T> — wszystkie pola wymagane (odwrotność Partial)
type StrictUser = Required<Partial<User>>;

// Pick<T, K> — wybierz tylko wymienione pola
type UserPreview = Pick<User, 'id' | 'name'>;
// { id: string; name: string }
// Użycie: DTO dla listy (nie potrzebujesz wszystkich pól)

// Omit<T, K> — pomiń wymienione pola
type UserWithoutId = Omit<User, 'id' | 'createdAt'>;
// { name: string; email: string; role: 'admin' | 'user' }
// Użycie: DTO do tworzenia (id generuje serwer, createdAt też)

// Record<K, V> — mapa kluczy do wartości
type UserMap = Record<string, User>;
const userMap: UserMap = { 'user-1': { id: 'user-1', name: 'Alice', ... } };
// Użycie: lookup table O(1) zamiast array.find O(n)

// ReturnType<T> — typ zwracany przez funkcję
function fetchUser() { return { id: '1', name: 'Alice' }; }
type FetchResult = ReturnType<typeof fetchUser>;
// { id: string; name: string }
// Użycie: gdy nie możesz zmodyfikować funkcji ale potrzebujesz jej typu zwracanego

// Parameters<T> — typy parametrów funkcji
function createUser(name: string, role: 'admin' | 'user') {}
type CreateParams = Parameters<typeof createUser>;
// [string, 'admin' | 'user']
// Użycie: tworzenie wrapperów z tymi samymi parametrami

// Extract<T, U> — część wspólna T i U
type AdminOrUser = Extract<'admin' | 'user' | 'guest', 'admin' | 'user'>;
// 'admin' | 'user'

// Exclude<T, U> — usuń U z T
type NonAdmin = Exclude<'admin' | 'user' | 'guest', 'admin'>;
// 'user' | 'guest'

// NonNullable<T> — usuń null i undefined
type DefinitelyUser = NonNullable<User | null | undefined>;
// User

// Awaited<T> — wyodrębnij typ z Promise (rekurencyjnie!)
type UserPromise = Promise<Promise<User>>; // nested Promise
type ResolvedUser = Awaited<UserPromise>;  // User (nie Promise<User>!)
```

> **Mechanizm Partial<T>:** To Mapped Type pod spodem: `type Partial<T> = { [K in keyof T]?: T[K] }`. Iteruje po wszystkich kluczach T i dodaje `?` (opcjonalność). TypeScript implementuje wszystkie utility types jako Mapped Types lub Conditional Types — nie ma magii.
>
> **Pick vs Omit — kiedy co:** `Pick` gdy wiesz KTÓRE pola chcesz (mała lista). `Omit` gdy wiesz które chcesz POMINĄĆ (usuń kilka, zostaw resztę). Przy dodaniu nowego pola do interfejsu: `Pick` go nie doda (bezpieczne), `Omit` go doda (może być niespodziewane).
>
> **Mechanizm ReturnType:** To Conditional Type: `type ReturnType<T> = T extends (...args: any) => infer R ? R : any`. `infer R` mówi "wyciągnij i nazwij typ zwracany jako R". Kluczowe słowo `infer` — TypeScript dedukuje typ wewnątrz `extends`.

---

## 4. Discriminated Unions — Bardzo Ważne

```tsx
// Discriminated union — typ z polem "discriminant" (tagiem/discriminatorem)
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

function UserProfile({ state }: { state: AsyncState<User> }) {
  switch (state.status) {
    case 'idle':    return <div>Not started</div>;
    case 'loading': return <Spinner />;
    case 'success': return <div>{state.data.name}</div>; // TS zna state.data ✓
    case 'error':   return <div>{state.error.message}</div>; // TS zna state.error ✓
  }
}
```

> **Mechanizm narrowing:** `status` to discriminant — wspólne pole które TypeScript sprawdza żeby zawęzić typ. Gdy TypeScript widzi `case 'success':` — wie że jesteśmy w wariancie `{ status: 'success'; data: T }`. Inne warianty są wykluczone. `state.data` jest bezpieczne tylko w tym branchu.
>
> **Dlaczego nie dwa oddzielne pola `isLoading`, `isError`:** Z dwoma boolean-ami możliwy jest impossible state `{ isLoading: true, isError: true }`. Discriminated union czyni impossible states niemożliwymi na poziomie typów — jedna wartość `status` determinuje wszystko. TypeScript sprawdza exhaustiveness — jeśli zapomnisz case, dostaniesz błąd.

```tsx
// ✅ Bardziej realistyczny przykład — API response
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: { code: string; message: string } };

function handleResponse<T>(response: ApiResponse<T>) {
  if (response.success) {
    console.log(response.data); // ✅ TS wie że data istnieje
  } else {
    console.log(response.error.code); // ✅ TS wie że error istnieje
  }
}
```

> **Dlaczego `success: true` a nie `ok: boolean`:** Gdy discriminant to `boolean`, TypeScript robi narrowing: `if (response.success)` → `response.success === true` → wariant z `data`. `if (!response.success)` → wariant z `error`. `boolean` jako discriminant działa tak samo jak `'success' | 'error'` — TypeScript rozumie oba.

---

## 5. Type Guards

```tsx
// Type guard — zawęża typ do bardziej konkretnego (type narrowing)

// 1. typeof guard — dla primitywów
function formatValue(value: string | number): string {
  if (typeof value === 'string') return value.toUpperCase(); // TS wie: string
  return value.toFixed(2); // TS wie: number
}

// 2. instanceof guard — dla klas i błędów
function handleError(error: unknown) {
  if (error instanceof Error) {
    console.log(error.message); // TS wie że to Error (ma .message)
  }
}

// 3. in operator — dla obiektów z różnymi polami
type Cat = { meow: () => void };
type Dog = { bark: () => void };

function makeSound(animal: Cat | Dog) {
  if ('meow' in animal) {
    animal.meow(); // TS wie: Cat
  } else {
    animal.bark(); // TS wie: Dog (przez eliminację)
  }
}

// 4. Predicate function (is keyword) — reużywalny type guard
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value
  );
}

const response: unknown = await fetchData();
if (isUser(response)) {
  console.log(response.name); // TS wie że to User ✓
}
```

> **Mechanizm type narrowing:** TypeScript analizuje "control flow" — śledzi co wiemy o typie w każdej gałęzi kodu. Po `if (typeof value === 'string')` TypeScript ZAWĘŻA typ `value` do `string` wewnątrz bloku if. Po bloku if — z powrotem do `string | number`. To jest "control flow analysis".
>
> **Mechanizm `value is User`:** Return type `value is User` to "type predicate" — gdy funkcja zwraca `true`, TypeScript zawęża typ parametru do `User` w miejscu wywołania. Sama implementacja to runtime JS — TypeScript ufa Tobie że sprawdzasz właściwe rzeczy. Niebezpieczne jeśli predicate jest błędny — TypeScript tego nie sprawdzi.
>
> **Dlaczego `unknown` zamiast `any` dla zewnętrznych danych:** `any` wyłącza type checking. `unknown` wymusza sprawdzenie przed użyciem. `response: unknown` → `isUser(response)` → `response.name`. Bezpieczny pattern dla danych z API, localStorage, WebSocket.

---

## 6. React-Specific Types — Checklista

```tsx
// Typy komponentów
React.FC<P>                     // Function Component z props P
React.ComponentType<P>          // FC LUB class component (bardziej ogólny)
React.ReactNode                 // Wszystko co React może renderować (string, number, JSX, null...)
React.ReactElement              // Tylko React element (JSX) — nie null, nie string
React.JSX.Element               // Alias dla ReactElement

// Typy zdarzeń — użyj gdy typujesz event handlery
React.MouseEvent<HTMLButtonElement>
React.ChangeEvent<HTMLInputElement>
React.FormEvent<HTMLFormElement>
React.KeyboardEvent<HTMLInputElement>
React.FocusEvent<HTMLInputElement>

// Ref types
React.RefObject<HTMLDivElement>     // useRef<HTMLDiv>(null) — .current może być null
React.MutableRefObject<number>      // useRef(0) — .current zawsze jest number
React.ForwardedRef<HTMLInputElement> // dla forwardRef

// Children — prefer ReactNode
React.PropsWithChildren<Props>  // Props & { children: ReactNode }

// Event handler types — skróty
type ClickHandler = React.MouseEventHandler<HTMLButtonElement>;
// = (event: React.MouseEvent<HTMLButtonElement>) => void

type ChangeHandler = React.ChangeEventHandler<HTMLInputElement>;
// = (event: React.ChangeEvent<HTMLInputElement>) => void

// HTML Element props — rozszerz natywne atrybuty
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant: 'primary' | 'secondary';
  isLoading?: boolean;
}
// ButtonProps automatycznie ma onClick, disabled, type, aria-* itp.

// Component with forward ref
const Input = React.forwardRef<HTMLInputElement, InputProps>(
  ({ label, ...props }, ref) => (
    <label>
      {label}
      <input ref={ref} {...props} />
    </label>
  )
);
```

> **Mechanizm ReactNode vs ReactElement:** `ReactNode = ReactElement | string | number | boolean | null | undefined | ReactFragment`. To wszystko co można zwrócić z komponentu lub przekazać jako children. `ReactElement` to TYLKO JSX — `<div />`, `React.createElement(...)`. Gdy prop może być stringiem LUB JSX — `ReactNode`. Gdy musi być JSX — `ReactElement`.
>
> **Mechanizm `extends React.ButtonHTMLAttributes`:** TypeScript ma definicje typów dla WSZYSTKICH HTML elementów. Rozszerzając `ButtonHTMLAttributes<HTMLButtonElement>` Twój komponent automatycznie akceptuje wszystkie atrybuty HTML button: `onClick`, `disabled`, `type`, `form`, `name`, `value`, `aria-*`, `data-*` itp. Użytkownik Twojego komponentu może spreadzić `...buttonProps` bez utraty type safety.

---

## 7. Zaawansowane Wzorce

### Mapped Types

```tsx
// Tworzenie nowych typów na podstawie istniejących
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UserGetters = Getters<{ name: string; age: number }>;
// { getName: () => string; getAge: () => number; }
```

> **Mechanizm `[K in keyof T]`:** Iteruje po wszystkich kluczach T (jak `for...in` ale dla typów). `as \`get${Capitalize<string & K>}\`` — remapping klucza: dodaj prefix "get" i capitalize. `T[K]` — indexed access type: typ wartości pod kluczem K. Razem: transformacja NAZW i TYPÓW kluczy.
>
> **`string & K` dlaczego:** `keyof T` może zwrócić `string | number | symbol`. `Capitalize` działa tylko na `string`. Intersection `string & K` zawęża typ do string — wyodrębniamy tylko string klucze.

### Template Literal Types

```tsx
type EventName = 'click' | 'focus' | 'blur';
type HandlerName = `on${Capitalize<EventName>}`;
// 'onClick' | 'onFocus' | 'onBlur'

type ApiRoute = `/api/${string}`;
const route: ApiRoute = '/api/users'; // ✅
const bad: ApiRoute = '/users';       // ❌ Error
```

> **Mechanizm:** TypeScript distributywnie aplikuje template literal do union typów. `` `on${Capitalize<'click' | 'focus' | 'blur'>}` `` = `` 'onClick' | 'onFocus' | 'onBlur' ``. Jak `Array.map` ale dla typów.
>
> **Zastosowanie:** API routes, CSS property names, event handler names, i18n keys. Zamiast `string` (zbyt ogólny) możesz mieć `` `/api/${string}` `` który wymusza poprawny format URL.

### Conditional Types

```tsx
// Typ zależy od innego typu
type NonNullable<T> = T extends null | undefined ? never : T;

// infer — wyodrębnij typ z zagnieżdżonego
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;
type Result = UnwrapPromise<Promise<string>>; // string
type NoOp = UnwrapPromise<string>;            // string (nie Promise, zwróć T)

// Przykład praktyczny
type ComponentProps<T> = T extends React.ComponentType<infer P> ? P : never;
type ButtonProps = ComponentProps<typeof Button>; // wyciąga Props z komponentu
```

> **Mechanizm `infer`:** Działa jak "zmienna" wewnątrz conditional type. `T extends Promise<infer U>` — "jeśli T jest Promisem czegokolwiek, nazwij to cokolwiek U". TypeScript dopasowuje wzorzec i wyodrębnia typ. `infer` może być tylko wewnątrz `extends` conditional type.
>
> **Mechanizm `never`:** `never` to "pusty union" — nie ma żadnej wartości tego typu. W `NonNullable<null>` → `null extends null | undefined ? never : null` → `never`. Union z `never` jest ignorowane: `string | never = string`. Używaj `never` jako "niemożliwy typ" lub do wymagania exhaustive checks.

---

## 8. "Co zwróci TypeScript?" — Klasyczne Pytania

### Pytanie 1: Intersection primitywów

```tsx
type A = { x: string } & { x: number };
const a: A = { x: ??? }; // Co jest poprawne?
```

**Odpowiedź:** `x` jest typu `string & number = never`. Obiekt nie może być stworzony — `x` musi być jednocześnie `string` i `number`, co jest niemożliwe.

> **Mechanizm:** Intersection `string & number` to typ który musi być JEDNOCZEŚNIE string i number. Żadna wartość w JavaScript nie jest jednocześnie stringiem i liczbą. TypeScript reprezentuje to jako `never` — pusty zbiór. Możesz zadeklarować `const a: A` ale TypeScript uniemożliwi stworzenie konkretnej wartości.

---

### Pytanie 2: Extract

```tsx
type Union = 'a' | 'b' | 'c';
type Intersection = Extract<Union, 'a' | 'b' | 'd'>;
// Jaki jest typ Intersection?
```

**Odpowiedź:** `'a' | 'b'` — Extract zwraca część wspólną.

> **Mechanizm:** `Extract<T, U> = T extends U ? T : never`. Distributywnie: `'a' extends 'a' | 'b' | 'd' ? 'a' : never` → `'a'`. `'b' extends 'a' | 'b' | 'd' ? 'b' : never` → `'b'`. `'c' extends 'a' | 'b' | 'd' ? 'c' : never` → `never`. Union: `'a' | 'b' | never` = `'a' | 'b'`.

---

### Pytanie 3: Generic inference

```tsx
function getValue<T extends object, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: 'Alice', age: 30 };
const name = getValue(user, 'name'); // Jaki typ?
const age = getValue(user, 'age');   // Jaki typ?
```

**Odpowiedź:** `name` jest `string`, `age` jest `number`.

> **Mechanizm:** TypeScript inferuje `T = { name: string; age: number }`. Dla `key = 'name'` — `K = 'name'`, return type `T[K] = T['name'] = string`. Dla `key = 'age'` — `K = 'age'`, return type `T['age'] = number`. TypeScript śledzi zależność klucza do wartości. `K extends keyof T` gwarantuje że key jest poprawny — `getValue(user, 'nonexistent')` to błąd TypeScript.

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

## 🆕 9. Operator `satisfies` — TypeScript 4.9+ (Uzupełnienie)

> **`satisfies` to jeden z najczęściej pytanych "nowszych" feature TypeScript na rozmowach senior level.**

```tsx
// Problem: as Type nadpisuje inferencję, zwykła anotacja usuwa literal types

// ❌ Zwykła anotacja — traci literal types
const palette: Record<string, string> = {
  red:   '#ff0000',
  green: '#00ff00',
};
palette.red;        // typ: string (nie '#ff0000'!)
palette.NONEXISTENT; // ✅ brak błędu! Record<string, string> akceptuje cokolwiek

// ❌ as const — brak walidacji struktury
const palette = {
  red:   '#ff0000',
  green: 123,       // Błąd powinien być! Ale TypeScript nie sprawdza
} as const;

// ✅ satisfies — waliduje strukturę BEZ utraty literal types
const palette = {
  red:   '#ff0000',
  green: '#00ff00',
  blue:  '#0000ff',
} satisfies Record<string, string>;

palette.red;         // typ: '#ff0000' (literal type zachowany!)
palette.NONEXISTENT; // ❌ Error! Klucz nie istnieje (narrowing działa)
palette.red.toUpperCase(); // ✅ TypeScript wie że to string z metodami

// Przykład z komponentem
type ButtonVariant = 'primary' | 'secondary' | 'danger';

const buttonConfig = {
  primary:   { bg: 'blue-600',  text: 'white' },
  secondary: { bg: 'gray-100',  text: 'gray-900' },
  danger:    { bg: 'red-600',   text: 'white' },
  // invalid: { bg: 'x', text: 'x' }, // ❌ Error! Klucz nie jest w ButtonVariant
} satisfies Record<ButtonVariant, { bg: string; text: string }>;

// buttonConfig.primary.bg → typ: 'blue-600' (nie string!)
// Autocomplete na 'primary' | 'secondary' | 'danger'

// Różnica: satisfies vs as vs anotacja
const x1: Record<string, string> = { a: '1' }; // anotacja: traci literal types, sprawdza strukturę
const x2 = { a: '1' } as Record<string, string>; // as: traci literal types, NIE sprawdza
const x3 = { a: '1' } satisfies Record<string, string>; // satisfies: zachowuje + sprawdza ✓
```

> **Mechanizm `satisfies`:** Operator weryfikuje że wyrażenie SPEŁNIA typ (jak anotacja) ale ZWRACA inferred typ wyrażenia (jak bez anotacji). Efekt: TypeScript sprawdza strukturę → błąd przy niezgodności; ale zmienna dostaje najbardziej precyzyjny typ → literal types zachowane. Myśl o tym jako "sprawdź i zachowaj".
>
> **Kiedy `satisfies` zamiast anotacji:** Gdy chcesz sprawdzić że obiekt ma właściwą strukturę AND chcesz zachować literal types dla autocomplete/narrowing. Typowe: konfiguracje (routes, theme tokens, i18n keys), lookup tables, stałe z typowanymi kluczami.

---

## 🆕 10. `const` Type Parameters — TypeScript 5.0 (Uzupełnienie)

```tsx
// Problem: TypeScript inferuje zbyt szerokie typy dla literałów w generykach

function createTuple<T>(items: T[]): T[] {
  return items;
}

const result = createTuple(['a', 'b', 'c']);
// result: string[] — za szeroki! Chcemy readonly ['a', 'b', 'c']

// ✅ const type parameter (TS 5.0) — infer jako const
function createTuple<const T>(items: T): T {
  return items;
}

const result = createTuple(['a', 'b', 'c']);
// result: readonly ['a', 'b', 'c'] — literal tuple type!

// Praktyczne zastosowanie — type-safe event system
function createEventMap<const T extends Record<string, unknown>>(map: T): T {
  return map;
}

const events = createEventMap({
  userCreated: (user: User) => void 0,
  userDeleted: (id: string) => void 0,
});
// events.userCreated → typ: (user: User) => void (nie Function!)
// events.NONEXISTENT → ❌ Error TypeScript

// Przed TS 5.0 wymagało: <T extends readonly string[]>
// TS 5.0: <const T extends string[]> = prostsze i bardziej intuicyjne
```

> **Mechanizm:** `const` przed parametrem typowym mówi TypeScript żeby inferował argument jako `as const` — czyli najwęższy możliwy typ. Wcześniej wymagało to `satisfies` lub `as const` przy wywołaniu. `const T` = "zinfero ten parametr tak jakby użytkownik napisał `as const`".

</div>

---

## SZYBKA ŚCIĄGA — TypeScript

```
interface vs type  → interface dla obiektów + extends; type dla union/tuple/mapped/conditional
Generyki <T>       → placeholder typu; TypeScript inferuje z argumentów; T extends = constraint
Partial<T>         → wszystkie pola ?: T[K]; [K in keyof T]?: T[K]
Pick<T,K>          → wybrane pola; dobry dla DTO read
Omit<T,K>          → wszystkie minus K; dobry dla DTO create (bez id/createdAt)
Record<K,V>        → mapa; O(1) lookup; { [K]: V }
ReturnType<T>      → infer R z return; gdy nie możesz zmodyfikować funkcji
Discriminated union → tag + narrowing w switch; impossible states niemożliwe
Type guard         → typeof/instanceof/in/'is': zawężaj typ w control flow
keyof T            → union wszystkich kluczy obiektu
T[K]               → indexed access; typ wartości pod kluczem K
infer R            → wyciągnij typ wewnątrz conditional type extends
never              → pusty zbiór; niemożliwy typ; ignorowany w union
```

<span style="color: #9333ea; font-style: italic;">

```
satisfies          → sprawdza strukturę BEZ utraty literal types (TS 4.9+)
                     const x = { a: '1' } satisfies Record<string, string>
                     vs anotacja: traci literals; vs as: nie sprawdza
const T            → const type param (TS 5.0); inferuj jak as const
                     function f<const T>(x: T): T — literal tuple type zachowany
```

</span>
