# Performance i Web Vitals — Mierzenie, Analiza, Naprawa

---

## 1. Web Vitals — Co i Dlaczego

### Core Web Vitals (Google Ranking Factor!)

```
LCP — Largest Contentful Paint
  Co mierzy: kiedy GŁÓWNA TREŚĆ strony staje się widoczna
  Cel: < 2.5 sekundy
  Co na to wpływa: duże obrazy, wolny server, blokujący JS/CSS

FID (zastąpiony przez INP w 2024)
INP — Interaction to Next Paint
  Co mierzy: czas odpowiedzi UI na interakcję użytkownika (klik, wpisanie)
  Cel: < 200ms
  Co na to wpływa: długi JS na main thread, ciężkie event handlery

CLS — Cumulative Layout Shift
  Co mierzy: ile wizualnie "skacze" strona podczas ładowania
  Cel: < 0.1
  Co na to wpływa: obrazy bez wymiarów, dynamicznie wstrzykiwane elementy, fonty

TTFB — Time to First Byte (dodatkowa metryka)
  Co mierzy: czas do pierwszego bajtu z serwera
  Cel: < 600ms
  Co na to wpływa: wolny backend, sieć, brak cache
```

### Jak mierzyć?

```tsx
// 1. web-vitals library — w kodzie aplikacji
import { onLCP, onINP, onCLS, onTTFB } from 'web-vitals';

function sendToAnalytics({ name, value, rating }: Metric) {
  // Wyślij do GA4, Sentry, DataDog, itp.
  console.log(`${name}: ${value} (${rating})`); // 'good' | 'needs-improvement' | 'poor'

  // Przykład wysyłki do Google Analytics
  gtag('event', name, {
    value: Math.round(name === 'CLS' ? value * 1000 : value),
    metric_rating: rating,
  });
}

onLCP(sendToAnalytics);
onINP(sendToAnalytics);
onCLS(sendToAnalytics);
onTTFB(sendToAnalytics);

// Wywołaj w main.tsx / App.tsx

> **Mechanizm Web Vitals:** LCP = czas kiedy **największy element** (obraz, blok tekstu, video) staje się widoczny. Przeglądarka śledzi to przez `PerformanceObserver`. INP (zastąpił FID w 2024) = czas od interakcji do **następnego paint** — mierzy responsywność UI. CLS = suma `layout shift score` dla każdego niespodziewanego przesunięcia elementów. TTFB = czas serwera + czas sieci do pierwszego bajtu odpowiedzi.
> **Dlaczego Google ranking factor?** Google używa CrUX (Chrome User Experience Report) — real user data z Chrome. Słabe Web Vitals → niższy ranking w wyszukiwarce. Business case: "SEO" + "UX" + "revenue" w jednej metryce.
```

```
2. Chrome DevTools:
   - Lighthouse tab → "Performance" audit → ocena + wskazówki
   - Performance tab → Record → Execute → Stop → Flame chart
   - Network tab → Waterfall → wolne requesty

3. PageSpeed Insights (pagespeed.web.dev)
   - Dane rzeczywistych użytkowników (CrUX data)
   - Lab data (Lighthouse)

4. React DevTools Profiler
   - Commit duration → które commity trwają >16ms (drop poniżej 60fps)
   - "Why did this render?" → nieoczekiwane re-rendery
```

---

## 2. LCP — Optymalizacja

### Najczęstsze przyczyny słabego LCP

```tsx
// Problem 1: Duży hero image bez preload
// ❌ Przeglądarka nie wie że to LCP element
<img src="hero.jpg" alt="Hero" />

// ✅ Preload LCP image w <head>
<link rel="preload" as="image" href="hero.jpg" fetchpriority="high" />

// ✅ W React (Next.js / Vite)
// next/image automatycznie obsługuje
// Vite: <link rel="preload"> w index.html

// Problem 2: Lazy loading LCP elementu
// ❌ Nie ładuj LCP element lazy!
<img src="hero.jpg" loading="lazy" />  // BŁĄD! LCP nie powinien być lazy

// ✅ Lazy ładuj tylko poza viewport
<img src="hero.jpg" loading="eager" /> // LCP element
<img src="below-fold.jpg" loading="lazy" /> // Elementy niżej

// Problem 3: CSS blokuje render
// ❌ Wielki CSS bundle
// ✅ Critical CSS inline, reszta async
<style>/* critical CSS tu */</style>
<link rel="stylesheet" href="styles.css" media="print" onload="this.media='all'" />

// Problem 4: React bundle blokuje render
// ✅ Code splitting — ładuj tylko to co potrzebne na starcie
const Dashboard = React.lazy(() => import('./Dashboard'));

// Problem 5: Wolne API
// ✅ SSR / prefetch / skeleton podczas ładowania
const { data, isLoading } = useQuery({ queryKey: ['data'], staleTime: 60000 });
if (isLoading) return <SkeletonLCP />;
```

> **Mechanizm LCP:** Przeglądarka inicjalnie nie wie który element będzie LCP. Parsuje HTML, pobiera zasoby (CSS, JS, fonts, images). Gdy element wchodzi w viewport i jest "rendered" (pixel painted) → LCP candidate. `<link rel="preload" fetchpriority="high">` → przeglądarka wie wcześniej że ten zasób jest krytyczny → pobiera go przed parsowaniem JS.
> **Dlaczego `loading="lazy"` niszczy LCP?** Browser nie pobiera lazy images dopóki nie są blisko viewport. LCP image jest w viewport → powinna być ładowana natychmiast. `loading="lazy"` opóźnia download → opóźnia LCP.

---

## 3. INP — Optymalizacja Interaktywności

### Jak React wpływa na INP

```tsx
// Problem: Ciężki event handler blokuje main thread
function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setQuery(e.target.value);
    // ❌ Synchronicznie filtruje 100k elementów → main thread zablokowany
    setResults(bigData.filter(item => item.name.includes(e.target.value)));
  };

  return <input onChange={handleChange} />;
}

// ✅ useTransition — oznacz ciężką aktualizację jako "nieurgentną"
function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setQuery(e.target.value); // URGENT — natychmiast (input responsywny)

    startTransition(() => {
      // NIEURGENTNE — React może przerywać to renderowanie
      setResults(bigData.filter(item => item.name.includes(e.target.value)));
    });
  };

  return (
    <>
      <input onChange={handleChange} value={query} />
      {isPending ? <span>Searching...</span> : <ResultList results={results} />}
    </>
  );
}

> **Mechanizm useTransition:** `startTransition` oznacza aktualizację stanu jako "nieurgentną". React może przerywać ten render aby obsłużyć pilniejsze aktualizacje (input). Bez `useTransition`: React blokuje main thread podczas filtrowania → input przestaje odpowiadać → zły INP. Z `useTransition`: input jest "urgent" (renderuje natychmiast), filtrowanie jest "transition" (może poczekać).
> **Dlaczego INP a nie FPS?** INP mierzy czas od interakcji do widocznej odpowiedzi. Nawet 60fps animacja z laggy input = zły INP. `useTransition` poprawia INP bo input odpowiada natychmiast.

// ✅ useDeferredValue — gdy nie kontrolujesz useState
function SearchResults({ query }: { query: string }) {
  const deferredQuery = useDeferredValue(query);
  // deferredQuery "opóźnia się" za query → rendering nie blokuje inputu

  const results = useMemo(
    () => bigData.filter(item => item.name.includes(deferredQuery)),
    [deferredQuery]
  );

  return <ResultList results={results} />;
}
```

---

## 4. CLS — Zapobieganie Skokom Layoutu

```tsx
// Problem 1: Obrazy bez wymiarów — rezerwuj miejsce z góry
// ❌
<img src="photo.jpg" alt="Photo" />

// ✅ Reservuj przestrzeń
<img src="photo.jpg" alt="Photo" width={800} height={600} style={{ aspectRatio: '4/3' }} />

// CSS trick
.image-container {
  aspect-ratio: 16 / 9;
  background: #f0f0f0; /* placeholder */
}

// Problem 2: Dynamiczne wstrzykiwanie contentu NA GÓRZE
// ❌ Baner który się pojawia i przesuwa content
function App() {
  const [showBanner, setShowBanner] = useState(false);
  useEffect(() => {
    setTimeout(() => setShowBanner(true), 2000); // ← SKLASYFIKOWANE jako shift!
  }, []);
  return (
    <div>
      {showBanner && <Banner />} {/* Przesuwa content poniżej! */}
      <MainContent />
    </div>
  );
}

// ✅ Rezerwuj miejsce z góry
<div style={{ minHeight: showBanner ? 'auto' : '60px' }}>
  {showBanner && <Banner />}
</div>

// Problem 3: Fonty bez font-display
// ❌ Font ładuje się → tekst zmienia rozmiar → CLS
// ✅ W CSS:
@font-face {
  font-family: 'MyFont';
  src: url('/fonts/myfont.woff2') format('woff2');
  font-display: swap; /* lub 'optional' dla minimalnego CLS */
}

// Problem 4: Dynamiczne skeleton → content
// ✅ Skeleton musi mieć TEN SAM rozmiar co finalny content
function UserCard() {
  const { data: user, isLoading } = useQuery({ queryKey: ['user'], queryFn: fetchUser });

  if (isLoading) {
    return (
      // Skeleton z IDENTYCZNĄ wysokością co UserCardContent
      <div style={{ height: 120, background: '#f0f0f0', borderRadius: 8 }} />
    );
  }
  return <UserCardContent user={user} />;
}
```

> **Mechanizm CLS:** Przeglądarka oblicza Layout Shift Score = `impact fraction * distance fraction`. Każde przesunięcie elementów bez interakcji użytkownika = shift. Skumulowana suma przez cały czas życia strony = CLS. Obrazy bez `width`/`height` → przeglądarka nie rezerwuje miejsca → po załadowaniu obrazu wszystko przesuwa się w dół.
> **Dlaczego skeleton musi mieć ten sam rozmiar?** Skeleton → finalny content = "oczekiwana zmiana" jeśli rozmiary są identyczne (zero shift). Skeleton mały → duże UserCard = shift! Mierz height finalnego komponentu i daj skeleton tyle samo.

---

## 5. Bundle Analysis — Co i Jak

### Webpack Bundle Analyzer

```bash
# Instalacja
npm install --save-dev webpack-bundle-analyzer

# webpack.config.js
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',  // Generuje HTML file
      openAnalyzer: false,
    }),
  ],
};
```

### Vite Bundle Visualizer

```bash
npm install --save-dev rollup-plugin-visualizer

# vite.config.ts
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    react(),
    visualizer({
      open: true,
      filename: 'dist/stats.html',
      gzipSize: true,
    }),
  ],
});
```

### Co szukasz w bundlu?

```
1. Duplikaty — ta sama biblioteka kilka razy
   Np. lodash (CommonJS) + lodash-es (ESM) w jednym bundlu

2. Nieoczekiwane wielkości
   date-fns: cały bundle zamiast pojedynczych funkcji
   ❌ import { format } from 'date-fns' + brak tree shaking
   ✅ import format from 'date-fns/format' (bezpośredni import)

3. Zbyt duże vendor chunki
   Rozwiąż: manualChunks w Vite/Webpack

4. Brak code splitting
   Wszystko w jednym bundle → długi initial load

5. Nieskompresowane bundle
   ✅ Sprawdź gzip/brotli size (rollup-plugin-visualizer pokazuje)
```

### Rozmiary które powinny cię niepokoić

```
Initial bundle > 200KB gzipped → za duży
react + react-dom: ~45KB gzipped → OK
react-router-dom: ~25KB gzipped → OK
@tanstack/react-query: ~20KB gzipped → OK
moment.js: ~72KB gzipped → za duży! Użyj date-fns lub dayjs
lodash: ~72KB gzipped → za duży! Używaj pojedynczych importów
```

> **Mechanizm Bundle Analysis:** Bundler (Webpack/Rollup/Vite) łączy wszystkie importy w pliki `.js`. Bundle Analyzer wizualizuje co i ile zajmuje. Duplikaty — ta sama biblioteka importowana przez różne ścieżki (CommonJS + ESM). `lodash` bez tree-shaking = cały 72KB nawet jeśli używasz tylko `_.get`. `import get from 'lodash/get'` = tylko `get` funkcja.
> **Dlaczego gzip size?** Serwer kompresuje pliki gzip/brotli przy transferze. Raw size (np. 500KB) → gzip (~150KB). Użytkownik pobiera compressed size. Mierz i optymalizuj compressed, nie raw.

---

## 6. React-Specific Performance Patterns

### Windowing / Virtualizacja

```tsx
// Problem: render 10000 elementów jednocześnie → wolno
// Rozwiązanie: renderuj tylko widoczne elementy

// react-window
import { FixedSizeList } from 'react-window';

function BigList({ items }: { items: Item[] }) {
  const Row = ({ index, style }: { index: number; style: React.CSSProperties }) => (
    <div style={style} key={items[index].id}>
      <ItemRow item={items[index]} />
    </div>
  );

  return (
    <FixedSizeList
      height={600}        // Widoczna wysokość kontenera
      itemCount={items.length}
      itemSize={60}       // Wysokość każdego elementu (stała!)
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}

// @tanstack/react-virtual — nowsza, bardziej elastyczna
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualTable({ rows }: { rows: Row[] }) {
  const parentRef = useRef<HTMLDivElement>(null);

  const virtualizer = useVirtualizer({
    count: rows.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,
    overscan: 5, // Renderuj 5 ekstra elementów (buffer)
  });

  return (
    <div ref={parentRef} style={{ height: '500px', overflow: 'auto' }}>
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
        {virtualizer.getVirtualItems().map(virtualItem => (
          <div
            key={rows[virtualItem.index].id}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              height: `${virtualItem.size}px`,
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            <TableRow row={rows[virtualItem.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}

> **Mechanizm Windowing/Virtualizacji:** Bez virtualizacji: React renderuje 10,000 DOM nodes — wolne initial render, wolne scrollowanie. Z windowing: kontener ma `overflow: auto`. Virtualizer śledzi `scrollTop`. Renderuje tylko elementy w viewport + kilka ekstra (overscan). `totalSize` = wszystkie 10,000 × itemHeight → scrollbar ma właściwy rozmiar. Elementy są pozycjonowane absolutnie z `transform: translateY` → CSS GPU acceleration.
> **Kiedy virtualizować?** Listy > 100-200 elementów. Dla mniej elementów overhead virtualizacji przewyższa korzyści. `overscan: 5` → renderuj 5 elementów poza viewport (buffer na szybkie scrollowanie).
```

---

## 7. Checklista Performance — Przed Deploymentem

```
BUNDLE:
□ Bundle size sprawdzony (analyzer)
□ Code splitting dla routes (React.lazy)
□ Duże biblioteki zastąpione mniejszymi (date-fns > moment)
□ Lodash → pojedyncze importy lub natywny JS
□ Tree shaking działa (ES modules)

IMAGES:
□ Właściwy format (WebP/AVIF zamiast JPEG dla nowych)
□ Wymiary w HTML (width + height)
□ loading="lazy" dla obrazów poza viewport
□ LCP image NIE jest lazy
□ Preload dla LCP image

FONTS:
□ font-display: swap lub optional
□ Font subset (tylko potrzebne znaki)
□ Preconnect do font CDN

REACT:
□ React.memo dla kosztownych komponentów
□ useCallback dla funkcji w deps / props do memo
□ useMemo dla kosztownych kalkulacji
□ Wirtualizacja dla list > 100 elementów
□ Code splitting (React.lazy + Suspense)
□ useTransition dla nieurgentnych aktualizacji

SIEĆ:
□ API responses skompresowane (gzip/brotli)
□ React Query staleTime odpowiedni
□ Prefetch dla przewidywanych nawigacji
□ HTTP/2 push dla krytycznych zasobów

MIERZENIE:
□ Lighthouse score > 90 (Performance)
□ Core Web Vitals: LCP < 2.5s, INP < 200ms, CLS < 0.1
□ web-vitals wysyłane do analytics
□ Profiler użyty w dev
```

---

## SZYBKA ŚCIĄGA — Performance

```
LCP         → kiedy główna treść widoczna — preload hero, nie lazy LCP element
INP         → responsywność — useTransition dla ciężkich aktualizacji
CLS         → stabilność — wymiary obrazów, rezerwuj miejsce dla dynamic content
TTFB        → wolny serwer → SSR / CDN / cache

Bundle      → analyzer (BundleAnalyzerPlugin / rollup-plugin-visualizer)
             > 200KB gzipped → problem
             Code splitting (lazy), tree shaking (ESM), mniejsze biblioteki

Wirtualizacja → react-window / @tanstack/react-virtual dla list > 100 items

web-vitals  → onLCP, onINP, onCLS, onTTFB → wyślij do analytics
Lighthouse  → Performance tab, > 90 score
Profiler    → Flame Graph, "Why did this render?", commit duration > 16ms
```
