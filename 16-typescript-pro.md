# TypeScript Pro — Branded Types, Const Params, Asserts i inne

---

## 1. Branded Types (Opaque Types)

### Problem który rozwiązują

```tsx
// Bez branded types — typ string jest "za szeroki"
function sendEmail(userId: string, email: string): void { ... }
function deleteUser(userId: string): void { ... }

const userId = 'user-123';
const orderId = 'order-456';

deleteUser(orderId); // ✅ TypeScript: OK... ale to BUG! order zamiast user
sendEmail(orderId, userId); // ✅ TypeScript: OK... ale to BUG! parametry zamienione
```

> **Mechanizm:** TypeScript ma strukturalny system typów — dwa typy są kompatybilne jeśli mają tę samą strukturę. `string` i `string` to ten sam typ, więc możesz zamienić `userId` z `orderId`. Branded types dodają "tag" który sprawia że strukturalnie identyczne typy stają się niekompatybilne.
> **Dlaczego:** Błędy gdzie `orderId` jest przekazany zamiast `userId` są łatwe do popełnienia i trudne do wykrycia bez branded types. TypeScript normalnie nie może ci pomóc — oba to `string`.

### Branded Types — rozwiązanie

```tsx
// Branded type = string (lub inny primityw) z "tagiem" który go identyfikuje
// Tag istnieje TYLKO na poziomie typów — 0 runtime overhead

type UserId   = string & { readonly __brand: 'UserId' };
type OrderId  = string & { readonly __brand: 'OrderId' };
type Email    = string & { readonly __brand: 'Email' };
type PositiveNumber = number & { readonly __brand: 'PositiveNumber' };

// Factory functions — tworzą branded values
const UserId = (id: string): UserId => id as UserId;
const OrderId = (id: string): OrderId => id as OrderId;

// Lub: walidujące factory
function createEmail(value: string): Email {
  if (!/\S+@\S+\.\S+/.test(value)) {
    throw new Error(`Invalid email: ${value}`);
  }
  return value as Email;
}

function createPositiveNumber(n: number): PositiveNumber {
  if (n <= 0) throw new Error(`Must be positive: ${n}`);
  return n as PositiveNumber;
}

// Teraz funkcje są bezpieczne typowo
function sendEmail(userId: UserId, email: Email): void { ... }
function deleteUser(userId: UserId): void { ... }

const userId = UserId('user-123');
const orderId = OrderId('order-456');
const email = createEmail('alice@example.com');

deleteUser(orderId);        // ❌ TypeScript Error! OrderId ≠ UserId
sendEmail(userId, orderId); // ❌ TypeScript Error! OrderId ≠ Email
sendEmail(userId, email);   // ✅ Poprawnie
```

> **Mechanizm:** `string & { readonly __brand: 'UserId' }` to intersection type — wartość musi być jednocześnie `string` i `{ __brand: 'UserId' }`. Normalne stringi nie mają `__brand`, więc nie są kompatybilne. Ale ponieważ `__brand` nie istnieje w runtime (TypeScript usuwa typy), nie ma żadnego narzutu. `as UserId` (type assertion) to jedyne miejsce gdzie "przekraczasz granicę" — tu jesteś odpowiedzialny za poprawność.
> **Dlaczego factory function z walidacją?** Bo `as UserId` to "unsafe" — możesz oznaczyć każdego stringa. Factory function wymusza walidację: żeby mieć `Email`, musisz przejść przez `createEmail()` który sprawdzi format. To "parse, don't validate" pattern.

### Branded Types w React / API

```tsx
// Silnie typowane API
interface User {
  id: UserId;
  email: Email;
  createdAt: Date;
}

function useUser(id: UserId) {
  return useQuery({
    queryKey: ['users', id],
    queryFn: () => fetchUser(id),
  });
}

// Parser danych z API — konwertuj surowe strings na branded types
function parseUser(raw: Record<string, unknown>): User {
  return {
    id: UserId(raw.id as string),
    email: createEmail(raw.email as string),
    createdAt: new Date(raw.createdAt as string),
  };
}

// Teraz nigdy nie przekażesz przypadkowego stringa tam gdzie potrzeba UserId
```

> **Mechanizm:** "Trust boundary" — granica między niezaufanymi danymi (API response, user input) a zaufanymi danymi (branded types) jest jawna: `parseUser()`. Po przejściu przez parser, wszystkie wartości są branded → TypeScript pilnuje ich poprawnego użycia w całej aplikacji. Bez parsera: każdy `string` mógłby być `userId`.

### Branded Types z `unique symbol` (silniejszy)

```tsx
// Mocniejszy brand — `unique symbol` zamiast string literal
declare const userIdSymbol: unique symbol;
type UserId = string & { readonly [userIdSymbol]: void };

// Różnica: string & { __brand: 'UserId' } — mogłoby być przypadkowo utworzone
// string & { [unique_symbol]: void } — NIEMOŻLIWE przypadkowe tworzenie
```

> **Mechanizm:** `unique symbol` jest dosłownie unikalny — każda deklaracja `const x: unique symbol` tworzy nowy, niepowtarzalny symbol. Żaden kod nie może przypadkowo stworzyć wartości z tym symbolem bez jawnego dostępu do `userIdSymbol`. Silniejsza gwarancja niż string literal brand.

---

## 2. Const Type Parameters — TypeScript 5.0+

### Problem

```tsx
// Bez const — TypeScript "widen" typy
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

const result = first(['a', 'b', 'c']); // Typ: string | undefined
// TypeScript "widen" 'a' | 'b' | 'c' do string
// Bo T = string (nie 'a' | 'b' | 'c')
```

> **Mechanizm:** TypeScript domyślnie "widuje" (widen) typy przy inferowaniu. `['a', 'b', 'c']` bez kontekstu jest `string[]` (nie `readonly ['a', 'b', 'c']`). T inferuje się jako `string`. To jest celowe zachowanie — TypeScript zakłada że tablica może być mutowana.

### `const` type parameter — zachowaj literal types

```tsx
// const T — TypeScript NIE widen typów
function first<const T>(arr: T[]): T | undefined {
  return arr[0];
}

const result = first(['a', 'b', 'c']); // Typ: 'a' | undefined (!!!)
// T = readonly ['a', 'b', 'c'] — literal types zachowane!

// Praktyczny przykład — budowanie query params
function buildUrl<const T extends Record<string, string>>(
  base: string,
  params: T
): string & { _params: T } {
  const query = new URLSearchParams(params).toString();
  return `${base}?${query}` as string & { _params: T };
}

const url = buildUrl('/api/users', { status: 'active', role: 'admin' });
// url._params jest typowany jako { status: 'active'; role: 'admin' } (literały!)
// Nie jako { status: string; role: string }

// Praktyczny przykład 2 — event system
function createEventBus<const Events extends Record<string, unknown>>() {
  // Events jest precyzyjny — zachowuje kształt i typy
}

const bus = createEventBus<{
  userCreated: { userId: UserId; email: Email };
  orderPlaced: { orderId: OrderId; total: number };
}>();
```

> **Mechanizm:** `<const T>` w definicji generycznej mówi TypeScriptowi "nie widuj T — zachowaj najwęższy możliwy typ". Działa jak `as const` przy wywołaniu, ale bez potrzeby `as const` po stronie callera. TypeScript inferuje T jako `readonly ['a', 'b', 'c']` zamiast `string[]`.
> **Dlaczego to ważne?** Pozwala pisać generyczne funkcje które zachowują precyzję typów argumentów. Przydatne przy meta-programowaniu, budowaniu SDK, event systemach.

---

## 3. `asserts` — Type Assertion Functions

### Czym są assertion functions?

```tsx
// Type predicate: function isUser(x): x is User — zwraca boolean
// Assertion function: function assertUser(x): asserts x is User — rzuca lub nie zwraca

// Assertion function — TypeScript zakłada że JEŚLI funkcja wróci (nie rzuci),
// to typ jest zgodny z asserts

function assertIsUser(value: unknown): asserts value is User {
  if (
    typeof value !== 'object' ||
    value === null ||
    typeof (value as any).id !== 'string' ||
    typeof (value as any).name !== 'string'
  ) {
    throw new Error(`Expected User, got: ${JSON.stringify(value)}`);
  }
}

// Użycie
const response: unknown = await fetchUserData();
assertIsUser(response); // Jeśli przejdzie → response jest User poniżej
console.log(response.name); // ✓ TypeScript wie że to User

// Vs type predicate (różnica):
function isUser(value: unknown): value is User { ... } // Zwraca boolean, sprawdzasz if
assertIsUser(response); // Rzuca jeśli błąd — bardziej agresywne

// asserts condition (bez is)
function assert(condition: boolean, message: string): asserts condition {
  if (!condition) throw new Error(message);
}

function processAge(age: number | undefined) {
  assert(age !== undefined, 'Age is required');
  console.log(age + 1); // ✓ TypeScript wie że age: number (nie undefined)
}
```

> **Mechanizm:** `asserts x is T` to specjalna sygnatura zwracana — TypeScript traktuje wywołanie tej funkcji jak "jeśli funkcja zwróci (nie rzuci), to kontrola przepływu (control flow analysis) narrowuje typ x do T". To jak `if (x is T) { ... }` ale jako osobna funkcja. TypeScript śledzi to przez granice funkcji.
> **Dlaczego lepsze od `as User`?** `as User` to "ślepe" rzutowanie — TypeScript ci ufa bez żadnej walidacji. `assertIsUser` waliduje dane runtime i TypeScript narrowuje TYP tylko jeśli walidacja przeszła. Masz ochronę w runtime i type safety po assert.

### Praktyczne użycie w React

```tsx
// Walidacja props w development
function assertValidProps(props: Record<string, unknown>): asserts props is ValidProps {
  if (!props.userId || typeof props.userId !== 'string') {
    throw new Error('userId prop is required and must be a string');
  }
}

// Walidacja danych API
async function fetchTypedUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  const data: unknown = await response.json();
  assertIsUser(data); // Rzuca jeśli API zwróciło niepoprawne dane
  return data; // Teraz TypeScript wie że to User
}
```

> **Mechanizm:** `response.json()` zwraca `any` (lub `unknown` jeśli skonfigurowane). Bez `assertIsUser`, TypeScript nie wie co jest w `data`. Po `assertIsUser(data)` — TypeScript wie że `data` jest `User` i pozwala używać `data.name` bez błędów. To "safe casting" w odróżnieniu od "unsafe as".

---

## 4. Recursive Types

### Kiedy potrzebujesz rekurencyjnych typów

```tsx
// Drzewo kategorii, JSON, zagnieżdżone menu, AST

// JSON — rekurencyjny typ
type JSONValue =
  | string
  | number
  | boolean
  | null
  | JSONValue[]
  | { [key: string]: JSONValue };

const config: JSONValue = {
  server: {
    host: 'localhost',
    port: 3000,
    tags: ['web', 'api'],
  },
  debug: true,
};

// Drzewo węzłów
interface TreeNode<T> {
  value: T;
  children?: TreeNode<T>[];
}

const categoryTree: TreeNode<string> = {
  value: 'Electronics',
  children: [
    {
      value: 'Phones',
      children: [
        { value: 'iPhone' },
        { value: 'Android' },
      ],
    },
    { value: 'Laptops' },
  ],
};

// Operacje na rekurencyjnym typie
function flattenTree<T>(node: TreeNode<T>): T[] {
  const children = node.children?.flatMap(child => flattenTree(child)) ?? [];
  return [node.value, ...children];
}

// DeepPartial — rekurencyjny partial
type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

// Użycie dla konfiguracji merge
function mergeConfig(defaults: Config, overrides: DeepPartial<Config>): Config {
  return deepMerge(defaults, overrides);
}
```

> **Mechanizm:** TypeScript pozwala na typy które referencjonują samych siebie — rekurencja na poziomie typów. `JSONValue[]` i `{ [key: string]: JSONValue }` referencjonują `JSONValue`. TypeScript ewaluuje je "lazy" — nie próbuje rozwinąć nieskończenie, tylko gdy sprawdza konkretne użycie.
> **Dlaczego `interface` zamiast `type` dla rekurencji?** Historycznie `interface` lepiej obsługiwał rekurencję. Teraz oba działają, ale `interface` jest nieco bardziej wydajne dla TypeScript Compiler (nie musi ewaluować conditional types).

---

## 5. Variadic Tuple Types

```tsx
// Variadic tuples — "spread" w typach tuple
// Przydatne dla: middleware, composition, curry

// Concat tuple types
type Concat<T extends unknown[], U extends unknown[]> = [...T, ...U];
type R1 = Concat<[string, number], [boolean, Date]>;
// [string, number, boolean, Date]

// Head i Tail
type Head<T extends unknown[]> = T extends [infer H, ...infer _] ? H : never;
type Tail<T extends unknown[]> = T extends [infer _, ...infer T] ? T : never;

type H = Head<[string, number, boolean]>; // string
type T = Tail<[string, number, boolean]>; // [number, boolean]

// Praktyczne — funkcja pipe (composition)
function pipe<T>(value: T): T;
function pipe<T, A>(value: T, fn1: (x: T) => A): A;
function pipe<T, A, B>(value: T, fn1: (x: T) => A, fn2: (x: A) => B): B;
function pipe<T, A, B, C>(value: T, fn1: (x: T) => A, fn2: (x: A) => B, fn3: (x: B) => C): C;
function pipe(value: unknown, ...fns: Function[]): unknown {
  return fns.reduce((acc, fn) => fn(acc), value);
}

const result = pipe(
  '  Hello World  ',
  (s: string) => s.trim(),
  (s: string) => s.toLowerCase(),
  (s: string) => s.split(' ')
);
// Typ: string[]

// Middleware pattern
type Middleware<T> = (value: T) => T;
function compose<T>(...middlewares: Middleware<T>[]): Middleware<T> {
  return (value: T) => middlewares.reduceRight((acc, fn) => fn(acc), value);
}
```

> **Mechanizm:** `[...T, ...U]` gdzie T i U to tuple types pozwala TypeScriptowi "sklejać" tupla na poziomie typów. `infer H, ...infer Rest` w tuple context — `H` to pierwszy element, `Rest` to reszta (tuple). Variadic tuples pozwalają na type-safe `pipe` i `compose` gdzie TypeScript śledzi typy przez każde wywołanie.
> **Dlaczego overloads dla pipe zamiast variadic?** Variadic pipe można zdefiniować z variadic tuples (zaawansowane), ale overloads są bardziej czytelne i praktyczne dla ograniczonej liczby argumentów (3-4 transformacje w pipe to typowy limit).

---

## 6. Template Literal Types z infer — Parsowanie Stringów

```tsx
// Parsowanie formatu "GET /api/users/:id"
type ParseMethod<T extends string> =
  T extends `${infer Method} ${infer _}` ? Method : never;

type ParsePath<T extends string> =
  T extends `${infer _} ${infer Path}` ? Path : never;

type GetMethod = ParseMethod<'GET /api/users'>; // 'GET'
type GetPath = ParsePath<'GET /api/users/:id'>; // '/api/users/:id'

// Extract params z path
type ExtractParams<Path extends string> =
  Path extends `${infer _}:${infer Param}/${infer Rest}`
    ? { [K in Param | keyof ExtractParams<`/${Rest}`>]: string }
    : Path extends `${infer _}:${infer Param}`
    ? { [K in Param]: string }
    : {};

type Params = ExtractParams<'/users/:userId/posts/:postId'>;
// { userId: string; postId: string }

// Praktyczne użycie — typowany router
function createRoute<const Path extends string>(
  path: Path,
  handler: (params: ExtractParams<Path>) => Response
) {
  return { path, handler };
}

createRoute('/users/:userId/orders/:orderId', ({ userId, orderId }) => {
  // userId: string, orderId: string — TypeScript wie!
  return new Response(`User ${userId}, Order ${orderId}`);
});
```

> **Mechanizm:** Template literal types z `infer` pozwalają na parsowanie stringów na poziomie typów. TypeScript "dopasowuje wzorzec" — `${infer _}:${infer Param}/${infer Rest}` pasuje do `'/users/:userId/posts'` i wyciąga `Param = 'userId'`, `Rest = 'posts'`. Rekurencja pozwala przetwarzać wiele parametrów. To dzieje się WYŁĄCZNIE w kompilatorze — zero runtime.
> **Dlaczego to imponujące na rozmowie?** Pokazuje że rozumiesz TypeScript na poziomie "meta-programowania" — piszesz kod który manipuluje typami jak danymi. Użyteczne w bibliotekach (tRPC, React Router v7).

---

## 7. Covariant i Contravariant — Zaawansowane

```tsx
// TypeScript 4.7+ — explicit variance annotations
interface Provider<out T> {   // out = covariant (tylko zwraca T)
  get(): T;
}

interface Consumer<in T> {    // in = contravariant (tylko przyjmuje T)
  set(value: T): void;
}

interface Both<in out T> {    // invariant (i zwraca i przyjmuje)
  get(): T;
  set(value: T): void;
}

// Dlaczego to ważne?
type Animal = { name: string };
type Dog = Animal & { breed: string };

// Provider jest covariant — DogProvider extends AnimalProvider
const dogProvider: Provider<Dog> = { get: () => ({ name: 'Rex', breed: 'Lab' }) };
const animalProvider: Provider<Animal> = dogProvider; // ✓ Dog extends Animal → DogProvider extends AnimalProvider

// Consumer jest contravariant — AnimalConsumer extends DogConsumer (odwrotnie!)
const animalConsumer: Consumer<Animal> = { set: (a) => console.log(a.name) };
const dogConsumer: Consumer<Dog> = animalConsumer; // ✓ AnimalConsumer can handle Dog
```

> **Mechanizm:** `out T` mówi TypeScriptowi "T jest używany tylko na pozycji covariant (zwracany)". `in T` = "tylko na pozycji contravariant (parametr)". TypeScript może używać tych adnotacji do szybszego sprawdzania typów (nie musi analizować struktury) i do jasnej dokumentacji zamierzonej variance. Bez adnotacji TypeScript inferuje variance ze struktury.
> **Dlaczego variance ma znaczenie?** Błędna variance to runtime błędy. Jeśli `Provider<Dog>` nie extends `Provider<Animal>`, nie możesz używać DogProvider tam gdzie oczekujesz Animal. TypeScript domyślnie wyciąga to ze struktury, ale explicit adnotacje są szybsze i bardziej czytelne.

---

## 8. `using` — Resource Management (TS 5.2+)

```tsx
// using = automatyczne wywołanie cleanup gdy wartość wychodzi z zakresu
// Wymaga: Symbol.dispose (lub Symbol.asyncDispose)

// Definiowanie disposable resource
class DatabaseConnection {
  readonly connection: Connection;

  constructor(url: string) {
    this.connection = openConnection(url);
  }

  [Symbol.dispose]() {
    this.connection.close(); // Wywołane automatycznie!
  }
}

// Użycie
function processData() {
  using db = new DatabaseConnection(DATABASE_URL);
  // db.connection jest dostępne
  const users = db.connection.query('SELECT * FROM users');
  // Gdy funkcja kończy się (nawet przez throw), db[Symbol.dispose]() jest wywołane
  return users;
}

// Async variant
class FileHandle {
  async [Symbol.asyncDispose]() {
    await this.fileHandle.close();
  }
}

async function readFile(path: string) {
  await using file = new FileHandle(path);
  return await file.read();
  // file[Symbol.asyncDispose]() wywołane automatycznie
}
```

> **Mechanizm:** `using` to nowa deklaracja (jak `const`/`let`) która rejestruje `Symbol.dispose`. TypeScript/JS runtime kompiluje `using db = ...` do `try { ... } finally { db[Symbol.dispose]() }`. Nawet gdy funkcja rzuca błąd, cleanup jest wywoływany. To JavaScript Explicit Resource Management proposal (Stage 4).
> **Dlaczego lepsze od try/finally ręcznego?** `try/finally` jest verbose i łatwo zapomnieć. `using` jest deklaratywne — blisko siebie masz "tu używam zasobu" i "tu definiuję cleanup". Analogia: `defer` w Go, `using` w C#.

---

## 9. Zaawansowane Type Puzzles — Senior Level

### Puzzle: Implement `OmitDeep`

```tsx
// Zadanie: Stwórz OmitDeep<T, K> który usuwa klucz K na dowolnej głębokości
type OmitDeep<T, K extends string> = T extends object
  ? { [P in keyof T as P extends K ? never : P]: OmitDeep<T[P], K> }
  : T;

interface Config {
  id: string;
  name: string;
  settings: {
    id: string; // Też powinno być usunięte!
    theme: string;
    nested: {
      id: string; // I to też!
      value: number;
    };
  };
}

type ConfigWithoutId = OmitDeep<Config, 'id'>;
// {
//   name: string;
//   settings: {
//     theme: string;
//     nested: { value: number; };
//   };
// }
```

> **Mechanizm:** `[P in keyof T as P extends K ? never : P]` — remapping (zmiana nazwy klucza przez `as`). Gdy klucz P extends K (pasuje do usuwanego klucza), mapuje P na `never` → klucz jest usuwany. Dla wartości `OmitDeep<T[P], K>` → rekurencja w głąb. `T extends object ? ... : T` — baza rekurencji: jeśli T to primityw, zwróć T bez zmian.

### Puzzle: Implement `PickByValue`

```tsx
// Wybierz klucze gdzie TYP WARTOŚCI pasuje do V
type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K];
};

interface User {
  id: string;
  name: string;
  age: number;
  isAdmin: boolean;
  score: number;
}

type StringFields = PickByValue<User, string>;  // { id: string; name: string }
type NumberFields = PickByValue<User, number>;  // { age: number; score: number }
type BoolFields = PickByValue<User, boolean>;   // { isAdmin: boolean }
```

> **Mechanizm:** `[K in keyof T as T[K] extends V ? K : never]` — key remapping z filtrowaniem. Dla każdego klucza K: sprawdź czy wartość `T[K]` jest podtypem V. Jeśli tak → zachowaj K (mapuj na K). Jeśli nie → usuń (mapuj na `never`). Wynik: obiekt tylko z kluczami których wartości pasują do V.

### Puzzle: Implement `UnionToIntersection`

```tsx
// Zamień union na intersection (zaawansowane!)
type UnionToIntersection<U> =
  (U extends any ? (x: U) => void : never) extends (x: infer I) => void ? I : never;

type U = { a: string } | { b: number } | { c: boolean };
type I = UnionToIntersection<U>;
// { a: string } & { b: number } & { c: boolean }

// Dlaczego to działa?
// 1. U extends any → distributive → (x: { a: string }) => void | (x: { b: number }) => void ...
// 2. Function params są CONTRAVARIANT
// 3. Contravariant union → intersection (matematyka typów!)
// To jest jeden z najtrudniejszych TypeScript patterns — jeśli znasz to imponuje!
```

> **Mechanizm:** Krok 1 — distributive conditional type tworzy union funkcji: `((x: A) => void) | ((x: B) => void) | ((x: C) => void)`. Krok 2 — `extends (x: infer I) => void` gdzie lewa strona to union funkcji. Ponieważ parametry funkcji są contravariant, TypeScript musi znaleźć I takie że `I extends A` i `I extends B` i `I extends C` — czyli I to intersection A & B & C. To trick matematyczny: contravariance zamienia union w intersection.

### Puzzle: `Prettify` — Debug Helper

```tsx
// Typowy problem: intersection types są nieczytelne w DevTools
type A = { a: string } & { b: number } & { c: boolean };
// Hover: { a: string } & { b: number } & { c: boolean } — trudne do czytania

// Prettify: "spłaszcza" intersection do jednego obiektu
type Prettify<T> = { [K in keyof T]: T[K] } & {};

type B = Prettify<A>;
// Hover: { a: string; b: number; c: boolean } — czytelne!

// Przydatne do debugowania i dokumentacji typów
```

> **Mechanizm:** `{ [K in keyof T]: T[K] }` — mapped type który iteruje po wszystkich kluczach T (włącznie z kluczami z intersection) i tworzy nowy obiekt. `& {}` — zapobiega TypeScriptowi od upraszczania powrotem do intersection. Wynik: TypeScript "rozwija" intersection do flat object przy hover. Zero runtime effect.

---

## SZYBKA ŚCIĄGA — TypeScript Pro

```
Branded Types   → T & { __brand: 'Name' } — bezpieczne ID, nie mylące string z string
const T param   → <const T> — zachowaj literal types, nie widen do string/number
asserts x is T  → rzuca jeśli błąd, TypeScript wie że po wywołaniu typ jest T
Recursive types → TreeNode<T>, JSON, DeepPartial — typ może się referować do siebie
Variadic tuples → [...A, ...B] — spread w typach
infer w TLT     → `${infer Method} ${infer Path}` — parsuj stringi na poziomie typów
using           → Symbol.dispose — auto cleanup, jak "try/finally" wbudowane w składnię
OmitDeep        → recurse do każdego poziomu obiektu
PickByValue     → [K in keyof T as T[K] extends V ? K : never]
UnionToIntersection → contravariance trick z infer w funkcjach
Prettify        → { [K in keyof T]: T[K] } & {} — flatten intersection dla DevTools
```
