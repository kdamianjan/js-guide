# Styled Components, Webpack, Vite, Storybook

> Format: odpowiedź → **MECHANIZM** (co się dzieje pod spodem i dlaczego tak).

---

## CZĘŚĆ 1: Styled Components

---

### 1.1 Podstawy

```tsx
import styled from 'styled-components';

const Button = styled.button`
  background: #007bff;
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;

  &:hover { background: #0056b3; }
  &:disabled { opacity: 0.5; cursor: not-allowed; }
`;

<Button>Click me</Button>
<Button disabled>Disabled</Button>
```

> **Mechanizm:** `styled.button` to tagged template literal — funkcja wywoływana z template stringiem jako argument. Styled Components generuje unikalną klasę CSS (np. `.sc-abc123`) przy pierwszym renderze, wstrzykuje CSS do `<style>` tagu w `<head>`. Każdy `Button` dostaje tę klasę. To CSS-in-JS — style są generowane i zarządzane przez JavaScript.
>
> **Dlaczego CSS-in-JS zamiast CSS modules:** Style są KOLOKOWANE z komponentem — jeden plik, jedna odpowiedzialność. Scoping automatyczny — bez potrzeby BEM czy globalnych klas. Props-based styling (patrz sekcja 1.2). Dynamiczne style bazowane na JavaScript (theme, state). Wadą jest runtime overhead — style są generowane przez JS, nie przez statyczny CSS.

---

### 1.2 Props-based Styling

```tsx
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  fullWidth?: boolean;
}

const Button = styled.button<ButtonProps>`
  padding: ${({ size }) => {
    switch (size) {
      case 'sm': return '4px 8px';
      case 'lg': return '12px 24px';
      default: return '8px 16px';
    }
  }};

  background: ${({ variant }) => {
    switch (variant) {
      case 'secondary': return '#6c757d';
      case 'danger': return '#dc3545';
      default: return '#007bff';
    }
  }};

  width: ${({ fullWidth }) => fullWidth ? '100%' : 'auto'};

  span { margin-left: 8px; } /* Zagnieżdżone selektory */
`;

<Button variant="danger" size="lg" fullWidth>Delete All</Button>
```

> **Mechanizm props interpolacji:** `${({ variant }) => ...}` to funkcja wywołana z props podczas renderowania. Styled Components generuje NOWĄ klasę CSS gdy wartość interpolacji się zmienia. Jeśli masz 3 warianty × 3 rozmiary = potencjalnie 9 kombinacji klas CSS. Style są cachowane — ta sama kombinacja = ta sama klasa.
>
> **Dlaczego TypeScript generic `<ButtonProps>`:** Bez generic, TypeScript nie wie że `variant` i `size` są legalnymi propsami. Mógłbyś napisać `<Button color="red">` bez błędu. Generic `<ButtonProps>` informuje styled-components o dodatkowych typowanych props — autocomplete i type safety.
>
> **Uwaga: custom props do DOM:** Jeśli prop ma niestandardową nazwę (nie HTML attribute), styled-components przekaże go do DOM → warning w konsoli. Rozwiązanie: prefix `$` (transient props): `$variant`, `$size` — SC używa do stylowania, nie przekazuje do DOM.

---

### 1.3 ThemeProvider

```tsx
// theme.ts — definicja tematu jako const
export const theme = {
  colors: { primary: '#007bff', secondary: '#6c757d', background: '#ffffff', text: '#212529' },
  spacing: { xs: '4px', sm: '8px', md: '16px', lg: '24px', xl: '32px' },
  fontSizes: { sm: '12px', md: '16px', lg: '20px', xl: '24px' },
  breakpoints: { mobile: '768px', tablet: '1024px' },
} as const;

// TypeScript — augment DefaultTheme (declaration merging)
type AppTheme = typeof theme;
declare module 'styled-components' {
  export interface DefaultTheme extends AppTheme {}
}

// App wrapper
function App() {
  return (
    <ThemeProvider theme={theme}>
      <GlobalStyle />
      <Router />
    </ThemeProvider>
  );
}

// Użycie theme — autocomplete + type safety
const Title = styled.h1`
  color: ${({ theme }) => theme.colors.primary};
  font-size: ${({ theme }) => theme.fontSizes.xl};
`;
```

> **Mechanizm ThemeProvider:** To React Context Provider który udostępnia obiekt `theme` przez Context. Każdy styled component automatycznie subskrybuje ten Context i dostaje `theme` jako prop w interpolacjach. Nie musisz ręcznie przekazywać theme.
>
> **Dlaczego declaration merging dla DefaultTheme:** Styled-components definiuje pusty `DefaultTheme`. Przez `declare module 'styled-components' { interface DefaultTheme extends AppTheme {} }` rozszerzasz ten typ o swój theme. Teraz we wszystkich interpolacjach `theme` ma typ `AppTheme` — autocomplete na `theme.colors.primary`.
>
> **`as const` na theme:** Bez `as const`, TypeScript inferuje typ `string` dla wszystkich wartości (`colors: { primary: string }`). Z `as const` → literal types (`primary: '#007bff'`). W tym przypadku ważniejsze jest że `as const` zapobiega mutacji theme (readonly deep).

---

### 1.4 Global Styles

```tsx
import { createGlobalStyle } from 'styled-components';

const GlobalStyle = createGlobalStyle`
  *, *::before, *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    color: ${({ theme }) => theme.colors.text};
    background: ${({ theme }) => theme.colors.background};
  }
`;
```

> **Mechanizm createGlobalStyle:** Nie renderuje żadnego elementu DOM. Zamiast tego wstrzykuje CSS do `<head>` bez class name (globalne selektory). Ma dostęp do `theme` jeśli jest wewnątrz `ThemeProvider`. Render: `<GlobalStyle />` → side effect → style w head. Używaj dla: CSS reset, base typography, CSS custom properties.
>
> **Dlaczego `*::before, *::after` w box-sizing:** `box-sizing: border-box` sprawia że `width: 100px` oznacza 100px włącznie z padding i border. `*` ustawia na wszystkich elementach. `::before/::after` — pseudo-elementy które CSS tworzy — domyślnie mają `content-box`, więc muszą być jawnie uwzględnione.

---

### 1.5 Rozszerzanie i Kompozycja

```tsx
// Extend styled component — dodaje/nadpisuje style
const PrimaryButton = styled(Button)`
  background: ${({ theme }) => theme.colors.primary};
  font-weight: bold;
`;

// As prop — zmiana elementu HTML przy zachowaniu stylów
const Heading = styled.h1`font-size: 2rem; font-weight: bold;`;

<Heading as="h2">Smaller heading with h1 styles</Heading>
<Heading as="p">Paragraph with heading styles</Heading>

// css helper — warunki i współdzielone style (reużywalne mixin)
import { css } from 'styled-components';

const flexCenter = css`
  display: flex;
  align-items: center;
  justify-content: center;
`;

const Card = styled.div`
  ${flexCenter}
  padding: 16px;
`;
```

> **Mechanizm `styled(Button)`:** Tworzy nowy komponent który renderuje `Button` (HTML button z klasami SC), ale z dodanymi/nadpisanymi stylami. Klasy CSS są mergowane — `Button` ma klasę `sc-abc`, `PrimaryButton` ma klasę `sc-xyz`. Oba są stosowane.
>
> **Mechanizm `as` prop:** Runtime zmiana renderowanego elementu. `<Heading as="h2">` renderuje `<h2>` z class "sc-abc". Przydatne dla komponentów które powinny być semantycznie poprawne: `<Heading as="h1">` na stronie głównej, `<Heading as="h2">` w sekcji.
>
> **Dlaczego `css` helper zamiast string:** `css` jest potrzebny gdy chcesz mieć **interpolacje** (dostęp do props/theme) w wyodrębnionym stylu. Bez `css`: `const flexCenter = \`...\`` — prosty string, brak interpolacji. Z `css\`...\`` — styled-components rozumie interpolacje.

---

### 1.6 Performance — Ważna Kwestia

```tsx
// ❌ Tworzenie styled component wewnątrz render — NIGDY!
function Component() {
  const DynamicDiv = styled.div`color: red;`;
  return <DynamicDiv>Bad!</DynamicDiv>;
}

// ✅ Zawsze na poziomie modułu (poza komponentem)
const DynamicDiv = styled.div`color: red;`;
function Component() {
  return <DynamicDiv>Good!</DynamicDiv>;
}
```

> **Mechanizm dlaczego to bug:** `styled.div` tworzy NOWY komponent (nową klasę CSS, nową referencję) przy każdym renderze. React porównuje typy komponentów przez referencję — nowy typ przy każdym renderze = UNMOUNT starego + MOUNT nowego. Nie ma stabilności komponentu, nie ma memoizacji, utrata focus, animacje się resetują. Styled Components wywoła warning "The component StyleSheet has been reinjected".

---

## CZĘŚĆ 2: Webpack

---

### 2.1 Koncepty (Na Pytania Rekrutacyjne)

```
Entry    → punkt wejścia (np. src/index.tsx) — skąd zacząć bundlowanie
Output   → gdzie trafia bundle (np. dist/bundle.js)
Loaders  → transformują pliki: TypeScript→JS, SCSS→CSS, obrazki→base64/URL
Plugins  → operacje na całym bundlu: HtmlWebpackPlugin, MiniCssExtractPlugin, BundleAnalyzerPlugin
```

```javascript
// webpack.config.js — uproszczony przykład
module.exports = {
  entry: './src/index.tsx',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].[contenthash].js', // contenthash = hash zawartości = cache busting
    clean: true, // usuń dist/ przed buildem
  },
  module: {
    rules: [
      { test: /\.(ts|tsx)$/, use: 'ts-loader', exclude: /node_modules/ },
      { test: /\.css$/, use: ['style-loader', 'css-loader'] }, // right-to-left!
    ],
  },
  optimization: {
    splitChunks: { chunks: 'all' }, // vendor chunk oddzielnie
  },
};
```

> **Mechanizm contenthash:** `[contenthash]` w nazwie pliku = hash wyliczony z zawartości pliku. Zmiana kodu → nowy hash → nowa nazwa → przeglądarka pobiera nowy plik (cache miss). Bez zmiany → ten sam hash → przeglądarka używa cache (cache hit). Cache busting automatycznie!
>
> **Mechanizm loaderów (right-to-left):** `use: ['style-loader', 'css-loader']` — kolejność ma znaczenie! Webpack aplikuje loadery od PRAWEJ do LEWEJ: najpierw `css-loader` (parsuje CSS, resolwuje importy) → potem `style-loader` (wstrzykuje CSS do DOM przez `<style>`). Błąd kolejności = błąd kompilacji.
>
> **Mechanizm splitChunks:** Webpack analizuje zależności i wyodrębnia współdzielone moduły do osobnego "vendor" chunka. React, React DOM i inne biblioteki rzadko się zmieniają → vendor.js ma długi TTL cache. Kod aplikacji zmienia się często → app.js ma krótki TTL. Użytkownik pobiera vendor.js raz, app.js przy każdej zmianie.

---

### 2.2 Code Splitting i Tree Shaking

```
Code Splitting → podziel bundle na mniejsze chunks ładowane na żądanie
  1. dynamic import() → automatyczny chunk (Webpack/Vite widzi import())
  2. React.lazy() + Suspense → lazy loaded routes
  3. SplitChunksPlugin (Webpack) / manualChunks (Vite) → wspólne deps w osobnym chunk

Tree Shaking → usuń nieużywany kod (dead code elimination)
  - Działa TYLKO z ES Modules (import/export)
  - Webpack mode: 'production' lub usedExports: true
  - NIE działa z CommonJS (require) — require jest dynamiczny, import jest statyczny
```

> **Mechanizm tree shaking:** ES modules `import { format } from 'date-fns'` — statyczna deklaracja. Bundler w trakcie budowania WIDZI który export jest używany. `format` — używany, zostaje. `addDays` — nieużywany, usuwany. CommonJS `const { format } = require('date-fns')` — dynamiczny, bundler nie może przewidzieć co zostanie użyte → musi dołączyć CAŁĄ bibliotekę.
>
> **Praktyczny przykład tree shaking:** `import _ from 'lodash'` (CommonJS) → 72KB bundle. `import { debounce } from 'lodash-es'` (ESM) → ~2KB bundle (tylko debounce). Zawsze importuj named exports, nie default z całej biblioteki.

---

## CZĘŚĆ 3: Vite

---

### 3.1 Vite vs Webpack

| Cecha | Vite | Webpack |
|-------|------|---------|
| Dev server start | Natychmiastowy (<1s) | Wolny (bundluje wszystko) |
| Hot Module Replacement | Bardzo szybki | Wolniejszy |
| Build | Rollup (szybki) | Webpack (konfigurowalny) |
| Konfiguracja | Minimalna | Rozbudowana |
| Ekosystem | Rosnący | Dojrzały, bogaty |

> **Mechanizm dlaczego Vite jest szybszy w dev:** Webpack bundluje CAŁĄ aplikację przed uruchomieniem dev serwera — musi przetworzyć wszystkie pliki. Vite startuje serwer natychmiast i serwuje pliki jako natywne ES Modules. Przeglądarka robi import → Vite transformuje TYLKO ten plik (TypeScript→JS, JSX→JS) i zwraca. Transformacja on-demand zamiast z góry.
>
> **Mechanizm HMR w Vite:** Gdy zmienisz plik → Vite przelicza tylko TEN moduł i moduły które go importują (dependency chain). Wysyła do przeglądarki przez WebSocket: "moduł X się zmienił". Przeglądarka pobiera nową wersję modułu X i zastępuje go. Webpack musi przebudować potencjalnie więcej modułów.

---

### 3.2 Konfiguracja Vite

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],

  resolve: {
    alias: { '@': path.resolve(__dirname, './src') }, // @/components/Button
  },

  server: {
    port: 3000,
    proxy: {
      '/api': 'http://localhost:8080', // Proxy — unikasz CORS w dev
    },
  },

  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],  // Osobny chunk dla React
          router: ['react-router-dom'],    // Osobny chunk dla routera
        },
      },
    },
  },
});
```

> **Mechanizm proxy w Vite:** Vite dev server przechwytuje requesty do `/api/*` i przekierowuje je do `http://localhost:8080`. Przeglądarka widzi że request idzie na `localhost:3000/api/users` (ten sam origin) — brak CORS. Serwer dostaje request z Vite, nie z przeglądarki. W produkcji: nginx/CDN robi to samo proxowanie.
>
> **Mechanizm manualChunks:** Tells Rollup aby moduły react i react-dom trafiły do jednego chunka `vendor`. React rzadko się zmienia → długi TTL cache dla vendor.js. Kod aplikacji zmienia się → app.js pobierany częściej. Separacja = lepszy caching.

---

### 3.3 Zmienne Środowiskowe w Vite

```typescript
// .env, .env.local, .env.development, .env.production
// VITE_ prefix = publiczne (trafiają do bundle)
// Bez VITE_ = tylko po stronie serwera (Vite je ignoruje w bundle)

const apiUrl = import.meta.env.VITE_API_URL;
const isDev = import.meta.env.DEV;    // true w dev
const isProd = import.meta.env.PROD;  // true w produkcji

// TypeScript — typowanie env
interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}
```

> **Mechanizm `import.meta.env`:** Vite w trakcie budowania zastępuje `import.meta.env.VITE_API_URL` dosłownie wartością z pliku `.env`. To statyczna substytucja — bundler widzi kod i zamienia wyrażenie na string. `process.env` (Node.js) nie istnieje w przeglądarce — `import.meta.env` to Vite-specific API które działa w obu środowiskach.
>
> **Dlaczego VITE_ prefix:** Zabezpieczenie przed przypadkowym ujawnieniem sekretów. Zmienna `DATABASE_URL` (bez VITE_) nigdy nie trafi do bundle — Vite ją ignoruje. `VITE_API_URL` — celowo publiczna, trafia do bundle.

---

## CZĘŚĆ 4: Storybook

---

### 4.1 Co to jest Storybook?

```
Storybook = narzędzie do izolowanego developmentu i dokumentacji komponentów
- Renderujesz komponent w izolacji (bez reszty aplikacji)
- Katalog UI ze wszystkimi stanami komponentu
- Automatyczna dokumentacja z argTypes
- Testing wizualny (Chromatic)
- Interaktywne testy (play function)
```

> **Mechanizm "izolacja":** Storybook uruchamia osobny serwer (port 6006 domyślnie) który renderuje komponenty w specjalnym frameworku — bez React Router, bez AuthContext, bez rzeczywistych danych. Każda "story" to osobna konfiguracja komponentu. Możesz zobaczyć Button z wariantem "danger" bez uruchamiania całej aplikacji.
>
> **Dlaczego Storybook dla zespołów:** Designerzy mogą sprawdzić wszystkie stany komponentu bez developera. QA może testować edge cases (empty state, error state, loading) na żądanie. Onboarding nowych developerów — widzą jak komponenty wyglądają i jak działają.

---

### 4.2 CSF3 — Component Story Format

```tsx
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

// Meta — konfiguracja dla wszystkich stories w tym pliku
const meta: Meta<typeof Button> = {
  title: 'Components/Button',  // Ścieżka w sidebar Storybook
  component: Button,
  tags: ['autodocs'],          // Auto-generuj stronę dokumentacji
  argTypes: {
    variant: {
      control: { type: 'select' },
      options: ['primary', 'secondary', 'danger'],
    },
    onClick: { action: 'clicked' }, // Loguje click w Actions panel
  },
};
export default meta;

type Story = StoryObj<typeof Button>; // Typ inferowany z komponentu

// Story = jeden konkretny stan komponentu
export const Primary: Story = {
  args: {
    variant: 'primary',
    children: 'Primary Button',
  },
};

export const Loading: Story = {
  args: { children: 'Loading...', disabled: true, isLoading: true },
};

// Story z automatyczną interakcją (play function)
export const WithInteraction: Story = {
  args: { children: 'Click me' },
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByRole('button'));
    // Storybook uruchamia to automatycznie — widać wynik w UI
  },
};
```

> **Mechanizm `args`:** Args to props komponentu w Storybook. Controls panel pozwala zmieniać je interaktywnie. `argTypes` definiuje TYP kontrolki (select, radio, text). Storybook łączy args z komponentem: `<Button {...args} />`. Gdy zmieniasz arg w Controls → komponent re-renderuje.
>
> **Mechanizm `play` function:** Storybook uruchamia play po wyrenderowaniu story — automatyczne testy interakcji. Używa `@testing-library/user-event` pod spodem. Możesz sprawdzić czy kliknięcie przycisku pokazuje modal — w Storybook UI, bez pisania osobnych testów.
>
> **Dlaczego `StoryObj<typeof Button>` zamiast własnego interfejsu:** TypeScript inferuje props z komponentu. Jeśli zmienisz API Button (np. usuniesz prop `variant`), TypeScript poinformuje że stories muszą być zaktualizowane. Single source of truth.

---

### 4.3 Dekoratory (Decorators)

```tsx
// .storybook/preview.ts — globalne dekoratory
const queryClient = new QueryClient();

const preview: Preview = {
  decorators: [
    (Story) => (
      <QueryClientProvider client={queryClient}>
        <ThemeProvider theme={theme}>
          <Story />   {/* Aktualnie renderowana story */}
        </ThemeProvider>
      </QueryClientProvider>
    ),
  ],
  parameters: {
    layout: 'centered', // Komponent wycentrowany w canvas
  },
};
```

> **Mechanizm decorators:** Decorator to wrapper dla każdej story — jak React HOC. Globalne dekoratory (w `preview.ts`) owijają KAŻDĄ story. Lokalne dekoratory (w `meta.decorators`) owijają stories w danym pliku. Kompozycja: globalne → per-file → per-story.
>
> **Dlaczego `QueryClientProvider` w dekoratorze:** Komponenty które używają `useQuery` potrzebują `QueryClientProvider` w drzewie. Bez dekoratora: każda story musiałaby sama owijać komponent. Z dekoratorem: automatycznie dla wszystkich stories.

---

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

## 🆕 CZĘŚĆ 5: Tailwind CSS — Utility-First (Uzupełnienie)

> **Tailwind CSS to najczęściej używane podejście do stylowania w 2024/2025. Wiele firm migruje ze Styled Components na Tailwind. Senior powinien znać oba i umieć uzasadnić wybór.**

### Podstawy — dlaczego utility-first?

```tsx
// ❌ Tradycyjne CSS / Styled Components — dwa pliki, konteksty przełączania
const Card = styled.div`
  display: flex;
  flex-direction: column;
  padding: 16px;
  border-radius: 8px;
  background: white;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
`;

// ✅ Tailwind — wszystko inline, zero context switching
function Card({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex flex-col p-4 rounded-lg bg-white shadow-sm">
      {children}
    </div>
  );
}
```

> **Mechanizm Tailwind:** Tailwind skanuje kod (className, template literals) podczas buildu i generuje minimalny CSS który zawiera TYLKO używane klasy. Nie ma runtime — to statyczny CSS. W odróżnieniu od Styled Components, nie ma żadnego JavaScript overhead (generowanie klas, wstrzykiwanie do head). W produkcji: ~5-15KB CSS zamiast runtime CSS-in-JS.
>
> **Dlaczego Tailwind nie jest "messy":** Zarzut "zbyt wiele klas w HTML" jest słuszny dla niezorganizowanego kodu. W praktyce: wyciągasz powtarzające się wzorce do komponentów React (nie do klas CSS). Zamiast klasy `.card` w CSS, masz komponent `<Card>`. To "utility-first" podejście — narzędzia zamiast abstrakcji.

### Warunkowe klasy — biblioteka `clsx` / `cn`

```tsx
import { clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

// cn = clsx + twMerge — standardowe narzędzie w projektach Tailwind
function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Przykład użycia
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  className?: string;
  children: React.ReactNode;
}

function Button({ variant, size = 'md', disabled, className, children }: ButtonProps) {
  return (
    <button
      disabled={disabled}
      className={cn(
        // Base classes — zawsze
        'inline-flex items-center justify-center rounded-md font-medium transition-colors',
        'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2',
        // Size variants
        {
          'text-sm px-3 py-1.5': size === 'sm',
          'text-sm px-4 py-2':   size === 'md',
          'text-base px-6 py-3': size === 'lg',
        },
        // Color variants
        {
          'bg-blue-600 text-white hover:bg-blue-700 focus-visible:ring-blue-600':
            variant === 'primary',
          'bg-gray-100 text-gray-900 hover:bg-gray-200 focus-visible:ring-gray-500':
            variant === 'secondary',
          'bg-red-600 text-white hover:bg-red-700 focus-visible:ring-red-600':
            variant === 'danger',
        },
        // Disabled state
        'disabled:opacity-50 disabled:cursor-not-allowed',
        // Consumer override (twMerge rozwiązuje konflikty klas!)
        className
      )}
    >
      {children}
    </button>
  );
}
```

> **Mechanizm `twMerge`:** Tailwind generuje klasy przez specificity CSS. Gdy masz `p-4 p-6` — wygrywają oba (błąd!), bo obydwie klasy są wstrzykiwane. `tailwind-merge` inteligentnie scala klasy — wykrywa konflikty (`p-4` vs `p-6` to ta sama właściwość `padding`) i zostawia tylko ostatnią. Dlatego consumer `className` może nadpisywać defaulty komponentu.
>
> **`clsx` vs `classnames`:** Obie robią to samo (conditional classes), ale `clsx` jest lżejszy (600B vs 1.1KB) i szybszy. Standard w ekosystemie shadcn/ui.

### Dark Mode

```tsx
// tailwind.config.ts
export default {
  darkMode: 'class', // lub 'media' (system preference)
  // 'class' → <html class="dark"> kontroluje dark mode
  // 'media' → @media (prefers-color-scheme: dark) automatycznie
} satisfies Config;

// Komponenty z dark mode
function ThemeCard() {
  return (
    <div className="bg-white dark:bg-gray-800 text-gray-900 dark:text-gray-100 p-6 rounded-lg">
      <h2 className="text-xl font-semibold">Card Title</h2>
      <p className="text-gray-600 dark:text-gray-400">Description</p>
    </div>
  );
}

// Toggle dark mode
function ThemeToggle() {
  const toggleDark = () => {
    document.documentElement.classList.toggle('dark');
  };
  return <button onClick={toggleDark}>Toggle Dark</button>;
}
```

### Tailwind vs Styled Components — Kiedy Co?

| Cecha | Tailwind CSS | Styled Components |
|-------|-------------|-------------------|
| Performance (runtime) | Zero | JS overhead |
| Bundle size | ~5-15KB CSS | +~12KB JS + CSS |
| Type safety | `className: string` | Full TypeScript props |
| Dynamic styles | `cn()` / arbitrary values | Interpolacje JS |
| Dark mode | `dark:` prefix | `ThemeProvider` |
| Learning curve | Nazwy klas | CSS-in-JS patterns |
| Team adoption | Szybsze (intuicyjny) | Wolniejsze |
| Debugging | Klasy w DOM | Generowane nazwy |

> **Kiedy Tailwind:** Nowe projekty, szybki prototyping, zespół ze zmiennym doświadczeniem CSS, performance-critical apps, używasz shadcn/ui / Radix UI.
>
> **Kiedy Styled Components:** Istniejący projekt z SC, silna zależność od props-based theming, design tokens w JS są krytyczne, zespół ekspertów CSS-in-JS.
>
> **Na rozmowie:** "W nowych projektach preferuję Tailwind z powodu zero runtime overhead i szybszego onboardingu. Dla zaawansowanego theming z tokenami designu Styled Components jest bardziej expressywny. Znam oba."

### shadcn/ui — De Facto Standard (2024+)

```tsx
// shadcn/ui to NIE jest biblioteka komponentów — to kolekcja copy-paste'owalnych
// komponentów zbudowanych na Radix UI (headless) + Tailwind CSS

// Instalacja konkretnego komponentu (nie całej biblioteki!)
// npx shadcn-ui@latest add button

// Wygenerowany komponent Button (modyfikowalny!)
// src/components/ui/button.tsx — masz pełną kontrolę nad kodem
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md text-sm font-medium ring-offset-background transition-colors focus-visible:outline-none focus-visible:ring-2',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-input bg-background hover:bg-accent',
        ghost: 'hover:bg-accent hover:text-accent-foreground',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-9 rounded-md px-3',
        lg: 'h-11 rounded-md px-8',
        icon: 'h-10 w-10',
      },
    },
    defaultVariants: { variant: 'default', size: 'default' },
  }
);

export interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {}

export function Button({ className, variant, size, ...props }: ButtonProps) {
  return (
    <button className={cn(buttonVariants({ variant, size, className }))} {...props} />
  );
}
```

> **Mechanizm CVA (class-variance-authority):** CVA to TypeScript-first API dla wariantów komponentów. `cva(baseClasses, { variants })` generuje funkcję która przyjmuje variant props i zwraca odpowiedni string klas. `VariantProps<typeof buttonVariants>` automatycznie tworzy TypeScript typ dla props — autocomplete i type safety bez ręcznych interfejsów.
>
> **Dlaczego shadcn/ui zamiast MUI/Ant Design:** shadcn/ui to "copy-paste" — masz pełną kontrolę nad kodem, możesz modyfikować dowolny komponent. MUI/Ant Design to czarna skrzynka — modyfikujesz przez override i theme, często frustrujące. shadcn = własność kodu + Radix (accessibility za darmo) + Tailwind (styling).

</div>

## SZYBKA ŚCIĄGA

### Styled Components
```
styled.button``     → CSS-in-JS; generuje unikalną klasę CSS; wstrzykuje do <head>
${({ prop }) => ..} → props-based styling; nowa klasa per kombinacja
ThemeProvider        → Context z theme; dostępny w interpolacjach przez ({ theme })
DefaultTheme augment → declare module 'styled-components' → type safety
createGlobalStyle    → globalne CSS; dostęp do theme
styled(Button)``    → rozszerzanie; merguje klasy CSS
as="h2"              → zmiana elementu HTML; ta sama klasa CSS
css``                → helper dla mixinów z interpolacjami
NIGDY w render()    → unmount + mount przy każdym renderze!
```

### Webpack vs Vite
```
Webpack: bundluje z góry; konfigurowalny; dojrzały ekosystem; loaders right-to-left
Vite:    ESM on-demand; szybki start; minimalna config; Rollup build
contenthash  → cache busting automatyczny
splitChunks  → vendor chunk (rzadko zmienia się) vs app chunk (często)
tree shaking → tylko ES Modules (import/export); CommonJS require nie działa
proxy serwer → unikasz CORS w dev; nginx robi to w prod
```

### Storybook
```
Meta        → konfiguracja; title = ścieżka sidebar; argTypes = kontrolki
StoryObj    → inferuje typ z komponentu; TypeScript sprawdza args
args        → props komponentu; interaktywne Controls
play        → automatyczne interakcje; Testing Library pod spodem
decorators  → wrapper per story; globalne (preview.ts) + per-file
tags: autodocs → auto dokumentacja ze wszystkich args
```

<span style="color: #9333ea; font-style: italic;">

### Tailwind CSS + shadcn/ui

```
Tailwind     → utility-first; zero runtime; klasy w HTML; build-time CSS
cn()         → clsx + twMerge; conditional classes + conflict resolution
twMerge      → rozwiązuje konflikty (p-4 vs p-6 = ostatnia wygrywa)
darkMode: 'class' → <html class="dark"> + dark: prefix w klasach
CVA          → class-variance-authority; TypeScript-first variants
shadcn/ui    → Radix UI (headless a11y) + Tailwind + copy-paste ownership
               npx shadcn-ui add button → lokalny kod, pełna kontrola
Styled vs TW → SC: props-based theming, TS types; TW: zero runtime, szybszy DX
```

</span>
