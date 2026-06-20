# TypeScript Advanced — Zaawansowane Wzorce i Puzzles

---

## 1. satisfies — Operator TypeScript 4.9+

### Q: Co robi `satisfies` i czym różni się od type annotation?

```tsx
// Problem: type annotation traci precyzję
const palette: Record<string, string> = {
  red: '#ff0000',
  green: '#00ff00',
  blue: '#0000ff',
};
palette.red.toUpperCase(); // OK — TS wie że string
palette.purple;             // ❌ Nie ma błędu! Record<string,string> akceptuje wszystko

// ❌ Alternatywa: as const — traci możliwość sprawdzenia kształtu
const palette = {
  red: '#ff0000',
  // brak walidacji czy to jest poprawny kolor
} as const;

// ✅ satisfies — waliduje kształt, zachowuje precyzję
const palette = {
  red: '#ff0000',
  green: '#00ff00',
  blue: '#0000ff',
  purple: 'NOT_A_COLOR', // ❌ TS error! Gdybyśmy mieli odpowiedni typ
} satisfies Record<'red' | 'green' | 'blue', string>;

palette.red.toUpperCase(); // ✓ TS wie że to string
palette.purple;             // ❌ Błąd kompilacji — purple nie istnieje
```

> **Mechanizm:** `satisfies` to operator walidacji — TypeScript sprawdza czy wyrażenie spełnia (`satisfies`) dany typ, ale NIE zmienia inferowanego typu wyrażenia. Z `: Record<string, string>` TypeScript "widuje" typ jako `Record<string, string>` (traci precyzję). Z `satisfies` TypeScript zachowuje typ inferowany (`{ red: '#ff0000'; green: '#00ff00'; blue: '#0000ff' }`).
> **Dlaczego:** Problem "widen vs validate" — type annotation rozszerza typ do deklarowanego (`string` zamiast `'#ff0000'`). `satisfies` rozwiązuje to: waliduj kształt, ale zachowaj precyzję. Przydatne szczególnie dla konfiguracji i stałych.

**Praktyczny przykład:**
```tsx
type Route = {
  path: string;
  component: React.ComponentType;
  auth?: boolean;
};

// satisfies: sprawdza kształt KAŻDEGO elementu + zachowuje literal types
const routes = [
  { path: '/home', component: HomePage },
  { path: '/settings', component: SettingsPage, auth: true },
] satisfies Route[];

// TS zna dokładny typ: Array<{ path: '/home' | '/settings', ... }>
```

> **Mechanizm:** `satisfies Route[]` sprawdza czy każdy element tablicy pasuje do `Route`, ale wynikowy typ to nadal literal types (`'/home'`, `'/settings'`), nie ogólny `string`. Gdybyś napisał `const routes: Route[]`, TS "widowałby" `path` jako `string`.
> **Dlaczego:** W praktyce często potrzebujesz OBIE właściwości: sprawdzenie kształtu (nie popełnij błędu) ORAZ precyzję typów (wyłap typo `'/hom'` zamiast `'/home'`).

---

## 2. as const — Const Assertions

```tsx
// as const → każda wartość staje się readonly i literal type

// Bez as const
const config = {
  endpoint: '/api',     // typ: string
  timeout: 5000,        // typ: number
  methods: ['GET', 'POST'], // typ: string[]
};

// Z as const
const config = {
  endpoint: '/api',     // typ: '/api' (literal!)
  timeout: 5000,        // typ: 5000 (literal!)
  methods: ['GET', 'POST'], // typ: readonly ['GET', 'POST']
} as const;

config.endpoint = '/new'; // ❌ Readonly!
config.methods.push('PUT'); // ❌ Readonly!

// Praktyczne zastosowania:

// 1. Union z wartości obiektu
const STATUS = {
  IDLE: 'idle',
  LOADING: 'loading',
  SUCCESS: 'success',
  ERROR: 'error',
} as const;

type Status = typeof STATUS[keyof typeof STATUS];
// 'idle' | 'loading' | 'success' | 'error'

// 2. Tuple types
function createRange(start: number, end: number) {
  return [start, end] as const; // readonly [number, number]
}
const [min, max] = createRange(1, 100); // Typowe destrukturowanie

// 3. Const enum alternative
const DIRECTION = {
  NORTH: 'N',
  SOUTH: 'S',
  EAST: 'E',
  WEST: 'W',
} as const;
type Direction = typeof DIRECTION[keyof typeof DIRECTION]; // 'N' | 'S' | 'E' | 'W'
```

> **Mechanizm:** `as const` mówi TypeScriptowi "traktuj każdą wartość jako najwęższy możliwy typ i dodaj `readonly`". Bez `as const` TypeScript "widuje" `'idle'` jako `string` (bo string można zmienić). Z `as const` zachowuje `'idle'` — literal type. TypeScript nie może zakładać mutacji (bo `readonly`), więc literal type jest bezpieczny.
> **Dlaczego unikać `enum`?** Enumy generują runtime JavaScript (dodatkowy kod), numeric enum ma "reverse mapping" (zaskakujące), `const enum` jest niekompatybilny z Vite/esbuild. `as const` + union type = zero runtime overhead, pełna kompatybilność, tree-shakeable.

---

## 3. Function Overloads

### Q: Kiedy i jak używać function overloads?

```tsx
// Overloads — gdy funkcja zachowuje się różnie zależnie od typów argumentów

// ❌ Bez overloads — nieczytelne
function format(value: string | number | Date): string {
  if (typeof value === 'string') return value.trim();
  if (typeof value === 'number') return value.toFixed(2);
  return value.toISOString();
}

// ✅ Z overloads — TS wie jaki typ zwróci
function format(value: string): string;
function format(value: number): string;
function format(value: Date): string;
function format(value: string | number | Date): string {
  if (typeof value === 'string') return value.trim();
  if (typeof value === 'number') return value.toFixed(2);
  return value.toISOString();
}

const s = format('hello'); // TypeScript wie: string
const n = format(3.14);    // TypeScript wie: string

// Praktyczny przykład: useQuery-like overload
function useData(key: string): { data: unknown; loading: boolean };
function useData<T>(key: string, schema: ZodSchema<T>): { data: T | undefined; loading: boolean };
function useData<T>(key: string, schema?: ZodSchema<T>) {
  // implementacja
}
```

> **Mechanizm:** TypeScript obsługuje overloads przez "signature matching" — szuka pierwszej sygnatury overload która pasuje do argumentów. Implementacja (ostatnia sygnatura) NIE jest widoczna dla zewnętrznego kodu — to tylko wewnętrzna logika. Zamawiający widzi tylko sygnatury overload.
> **Dlaczego:** Overloads są przydatne gdy funkcja zwraca różne typy zależnie od inputu, albo gdy kombinacje argumentów mają różną semantykę. Alternatywa (union return type) traci precyzję — caller musi robić type narrowing po stronie swojej.

---

## 4. Index Signatures

```tsx
// Index signature — gdy klucze są dynamiczne
interface StringMap {
  [key: string]: string; // dowolny string key → string value
}

// Problem: index signature jest "zaraźliwy"
interface Config {
  [key: string]: unknown; // ← to sprawia, że WSZYSTKIE klucze → unknown
  name: string;           // ✅ OK — string extends unknown
  count: number;          // ✅ OK — number extends unknown
}

// Kombinacja Record + Pick
type FlexibleConfig = Record<string, unknown> & {
  name: string;
  count: number;
};

// Mapped type z index signature
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

type OptionalUser = Nullable<User>;
// { id: string | null; name: string | null; ... }

// Template literal index signature (TS 4.4+)
interface EventEmitter {
  [key: `on${string}`]: (event: Event) => void;
}
const emitter: EventEmitter = {
  onClick: (e) => {},  // ✓
  onKeyDown: (e) => {}, // ✓
  invalid: () => {},    // ❌ Nie zaczyna się od "on"
};
```

> **Mechanizm:** Index signature `[key: string]: T` mówi TypeScriptowi "każdy string klucz mapuje się na T". Ale TypeScript wymaga by wszystkie named properties też były kompatybilne z `T` — dlatego index sig "zaraża" inne właściwości. Template literal index sig (`on${string}`) to precyzyjniejszy wariant — ogranicza klucze do wzorca.
> **Dlaczego nie zawsze `[key: string]: unknown`?** Bo tracisz type safety dla named properties. Lepiej: używaj `Record<string, unknown>` dla dynamicznych danych + osobnych typów dla znanych kluczy.

---

## 5. Declaration Merging i Module Augmentation

```tsx
// Declaration Merging — łączenie deklaracji z tym samym name
// Przydatne do rozszerzania external typów

// Przykład 1: Extend Express Request
declare global {
  namespace Express {
    interface Request {
      user?: User; // Dodaj user do każdego Request
    }
  }
}

// Przykład 2: Extend window
declare global {
  interface Window {
    analytics: AnalyticsClient;
  }
}
window.analytics.track('event'); // TypeScript nie krzyczy!

// Przykład 3: Module augmentation — extend imported module
import 'styled-components';

declare module 'styled-components' {
  export interface DefaultTheme {
    colors: {
      primary: string;
      secondary: string;
    };
    spacing: Record<'sm' | 'md' | 'lg', string>;
  }
}

// Przykład 4: Rozszerz zewnętrzną bibliotekę
declare module '@tanstack/react-query' {
  interface Register {
    defaultError: ApiError; // Globalny typ błędu dla React Query
  }
}
```

> **Mechanizm:** TypeScript zbiera WSZYSTKIE deklaracje interface o tej samej nazwie w tym samym scope i scala je. To działa dla `interface` (nie `type`). `declare module 'X'` to sposób na "dołączenie" do modułu X i rozszerzenie jego typów. TypeScript scali Twoją deklarację z typami z `node_modules/@types/X`.
> **Dlaczego:** Zewnętrzne biblioteki często mają "extension points" — miejsca gdzie możesz dodać własne typy. To pozwala osiągnąć type-safety bez fork-owania typów biblioteki. Bez tego musiałbyś używać `as any` lub własnych wrapperów.

---

## 6. Conditional Types — Zaawansowane

```tsx
// infer — wyodrębnianie typów
type UnpackPromise<T> = T extends Promise<infer U> ? U : T;
type UnpackArray<T> = T extends Array<infer U> ? U : T;
type UnpackFunction<T> = T extends (...args: any[]) => infer R ? R : never;

// Rekurencyjne conditional types
type DeepReadonly<T> = T extends object
  ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
  : T;

type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

// Distributor conditional types
type IsString<T> = T extends string ? 'yes' : 'no';
type R1 = IsString<string | number>; // 'yes' | 'no' — DISTRIBUTES!
type R2 = IsString<string>;          // 'yes'

// Prevent distribution z tuple
type IsStringExact<T> = [T] extends [string] ? 'yes' : 'no';
type R3 = IsStringExact<string | number>; // 'no' — NO distribution

// Praktyczne — RemoveNever
type RemoveNeverKeys<T> = {
  [K in keyof T as T[K] extends never ? never : K]: T[K];
};

// Flatten nested union
type Flatten<T> = T extends Array<infer U> ? U : T;
type Strings = Flatten<string[]>; // string
type Mixed = Flatten<(string | number)[]>; // string | number
```

> **Mechanizm:** `infer R` tworzy "zmienną typową" R którą TypeScript infeuuje w kontekście conditional type. `T extends Promise<infer U>` — "jeśli T pasuje do `Promise<coś>`, to `U` = to `coś`". Distributive conditional types działają gdy T jest union: TypeScript "distribuuje" conditional na każdy element unii osobno i łączy wyniki w union.
> **Dlaczego trick `[T] extends [U]`?** Opakowując T i U w tuple, TypeScript przestaje distributować — sprawdza całą union naraz. Przydatne gdy chcesz sprawdzić "czy cała unia jest podtypem" zamiast "czy każdy element unii jest podtypem".

---

## 7. Template Literal Types — Zaawansowane

```tsx
// Podstawy
type Greeting = `Hello, ${string}!`;
const g: Greeting = `Hello, World!`; // ✓
const bad: Greeting = `Bye!`;         // ❌

// Kombinacje
type Padding = 'top' | 'right' | 'bottom' | 'left';
type CSSPadding = `padding-${Padding}`;
// 'padding-top' | 'padding-right' | 'padding-bottom' | 'padding-left'

// API routes pattern
type ApiVersion = 'v1' | 'v2';
type Resource = 'users' | 'products' | 'orders';
type ApiRoute = `/api/${ApiVersion}/${Resource}`;
// '/api/v1/users' | '/api/v1/products' | ... (6 kombinacji)

// Manipulacja stringiem
type EventHandler<T extends string> = `on${Capitalize<T>}`;
type ClickHandler = EventHandler<'click'>; // 'onClick'

// Automatyczne generowanie event handlerów
type ComponentEvents = 'click' | 'focus' | 'blur' | 'change';
type EventHandlers = {
  [K in ComponentEvents as `on${Capitalize<K>}`]?: (event: Event) => void;
};
// { onClick?: ...; onFocus?: ...; onBlur?: ...; onChange?: ...; }

// Parsowanie path params
type ExtractRouteParams<T extends string> =
  T extends `${infer _}:${infer Param}/${infer Rest}`
    ? { [K in Param | keyof ExtractRouteParams<`/${Rest}`>]: string }
    : T extends `${infer _}:${infer Param}`
    ? { [K in Param]: string }
    : {};

type Params = ExtractRouteParams<'/users/:userId/posts/:postId'>;
// { userId: string; postId: string }
```

> **Mechanizm:** Template literal types w TypeScript działają jak template literals w JS — ale na poziomie typów. Gdy interpolujesz union (`'v1' | 'v2'`), TypeScript generuje kartezjański iloczyn wszystkich kombinacji. Połączone z `infer` w conditional types pozwalają na parsowanie stringów w czasie kompilacji.
> **Dlaczego to ważne?** Pozwala na walidację typów dla stringów które mają strukturę (URL-e, CSS properties, eventy). Zamiast `string` możesz mieć `'/api/v1/users' | '/api/v2/users' | ...` — TypeScript złapie literówki.

---

## 8. Variance — Kowariancja i Kontrawariancja

```tsx
// Kowariancja — "wychodzi" (return type, readonly)
// T jest kowariancyjne jeśli: Derived extends Base → Box<Derived> extends Box<Base>

// Kontrawariancja — "wchodzi" (parametry funkcji)
// T jest kontrawariancyjne jeśli: Derived extends Base → Handler<Base> extends Handler<Derived>

// Przykład:
type Animal = { name: string };
type Dog = Animal & { breed: string };

// Kowariancyjne (return) — Dog extends Animal → () => Dog extends () => Animal
type AnimalFactory = () => Animal;
type DogFactory = () => Dog;
const dogFactory: DogFactory = () => ({ name: 'Rex', breed: 'Labrador' });
const animalFactory: AnimalFactory = dogFactory; // ✓ — DogFactory "extends" AnimalFactory

// Kontrawariancyjne (parameter) — ODWRÓCONE
type AnimalHandler = (animal: Animal) => void;
type DogHandler = (dog: Dog) => void;
const handleAnimal: AnimalHandler = (animal) => console.log(animal.name);
// handleAnimal może obsłużyć Dog (bo Dog has name)
const handleDog: DogHandler = handleAnimal; // ✓ — AnimalHandler "extends" DogHandler

// Praktyczna konsekwencja:
function callWith<T>(fn: (arg: T) => void, value: T) {
  fn(value);
}
// Gdy T = Dog: fn musi akceptować Dog
// AnimalHandler akceptuje Animal, więc akceptuje też Dog ✓
```

> **Mechanizm:** Kowariancja: "szerszy input, węższy output" jest bezpieczny. Jeśli oczekujesz funkcji zwracającej Animal, funkcja zwracająca Dog jest OK (Dog to Animal). Kontrawariancja: parametry idą odwrotnie — jeśli oczekujesz handlera dla Dog, handler dla Animal jest OK (bo Animal handler zaakceptuje Dog, bo Dog has wszystkie właściwości Animal). To jest "bezpieczne podstawianie".
> **Dlaczego to ważne?** TypeScript używa tych zasad do sprawdzenia bezpieczeństwa przypisań. W praktyce — rozumienie tłumaczy dlaczego TypeScript pozwala (lub nie) na pewne przypisania. Kowariancja/kontrawariancja to fundament systemu typów.

---

## 9. Utility Types — Implementacja od Zera

```tsx
// Rozumienie przez implementację — ważne na rozmowach!

// Partial<T>
type MyPartial<T> = { [K in keyof T]?: T[K] };

// Required<T>
type MyRequired<T> = { [K in keyof T]-?: T[K] }; // -? usuwa opcjonalność

// Readonly<T>
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };

// Mutable<T> (odwrotność Readonly)
type Mutable<T> = { -readonly [K in keyof T]: T[K] };

// Pick<T, K>
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };

// Omit<T, K>
type MyOmit<T, K extends keyof T> = { [P in Exclude<keyof T, K>]: T[P] };

// Record<K, V>
type MyRecord<K extends keyof any, V> = { [P in K]: V };

// Exclude<T, U>
type MyExclude<T, U> = T extends U ? never : T;

// Extract<T, U>
type MyExtract<T, U> = T extends U ? T : never;

// NonNullable<T>
type MyNonNullable<T> = T extends null | undefined ? never : T;

// ReturnType<T>
type MyReturnType<T extends (...args: any) => any> =
  T extends (...args: any) => infer R ? R : never;

// Parameters<T>
type MyParameters<T extends (...args: any) => any> =
  T extends (...args: infer P) => any ? P : never;

// InstanceType<T>
type MyInstanceType<T extends new (...args: any) => any> =
  T extends new (...args: any) => infer I ? I : never;
```

> **Mechanizm:** Wszystkie utility types to **Mapped Types** (`[K in keyof T]`) lub **Conditional Types** (`T extends X ? Y : Z`). `Partial<T>` dodaje `?` do każdego klucza (`[K in keyof T]?: T[K]`). `-?` usuwa opcjonalność (odwrotny modyfikator). `Exclude<T, U>` używa distributive conditional type — dla każdego elementu unii T: jeśli jest podtypem U, zastąp przez `never`; `never` w unii jest eliminowany.
> **Dlaczego ważne na rozmowie?** Pytanie "zaimplementuj `Partial` od zera" sprawdza czy ROZUMIESZ mapped types, nie tylko ich używasz. To odróżnia senior który "zna API" od seniora który "rozumie mechanizm".

---

## 10. TYPE PUZZLES — Pytania Rekrutacyjne

### Puzzle 1: Co to jest T?

```tsx
type Puzzle1 = string extends string | number ? 'yes' : 'no';
// Odpowiedź: 'yes' — string extends string | number (jest jej częścią)

type Puzzle2 = string | number extends string ? 'yes' : 'no';
// Odpowiedź: 'no' — string | number nie extends string (bo number nie)

type Puzzle3 = never extends string ? 'yes' : 'no';
// Odpowiedź: 'yes' — never extends wszystko (pusta unia)

type Puzzle4 = string extends never ? 'yes' : 'no';
// Odpowiedź: 'no' — nic nie extends never (poza never)
```

> **Mechanizm:** `A extends B` = "A jest podtypem B" = "każda wartość A może być użyta tam gdzie oczekiwane B". `string extends string | number` — string jest węższy niż `string | number`, więc TAK. `never extends X` — never to pusty zbiór, podzbiór każdego zbioru → zawsze YES. `X extends never` — tylko `never` jest podtypem `never` → NO dla wszystkiego innego.
> **Dlaczego `never extends everything`?** To aksjomat teorii zbiorów: pusty zbiór jest podzbiorem każdego zbioru. `never` to zbiór z 0 wartościami → podbiór każdego zbioru.

### Puzzle 2: Jaki jest wynik?

```tsx
type A = { a: string } & { b: number };
type B = keyof A;
// Odpowiedź: 'a' | 'b'

type C = keyof (string | number);
// Odpowiedź: keyof string & keyof number = metody wspólne dla string i number
// = 'toString' | 'valueOf' | ...

type D = { [K in 'a' | 'b' | 'c']: K };
// Odpowiedź: { a: 'a'; b: 'b'; c: 'c' }

type E = { a: string; b: number; c: boolean };
type F = { [K in keyof E as E[K] extends string ? K : never]: E[K] };
// Odpowiedź: { a: string } — filtruje tylko string wartości
```

> **Mechanizm:** `keyof (A | B)` = klucze wspólne dla A i B (intersection kluczy) — logika: z union możesz tylko bezpiecznie odwołać się do kluczy które OBIE strony mają. `keyof (A & B)` = union kluczy z obu. Mapped type z `as` (`as E[K] extends string ? K : never`) pozwala filtrować klucze — klucze zmapowane na `never` są usuwane.

### Puzzle 3: Napraw błąd TypeScript

```tsx
// ❌ Kod z błędem — co i jak naprawić?
function pluck(obj: object, key: string) {
  return obj[key]; // Error: Element implicitly has 'any' type
}

// ✅ Naprawienie
function pluck<T extends object, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { name: 'Alice', age: 30 };
const name = pluck(user, 'name'); // string ✓
```

> **Mechanizm:** `object` jest zbyt szeroki — TypeScript nie wie jakie klucze ma. `T extends object` + `K extends keyof T` tworzy constraint: K musi być kluczem T. Zwracamy `T[K]` — "indeksowany typ dostępu" — TypeScript wylicza dokładny typ wartości dla tego klucza.

### Puzzle 4: Stwórz typ

```tsx
// Zadanie: Stwórz typ który zamienia optional na required dla wybranych kluczy

type RequireOnly<T, K extends keyof T> =
  Omit<T, K> & Required<Pick<T, K>>;

interface User {
  id?: string;
  name?: string;
  email?: string;
}

type UserWithRequiredId = RequireOnly<User, 'id'>;
// { name?: string; email?: string; id: string }

// Test
const u1: UserWithRequiredId = { id: '1' };         // ✓
const u2: UserWithRequiredId = { id: '1', name: 'A' }; // ✓
const u3: UserWithRequiredId = {};                   // ❌ id wymagane
```

> **Mechanizm:** `Omit<T, K>` usuwa K z T → zostają reszta pól (z oryginalnymi modyfikatorami). `Required<Pick<T, K>>` bierze tylko K i usuwa opcjonalność (`-?`). `&` (intersection) łączy obie części. Kluczowa kolejność: Omit usuwa K, Pick+Required dodaje K z powrotem jako required.

### Puzzle 5: Discriminated Union + Exhaustive Check

```tsx
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'square'; side: number }
  | { kind: 'triangle'; base: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2;
    case 'square':
      return shape.side ** 2;
    case 'triangle':
      return (shape.base * shape.height) / 2;
    default:
      // Exhaustive check — jeśli dodasz nowy shape i zapomnisz obsłużyć:
      const _exhaustive: never = shape; // ❌ TS error!
      throw new Error(`Unhandled shape: ${_exhaustive}`);
  }
}

// Dodanie nowego kształtu bez obsługi:
type Shape2 = Shape | { kind: 'pentagon'; sides: number };
// → TS error w default case → wymusza obsługę
```

> **Mechanizm:** Po obsłużeniu wszystkich 3 case'ów, TypeScript wie że `shape` w `default` jest typem `never` (wszystkie możliwe wartości były obsłużone). Przypisanie `shape` do `never` jest OK (never extends everything). Ale gdy dodasz `pentagon`, TypeScript wie że w `default` `shape` może być `{ kind: 'pentagon' }` — a to NIE extends `never` → błąd kompilacji. To "compile-time exhaustiveness check".
> **Dlaczego:** To gwarantuje że gdy ktoś rozszerzy typ, zapomnienie obsługi nowego case NIE przejdzie przez kompilację. Zero runtime overhead.

### Puzzle 6: Generic Constraints

```tsx
// Zadanie: Stwórz funkcję która:
// - Przyjmuje obiekt T
// - Przyjmuje klucz K który musi być kluczem T
// - Klucz K musi wskazywać na wartość typu string
// - Zwraca T z tym kluczem zamieniony na uppercase

function toUpperCaseKey<T extends Record<K, string>, K extends keyof T>(
  obj: T,
  key: K
): T {
  return {
    ...obj,
    [key]: obj[key].toUpperCase(),
  };
}

const user = { name: 'alice', age: 30, city: 'warsaw' };
toUpperCaseKey(user, 'name');  // ✓ — name jest string
toUpperCaseKey(user, 'city');  // ✓ — city jest string
toUpperCaseKey(user, 'age');   // ❌ — age jest number, nie string
```

> **Mechanizm:** `T extends Record<K, string>` i `K extends keyof T` — to okrężne constrainty (circular). TypeScript rozwiązuje je przez wnioskowanie: inferuje T z obiektu, inferuje K z klucza, sprawdza czy `T[K]` extends `string`. Klucz `K` jest constrained do "kluczy T których wartość jest string" — TypeScript odrzuci `'age'` bo `T['age']` = `number`.

---

## 11. Zaawansowane Wzorce w React + TypeScript

### Builder Pattern dla konfiguracji

```tsx
// Gdy masz dużo opcjonalnych konfiguracji
class QueryBuilder<T> {
  private config: {
    select?: (data: any) => T;
    enabled?: boolean;
    staleTime?: number;
  } = {};

  withSelect<U>(fn: (data: T) => U): QueryBuilder<U> {
    const next = new QueryBuilder<U>();
    next.config = { ...this.config, select: fn };
    return next;
  }

  withEnabled(enabled: boolean): this {
    this.config.enabled = enabled;
    return this;
  }

  build() {
    return this.config;
  }
}
```

> **Mechanizm:** Builder pattern z TypeScript pozwala na "chain" wywołań gdzie każde wywołanie może zmienić typ. `withSelect<U>` zwraca `QueryBuilder<U>` (nowy typ!), więc TypeScript śledzi transformację typów przez cały chain. Wzorzec pozwala budować złożone konfiguracje z type safety.

### Discriminated Union dla API Responses

```tsx
// Wzorzec Result<T, E> — lepszy od throw
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

async function fetchUser(id: string): Promise<Result<User, ApiError>> {
  try {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) {
      return { success: false, error: new ApiError(response.status) };
    }
    const data = await response.json();
    return { success: true, data };
  } catch (error) {
    return { success: false, error: new ApiError(0, 'Network error') };
  }
}

// Użycie z pełną type safety
const result = await fetchUser('1');
if (result.success) {
  console.log(result.data.name); // TypeScript wie że data istnieje
} else {
  console.log(result.error.message); // TypeScript wie że error istnieje
}
```

> **Mechanizm:** `Result<T, E>` to discriminated union z discriminantem `success: boolean`. Po `if (result.success)` TypeScript narrowuje typ do `{ success: true; data: T }` — wie że `data` istnieje. W `else` wie że `{ success: false; error: E }` — `error` istnieje. Zero `undefined` access runtime errors.
> **Dlaczego lepiej od throw?** `throw` nie jest widoczny w typie funkcji — caller nie wie co może zostać rzucone. `Result<T, E>` wymusza obsługę błędu (bo caller dostaje `Result`, nie `T`). To wzorzec z Rust/Go który coraz popularniejszy w TS ekosystemie.

---

## SZYBKA ŚCIĄGA — TypeScript Advanced

```
satisfies    → waliduj kształt + zachowaj precyzję typów
as const     → literal types + readonly (zamiast enum!)
overloads    → różne typy zwracane zależnie od inputu
index sig    → [key: string]: T — dynamiczne klucze
declaration merging → extend interface/namespace z zewnętrznych lib
infer        → wyodrębnij typ w conditional types
never        → extends wszystko; nic nie extends never
distributive → T extends U gdy T to union → każdy element osobno
[]-trick     → [T] extends [U] → zatrzymaj dystrybucję
Omit+Required+Pick kombinacje → kompleksowe transformacje typów
Result<T,E>  → bezpieczniejszy niż throw
satisfies vs :Type → satisfies = waliduj ale nie "widen" typ
```
