# Brakujące Tematy — useId, Event System, Hydration, Enums i inne

---

## 1. useId — React 18

### Q: Co to jest useId i kiedy go używasz?

**Mechanizm:** `useId` generuje stabilne, unikalne ID które jest IDENTYCZNE między renderem server-side i client-side (nie ma problemu z hydration mismatch).

**Dlaczego nie Math.random() ani Date.now()?**
```
SSR: serwer generuje HTML z id="random-123"
Klient: hydration generuje id="random-456" (inny losowy!)
→ Mismatch → React warning / błędna dostępność
useId: deterministyczny, oparty o pozycję w drzewie → zawsze ten sam
```

```tsx
// ❌ Zły sposób — mismatch między SSR i klientem
const id = Math.random().toString(36);

// ❌ Też zły — nie unikalny jeśli komponent użyty wielokrotnie
const id = 'email-input';

// ✅ useId — unikalny, stabilny, SSR-safe
function EmailField({ label }: { label: string }) {
  const id = useId(); // e.g., ":r0:"

  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} type="email" />
    </div>
  );
}

// Użyty dwa razy? Każda instancja dostaje INNE id
<EmailField label="Primary email" />   // id=":r0:"
<EmailField label="Secondary email" /> // id=":r1:"

// Dla wielu powiązanych elementów — prefix pattern
function Form() {
  const id = useId();

  return (
    <form>
      <label htmlFor={`${id}-name`}>Name</label>
      <input id={`${id}-name`} name="name" />

      <label htmlFor={`${id}-email`}>Email</label>
      <input id={`${id}-email`} name="email" />
    </form>
  );
}
```

---

## 2. Event System — Synthetic Events i Delegacja

### Q: Jak React obsługuje eventy? Czym jest SyntheticEvent?

**Mechanizm:**
```
Natywne przeglądarki: każdy element ma swoje event listenery
React: ONE event listener na root (#root) + delegacja

React 17: event listeners na <body>
React 18: event listeners na React root element (#root)

Gdy klikniesz button:
1. Przeglądarka triggeruje natywny click event (bubbles up)
2. React root przechwytuje event
3. React identyfikuje który komponent powinien obsłużyć
4. Wywołuje Twój handler z SyntheticEvent (wrapper)
```

**Dlaczego SyntheticEvent (wrapper)?**
```
1. Cross-browser kompatybilność (normalizacja API)
2. Pooling w starszych wersjach React (performance)
3. Gwarantuje spójne zachowanie (stopPropagation, preventDefault)
```

```tsx
function Button() {
  const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
    e.preventDefault();     // Zapobiega domyślnej akcji
    e.stopPropagation();    // Zatrzymuje bubbling w React tree

    // nativeEvent = oryginalny Event z przeglądarki
    console.log(e.nativeEvent instanceof MouseEvent); // true

    // e.target = element który wywołał event
    // e.currentTarget = element z handlerem (zawsze button)
  };

  return <button onClick={handleClick}>Click</button>;
}

// Różnica: target vs currentTarget
function Container() {
  const handleClick = (e: React.MouseEvent) => {
    console.log(e.target);        // element który KLIKNIĘTO (może być child)
    console.log(e.currentTarget); // element z onClick (zawsze Container)
  };

  return (
    <div onClick={handleClick}>
      <span>Click me</span>  {/* e.target = span, e.currentTarget = div */}
    </div>
  );
}
```

### Dlaczego React 17+ zmienił delegację z body na root?

```
Przed React 17: event listeners na document/body
Problem: gdy masz KILKA React aplikacji na stronie (micro-frontends)
         → e.stopPropagation() z jednej apki blokuje event drugiej

React 17+: event listeners na konkretny root → izolacja między appkami
```

---

## 3. Controlled vs Uncontrolled — Głębiej

### Mechanizm i kiedy co

```tsx
// CONTROLLED — React jest "source of truth"
function ControlledInput() {
  const [value, setValue] = useState('');
  // value prop kontroluje co widzi DOM
  // onChange MUSI aktualizować state, bo React nadpisuje DOM
  return (
    <input
      value={value}                          // ← React kontroluje
      onChange={e => setValue(e.target.value)}
    />
  );
}

// UNCONTROLLED — DOM jest "source of truth"
function UncontrolledInput() {
  const ref = useRef<HTMLInputElement>(null);

  const handleSubmit = () => {
    console.log(ref.current?.value); // Czytaj z DOM gdy potrzeba
  };

  return (
    <>
      <input ref={ref} defaultValue="initial" /> {/* defaultValue, nie value */}
      <button onClick={handleSubmit}>Submit</button>
    </>
  );
}
```

| Cecha | Controlled | Uncontrolled |
|-------|-----------|--------------|
| Source of truth | React state | DOM |
| Re-rendery | Przy każdym keystroke | Brak podczas wpisywania |
| Dostęp do wartości | Zawsze (state) | Na żądanie (ref) |
| Walidacja real-time | ✓ Łatwe | Trudniejsze |
| Integracja z RHF | Przez `Controller` | Natywne (`register`) |
| Kiedy używać | Zależne pola, real-time validation | Proste formy, file input |

**Specjalny przypadek: `<input type="file">`**
```tsx
// File input jest ZAWSZE uncontrolled — nie możesz ustawić value programatycznie
// (byłoby to zagrożenie bezpieczeństwa)
const fileRef = useRef<HTMLInputElement>(null);
// Odczyt: fileRef.current?.files?.[0]
```

---

## 4. Hydration i SSR

### Q: Co to jest hydration i dlaczego może się nie powieść?

**Mechanizm:**
```
SSR (Server-Side Rendering):
1. Serwer renderuje React do HTML string
2. Przeglądarka dostaje HTML → użytkownik widzi treść natychmiast
3. Przeglądarka pobiera JS bundle
4. React "hydratuje" — "ożywia" statyczny HTML
   → Przyczepia event handlers
   → Tworzy Virtual DOM odpowiadający istniejącemu HTML
5. Aplikacja staje się interaktywna
```

**Dlaczego hydration może się nie powieść?**
```tsx
// Hydration mismatch — HTML z serwera różni się od pierwszego renderu klienta

// ❌ Przyczyna 1: Math.random() / Date.now()
function Component() {
  return <div>{Math.random()}</div>;
  // Serwer: 0.123, Klient: 0.456 → MISMATCH!
}

// ❌ Przyczyna 2: typeof window
function Component() {
  return <div>{typeof window !== 'undefined' ? 'client' : 'server'}</div>;
  // Na serwerze: "server", na kliencie: "client" → MISMATCH!
}

// ✅ Naprawienie — efekt tylko na kliencie
function Component() {
  const [isClient, setIsClient] = useState(false);
  useEffect(() => setIsClient(true), []); // Działa tylko po hydration

  return <div>{isClient ? 'client' : 'server'}</div>;
}

// ❌ Przyczyna 3: useLayoutEffect w SSR
// useLayoutEffect nie istnieje po stronie serwera → warning

// ✅ useIsomorphicLayoutEffect
const useIsomorphicLayoutEffect =
  typeof window !== 'undefined' ? useLayoutEffect : useEffect;
```

---

## 5. Enums w TypeScript — Dlaczego Ich Unikać?

### Problem z enumami

```tsx
// ❌ Numeric enum — zaskakujące zachowanie
enum Direction { Up, Down, Left, Right }
Direction.Up    // 0
Direction[0]    // "Up" ← reverse mapping! Zaskakujące

// Numeric enum przechodzi do runtime JS:
var Direction;
Direction[Direction["Up"] = 0] = "Up";
// Generuje kod JS! Bundle size rośnie

// ❌ String enum — brak reverse mapping ale nadal generuje kod
enum Status {
  Idle = 'idle',
  Loading = 'loading',
}

// const enum — usuwa enum z JS (inline wartości)
const enum Size { Small = 'sm', Medium = 'md', Large = 'lg' }
// Ale: nie działa z isolatedModules (Vite/esbuild!)
// → Błąd kompilacji w większości nowoczesnych toolchainsów
```

**Dlaczego unikać enumów?**
```
1. Generują runtime JS (więcej kodu niż typy)
2. Numeric enum → reverse mapping (nieoczekiwane)
3. const enum → niekompatybilne z Vite/esbuild
4. Nominal — enum Foo { A } ≠ enum Bar { A } nawet jeśli identyczne wartości
```

**✅ Alternatywa: as const + union type**
```tsx
// Zero runtime overhead — tylko typy
const Direction = {
  Up: 'up',
  Down: 'down',
  Left: 'left',
  Right: 'right',
} as const;

type Direction = typeof Direction[keyof typeof Direction];
// 'up' | 'down' | 'left' | 'right'

// Użycie identyczne jak enum
function move(dir: Direction) { ... }
move(Direction.Up);   // ✓
move('up');           // ✓ (string literal jest kompatybilny)
move('diagonal');     // ❌ Error — perfect!

// Bonus: tree-shakeable, zero runtime, działa z Vite
```

---

## 6. flushSync — Wymuś Synchroniczny Render

### Q: Co to jest flushSync i kiedy używasz?

**Mechanizm:**
```
React 18 batching: settery są asynchroniczne → 1 render na końcu
flushSync: wymuś NATYCHMIASTOWY synchroniczny render

flushSync(() => setState(x)) → DOM zaktualizowany zanim flushSync zwróci
```

**Dlaczego to jest edge case (zazwyczaj nie używaj)?**
```
flushSync blokuje browser rendering thread
Zbyt częste użycie → laggy UI (bo odbierasz przeglądarce czas na malowanie)
Używaj TYLKO gdy musisz:
  - Odczytać DOM natychmiast po setState
  - Integracja z third-party (non-React) bibliotekami
  - Animacje które wymagają pomiaru DOM po update
```

```tsx
import { flushSync } from 'react-dom';

function Component() {
  const [count, setCount] = useState(0);
  const divRef = useRef<HTMLDivElement>(null);

  const handleClick = () => {
    // Bez flushSync: setState jest async, DOM nie jest jeszcze zaktualizowany
    flushSync(() => {
      setCount(c => c + 1);
    });
    // Tutaj DOM jest już zaktualizowany!
    console.log(divRef.current?.textContent); // "1" (nie "0")
  };

  return <div ref={divRef} onClick={handleClick}>{count}</div>;
}

// Typowe użycie — scroll po dodaniu elementu
function ChatWindow() {
  const bottomRef = useRef<HTMLDivElement>(null);
  const [messages, setMessages] = useState<Message[]>([]);

  const sendMessage = (text: string) => {
    flushSync(() => {
      setMessages(m => [...m, { text, id: Date.now() }]);
    });
    // Teraz DOM ma nową wiadomość → możemy scrollować
    bottomRef.current?.scrollIntoView();
  };
}
```

---

## 7. import type — Tree Shaking i Typy

### Q: Czym różni się `import type` od `import`?

**Mechanizm:**
```
import { User } from './types'         → import wartości I/LUB typów
import type { User } from './types'    → import TYLKO typów

Typy są usuwane podczas kompilacji TypeScript.
import type gwarantuje że NICZEGO z runtime nie importujesz.
```

**Dlaczego to ważne?**
```tsx
// Bez import type — ryzyko circular imports
import { User } from './user.model';     // User to interface, nie wartość
// → TypeScript może to zoptymalizować, ale nie musi

// Z import type — jawna deklaracja
import type { User } from './user.model'; // Na pewno 0 JS code dla User
// → Bezpiecznie: circular import nie może powodować runtime errors
// → Bundler (Vite/Webpack) wie że to tylko typy → lepszy tree shaking

// Praktyczna różnica z verbatimModuleSyntax (tsconfig strict option)
// ts z verbatimModuleSyntax: WYMAGA import type dla type-only imports
```

```tsx
// ✅ Best practice
import type { User, CreateUserDto } from './types';   // Tylko typy
import { createUser, deleteUser } from './api';        // Wartości (funkcje)
import type { QueryClient } from '@tanstack/react-query'; // Typ klasy
import { useQuery } from '@tanstack/react-query';     // Hook (wartość)
```

---

## 8. tsconfig — Opcje które Musisz Znać

```json
{
  "compilerOptions": {
    // Podstawowe
    "target": "ES2020",          // Do jakiego JS kompiluj
    "module": "ESNext",           // Format modułów
    "moduleResolution": "bundler", // Jak resolver importy (Vite)

    // Strict mode (ZAWSZE włączaj!)
    "strict": true,               // Włącza:
    //   strictNullChecks         → null/undefined nie są automatycznie kompatybilne
    //   strictFunctionTypes      → sprawdza parametry funkcji
    //   strictPropertyInitialization → właściwości muszą być inicjalizowane
    //   noImplicitAny            → brak niejawnego any

    // Przydatne dodatkowe
    "noUnusedLocals": true,       // Błąd dla nieużywanych zmiennych
    "noUnusedParameters": true,   // Błąd dla nieużywanych parametrów
    "noImplicitReturns": true,    // Wszystkie ścieżki muszą zwracać wartość
    "exactOptionalPropertyTypes": true, // T | undefined ≠ optional field

    // React
    "jsx": "react-jsx",           // Nowe JSX transform (bez import React)
    "lib": ["DOM", "DOM.Iterable", "ESNext"],

    // Paths (aliasy)
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]            // import { X } from '@/components/X'
    }
  }
}
```

**Najważniejsza: `strictNullChecks`**
```tsx
// strictNullChecks: false (NIEBEZPIECZNE)
function getLength(s: string) { return s.length; }
getLength(null); // Brak błędu! Null exception w runtime

// strictNullChecks: true (BEZPIECZNE)
function getLength(s: string) { return s.length; }
getLength(null); // ❌ TypeScript Error! Null nie jest string

// Z strictNullChecks:
const maybeUser: User | null = getUser();
maybeUser.name; // ❌ Może być null!
maybeUser?.name; // ✓ Optional chaining
if (maybeUser) maybeUser.name; // ✓ Type narrowing
```

---

## 9. useInsertionEffect — CSS-in-JS Internals

### Q: Co to jest useInsertionEffect?

**Mechanizm:**
```
useInsertionEffect uruchamia się PRZED useLayoutEffect i useEffect
PRZED jakimikolwiek mutacjami DOM

Timeline:
Render → useInsertionEffect → DOM mutations → useLayoutEffect → Paint → useEffect
```

**Kto tego używa?**
```
Biblioteki CSS-in-JS (Styled Components, Emotion) wewnętrznie!
Muszą wstrzyknąć <style> TAG zanim React zmutuje DOM
Inaczej: "flash of unstyled content" lub błędne layouty

Ty jako developer aplikacji: NIE używasz bezpośrednio
Ale możesz zostać zapytany co to jest i dlaczego istnieje
```

```tsx
// Styled Components używa tego wewnętrznie (pseudokod):
useInsertionEffect(() => {
  // Wstrzyknij CSS do <head> ZANIM DOM zostanie zaktualizowany
  const styleSheet = document.createElement('style');
  styleSheet.textContent = generatedCSS;
  document.head.appendChild(styleSheet);
}, [generatedCSS]);
```

---

## 10. React.cloneElement — Kiedy i Dlaczego

### Q: Do czego służy React.cloneElement?

**Mechanizm:**
```
React.cloneElement(element, additionalProps, ...children)
Tworzy kopię elementu z dodatkowymi/nadpisanymi props

Używany gdy parent chce "wstrzyknąć" props do children
bez wymagania od children konkretnego API
```

```tsx
// Przykład: Space komponent który dodaje margin do wszystkich dzieci
function Space({ children, gap = 8 }: { children: React.ReactNode; gap?: number }) {
  return (
    <div style={{ display: 'flex', gap }}>
      {React.Children.map(children, (child, index) => {
        if (!React.isValidElement(child)) return child;

        return React.cloneElement(child, {
          style: {
            ...(child.props.style ?? {}),
            marginRight: index === React.Children.count(children) - 1 ? 0 : gap,
          },
        });
      })}
    </div>
  );
}

// Dlaczego to jest anty-pattern (w większości przypadków)?
// cloneElement łamie enkapsulację — parent "nie powinien" modyfikować children
// Lepsze alternatywy: Context, Compound Components, explicit props

// Kiedy cloneElement jest OK:
// - Wewnętrzna implementacja komponentów (Tabs, Accordion)
// - Biblioteki UI (React Router <Routes>/<Route>)
// - Gdy nie kontrolujesz struktury children
```

---

## 11. React DevTools — Jak Naprawdę Profilu Wydajność

### Q: Jak używasz React DevTools do profilowania?

**Profiler tab — workflow:**
```
1. Otwórz React DevTools (F12 → Components / Profiler)
2. Kliknij "Record" ●
3. Wykonaj podejrzaną akcję (kliknij, wpisz, najedź)
4. Kliknij "Stop"
5. Analizuj Flame Graph
```

**Co szukasz?**
```
Flame Graph:
  - Szerokość = czas renderowania
  - Kolor:
    Żółty/Czerwony = dużo czasu (problem!)
    Niebieski/Szary = mało czasu
    Szary bez koloru = NIE renderował się (memoizacja zadziałała!)

"Why did this render?" (kliknij na komponent):
  - "Props changed" + lista zmienionych props → sprawdź czy konieczne
  - "Hook changed" + nr hooka → sprawdź który useState/useContext

Ranked Chart:
  - Lista komponentów posortowana wg czasu renderu
  - Zacznij optymalizację od GÓRY listy
```

```tsx
// Profiler API — programowe mierzenie
import { Profiler } from 'react';

function onRenderCallback(
  id: string,             // nazwa Profiler
  phase: 'mount' | 'update',
  actualDuration: number, // czas renderu (ms)
  baseDuration: number,   // czas bez memoizacji
  startTime: number,
  commitTime: number
) {
  if (actualDuration > 16) { // 16ms = 60fps target
    console.warn(`Slow render: ${id} took ${actualDuration.toFixed(2)}ms`);
  }
}

<Profiler id="UserList" onRender={onRenderCallback}>
  <UserList />
</Profiler>
```

---

## 12. Wzorzec — State Machines z useReducer

### Q: Jak modelować złożony state jako maszynę stanów?

**Mechanizm:**
```
Maszyna stanów: skończona liczba STANÓW + przejścia między nimi
Eliminuje niemożliwe kombinacje (np. loading=true + data=[] + error="")
```

```tsx
// Złożony formularz jako maszyna stanów
type FormState =
  | { status: 'idle' }
  | { status: 'validating' }
  | { status: 'submitting'; data: FormData }
  | { status: 'success'; userId: string }
  | { status: 'error'; error: string; data: FormData }; // Zachowaj dane do retry

type FormAction =
  | { type: 'VALIDATE' }
  | { type: 'SUBMIT'; data: FormData }
  | { type: 'SUBMIT_SUCCESS'; userId: string }
  | { type: 'SUBMIT_ERROR'; error: string }
  | { type: 'RETRY' }
  | { type: 'RESET' };

function formReducer(state: FormState, action: FormAction): FormState {
  switch (action.type) {
    case 'VALIDATE':
      if (state.status !== 'idle') return state; // Ignoruj w złym stanie
      return { status: 'validating' };

    case 'SUBMIT':
      if (state.status !== 'validating') return state; // Tylko po walidacji
      return { status: 'submitting', data: action.data };

    case 'SUBMIT_SUCCESS':
      if (state.status !== 'submitting') return state;
      return { status: 'success', userId: action.userId };

    case 'SUBMIT_ERROR':
      if (state.status !== 'submitting') return state;
      return { status: 'error', error: action.error, data: state.data };

    case 'RETRY':
      if (state.status !== 'error') return state;
      return { status: 'submitting', data: state.data }; // Użyj poprzednich danych

    case 'RESET':
      return { status: 'idle' };

    default:
      return state;
  }
}

// Komponent korzystający z maszyny stanów
function UserForm() {
  const [state, dispatch] = useReducer(formReducer, { status: 'idle' });

  return (
    <div>
      {state.status === 'idle' && (
        <button onClick={() => dispatch({ type: 'VALIDATE' })}>
          Start
        </button>
      )}
      {state.status === 'submitting' && <Spinner />}
      {state.status === 'success' && (
        <p>Created user: {state.userId}</p>
      )}
      {state.status === 'error' && (
        <div>
          <p>Error: {state.error}</p>
          <button onClick={() => dispatch({ type: 'RETRY' })}>Retry</button>
        </div>
      )}
    </div>
  );
}
```

---

## 13. Co to jest "Lifting State Up" i kiedy to robić?

### Mechanizm
```
Sibling components NIE mogą bezpośrednio komunikować się ze sobą.
Rozwiązanie: przenieś state do ich wspólnego rodzica (najniższego wspólnego przodka).
Parent staje się "source of truth" i przekazuje state + setter jako props.
```

```tsx
// ❌ Problem: dwa sibling components chcą dzielić state
function TemperatureInput({ label }) {
  const [temp, setTemp] = useState(0); // Lokalny state — niewidoczny dla sibling
  return (
    <label>{label}: <input value={temp} onChange={e => setTemp(+e.target.value)} /></label>
  );
}

function App() {
  return (
    <>
      <TemperatureInput label="Celsius" />
      <TemperatureInput label="Fahrenheit" />
      {/* Jak zsynchronizować? Nie mogą "rozmawiać" bezpośrednio */}
    </>
  );
}

// ✅ Lifting state up
function App() {
  const [celsius, setCelsius] = useState(0);
  const fahrenheit = celsius * 9/5 + 32;

  return (
    <>
      <TemperatureInput
        label="Celsius"
        value={celsius}
        onChange={setCelsius}
      />
      <TemperatureInput
        label="Fahrenheit"
        value={fahrenheit}
        onChange={f => setCelsius((f - 32) * 5/9)}
      />
    </>
  );
}
```

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

## 🆕 14. Internacjonalizacja (i18n) — react-i18next (Uzupełnienie)

> **i18n jest pytany w kontekście enterprise apps. Warto znać podstawy react-i18next i umieć uzasadnić podejście.**

```tsx
// Konfiguracja — i18n.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import LanguageDetector from 'i18next-browser-languagedetector';

i18n
  .use(LanguageDetector)     // Wykrywa język z browser/localStorage/URL
  .use(initReactI18next)     // React binding
  .init({
    resources: {
      en: {
        translation: {
          'nav.home':        'Home',
          'nav.settings':    'Settings',
          'user.greeting':   'Hello, {{name}}!',       // Interpolacja
          'items.count':     '{{count}} item',          // Pluralization
          'items.count_other': '{{count}} items',       // Pluralization plural
        },
      },
      pl: {
        translation: {
          'nav.home':          'Strona główna',
          'nav.settings':      'Ustawienia',
          'user.greeting':     'Cześć, {{name}}!',
          'items.count':       '{{count}} element',
          'items.count_other': '{{count}} elementów',
        },
      },
    },
    lng: 'en',              // Język domyślny
    fallbackLng: 'en',      // Fallback gdy tłumaczenie brakuje
    interpolation: { escapeValue: false }, // React sam escape'uje
  });

export default i18n;

// Użycie w komponentach
import { useTranslation } from 'react-i18next';

function Navigation() {
  const { t, i18n } = useTranslation();

  return (
    <nav>
      <a href="/">{t('nav.home')}</a>
      <a href="/settings">{t('nav.settings')}</a>

      {/* Interpolacja */}
      <p>{t('user.greeting', { name: 'Alice' })}</p>

      {/* Pluralization — i18next wybiera wariant automatycznie */}
      <p>{t('items.count', { count: 5 })}</p>    {/* "5 items" */}
      <p>{t('items.count', { count: 1 })}</p>    {/* "1 item" */}

      {/* Zmiana języka */}
      <select
        value={i18n.language}
        onChange={e => i18n.changeLanguage(e.target.value)}
      >
        <option value="en">English</option>
        <option value="pl">Polski</option>
      </select>
    </nav>
  );
}

// Lazy loading tłumaczeń (dla dużych aplikacji)
import HttpBackend from 'i18next-http-backend';

i18n.use(HttpBackend).init({
  backend: {
    loadPath: '/locales/{{lng}}/{{ns}}.json', // Ładuje /locales/pl/translation.json
  },
  // Tłumaczenia ładują się asynchronicznie — wrap App w Suspense!
});

// Provider — wrapper w App
import { Suspense } from 'react';
function App() {
  return (
    <Suspense fallback="Loading translations...">
      <Router />
    </Suspense>
  );
}

// Typowanie kluczy tłumaczeń (TypeScript)
// i18next.d.ts — declaration merging
import 'i18next';
import type translation from './locales/en/translation.json';

declare module 'i18next' {
  interface CustomTypeOptions {
    resources: { translation: typeof translation };
    // t('nav.home') → TypeScript sprawdza czy klucz istnieje!
    // t('nav.TYPO') → ❌ Error TypeScript
  }
}
```

> **Mechanizm `t()` funkcji:** `useTranslation()` zwraca `t` — funkcja która przyjmuje klucz i opcjonalne parametry. i18next przeszukuje załadowane zasoby dla aktualnego języka → fallback jeśli nie znajdzie → wstawia interpolacje. `{{name}}` w stringu jest zastępowane wartością z obiektu opcji. Pluralizacja: i18next sprawdza `count` i wybiera wariant (`_one`, `_other`, `_zero`) wg reguł języka (angielski ma 2 formy, polski ma 4!).
>
> **Dlaczego `escapeValue: false`:** React już escape'uje wartości przez `{}` — podwójny escaping zepsułby znaki specjalne (&amp; zamiast &). i18next domyślnie escape'uje dla bezpieczeństwa w nie-React kontekstach.
>
> **i18n na rozmowie:** "Używamy react-i18next z lazy loading JSON plików tłumaczeń przez HTTP backend. Klucze są typowane — TypeScript wykrywa brakujące lub błędne klucze. Zmiany języka są natychmiastowe — komponent re-renderuje przez Context i18n. Dla formatowania dat/liczb używamy `Intl` API przeglądarki przez `i18n.format()`."

---

## 🆕 15. Next.js — Kluczowe Koncepty (Uzupełnienie)

> **Next.js jest de facto standardem dla React w enterprise. Na rozmowie często padają pytania o App Router vs Pages Router.**

```tsx
// App Router (Next.js 13+) — NOWE podejście
// Plik: app/users/[id]/page.tsx

// Server Component (domyślnie!) — renderuje się na serwerze
// Może być async, dostęp do DB, brak useState/useEffect
export default async function UserPage({ params }: { params: { id: string } }) {
  const user = await fetchUser(params.id); // Bezpośrednio! Bez API call z klienta

  return (
    <div>
      <h1>{user.name}</h1>
      <UserClientFeatures userId={user.id} /> {/* Client Component jako dziecko */}
    </div>
  );
}

// Metadane SEO — eksport z page.tsx
export async function generateMetadata({ params }: { params: { id: string } }) {
  const user = await fetchUser(params.id);
  return { title: `${user.name} — Profile` };
}

// Static params — dla Static Site Generation
export async function generateStaticParams() {
  const users = await fetchAllUsers();
  return users.map(u => ({ id: u.id })); // Pre-generuje /users/1, /users/2...
}

// 'use client' — Client Component (interaktywność, hooks)
'use client';
function UserClientFeatures({ userId }: { userId: string }) {
  const [isEditing, setIsEditing] = useState(false);
  // useState, useEffect, event handlers — tu możliwe
  return <button onClick={() => setIsEditing(true)}>Edit</button>;
}
```

```tsx
// Routing — konwencje plików (App Router)
// app/
//   layout.tsx       → RootLayout (wraps ALL pages)
//   page.tsx         → Home page (/)
//   loading.tsx      → Automatic Suspense fallback
//   error.tsx        → Error Boundary dla tej sekcji
//   not-found.tsx    → 404
//   users/
//     page.tsx       → /users
//     [id]/
//       page.tsx     → /users/:id
//   (auth)/          → Grupowanie tras (nie wpływa na URL!)
//     login/page.tsx → /login
//     register/page.tsx → /register

// layout.tsx — persystuje między nawigacjami (nie re-mountuje!)
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Navigation />  {/* Renderuje się raz, nie re-mountuje */}
        <main>{children}</main>
      </body>
    </html>
  );
}

// loading.tsx — automatyczny Suspense wrapper dla page.tsx
export default function Loading() {
  return <PageSkeleton />;
}
// Gdy page.tsx (Server Component) fetchuje dane → loading.tsx pojawia się automatycznie

// Route Handler — API endpoint (App Router)
// app/api/users/route.ts
import { NextResponse } from 'next/server';

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const users = await fetchUsers({ page: searchParams.get('page') });
  return NextResponse.json(users);
}

export async function POST(request: Request) {
  const body = await request.json();
  const user = await createUser(body);
  return NextResponse.json(user, { status: 201 });
}
```

> **App Router vs Pages Router:** Pages Router (`pages/` dir) — starsze API, `getServerSideProps`/`getStaticProps`, `_app.tsx`. App Router (`app/` dir) — Server Components domyślnie, pliki konwencjonalne (`layout`, `loading`, `error`), React Suspense native. App Router to przyszłość Next.js — wszystkie nowe projekty powinny go używać.
>
> **Dlaczego `layout.tsx` NIE re-mountuje:** W Pages Router nawigacja między stronami = pełny re-render `_app.tsx`. W App Router — `layout.tsx` jest shared segment, React zachowuje instancję. Nawigacja `/users` → `/users/1` → `layout.tsx` NIE jest re-montowany. Stan w layout (scroll, animacje) jest zachowany.
>
> **Server Components vs Client Components:** Pytanie kluczowe! "Domyślnie Server Component — zero JS bundle, async/await, DB access. Przełącz na `'use client'` tylko gdy: useState, useEffect, onClick, browser API. Minimalizuj Client Components — przesuwaj je jak najniżej w drzewie."

</div>

---

## SZYBKA ŚCIĄGA — Brakujące Tematy

```
useId          → stabilne ID dla a11y, SSR-safe, nie Math.random()
SyntheticEvent → wrapper nad natywnym eventem, delegacja na root
e.target       → element KTÓRY wywołał event
e.currentTarget → element Z handlerem
Controlled     → React state = source of truth, re-render co keystroke
Uncontrolled   → DOM = source of truth, ref do odczytu, 0 re-renderów
Hydration      → "ożywienie" SSR HTML przez React na kliencie
Mismatch       → różny render serwer vs klient → błąd/warning
Enum           → unikaj! as const + typeof ObjectName[keyof typeof ObjectName]
flushSync      → natychmiastowy render, blokuje browser — edge case
import type    → 0 runtime JS, circular safe, wymagany z verbatimModuleSyntax
strictNullChecks → bez tego TypeScript jest jak AnyScript
useInsertionEffect → dla CSS-in-JS libs, przed DOM mutations
cloneElement   → wstrzykuj props do children — anty-pattern, preferuj Context
Profiler       → Flame Graph + "Why did this render?" → zacznij optymalizację
State Machine  → useReducer z niemożliwymi kombinacjami wykluczonymi przez typy
Lifting state  → przenieś do najniższego wspólnego przodka
```

<span style="color: #9333ea; font-style: italic;">

```
i18n            → react-i18next; t('key', { name }); pluralizacja; lazy HTTP backend
                  TypeScript typing: CustomTypeOptions → kompilator sprawdza klucze
Next.js App Router → Server Components domyślnie; 'use client' dla interaktywności
                  layout.tsx nie re-mountuje; loading.tsx = auto Suspense
                  generateStaticParams → SSG; generateMetadata → SEO
                  Route Handler → app/api/route.ts zamiast pages/api
useActionState  → React 19; form action = async function; isPending; prevState
useFormStatus   → pending z parent <form>; bez prop-drillingu
```

</span>
