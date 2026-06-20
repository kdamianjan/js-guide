# Testing — Testing Library, Vitest, E2E

> "Testuj zachowanie, nie implementację" — główna zasada RTL
>
> Format: odpowiedź → **MECHANIZM** (dlaczego ta zasada istnieje i jak działa pod spodem).

---

## 1. FILOZOFIA Testing Library

### Co testować?

```
✅ Testuj TO co widzi użytkownik:
  - Tekst na ekranie
  - Interakcje (klik, wpisanie, submit)
  - Wyniki asynchroniczne
  - Role ARIA (button, heading, form)

❌ NIE testuj:
  - State komponentu (count, isOpen)
  - Nazwy funkcji wewnętrznych
  - Props przekazywane do child components
  - Implementacji CSS (klasy, style)
```

> **Mechanizm "testuj zachowanie":** Testy sprawdzają KONTRAKT komponentu z zewnętrznym światem, nie implementację. Gdy refaktoryzujesz (np. zmienisz useState na useReducer), testy NIE powinny się zepsuć — zachowanie się nie zmieniło. Gdy zmieniasz zachowanie (nowy error message), test POWINIEN się zepsuć — to właśnie wykrywasz.
>
> **Dlaczego nie testować state:** `component.state.isOpen === true` to test implementacji. Jutro możesz zmienić nazwę na `expanded` i test się psuje, mimo że dla użytkownika nic się nie zmieniło. Zamiast tego: `expect(screen.getByRole('dialog')).toBeInTheDocument()` — testujesz że dialog jest widoczny (zachowanie), nie jak to jest zaimplementowane.

---

### Priority Queries — od najlepszej do najgorszej

```
1. getByRole        ← NAJLEPSZA (accessibility-first, jak user AT widzi)
2. getByLabelText   ← formularze (label → input powiązanie)
3. getByPlaceholderText ← gorzej, placeholder nie jest dobry label
4. getByText        ← zawartość tekstowa (widoczny tekst)
5. getByDisplayValue ← wartość input/select
6. getByAltText     ← obrazki (alt text)
7. getByTitle       ← title attribute
8. getByTestId      ← OSTATECZNOŚĆ (data-testid)
```

> **Mechanizm priorytetu queries:** `getByRole` wyszukuje przez ARIA roles — tak jak czytniki ekranowe (screen readers) i assistive technology. Jeśli Twój test używa `getByRole('button', { name: 'Submit' })` i przechodzi, masz gwarancję że komponent jest ACCESSIBLE. To "podwójna wartość" — testujesz funkcjonalność I dostępność.
>
> **Dlaczego getByTestId to ostateczność:** `data-testid` to atrybut który ma znaczenie TYLKO w testach. Nie ma wartości dla użytkownika ani dla dostępności. Gdy używasz `getByTestId`, Twój test jest silnie sprzężony z implementacją — przesunięcie elementu lub zmiana struktury HTML psuje test, chociaż zachowanie jest identyczne.
>
> **Dlaczego getByRole → button, { name }:** Role 'button' to semantyczna rola HTML. `{ name: /submit/i }` to "accessible name" — tekst który czytnik ekranowy ogłasza. Razem: "znajdź przycisk który ma nazwę Submit". To jest dokładnie to co robi użytkownik — szuka przycisku po jego etykiecie.

---

## 2. getBy vs queryBy vs findBy

```tsx
// getBy* — rzuca błąd jeśli element NIE istnieje lub jest ich więcej niż 1
// Użyj gdy: element MUSI być na stronie
const button = screen.getByRole('button', { name: /submit/i });

// queryBy* — zwraca null jeśli nie istnieje (nie rzuca błędu)
// Użyj gdy: sprawdzasz że element NIE istnieje
expect(screen.queryByText('Error message')).not.toBeInTheDocument();

// findBy* — ASYNCHRONICZNE (zwraca Promise, czeka na element)
// Użyj gdy: element pojawia się po async operacji (fetch, timer)
const userList = await screen.findByRole('list');

// getAllBy*, queryAllBy*, findAllBy* — wiele elementów
const buttons = screen.getAllByRole('button'); // tablica
```

> **Mechanizm findBy:** `findBy` to sugar syntax dla `waitFor(() => getBy(...))`. Polling co 50ms, max 1000ms (configurowalny). Gdy element pojawi się w DOM — resolve Promise. Gdy timeout minie — reject z czytelnym komunikatem co było szukane.
>
> **Dlaczego queryBy dla "not exists" a nie getBy:** `getBy` rzuca błąd gdy element nie istnieje — to błąd testu, nie asercja. `queryByText('Error') === null` to świadome sprawdzenie że error nie ma. `not.toBeInTheDocument()` działa na `null` (queryBy zwraca null), ale rzuciłoby na `undefined` (błąd).

---

## 3. Podstawowy Test

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';

describe('LoginForm', () => {
  it('calls onSubmit with email and password', async () => {
    const user = userEvent.setup(); // Setup PRZED render!
    const handleSubmit = vi.fn();

    render(<LoginForm onSubmit={handleSubmit} />);

    // Znajdź elementy przez labelText — testuje powiązanie label↔input
    const emailInput = screen.getByLabelText(/email/i);
    const passwordInput = screen.getByLabelText(/password/i);
    const submitButton = screen.getByRole('button', { name: /login/i });

    // Symuluj interakcje
    await user.type(emailInput, 'alice@example.com');
    await user.type(passwordInput, 'password123');
    await user.click(submitButton);

    // Sprawdź wynik
    expect(handleSubmit).toHaveBeenCalledOnce();
    expect(handleSubmit).toHaveBeenCalledWith({
      email: 'alice@example.com',
      password: 'password123',
    });
  });
});
```

> **Mechanizm `userEvent.setup()`:** Tworzy "environment" który śledzi stan klawiatury, myszy, focus między interakcjami. Musi być wywołane PRZED render — inicjalizuje event handlers. `user.type()` symuluje KAŻDE naciśnięcie klawisza osobno — focus, keydown, keypress, input event, keyup — dokładnie jak prawdziwy user. Pozwala testować onKeyDown handlers, debounce, masking.
>
> **Dlaczego `vi.fn()` zamiast własnej implementacji:** `vi.fn()` to "spy" — pusta funkcja która śledzi wywołania. `toHaveBeenCalledWith` sprawdza ARGUMENTY wywołania. Testujesz że kontrakt między komponentem a rodzicem (callback z danymi formularza) jest spełniony — nie implementację formularza.
>
> **Mechanizm `getByLabelText(/email/i)`:** RTL szuka elementu `<label>` z tekstem pasującym do regex, potem szuka `<input>` powiązanego przez `for`/`id` lub przez owinięcie w label. Jeśli ta asercja przechodzi — wiesz że label i input są poprawnie powiązane (a to jest wymóg accessibility).

---

## 4. userEvent vs fireEvent

```tsx
// userEvent — PREFEROWANE — symuluje prawdziwe zachowanie użytkownika
const user = userEvent.setup();
await user.type(input, 'hello'); // Osobne zdarzenia: h, e, l, l, o (keydown+keypress+input+keyup każde)
await user.click(button);        // mouseenter, mouseover, mousedown, mouseup, click, focus...
await user.clear(input);         // Selectuje wszystko + Delete
await user.selectOptions(select, 'option-value');
await user.keyboard('{Enter}');
await user.tab(); // Tab + focus na następny element

// fireEvent — niskopoziomowe, POJEDYNCZE zdarzenia DOM
fireEvent.change(input, { target: { value: 'hello' } }); // Tylko jeden event
fireEvent.submit(form);
```

> **Mechanizm różnicy:** `fireEvent.change()` dispatchuje JEDEN synthetic event — wystarczy do prostego onChange handlera, ale nie symuluje real user experience. `userEvent.type('hello')` wywołuje sekwencję 5 liter × (keydown + keypress + input + keyup) = ~20 eventów. Jeśli masz handler na `onKeyDown` który blokuje niektóre znaki — `userEvent` to złapie, `fireEvent.change` nie.
>
> **Kiedy fireEvent jest OK:** Gdy testujesz konkretny event handler który TYLKO nasłuchuje na jeden event. Np. `fireEvent.submit(form)` gdy chcesz przetestować tylko submit logikę, nie wypełnianie pól. Czasem usevent jest zbyt powolny dla dużej liczby testów — fireEvent jest znacznie szybszy.

---

## 5. Async Testing

```tsx
// waitFor — pooling aż asercja przejdzie (lub timeout)
it('shows user after loading', async () => {
  render(<UserProfile userId="1" />);

  expect(screen.getByRole('progressbar')).toBeInTheDocument(); // loading state natychmiast

  await waitFor(() => {
    expect(screen.getByText('Alice Johnson')).toBeInTheDocument();
  });
});

// waitForElementToBeRemoved — czekaj aż element zniknie z DOM
it('removes loading spinner', async () => {
  render(<UserProfile userId="1" />);

  await waitForElementToBeRemoved(() => screen.queryByRole('progressbar'));
  // spinner zniknął → fetch się skończył → dane są

  expect(screen.getByText('Alice Johnson')).toBeInTheDocument();
});

// findBy* — najczystsze podejście dla async (sugar dla waitFor + getBy)
it('shows users', async () => {
  render(<UserList />);
  const items = await screen.findAllByRole('listitem');
  expect(items).toHaveLength(3);
});
```

> **Mechanizm waitFor:** Uruchamia callback co 50ms (domyślnie), czeka aż przejdzie bez rzucenia błędu. Max czas: 1000ms. Jeśli asercja rzuci po upływie timeoutu — test nie przechodzi z ostatnim błędem asercji (nie "timeout exceeded"). To sprawia że komunikaty błędów są czytelne.
>
> **Mechanizm waitForElementToBeRemoved:** Czytelniejszy intent — "czekam AŻ ZNIKNIE" vs "czekam AŻ POJAWI SIĘ". Pod spodem: robi zdjęcie elementu przed, potem polling aż go nie ma. Bardzo przydatne dla loading states — czekasz na zniknięcie spinnera zamiast pojawienia się danych.
>
> **Dlaczego async testing jest trudne:** React aktualizuje DOM asynchronicznie (batching, concurrent mode). Jeśli sprawdzisz DOM natychmiast po click/submit, możesz dostać stan sprzed aktualizacji. `waitFor`/`findBy` uwzględniają to — pozwalają React przetworzyć update zanim zrobisz asercję. Błąd "act() warning" = brakuje async handling w teście.

---

## 6. Custom Render — Providers

```tsx
// test-utils.tsx — wrapper z wszystkimi providerami
import { render, RenderOptions } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { MemoryRouter } from 'react-router-dom';
import { ThemeProvider } from 'styled-components';

function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        retry: false,       // Brak retry — natychmiastowy błąd
        gcTime: Infinity,   // Nie czyść cache podczas testu
      },
    },
  });
}

interface CustomRenderOptions extends Omit<RenderOptions, 'wrapper'> {
  initialRoute?: string;
  queryClient?: QueryClient;
}

function customRender(
  ui: React.ReactElement,
  {
    initialRoute = '/',
    queryClient = createTestQueryClient(),
    ...renderOptions
  }: CustomRenderOptions = {}
) {
  function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        <MemoryRouter initialEntries={[initialRoute]}>
          <ThemeProvider theme={theme}>
            {children}
          </ThemeProvider>
        </MemoryRouter>
      </QueryClientProvider>
    );
  }

  return { ...render(ui, { wrapper: Wrapper, ...renderOptions }), queryClient };
}

// Re-eksportuj wszystko — importujesz z test-utils zamiast @testing-library/react
export * from '@testing-library/react';
export { customRender as render };
```

> **Mechanizm `wrapper` option:** `render(ui, { wrapper: Wrapper })` opakowuje `ui` w `<Wrapper>` przed renderowaniem. Pozwala na dostęp do Context, Router, QueryClient wewnątrz komponentu. Bez wrappera: `useQuery()` rzuci błąd "No QueryClient set".
>
> **Dlaczego MemoryRouter zamiast BrowserRouter:** BrowserRouter używa prawdziwego `window.history` — niedostępnego w jsdom (Node.js). MemoryRouter trzyma historię w pamięci — bezpieczny w testach, izolowany między testami. `initialEntries=['/users/1']` pozwala testować komponenty które odczytują URL params.
>
> **Dlaczego nowy QueryClient per test:** Gdybyś reużywał tego samego QueryClient między testami, dane z `test A` byłyby w cache dla `test B`. Nowy QueryClient = czysty stan. Dobrze to widać w `createTestQueryClient()` — wywołujesz funkcję, nie reużywasz instancji.
>
> **`export * from '@testing-library/react'`:** Gdy importujesz `{ render, screen, waitFor }` z `./test-utils`, dostajesz SWÓJ `render` (z providerami) PLUS wszystkie inne eksporty z RTL (screen, waitFor, fireEvent). Nie musisz mieszać importów z dwóch miejsc.

---

## 7. Testowanie z React Query + MSW

```tsx
// handlers.ts — MSW v2 handlers
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/users', () => {
    return HttpResponse.json([
      { id: '1', name: 'Alice', email: 'alice@example.com' },
      { id: '2', name: 'Bob', email: 'bob@example.com' },
    ]);
  }),

  http.post('/api/users', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: '3', ...body }, { status: 201 });
  }),

  http.delete('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id });
  }),
];

// setup.ts
import { setupServer } from 'msw/node';
export const server = setupServer(...handlers);

// vitest.setup.ts
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers()); // usuwa per-test overrides
afterAll(() => server.close());
```

> **Mechanizm MSW:** MSW v2 przechwytuje requesty na poziomie Node.js (przez `@msw/node` który monkeypatches globalny `fetch`/XMLHttpRequest). Twój kod wywołuje prawdziwe `fetch('/api/users')` — MSW go przechwytuje ZANIM dotrze do sieci i zwraca mock response. Różnica od `vi.mock`: nie mocujesz IMPLEMENTACJI (np. axios), mocujesz SIEĆ. Twoja implementacja fetching jest prawdziwa, tylko serwer jest mock.
>
> **Dlaczego `onUnhandledRequest: 'error'`:** Jeśli komponent robi request do URL który nie ma handlera, test FAILUJE z czytelnym błędem. Bez tego: request "cichnie" (MSW go ignoruje) i test przechodzi z pustymi danymi — trudne do debugowania.
>
> **Mechanizm `server.use()` inside test:** Nadpisuje handler TYLKO dla tego testu. `afterEach(() => server.resetHandlers())` usuwa te override po teście. Pozwala testować error state bez modyfikowania globalnych handlerów.

```tsx
describe('UserList', () => {
  it('displays users from API', async () => {
    render(<UserList />);
    // findAllByRole czeka aż fetch się skończy i lista się wyrenderuje
    const users = await screen.findAllByRole('listitem');
    expect(users).toHaveLength(2);
  });

  it('shows error state on API failure', async () => {
    server.use(
      http.get('/api/users', () => new HttpResponse(null, { status: 500 }))
    );

    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByRole('alert')).toBeInTheDocument();
    });
  });

  it('deletes user on button click', async () => {
    const user = userEvent.setup();
    render(<UserList />);

    await screen.findAllByRole('listitem'); // Czekaj na załadowanie

    const deleteButton = screen.getAllByRole('button', { name: /delete/i })[0];
    await user.click(deleteButton);

    await waitFor(() => {
      expect(screen.queryByText('Alice')).not.toBeInTheDocument();
    });
  });
});
```

> **Mechanizm delete testu:** `findAllByRole('listitem')` — czekamy na załadowanie listy (async). Klikamy delete. `waitFor` — czekamy na re-render po mutacji (React Query invaliduje i refetchuje). `queryByText('Alice') === null` — Alice zniknęła. Ten test weryfikuje pełen flow: UI → mutation → cache invalidation → re-render.

---

## 8. Testowanie Custom Hooks

```tsx
import { renderHook, act } from '@testing-library/react';

describe('useCounter', () => {
  it('initializes with 0', () => {
    const { result } = renderHook(() => useCounter());
    expect(result.current.count).toBe(0);
  });

  it('increments count', () => {
    const { result } = renderHook(() => useCounter());

    act(() => {
      result.current.increment(); // state update wewnątrz act
      result.current.increment();
    });

    expect(result.current.count).toBe(2);
  });
});
```

> **Mechanizm renderHook:** RTL renderuje komponent "wrapper" który wywołuje Twój hook i eksponuje wynik przez `result.current`. Przy każdym re-renderze hooka, `result.current` się aktualizuje. To pozwala testować hooks w izolacji bez pisania komponentu testowego.
>
> **Dlaczego `act()` przy state updates w hookach:** React wymaga że wszystkie aktualizacje stanu (które triggerują re-render) są opakowane w `act()`. Bez `act()`: React wyda ostrzeżenie że update nastąpił poza "aktem", `result.current` może nie być zsynchronizowane. `act(() => { ... })` mówi React "to jest intentional update, poczekaj na re-render przed kontynuowaniem".
>
> **Hook z React Query:** Wymaga wrappera z `QueryClientProvider`. `renderHook(hook, { wrapper })` — identycznie jak customRender, ale dla hooków.

---

## 9. Vitest — Konfiguracja i Specyfika

```tsx
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',         // Symuluje DOM przeglądarki w Node.js
    globals: true,                // describe, it, expect bez importów (jak Jest)
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      provider: 'v8',             // Native V8 coverage (szybki)
      reporter: ['text', 'html'],
      exclude: ['node_modules', 'src/test'],
    },
  },
});
```

> **Mechanizm jsdom:** Jsdom to implementacja DOM API w czystym JavaScript (Node.js). Symuluje `document`, `window`, `HTMLElement`, CSS, zdarzenia — bez prawdziwej przeglądarki. Testujesz 10x szybciej niż z Selenium bo nie uruchamiasz Chromium. Ograniczenie: brak prawdziwego layoutu (getBoundingClientRect zwraca zera), brak animacji CSS.
>
> **Vitest vs Jest:** Vitest używa tego samego formatu (describe/it/expect) co Jest — migracja jest łatwa. Kluczowa różnica: Vitest używa Vite jako bundlera — przepuszcza kod przez te same transformacje co runtime. Wynik: nie musisz konfigurować osobnych babel transforms dla TS. Jest szybszy przy dużej liczbie testów (ESM native).

```tsx
// Najważniejsze Vitest API
const mockFn = vi.fn();                                    // mock bez implementacji
const mockFn = vi.fn().mockReturnValue(42);               // zawsze zwraca 42
const mockFn = vi.fn().mockResolvedValue({ data: 'ok' }); // async — resolve z danymi
const mockFn = vi.fn().mockRejectedValue(new Error('!')); // async — reject

vi.spyOn(console, 'error').mockImplementation(() => {});  // wycisz console.error w testach

vi.mock('./api', () => ({
  fetchUsers: vi.fn().mockResolvedValue([{ id: '1', name: 'Alice' }]),
}));

vi.useFakeTimers();           // zastąp setTimeout/setInterval fake'ami
vi.advanceTimersByTime(1000); // przesuń czas o 1s (triggeruje timeouty)
vi.useRealTimers();           // przywróć prawdziwe timery
```

> **Mechanizm vi.mock:** Interceptuje import `'./api'` i zastępuje go mock implementacją. Hoisting — Vitest przesuwa `vi.mock()` na góę pliku przed importami (bo importy są statyczne). Jeśli mockujesz moduł, wszystkie wywołania w CAŁYM teście używają mocka.
>
> **Mechanizm fake timers:** `vi.useFakeTimers()` zastępuje globalny `setTimeout`, `setInterval`, `Date` fake'ami. Bez fake timerów: test `useDebounce` z delay 300ms czekałby prawdziwe 300ms. Z fake timerami: `vi.advanceTimersByTime(300)` triggeruje debounce natychmiast. Testy są deterministyczne i szybkie.

---

## 10. E2E z Selenium — Podstawy

```javascript
// Selenium WebDriver — lokatory i interakcje
driver.findElement(By.id('username'));
driver.findElement(By.cssSelector('[data-testid="submit-btn"]'));
driver.findElement(By.xpath('//button[contains(text(), "Submit")]'));

await element.click();
await element.sendKeys('hello@example.com');
await element.clear();

// Czekanie — KLUCZOWE w E2E bo sieć i animacje są async
const wait = new WebDriverWait(driver, Duration.ofSeconds(10));
await wait.until(ExpectedConditions.elementIsVisible(element));
await wait.until(ExpectedConditions.urlContains('/dashboard'));

// Page Object Pattern — organizacja testów E2E
class LoginPage {
  async fillEmail(email) {
    await driver.findElement(By.id('email')).sendKeys(email);
  }
  async fillPassword(password) {
    await driver.findElement(By.id('password')).sendKeys(password);
  }
  async submit() {
    await driver.findElement(By.css('[type=submit]')).click();
  }
}
```

> **Mechanizm E2E vs Unit/Integration:** Selenium uruchamia prawdziwą przeglądarkę (Chrome, Firefox) z prawdziwym serwerem i prawdziwą bazą danych. Testujesz CAŁY system end-to-end. Koszt: wolne (sekundy na test vs milisekundy), niestabilne (flaky tests — timing issues, sieć), drogie w utrzymaniu. Używaj E2E tylko dla KRYTYCZNYCH user flows: login, checkout, signup. Wszystko inne — unit + integration.
>
> **Dlaczego ExplicitWaits zamiast sleep:** `sleep(2000)` czeka 2s zawsze — za długo gdy szybko, za krótko gdy wolno. `wait.until(elementIsVisible)` czeka dokładnie tyle ile trzeba (max timeout). Flaky tests z E2E często wynikają z użycia sleep zamiast explicit waits.
>
> **Page Object Pattern:** Enkapsulacja selektorów i akcji w klasie. Gdy zmieni się `id='email'` na `data-testid='email-input'`, zmieniasz w jednym miejscu (LoginPage), nie w 10 testach. Czytelność: `loginPage.submit()` vs `driver.findElement(By.css('[type=submit]')).click()`.

---

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

## 🆕 11. Playwright — Nowoczesne E2E (Uzupełnienie)

> **Playwright to aktualny standard branżowy dla E2E. Selenium jest przestarzały — większość senior-level ról pyta o Playwright lub Cypress.**

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,          // Testy równolegle (szybsze niż Selenium)
  retries: process.env.CI ? 2 : 0, // Retry tylko na CI
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',   // Nagrywaj trace przy retry → łatwy debug
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox',  use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit',   use: { ...devices['Desktop Safari'] } },
    { name: 'mobile',   use: { ...devices['iPhone 14'] } },
  ],
});

// e2e/login.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Login flow', () => {
  test('user can log in and see dashboard', async ({ page }) => {
    await page.goto('/login');

    // Lokatory — podobnie jak RTL ale na prawdziwym DOM
    await page.getByLabel('Email').fill('user@example.com');
    await page.getByLabel('Password').fill('password123');
    await page.getByRole('button', { name: 'Login' }).click();

    // Automatyczne czekanie na nawigację
    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
  });

  test('shows error on invalid credentials', async ({ page }) => {
    await page.goto('/login');

    await page.getByLabel('Email').fill('wrong@example.com');
    await page.getByLabel('Password').fill('wrongpassword');
    await page.getByRole('button', { name: 'Login' }).click();

    // Czeka automatycznie aż element będzie widoczny (max timeout z config)
    await expect(page.getByRole('alert')).toContainText('Invalid credentials');
  });

  test('intercept API — mock network', async ({ page }) => {
    // Playwright może mockować requesty jak MSW
    await page.route('/api/auth/login', async route => {
      await route.fulfill({
        status: 401,
        contentType: 'application/json',
        body: JSON.stringify({ error: 'Unauthorized' }),
      });
    });

    await page.goto('/login');
    await page.getByLabel('Email').fill('user@example.com');
    await page.getByLabel('Password').fill('wrong');
    await page.getByRole('button', { name: 'Login' }).click();

    await expect(page.getByRole('alert')).toBeVisible();
  });
});
```

> **Mechanizm Playwright vs Selenium:** Playwright komunikuje się z przeglądarką przez **Chrome DevTools Protocol (CDP)** lub **WebDriver BiDi** — natywne protokoły, nie wrapper jak Selenium WebDriver. Rezultat: szybsze wykonanie, stabilniejsze testy (brak "flaky" timing issues), wbudowane `auto-wait` (Playwright automatycznie czeka na element który jest "actionable" — widoczny, enabled, nie-animated). Selenium wymaga ręcznych `WebDriverWait`. Playwright obsługuje sieć na poziomie protokołu → `page.route()` bez dodatkowych narzędzi.
>
> **Playwright vs Cypress:** Playwright = multi-browser (Chrome/Firefox/Safari/Mobile) + multi-tab + iframes. Cypress = tylko Chrome/Electron (historycznie), świetny DX, wbudowany dashboard. Playwright to aktualnie lepszy wybór dla nowych projektów — cross-browser i szybszy.
>
> **Page Object Model (POM) w Playwright:**

```typescript
// e2e/pages/LoginPage.ts
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton = page.getByRole('button', { name: 'Login' });
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}

// Użycie w teście
test('login test', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password123');
  await expect(page).toHaveURL('/dashboard');
});
```

> **Dlaczego POM:** Centralizacja selektorów. Gdy zmieni się `aria-label` przycisku — zmieniasz w jednym miejscu (klasa), nie w dziesiątkach testów. Czytelność: `loginPage.login(email, pass)` vs `page.getByLabel(...).fill(...)` × 3. Dla Playwright bardziej preferowany niż dla Cypress (który ma swoje `commands`).

---

## 🆕 12. Accessibility Testing — jest-axe (Uzupełnienie)

> **Accessibility jest częścią senior code review. Warto znać narzędzie do automatycznego wykrywania błędów a11y.**

```tsx
// Instalacja: npm install --save-dev @axe-core/react jest-axe
// lub: @axe-core/playwright dla E2E

// Integracja z Vitest/Jest
import { axe, toHaveNoViolations } from 'jest-axe';
import { render } from './test-utils';

// Rozszerzenie matcherów
expect.extend(toHaveNoViolations);

describe('Button accessibility', () => {
  it('has no accessibility violations', async () => {
    const { container } = render(<Button variant="primary">Click me</Button>);

    // axe analizuje HTML w container szukając naruszeń WCAG
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });

  it('icon button requires aria-label', async () => {
    // ❌ Ten test POWINIEN FAIL — brak aria-label na icon-only button
    const { container } = render(
      <button>
        <svg aria-hidden="true">...</svg>
        {/* Brak tekstu i aria-label! */}
      </button>
    );

    const results = await axe(container);
    // Naruszenie: "Buttons must have discernible text"
    expect(results.violations).toHaveLength(1);
    expect(results.violations[0].id).toBe('button-name');
  });
});

// Playwright + axe dla E2E
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('homepage has no accessibility violations', async ({ page }) => {
  await page.goto('/');

  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag21aa']) // WCAG 2.1 AA standard
    .analyze();

  expect(results.violations).toEqual([]);
});
```

> **Mechanizm axe-core:** Silnik axe-core (od Deque Systems) analizuje DOM pod kątem ~80 reguł dostępności (kontrast kolorów, hierarchia nagłówków, etykiety formularzy, alternatywy dla obrazów, keyboard navigation). Wyniki: `violations` (błędy) + `incomplete` (wymagają manualnego sprawdzenia) + `passes`. Nie zastępuje manualnego testowania z screen readerem, ale automatycznie łapie ~30-40% problemów a11y.
>
> **Dlaczego warto dodać do CI:** Axe-core w CI to "safety net" — łapie regresje a11y zanim trafią na produkcję. Dodaj sprawdzenie do każdego testu komponentu: `expect(await axe(container)).toHaveNoViolations()`. To zajmuje ~10ms i daje duże pokrycie.

</div>

---

## SZYBKA ŚCIĄGA — Testing

```
Filozofia     → testuj zachowanie (co widzi user), nie implementację (state, metody)
Query prio    → role > labelText > text > testId
getBy         → element musi istnieć (rzuca błąd gdy brak)
queryBy       → może nie istnieć (null gdy brak) — dla "not exists" asercji
findBy        → async polling (waitFor + getBy) — dla elementów po fetch
userEvent     → realistyczne interakcje (sekwencja eventów); setup() przed render
fireEvent     → pojedynczy event; szybsze; OK dla prostych handlerów
waitFor       → polling asercji co 50ms, max 1s
waitForElementToBeRemoved → czekaj na zniknięcie (loading → done)
MSW           → mock na poziomie sieciowym; fetch jest prawdziwy; handler przechwytuje
vi.fn()       → mock funkcji z tracking wywołań
vi.mock()     → mock całego modułu; hoisting
vi.useFakeTimers() → kontroluj setTimeout/setInterval w testach
renderHook    → testuj custom hooks w izolacji
act()         → opakowuj state updates w testach hooków
E2E Selenium  → prawdziwa przeglądarka; krytyczne flows; Page Object Pattern
```

<span style="color: #9333ea; font-style: italic;">

```
Playwright    → aktualny standard E2E; auto-wait; CDP/WebDriver BiDi; multi-browser
               page.route() → network mock bez zewnętrznych narzędzi
               page.getByRole/Label/Text → te same priorytety co RTL
               POM (Page Object Model) → centralizacja selektorów
Cypress       → alternatywa; świetny DX; Cypress Studio; głównie Chromium
jest-axe      → automatyczne testy a11y; ~30-40% coverage; WCAG 2.1 AA
               expect(await axe(container)).toHaveNoViolations()
@axe-core/playwright → a11y w testach E2E; withTags(['wcag2aa'])
```

</span>
