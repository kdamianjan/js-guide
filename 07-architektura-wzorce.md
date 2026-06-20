# Architektura, Wzorce Projektowe i Soft Skills

> Format: każda odpowiedź → **MECHANIZM** (dlaczego ta decyzja i co z niej wynika).

---

## 1. ARCHITEKTURA PROJEKTU

---

### 1.1 Struktura Folderów — Feature-Based

```
src/
├── features/               ← Główna organizacja wg domeny/funkcji
│   ├── users/
│   │   ├── components/     ← Komponenty specyficzne dla tej funkcji
│   │   ├── hooks/          ← Custom hooks
│   │   ├── api/            ← API calls
│   │   ├── types/          ← TypeScript typy
│   │   └── index.ts        ← Public API (barrel file)
│   └── products/
├── components/             ← Shared, reusable components
│   ├── ui/                 ← Atomic UI (Button, Input, Modal)
│   └── layout/             ← Layout components (Header, Sidebar)
├── hooks/                  ← Shared custom hooks
├── lib/                    ← Konfiguracja (queryClient, axios)
├── utils/                  ← Helper functions
└── pages/                  ← Route-level components (thin wrappers)
```

> **Mechanizm feature-based:** Organizacja wg DOMENY zamiast TYPU (wszystkie komponenty razem, wszystkie hooki razem). Gdy usuwasz funkcję "users" — usuwasz jeden folder, nie szukasz po całym projekcie. Gdy dodajesz nową funkcję — tworzysz jeden folder i nie ruszasz reszty. To "vertical slice" architecture — każdy feature jest kompletny i niezależny.
>
> **Dlaczego nie type-based (components/, hooks/, utils/ na górze):** Przy 50 komponentach w `components/` trudno znaleźć co jest powiązane. Zmiany w jednej funkcji dotykają wielu folderów. Feature-based: wszystko co tyczy się "users" jest w `features/users/`.

---

### 1.2 Barrel Files — Eksport z Index

```tsx
// features/users/index.ts — publiczne API modułu
export { UserList } from './components/UserList';
export { UserCard } from './components/UserCard';
export { useUsers } from './hooks/useUsers';
export type { User, CreateUserDto } from './types/user.types';

// Użycie
import { UserList, useUsers } from '@/features/users';
// Nie: import { UserList } from '@/features/users/components/UserList'
```

> **Mechanizm barrel file:** `index.ts` jest "drzwiami wejściowymi" modułu — eksportuje tylko to co jest publicznym API. Wewnętrzne pliki (np. helpers używane tylko przez UserList) mogą być refaktoryzowane bez zmiany importów w reszcie aplikacji. To enkapsulacja na poziomie modułu.
>
> **Uwaga na tree shaking:** Barrel files mogą blokować tree shaking w niektórych konfiguracjach — bundler musi zanalizować cały barrel żeby zobaczyć co jest używane. W Vite/Webpack z ES modules zazwyczaj działa OK. Jeśli bundle jest za duży — importuj bezpośrednio zamiast przez barrel.

---

## 2. WZORCE KOMPONENTÓW

---

### 2.1 Compound Components

```tsx
// Wzorzec: Komponenty które działają razem, dzielą stan przez Context
// Przykład: Tabs, Select, Accordion, Modal

const TabsContext = createContext<TabsContextValue | null>(null);

function useTabsContext() {
  const ctx = useContext(TabsContext);
  if (!ctx) throw new Error('Must be used inside <Tabs>');
  return ctx;
}

function Tabs({ children, defaultTab }: { children: ReactNode; defaultTab: string }) {
  const [activeTab, setActiveTab] = useState(defaultTab);
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

function Tab({ id, children }: { id: string; children: ReactNode }) {
  const { activeTab, setActiveTab } = useTabsContext();
  return (
    <button
      role="tab"
      aria-selected={activeTab === id}
      onClick={() => setActiveTab(id)}
    >
      {children}
    </button>
  );
}

function TabPanel({ id, children }: { id: string; children: ReactNode }) {
  const { activeTab } = useTabsContext();
  if (activeTab !== id) return null;
  return <div role="tabpanel">{children}</div>;
}

Tabs.Tab = Tab;
Tabs.Panel = TabPanel;

// Użycie — czytelne, kompozytywne
<Tabs defaultTab="profile">
  <Tab id="profile">Profile</Tab>
  <Tab id="settings">Settings</Tab>
  <Tabs.Panel id="profile"><ProfileContent /></Tabs.Panel>
  <Tabs.Panel id="settings"><SettingsContent /></Tabs.Panel>
</Tabs>
```

> **Mechanizm:** Zamiast jednego dużego komponentu z props `tabs={[...]}`, masz zestaw małych komponentów które WSPÓŁDZIELĄ stan przez Context. Użytkownik API ma pełną kontrolę nad strukturą — może dodać dowolny element między tabami. Stan (activeTab) jest "ukryty" w Context, nie przecieka do użytkownika.
>
> **Dlaczego throw w useTabsContext:** Jeśli użyjesz `<Tab>` poza `<Tabs>`, dostaniesz czytelny błąd "Must be used inside Tabs" zamiast cryptycznego "Cannot read properties of null". Error-first development.
>
> **Compound Components vs Props-Only:** Props `tabs={[{ id, label, content }]}` jest prostsze w użyciu dla typowych przypadków. Compound Components wygrywa gdy: użytkownik potrzebuje niestandardowej struktury, chcesz pozwolić na dowolne zagnieżdżenie, lub masz wiele wariantów layoutu.

---

### 2.2 Container/Presenter (Smart/Dumb)

```tsx
// Container — logika, state, API calls
function UserListContainer() {
  const { data: users, isLoading } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  });
  const deleteMutation = useMutation({ mutationFn: deleteUser });

  if (isLoading) return <UserListSkeleton />;

  return (
    <UserListPresenter
      users={users ?? []}
      onDelete={id => deleteMutation.mutate(id)}
      isDeleting={deleteMutation.isPending}
    />
  );
}

// Presenter — czysty UI, bez logiki
interface UserListPresenterProps {
  users: User[];
  onDelete: (id: string) => void;
  isDeleting: boolean;
}

function UserListPresenter({ users, onDelete, isDeleting }: UserListPresenterProps) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name}
          <button onClick={() => onDelete(user.id)} disabled={isDeleting}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

> **Mechanizm:** Presenter to "dumb" komponent — przyjmuje dane i callbacki przez props, nic nie wie o API, React Query, czy auth. To sprawia że jest: łatwy do testowania (render z mockami props), łatwy do Storybook (wszystkie stany bez API), łatwy do zmiany logiki (zmień Container bez ruszania Presenter).
>
> **Kiedy NIE używać:** Gdy logika jest prosta — over-engineering. Custom hooks (useUsers) rozwiązują podobny problem bez tworzenia dwóch komponentów. Container/Presenter jest starszym wzorcem z czasów przed custom hooks — dziś często zastąpiony przez: `function UserList() { const { data } = useUsers(); return <ul>...</ul>; }`.

---

## 3. STATE MANAGEMENT — Kiedy Co?

```
Lokalny state (useState/useReducer):
  → Stan UI — czy modal jest otwarty, aktywna zakładka
  → Dane formularza (lub React Hook Form)
  → Stan niezdany do innych komponentów

Context API:
  → Theme, language, auth (rzadko zmieniające się)
  → Dane potrzebne głęboko w drzewie
  → UWAGA: każda zmiana re-renderuje WSZYSTKICH konsumentów!

React Query (Server State):
  → Dane z API — ZAWSZE React Query, nie useState + useEffect
  → Cache, synchronizacja, refetch, retry

Zustand / Jotai (Client State):
  → Globalny state który CZĘSTO się zmienia
  → Koszyk, notyfikacje, user preferences
  → Gdy Context ma problemy wydajnościowe
```

> **Mechanizm decyzji:** Pytaj "skąd pochodzi ta data?" Serwer → React Query. UI-only → useState. Wiele komponentów + rzadko zmienia → Context. Wiele komponentów + często zmienia → Zustand. Zustand nie używa Context pod spodem — subskrybenci są powiadamiani bezpośrednio przez store, nie przez re-render całego drzewa.
>
> **Dlaczego nie Redux dla wszystkiego:** Redux ma ogromny boilerplate (actions, reducers, selectors). Dla prostych przypadków: useState jest szybsze do napisania i łatwiejsze do zrozumienia. Redux wygrywa gdy: złożona logika state, time-travel debugging, duże teamy z potrzebą standaryzacji.

---

## 4. TRUNK-BASED DEVELOPMENT (TBD)

---

### Q: Co to jest Trunk-Based Development?

```
TBD = wszyscy developerzy commitują do jednej gałęzi (main)
lub tworzą krótko żyjące gałęzie (max 1-2 dni) szybko mergowane.

vs. Gitflow: długo żyjące feature branches (tygodnie/miesiące)
```

> **Mechanizm:** Długo żyjące branche = "merge hell" — im dłużej branch żyje, tym więcej konfliktów przy merge. TBD eliminuje problem przez ciągłą integrację. Jeśli commitujemy do main wiele razy dziennie, każda zmiana jest mała i łatwa do zintegrowania. Konflikty są małe i szybko rozwiązywane.
>
> **Dlaczego TBD wymaga feature flags:** Nie możesz wdrożyć nieukończoną funkcję bez mechanizmu ukrywania. Feature flag = "kod jest w produkcji ale włączony tylko dla określonych userów/warunków". Pozwala na ciągłe merge bez blokowania release.

**Kluczowe praktyki TBD:**
```
1. Małe, częste commity — wiele razy dziennie
2. Feature flags — kod w trunk, funkcja wyłączona flagą
3. Continuous Integration — każdy commit buduje i testuje
4. Pair programming — mniej blokerów code review
5. Branch by abstraction — stopniowe refactoring
```

---

### Feature Flags w Frontendie

```tsx
// Prosty przykład
const flags = {
  newDashboard: import.meta.env.VITE_FLAG_NEW_DASHBOARD === 'true',
  betaFeature: user.role === 'beta_tester',
};

function App() {
  return flags.newDashboard ? <NewDashboard /> : <OldDashboard />;
}

// Profesjonalne rozwiązanie — React Query + remote flags
function useFeatureFlag(flagName: string): boolean {
  const { data: flags } = useQuery({
    queryKey: ['feature-flags'],
    queryFn: fetchFeatureFlags,
    staleTime: 1000 * 60 * 5, // Cachuj 5 minut
  });
  return flags?.[flagName] ?? false;
}
```

> **Mechanizm feature flags:** Flag może być: env variable (deploy-time), database wartość (runtime, bez deploy!), A/B test (losowy split), user segment (beta testers). Runtime flags (z serwera) pozwalają włączać/wyłączać funkcje BEZ deployu. Narzędzia: LaunchDarkly, Unleash, Flagsmith.
>
> **Cykl życia flagi:** Tworzysz feature Z flagą → mergeujesz do main → testujesz za flagą → włączasz dla 10% → 100% → USUWASZ flagę i martwy kod. Flagi które nie są usuwane to "flag debt" — techniczny dług.

---

## 5. CONTINUOUS DELIVERY

---

### Q: Co to jest CD i jak wpływa na frontend?

```
Continuous Integration (CI) → automatyczne testy przy każdym push
Continuous Delivery (CD)    → każdy commit GOTOWY do deployu (ręczny trigger)
Continuous Deployment       → automatyczny deploy przy każdym merge do main

Pipeline dla frontendu:
1. Push do main
2. Linting (ESLint, Prettier check)
3. TypeScript check (tsc --noEmit)
4. Unit tests (Vitest)
5. E2E tests (Selenium / Playwright)
6. Build (Vite) + bundle size check
7. Deploy do staging
8. Smoke tests na staging
9. Deploy do production (manual lub auto)
```

> **Mechanizm CI/CD:** Każdy pull request jest "brama" — jeśli testy nie przechodzą, nie możesz zmergować. To zmusza developerów do pisania testów i utrzymywania ich w dobrym stanie. "Green main" = cały czas deployable = szybsza reakcja na bugi produkcyjne.
>
> **Dlaczego bundle size check w CI:** Bez tego: developer nieświadomie dodaje zależność która podwaja rozmiar bundle. Użytkownicy widzą powolniejsze ładowanie. Z bundle size check: CI failuje gdy bundle przekroczy próg → PR jest zablokowany → świadoma decyzja wymagana.

**Praktyki CD na frontendzie:**
```
- Feature flags → deploy bez release (oddzielenie "deploy" od "release")
- Preview deployments → każdy PR ma własne URL (Vercel, Netlify)
- Rollback strategy → revert commit lub toggle feature flag
- Monitoring → Sentry dla błędów JS, web-vitals dla performance
- Environment variables per environment (dev/staging/prod)
```

> **Dlaczego preview deployments są złote:** QA może testować PR zanim trafi do main. Designerzy mogą sprawdzić UI bez uruchamiania lokalnie. Product owner może zaakceptować funkcję. To eliminuje "działa u mnie" — testujemy na prawdziwym deploymencie.

---

## 6. CODE REVIEW — Dobre Praktyki

---

### Jako Reviewer — Co Sprawdzać?

```
✅ Correctness — czy kod robi to co deklaruje?
✅ Tests       — czy nowy kod ma testy?
✅ TypeScript  — czy typy są precyzyjne (nie 'any')?
✅ Performance — React.memo/useCallback gdzie potrzeba?
✅ Security    — XSS (dangerouslySetInnerHTML), CSRF, sensitive data w URL
✅ Accessibility — ARIA, keyboard nav, kontrast
✅ Naming      — czy nazwy mówią co to robi?

❌ Styl (to jest zadanie ESLint/Prettier)
❌ Osobiste preferencje bez uzasadnienia
❌ "Ja bym to napisał inaczej" bez wyjaśnienia dlaczego
```

> **Mechanizm dobrego code review:** Review to "rozmowa", nie "ocena". Zamiast "to jest złe", napisz "co sądzisz o X? Miałem podobne podejście Y, które... [uzasadnienie]". Pytajne pytania zamiast stwierdzeń. Prefix komentarzy: `nit:` (drobna preferencja), `suggestion:` (ulepszenie, ale OK bez), `blocking:` (nie może być zmergowane bez zmiany).
>
> **Dlaczego limit ~400 linii na PR:** Badania pokazują że recenzent po 400 liniach traci koncentrację i przeoczywa błędy. Małe PR = lepsza jakość review, szybszy feedback, mniej konfliktów merge. Duży PR? Podziel na osobne commity / PR'y z różnymi celami.

---

## 7. ACCESSIBILITY (a11y)

---

```tsx
// 1. Semantyczny HTML — priorytet
<button onClick={handleDelete}>Delete</button>  // ✅ button ma role="button" z natury
<div onClick={handleDelete}>Delete</div>         // ❌ div nie jest buttonem → niewidoczny dla AT

// 2. ARIA labels gdy tekst niewystarczający
<button aria-label="Delete user Alice" onClick={() => deleteUser('alice')}>
  <TrashIcon />  {/* Bez aria-label: screen reader powie "button" bez kontekstu */}
</button>

// 3. Zarządzanie focusem przy modalu
const dialogRef = useRef<HTMLDialogElement>(null);
useEffect(() => {
  if (isOpen) dialogRef.current?.focus(); // Focus trap w modalu
}, [isOpen]);

// 4. Keyboard navigation
const handleKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Escape') closeModal();
  if (e.key === 'Enter' || e.key === ' ') handleSelect();
};

// 5. role + aria-expanded dla custom komponentów
<div
  role="combobox"
  aria-expanded={isOpen}
  aria-controls="dropdown-list"
  tabIndex={0}
  onKeyDown={handleKeyDown}
>
```

> **Mechanizm semantycznego HTML:** Przeglądarka automatycznie nadaje role ARIA elementom HTML: `<button>` = role="button" + keyboard accessible + focused + activatable przez Enter/Space. `<div onClick>` = brak roli, brak focus, brak keyboard. Screen reader (NVDA, VoiceOver) czyta role żeby ogłosić element.
>
> **Dlaczego accessibility to kwestia biznesowa:** Kraje UE mają wymogi prawne (WCAG 2.1 AA od 2025). Osoby z niepełnosprawnościami to 15% użytkowników. Semantyczny HTML = lepsza SEO (Google używa podobnych sygnałów). Nie ma kosztu jeśli robisz to od początku — retro-fixing jest drogi.

---

## 8. SOFT SKILLS — Wzorzec STAR

---

### Q: Opisz sytuację gdy nie zgadzałeś się z decyzją techniczną.

```
S — Situation: "W projekcie X, przy wyborze state managera..."
T — Task:      "Moim zadaniem była implementacja globalnego koszyka..."
A — Action:    "Przedstawiłem proof of concept Zustand vs Redux..."
R — Result:    "Team wybrał Zustand, bundle zmniejszył się o 30KB..."
```

> **Mechanizm STAR:** Rekruter ocenia NIE tylko decyzję techniczną, ale SPOSÓB MYŚLENIA i KOMUNIKACJI. "Miałem rację" to słaba odpowiedź. "Zebrałem dane, przedstawiłem PoC, team podjął świadomą decyzję" — to senior mindset. Zawsze kończ wnioskiem: czego się nauczyłeś.

---

### Q: Jak tłumaczysz decyzje techniczne osobom nietech?

> **Podejście:** Zawsze w kategoriach biznesowych: czas (szybciej), pieniądze (tańsze), ryzyko (mniej błędów). Nie: "Potrzebujemy React Query bo staleTime jest elastyczny". Tak: "Bez tego narzędzia każdy developer musi ręcznie implementować cache — to tydzień pracy. Z nim — dzień. Przez rok oszczędzamy ~10 tygodni pracy zespołu."

---

### Q: Jak onboardujesz nowego developera?

```
Dzień 1:   Dostępy i środowisko gotowe PRZED przyściem (szacunek dla czasu)
Tydzień 1: Małe zadania: napraw bug, dodaj test — pełny cycle PR→review→merge
Tydzień 2: Rosnące zadania z paring
Miesiąc 1: Retrospektywa — co niejasne w onboarding, co poprawić
```

> **Mechanizm małych zadań na start:** Nie dla "sprawdzania" — dla pełnego przejścia przez workflow. Developer który zmergował PR w pierwszy tydzień zna: git flow, jak pisać commit messages, jak robić PR, jak wygląda review, jak działa CI/CD. To kapitał na resztę pracy.

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

## 🆕 9. Zustand — Global State Management (Uzupełnienie)

> **Zustand jest wymieniany w każdej rozmowie gdzie pada pytanie o globalny state. Znajomość kodu jest obowiązkowa.**

```tsx
// store/useCartStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface CartItem {
  id: string;
  name: string;
  price: number;
  quantity: number;
}

interface CartStore {
  items: CartItem[];
  // Akcje
  addItem:    (item: Omit<CartItem, 'quantity'>) => void;
  removeItem: (id: string) => void;
  updateQty:  (id: string, quantity: number) => void;
  clearCart:  () => void;
  // Selektory (computed)
  totalPrice: () => number;
  totalItems: () => number;
}

export const useCartStore = create<CartStore>()(
  persist(                         // ← middleware: automatyczny localStorage sync
    (set, get) => ({
      items: [],

      addItem: (item) =>
        set((state) => {
          const existing = state.items.find(i => i.id === item.id);
          if (existing) {
            return {
              items: state.items.map(i =>
                i.id === item.id ? { ...i, quantity: i.quantity + 1 } : i
              ),
            };
          }
          return { items: [...state.items, { ...item, quantity: 1 }] };
        }),

      removeItem: (id) =>
        set((state) => ({ items: state.items.filter(i => i.id !== id) })),

      updateQty: (id, quantity) =>
        set((state) => ({
          items: quantity <= 0
            ? state.items.filter(i => i.id !== id)
            : state.items.map(i => i.id === id ? { ...i, quantity } : i),
        })),

      clearCart: () => set({ items: [] }),

      // Selektory używają get() — nie są reaktywne same w sobie
      totalPrice: () => get().items.reduce((sum, i) => sum + i.price * i.quantity, 0),
      totalItems: () => get().items.reduce((sum, i) => sum + i.quantity, 0),
    }),
    {
      name: 'cart-storage', // klucz localStorage
      partialize: (state) => ({ items: state.items }), // persystuj tylko items, nie akcje
    }
  )
);

// Użycie — subskrypcja przez selektor (nie re-renderuje gdy inne pola zmieniają się)
function CartIcon() {
  // ✅ Subskrybujesz TYLKO totalItems — re-render gdy totalItems się zmieni
  const totalItems = useCartStore(state => state.totalItems());
  return <span>{totalItems}</span>;
}

function CartList() {
  // ✅ Dwa osobne selektory = dwa osobne re-rendery tylko przy swoich zmianach
  const items = useCartStore(state => state.items);
  const removeItem = useCartStore(state => state.removeItem);

  return (
    <ul>
      {items.map(item => (
        <li key={item.id}>
          {item.name} × {item.quantity}
          <button onClick={() => removeItem(item.id)}>Remove</button>
        </li>
      ))}
    </ul>
  );
}

// Dostęp poza React (np. w axios interceptorze)
import { useCartStore } from '@/store/useCartStore';
const clearCartOnLogout = () => useCartStore.getState().clearCart();
```

> **Mechanizm Zustand vs Context:** Context re-renderuje WSZYSTKICH konsumentów gdy zmienia się wartość. Zustand subskrybuje komponenty przez selektor — re-render tylko gdy wynik selektora się zmienia (porównanie przez `Object.is`). `state.items` zmienia się → `CartList` re-renderuje, `CartIcon` tylko jeśli `totalItems()` zwróci inną wartość. Zustand używa `useSyncExternalStore` pod spodem — bezpieczny w Concurrent Mode.
>
> **`persist` middleware:** Automatycznie serializuje (JSON.stringify) i deserializuje stan do localStorage. `partialize` pozwala persystować CZĘŚĆ stanu — akcje nie muszą być w localStorage (i nie powinny — nie są serializowalne). Inne middleware: `devtools` (Redux DevTools), `immer` (immutable updates przez mutacje).
>
> **Zustand vs Redux Toolkit:** Redux wymaga: store, actions, reducers, selectors, dispatch. Zustand: `create(set => ({ state, actions }))`. Dla 90% przypadków Zustand jest wystarczający i 5× prostszy. Redux wygrywa gdy: duże zespoły potrzebują standaryzacji, masz złożoną logikę middleware, chcesz time-travel debugging z Redux DevTools.

---

## 🆕 10. Security w React — XSS, CSRF, CSP (Uzupełnienie)

> **Security to obowiązkowy temat na senior level. Pytają wprost: "jakie zagrożenia znasz w React?"**

### XSS (Cross-Site Scripting)

```tsx
// ❌ XSS — dangerouslySetInnerHTML z niezaufanego źródła
function UserBio({ bio }: { bio: string }) {
  // BIO może zawierać: <script>stealCookies()</script>
  return <div dangerouslySetInnerHTML={{ __html: bio }} />;
}

// ✅ Bezpieczne renderowanie — React escape'uje automatycznie
function UserBio({ bio }: { bio: string }) {
  return <div>{bio}</div>; // React konwertuje < na &lt; — brak XSS
}

// ✅ Gdy MUSISZ renderować HTML (np. z CMS) — sanityzuj!
import DOMPurify from 'dompurify';

function RichTextContent({ html }: { html: string }) {
  const cleanHtml = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['p', 'b', 'i', 'strong', 'em', 'a', 'ul', 'li', 'br'],
    ALLOWED_ATTR: ['href', 'target', 'rel'],
  });

  return <div dangerouslySetInnerHTML={{ __html: cleanHtml }} />;
}

// ❌ XSS przez URL — javascript: protocol
function Link({ url, children }: { url: string; children: React.ReactNode }) {
  // url może być: "javascript:stealCookies()"
  return <a href={url}>{children}</a>; // ❌ NIEBEZPIECZNE!
}

// ✅ Walidacja URL
function SafeLink({ url, children }: { url: string; children: React.ReactNode }) {
  const isSafe = url.startsWith('https://') || url.startsWith('http://') || url.startsWith('/');
  if (!isSafe) return <span>{children}</span>;

  return (
    <a href={url} rel="noopener noreferrer" target="_blank">
      {children}
    </a>
  );
}
// rel="noopener noreferrer" — zapobiega window.opener atakowi (nowa karta dostępie do opener)
```

### CSRF (Cross-Site Request Forgery)

```tsx
// CSRF — atak gdzie złośliwa strona wysyła requesty w imieniu zalogowanego użytkownika

// ✅ Rozwiązanie 1: CSRF Token (server-side generated)
async function apiClient(url: string, options: RequestInit = {}) {
  const csrfToken = document.querySelector('meta[name="csrf-token"]')
    ?.getAttribute('content');

  return fetch(url, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      'X-CSRF-Token': csrfToken ?? '',  // Serwer weryfikuje ten header
      ...options.headers,
    },
    credentials: 'same-origin', // Wyślij cookies tylko do tego samego origin
  });
}

// ✅ Rozwiązanie 2: SameSite cookies (nowoczesne podejście)
// Serwer ustawia: Set-Cookie: session=...; SameSite=Strict; Secure; HttpOnly
// SameSite=Strict → cookie NIE jest wysyłane w cross-site requestach
// HttpOnly → JavaScript nie może odczytać cookie (ochrona przed XSS kradzieżą cookie)
// Secure → cookie tylko przez HTTPS
```

### Content Security Policy (CSP)

```tsx
// CSP — header HTTP który kontroluje co przeglądarka może załadować

// W index.html (Vite) lub przez serwer:
// Content-Security-Policy:
//   default-src 'self';                    → tylko własne zasoby
//   script-src 'self' 'nonce-RANDOM123';   → JS tylko z własnego origin lub z nonce
//   style-src 'self' 'unsafe-inline';      → CSS (unsafe-inline potrzebne dla Tailwind/SC)
//   img-src 'self' data: https:;           → obrazki z https i data URLs
//   connect-src 'self' https://api.myapp.com; → fetch tylko do zaufanych API
//   frame-ancestors 'none';                → blokuje clickjacking (strona w iframe)

// CSP niszczy Styled Components bez nonce!
// ✅ Styled Components z nonce CSP:
import { ServerStyleSheet } from 'styled-components';
const sheet = new ServerStyleSheet();
const nonce = crypto.randomBytes(16).toString('base64');
// Przekaż nonce do ServerStyleSheet i header CSP

// Nonce approach dla Vite:
// vite.config.ts → plugin który dodaje nonce do generowanych <script>
```

> **Mechanizm XSS:** React automatycznie escape'uje wszystkie wartości renderowane przez `{}` — `<`, `>`, `"`, `'`, `&` stają się HTML entities. `dangerouslySetInnerHTML` celowo wyłącza tę ochronę — dlatego wymaga sanityzacji przez DOMPurify.
>
> **Mechanizm CSRF:** Atak działa bo przeglądarka automatycznie wysyła cookies do danego origin, niezależnie skąd pochodzi request. Token CSRF musi być w nagłówku HTTP — to nagłówki przeglądarka NIE wysyła automatycznie przy cross-origin requestach (CORS blokuje). `SameSite=Strict` cookie to nowoczesne rozwiązanie — eliminuje CSRF bez tokenów.
>
> **Na rozmowie:** "React chroni przed XSS przez domyślny escaping — `dangerouslySetInnerHTML` jest jedynym miejscem gdzie to wyłączamy, i zawsze sanityzujemy przez DOMPurify. CSRF obsługujemy przez SameSite cookies na backendzie + CORS policy. CSP header to defense-in-depth dla obu."

</div>

---

## SZYBKA ŚCIĄGA — Architektura

```
Feature-based    → vertical slices; jeden feature = jeden folder; łatwe usuwanie
Barrel files     → index.ts jako public API modułu; enkapsulacja
Compound Comp    → Context + powiązane komponenty; elastic API
Container/Pres   → logika vs UI; Presenter testowalny w izolacji
State decision   → Serwer→RQ; UI→useState; global rzadki→Context; global częsty→Zustand
TBD              → krótkie branche; feature flags; CI obowiązkowy
Feature flags    → deploy bez release; A/B testing; rollback bez revert
CD pipeline      → lint→ts→test→build→staging→prod; każdy commit deployable
Preview deploy   → każdy PR = własne URL; QA/Design bez lokalnego środowiska
Code review      → nit/suggestion/blocking; pytania nie stwierdzenia; max 400 linii
a11y             → semantyczny HTML; ARIA; focus management; keyboard nav
STAR             → Situation→Task→Action→Result + czego się nauczyłem
```

<span style="color: #9333ea; font-style: italic;">

```
Zustand          → create(set => state+actions); selektor = granularny re-render
                   persist middleware → localStorage sync; partialize = tylko data
                   getState() → dostęp poza React (axios interceptor, router guard)
                   vs Redux: 5× prostszy; Redux wygrywa przy dużych teamach + middleware
XSS              → React escape'uje {} automatycznie; dangerouslySetInnerHTML + DOMPurify
                   URL: waliduj startsWith('https://'); rel="noopener noreferrer"
CSRF             → SameSite=Strict cookie (nowoczesne); lub X-CSRF-Token header
CSP Header       → default-src 'self'; frame-ancestors 'none' (clickjacking)
HttpOnly cookie  → JS nie może czytać → ochrona przed XSS kradzieżą session
```

</span>
