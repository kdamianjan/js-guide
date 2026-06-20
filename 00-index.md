# Kompletny Przewodnik Rekrutacyjny — Senior React Frontend Developer

> **Cel:** 100% poprawnych odpowiedzi na rozmowie technicznej (~1.5h) na stanowisko Senior Frontend React Developer

---

## Struktura Rozmowy (~1.5h)

```
0:00 – 0:15   Prezentacja — doświadczenie, projekty, stack
0:15 – 0:45   Pytania techniczne (React, TS, React Query, architektura)
0:45 – 1:15   Live coding / praca na przykładach kodu
1:15 – 1:30   Pytania do firmy, oczekiwania, Q&A
```

---

## Pliki Przewodnika — Priorytety

| # | Plik | Temat | Priorytet |
|---|------|-------|-----------|
| 1 | [01-react-core.md](01-react-core.md) | Hooks, rendering, performance, React 18 | ⭐⭐⭐⭐⭐ |
| 2 | [02-typescript.md](02-typescript.md) | Typy, generyki, utility types, wzorce | ⭐⭐⭐⭐ |
| 3 | [03-react-query.md](03-react-query.md) | useQuery, mutations, cache, optymistyczne update'y | ⭐⭐⭐⭐⭐ |
| 4 | [04-react-router-rhf.md](04-react-router-rhf.md) | React Router v6, React Hook Form | ⭐⭐⭐ |
| 5 | [05-testing.md](05-testing.md) | Testing Library, Vitest, E2E | ⭐⭐⭐⭐ |
| 6 | [06-styling-narzedzia.md](06-styling-narzedzia.md) | Styled Components, Webpack, Vite, Storybook | ⭐⭐⭐ |
| 7 | [07-architektura-wzorce.md](07-architektura-wzorce.md) | Wzorce, architektura, TBD, soft skills | ⭐⭐⭐⭐ |
| 8 | [08-live-coding.md](08-live-coding.md) | 5 ćwiczeń, "co zwróci", "co poprawić", 20 flash cards | ⭐⭐⭐⭐⭐ |
| 9 | [09-react-advanced.md](09-react-advanced.md) | Render/Commit fazy, Fiber, forwardRef, Portals, Memory Leaks, Suspense, React 19 | ⭐⭐⭐⭐⭐ |
| 10 | [10-typescript-advanced.md](10-typescript-advanced.md) | satisfies, as const, overloads, variance, type puzzles, implementacja utility types | ⭐⭐⭐⭐ |
| 11 | [11-live-coding-extra.md](11-live-coding-extra.md) | 10 ćwiczeń (virtual list, wizard, notification, tree) + type challenges | ⭐⭐⭐⭐⭐ |
| 12 | [12-mechanizmy-dlaczego.md](12-mechanizmy-dlaczego.md) | **"DLACZEGO"** — mechanizm + kontekst + konsekwencja dla 20 kluczowych konceptów | ⭐⭐⭐⭐⭐ |
| 13 | [13-brakujace-tematy.md](13-brakujace-tematy.md) | useId, Event System, Hydration, Enums, flushSync, tsconfig, State Machines | ⭐⭐⭐⭐ |
| 14 | [14-live-coding-hard.md](14-live-coding-hard.md) | Undo/Redo, Auth flow, Drag&Drop, Autocomplete, IntersectionObserver + hardkorowe "co zwróci" | ⭐⭐⭐⭐⭐ |
| 15 | [15-solid-hoc-render-props.md](15-solid-hoc-render-props.md) | SOLID w React (wszystkie 5 zasad), HOC z TypeScript generics, Render Props, useDebugValue | ⭐⭐⭐⭐ |
| 16 | [16-typescript-pro.md](16-typescript-pro.md) | Branded Types, const type params (TS 5.0), asserts, Recursive Types, Variadic Tuples, using (TS 5.2) | ⭐⭐⭐⭐ |
| 17 | [17-cwiczenia-combo.md](17-cwiczenia-combo.md) | 8 ćwiczeń combo (Shopping Cart, File Upload, Batch Ops, CRUD, Data Table, Theme, Keyboard Shortcuts) | ⭐⭐⭐⭐⭐ |
| 18 | [18-performance-webvitals.md](18-performance-webvitals.md) | LCP/INP/CLS/TTFB, web-vitals library, Bundle Analysis, Windowing, checklista performance | ⭐⭐⭐⭐ |
| 19 | [19-rozmowa-senior.md](19-rozmowa-senior.md) | Soft skills: STAR, 30 Q&A, decyzje techniczne, failure, onboarding, pytania do firmy, błędy | ⭐⭐⭐⭐⭐ |
| 21 | [21-czysty-javascript.md](21-czysty-javascript.md) | **CZYSTY JAVASCRIPT** — Event Loop, Closures, this, Prototypy, Promises, async/await pułapki, Generatory, WeakMap, Proxy, Coercion, nowe ES2020-2024, 20 pytań "Co zwróci?" + 🆕 arguments/rest, Symbol.toPrimitive/hasInstance, defineProperty, Reflect, AbortController, tagged templates, Map vs Object, Set ops, eval/with, freeze/seal, TCO, BigInt, new.target, import.meta, IIFE | ⭐⭐⭐⭐⭐ |
| 22 | [22-js-cwiczenia.md](22-js-cwiczenia.md) | 🆕 **JS LIVE CODING — IMPLEMENTACJE OD ZERA** — Promise.all, EventEmitter, curry, pipe/compose, deepClone, LRU Cache, Priority Queue, flattenObject, Fibonacci memo, Observable, groupBy, throttle (leading/trailing), deepEqual, flatten | ⭐⭐⭐⭐⭐ |

---

## TOP 20 Najbardziej Pewnych Pytań

### React
1. Kiedy komponent się re-renderuje? Jak temu zapobiec?
2. Różnica między `useMemo` a `useCallback` — kiedy którego używasz?
3. Co to jest stale closure? Pokaż przykład.
4. Jak działa `useEffect` — cleanup, deps array, pułapki.
5. Kiedy `useReducer` zamiast `useState`?
6. Co to jest React reconciliation i jak działają klucze (keys)?
7. React 18 — `useTransition`, `useDeferredValue`, automatic batching.

### TypeScript
8. `interface` vs `type` — różnice i kiedy co stosować?
9. Jak napisać generyczny komponent w React?
10. Utility types — `Partial`, `Pick`, `Omit`, `ReturnType`, `Extract`.
11. Co to są discriminated unions? Pokaż przykład.

### React Query
12. Co to jest `staleTime` vs `gcTime` (dawniej `cacheTime`)?
13. Jak działa optimistic update w `useMutation`?
14. Jak invalidujesz powiązane queries po mutacji?
15. Jak obsługujesz zależne queries (dependent queries)?

### Architektura/Process
16. Co to jest Trunk-Based Development? Jak to wpływa na pracę?
17. Jak zaprojektowałbyś architekturę folderów dla dużej aplikacji React?
18. Kiedy używasz Context API, kiedy zewnętrzny state manager?
19. Jak piszesz testy dla komponentów z React Query?
20. Co to jest Continuous Delivery i jak to implementujesz na frontendzie?

---

## Złote Zasady na Rozmowie

```
✅ MYŚL NA GŁOS — rekruter ocenia proces, nie tylko wynik
✅ PYTAJ O KONTEKST — "Jakie są wymagania wydajnościowe?"
✅ WSKAZUJ KOMPROMISY — każde rozwiązanie ma wady
✅ PODAWAJ PRZYKŁADY — "W poprzednim projekcie rozwiązałem to tak..."
✅ "NIE WIEM, ALE..." — pokaż jak szukasz wiedzy i myślisz
✅ BIZNES FIRST — zanim zaimplementujesz, zapytaj o cel
```

---

## Plan Nauki — Intensywny (10 dni)

| Dzień | Temat | Pliki | Czas |
|-------|-------|-------|------|
| 1 | React Core + DLACZEGO | 01, 12 | 3h |
| 2 | TypeScript (podstawy + zaawansowany) | 02, 10 | 3h |
| 3 | React Query — cały | 03 | 3h |
| 4 | Testing Library + Vitest + MSW | 05 | 2h |
| 5 | Architektura + SOLID + HOC + wzorce | 07, 15 | 3h |
| 6 | React Router, RHF, Styled Components, Storybook | 04, 06 | 2h |
| 7 | React Advanced + brakujące tematy | 09, 13 | 3h |
| 8 | TypeScript Pro + Performance + Web Vitals | 16, 18 | 2h |
| 9 | Live coding — podstawowe ćwiczenia | 08, 11 | 3h |
| 10 | Live coding — hard + combo + soft skills | 14, 17, 19 | 3h |
| +1 | Czysty JavaScript — uzupełnienie/weryfikacja | 21 | 2h |
| +2 | JS implementacje od zera (Promise.all, curry, LRU, throttle...) | 22 | 2h |

---

## Pytania DO firmy (na koniec)

Przygotuj minimum 3 pytania — to pokazuje zaangażowanie:

```
1. "Jak wygląda wasz proces code review?"
2. "Jak zarządzacie state'em globalnym w projekcie?"
3. "Jak wygląda wasz pipeline CI/CD dla frontnendu?"
4. "Jakie są największe wyzwania techniczne w projekcie?"
5. "Jak wygląda trunk-based development u Was w praktyce?"
```

> Pełna lista pytań, STAR patterns i soft skills → **[19-rozmowa-senior.md](19-rozmowa-senior.md)**

---

## Kompletność Przewodnika

```
React Core + Hooks + Rendering + Fiber    ✅ (01, 09, 12, 13)
TypeScript — podstawy + zaawansowane      ✅ (02, 10, 16)
React Query v5 — pełne API               ✅ (03)
React Router v6 + React Hook Form        ✅ (04)
Testing (TL + Vitest + MSW + Selenium)   ✅ (05)
Styled Components + Webpack + Vite       ✅ (06)
Storybook CSF3                           ✅ (06)
Architektura + folder structure          ✅ (07)
SOLID w React + HOC + Render Props       ✅ (15)
Wzorce (Compound, Container, State Mgmt) ✅ (07, 15)
Trunk-Based Development + CD             ✅ (07)
Performance + Web Vitals + Windowing     ✅ (18)
Memory Leaks (5 typów + detekcja)        ✅ (09)
React 19 (use, Server Components, useOptimistic) ✅ (09)
Live coding: 30+ ćwiczeń praktycznych   ✅ (08, 11, 14, 17)
"Co zwróci?" pułapki (15+ przykładów)   ✅ (08, 09, 14)
Soft skills + STAR + decyzje techniczne  ✅ (19)
Pytania do firmy                         ✅ (19)
Czysty JavaScript — Event Loop, Closures, Prototypy, Promises, ES2020-2024  ✅🆕 (21)
```

<span style="color: #9333ea; font-style: italic;">

```
— UZUPEŁNIENIA DODANE PRZEZ ANALIZĘ —

Playwright E2E + Cypress (vs Selenium)   ✅🆕 (05) — aktualny standard branżowy
jest-axe — accessibility testing         ✅🆕 (05) — WCAG 2.1 AA automated checks
Tailwind CSS + shadcn/ui + CVA           ✅🆕 (06) — najpopularniejszy styling 2024+
Zustand — pełna implementacja store      ✅🆕 (07) — persist middleware, selektory
Security: XSS, CSRF, CSP, HttpOnly       ✅🆕 (07) — obowiązkowy temat senior level
React 19 useActionState + useFormStatus  ✅🆕 (09) — form actions, Server Actions
initialData vs placeholderData           ✅🆕 (03) — mylone na rozmowach
i18n — react-i18next + TypeScript typing ✅🆕 (13) — enterprise apps
Next.js App Router basics                ✅🆕 (13) — de facto standard framework
Czysty JavaScript — cały plik 21        ✅🆕 (21) — Event Loop, Closures, this, Prototypy, Promises, async/await, Generatory, WeakMap, Proxy, Coercion, ES2020-2024, 20 pytań "Co zwróci?"

— UZUPEŁNIENIA VI.2026 (drugie przejście) —

JS rdzeń: arguments/rest, Symbol.toPrimitive/   ✅🆕 (21) — sekcje 20-42, każda z MECHANIZMEM
  hasInstance, defineProperty/descriptors, Reflect,
  AbortController, tagged templates, Map vs Object,
  Set ops, scope vs closure, eval/with, freeze/seal,
  TCO, microtask/rAF, this w class, for...of/in/forEach,
  ??=, destr. params, JSON reviver/replacer, BigInt,
  new.target, import.meta, IIFE
JS mechanizmy "DLACZEGO" (5 nowych)             ✅🆕 (12) — 0.1+0.2≠0.3 (IEEE754), typeof null,
                                                            []+[], NaN!==NaN, parseInt('08')
JS implementacje od zera (14 algorytmów)        ✅🆕 (22) — Promise.all, EventEmitter, curry,
                                                            pipe/compose, deepClone, LRU, PriorityQueue,
                                                            flattenObject, Fibonacci memo, Observable,
                                                            groupBy, throttle, deepEqual, flatten
```

</span>
