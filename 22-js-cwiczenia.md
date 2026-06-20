# Czysty JavaScript — Ćwiczenia Live Coding (Implementacje od Zera)

> Ten plik zawiera klasyczne zadania "zaimplementuj X od zera" które pojawiają się na rozmowach Senior.
> Każde: ZADANIE → KOD → **MECHANIZM** (dlaczego tak działa pod spodem) → pułapki.
>
> Uzupełnia pliki 08/11/14 (które są React-centric) o czyste algorytmy JS-owe.
> Rozwiązuj samodzielnie ZANIM spojrzysz na rozwiązanie. Ustaw timer.

---

## 1. `Promise.all` od zera

> **Zadanie:** Zaimplementuj `myPromiseAll(promises)` — resolve gdy wszystkie OK, reject przy pierwszym błędzie.

```javascript
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let completed = 0;

    if (promises.length === 0) return resolve([]);

    promises.forEach((p, index) => {
      Promise.resolve(p)                  // opakuj — elementy mogą być nie-Promise
        .then((value) => {
          results[index] = value;         // zapis po INDEKSIE (kolejność argumentów!)
          completed++;
          if (completed === promises.length) resolve(results);
        })
        .catch(reject);                   // pierwszy błąd → reject całości (fail-fast)
    });
  });
}

// Bonus: allSettled
function myAllSettled(promises) {
  return Promise.all(
    promises.map(p =>
      Promise.resolve(p)
        .then(value => ({ status: 'fulfilled', value }))
        .catch(reason => ({ status: 'rejected', reason }))
    )
  );
}

// Bonus: race
function myRace(promises) {
  return new Promise((resolve, reject) => {
    promises.forEach(p => Promise.resolve(p).then(resolve, reject));
    // pierwszy który settled "wygrywa" — kolejne resolve/reject są ignorowane
  });
}
```

> **MECHANIZM:** Wyniki zapisujemy po `index` (nie `push`) — `Promise.all` gwarantuje kolejność ARGUMENTÓW, nie kolejność zakończenia. Licznik `completed` wykrywa kiedy wszystkie gotowe. `Promise.resolve(p)` opakowuje wartości nie-Promise. Pierwszy `.catch(reject)` odrzuca cały Promise — kolejne odrzucenia nie mają efektu, bo Promise jest już settled (stan nieodwracalny). W `race` pierwszy `resolve`/`reject` wygrywa z tego samego powodu.

---

## 2. `EventEmitter` od zera

> **Zadanie:** Zaimplementuj pub/sub: `on`, `off`, `emit`, `once`.

```javascript
class EventEmitter {
  #events = new Map(); // event name → Set<listener>

  on(event, listener) {
    if (!this.#events.has(event)) this.#events.set(event, new Set());
    this.#events.get(event).add(listener);
    return () => this.off(event, listener); // zwróć unsubscribe (wygodne!)
  }

  off(event, listener) {
    this.#events.get(event)?.delete(listener);
  }

  emit(event, ...args) {
    // kopia przez [...] — listener może usunąć siebie podczas emit (bez mutacji w trakcie iteracji)
    this.#events.get(event)?.forEach(listener => listener(...args));
  }

  once(event, listener) {
    const wrapper = (...args) => {
      listener(...args);
      this.off(event, wrapper); // usuń po pierwszym wywołaniu
    };
    return this.on(event, wrapper);
  }
}

// Użycie
const bus = new EventEmitter();
const unsub = bus.on('login', user => console.log('Welcome', user));
bus.once('init', () => console.log('Init once'));
bus.emit('login', 'Alice'); // 'Welcome Alice'
bus.emit('init');           // 'Init once'
bus.emit('init');           // (nic — once)
unsub();                    // odpisz
```

> **MECHANIZM:** `Map<event, Set<listener>>` — `Set` zapewnia unikalność listenerów i O(1) add/delete. `on` zwraca funkcję unsubscribe (pattern jak `useEffect` cleanup). W `emit` iterujemy po KOPII (`[...set]` lub `forEach` na Set jest bezpieczny, ale przy mutacji w trakcie — kopia chroni). `once` opakowuje listener tak, by sam się wypisał po pierwszym wywołaniu (closure trzyma referencję do `wrapper`, żeby `off` mógł go usunąć).

---

## 3. `curry` od zera

> **Zadanie:** `curry(fn)` — zamień funkcję N-arg na łańcuch wywołań.

```javascript
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {  // fn.length = liczba parametrów (arity)
      return fn.apply(this, args);   // mamy wszystkie → wywołaj
    }
    // za mało → zwróć funkcję czekającą na resztę
    return (...moreArgs) => curried.apply(this, [...args, ...moreArgs]);
  };
}

const sum = curry((a, b, c) => a + b + c);
sum(1)(2)(3);    // 6
sum(1, 2)(3);    // 6
sum(1)(2, 3);    // 6
sum(1, 2, 3);    // 6

// Placeholder curry (zaawansowane)
const _ = Symbol('placeholder');
function curryWithPlaceholder(fn) {
  return function curried(...args) {
    const complete = args.length >= fn.length && !args.slice(0, fn.length).includes(_);
    if (complete) return fn.apply(this, args);
    return (...more) => {
      // wstaw 'more' w miejsca placeholderów
      const merged = args.map(a => (a === _ && more.length ? more.shift() : a));
      return curried.apply(this, [...merged, ...more]);
    };
  };
}
const sub = curryWithPlaceholder((a, b) => a - b);
sub(_, 5)(10); // 10 - 5 = 5
```

> **MECHANIZM:** `fn.length` zwraca arity (liczbę zadeklarowanych parametrów, bez default/rest). `curried` zbiera argumenty aż uzbiera `>= arity`, wtedy wywołuje oryginał. Dopóki za mało — zwraca nową funkcję domykającą (closure) dotychczasowe argumenty. Każde częściowe wywołanie tworzy nowy closure z połączonymi argumentami. Pułapka: rest params (`...args`) dają `fn.length === 0` → curry nie zadziała poprawnie.

---

## 4. `pipe` / `compose` od zera

> **Zadanie:** `pipe` (lewo→prawo) i `compose` (prawo→lewo) — kompozycja funkcji.

```javascript
// pipe: pipe(f, g, h)(x) === h(g(f(x))) — czytaj od lewej
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// compose: compose(f, g, h)(x) === f(g(h(x))) — czytaj od prawej (matematyczne)
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);

const trim = s => s.trim();
const lower = s => s.toLowerCase();
const slug = s => s.replace(/\s+/g, '-');

pipe(trim, lower, slug)('  Hello World  ');    // 'hello-world' (trim→lower→slug)
compose(slug, lower, trim)('  Hello World  '); // 'hello-world' (trim→lower→slug)

// Wersja async (każda funkcja może zwracać Promise)
const pipeAsync = (...fns) => (x) =>
  fns.reduce((acc, fn) => acc.then(fn), Promise.resolve(x));

// Wariadyczna (wiele argumentów do pierwszej funkcji)
const pipeMulti = (...fns) => (...args) =>
  fns.slice(1).reduce((acc, fn) => fn(acc), fns[0](...args));
```

> **MECHANIZM:** `pipe` używa `reduce` (od lewej): wynik `f(x)` staje się wejściem `g`, itd. — `acc` "płynie" przez funkcje. `compose` używa `reduceRight` (od prawej) — to konwencja matematyczna `f∘g∘h`. Każda funkcja powinna być jednoargumentowa (unary) — dla wielu argumentów tylko pierwsza funkcja je przyjmuje. Async wersja zamienia `reduce` na łańcuch `.then` na `Promise.resolve(x)`.

---

## 5. `deepClone` od zera

> **Zadanie:** Głęboka kopia obiektu z obsługą zagnieżdżenia, tablic, Date, Map, Set i cykli.

```javascript
function deepClone(value, seen = new WeakMap()) {
  // prymitywy i funkcje — zwróć bez zmian
  if (value === null || typeof value !== 'object') return value;

  // cykle — jeśli już klonowaliśmy ten obiekt, zwróć istniejącą kopię
  if (seen.has(value)) return seen.get(value);

  // typy specjalne
  if (value instanceof Date) return new Date(value);
  if (value instanceof RegExp) return new RegExp(value.source, value.flags);

  if (value instanceof Map) {
    const result = new Map();
    seen.set(value, result);
    value.forEach((v, k) => result.set(k, deepClone(v, seen)));
    return result;
  }

  if (value instanceof Set) {
    const result = new Set();
    seen.set(value, result);
    value.forEach(v => result.add(deepClone(v, seen)));
    return result;
  }

  if (Array.isArray(value)) {
    const result = [];
    seen.set(value, result);              // zarejestruj PRZED rekurencją (cykle!)
    value.forEach((item, i) => { result[i] = deepClone(item, seen); });
    return result;
  }

  // zwykły obiekt — zachowaj prototyp
  const result = Object.create(Object.getPrototypeOf(value));
  seen.set(value, result);
  for (const key of Reflect.ownKeys(value)) { // ownKeys = + symbole
    result[key] = deepClone(value[key], seen);
  }
  return result;
}

// W produkcji: structuredClone() (ES2022) — ale nie klonuje funkcji/prototypów klas
```

> **MECHANIZM:** `WeakMap` (`seen`) mapuje oryginał → kopia, żeby wykryć CYKLE (`a.self = a`) — bez tego nieskończona rekurencja. KLUCZOWE: rejestrujemy kopię w `seen` ZANIM zejdziemy w rekurencję (inaczej cykl by jej nie znalazł). Typy specjalne (Date, RegExp, Map, Set) wymagają osobnej obsługi — spread/`Object.assign` by je zepsuł. `Reflect.ownKeys` łapie też klucze-symbole. `Object.create(getPrototypeOf)` zachowuje prototyp. `structuredClone` robi to natywnie, ale gubi funkcje i metody klas.

---

## 6. `LRU Cache` (Least Recently Used)

> **Zadanie:** Cache o stałej pojemności — usuwa najdawniej używany element. `get`/`put` w O(1).

```javascript
class LRUCache {
  #capacity;
  #map = new Map(); // Map zachowuje kolejność WSTAWIANIA → wykorzystujemy to!

  constructor(capacity) {
    this.#capacity = capacity;
  }

  get(key) {
    if (!this.#map.has(key)) return undefined;
    const value = this.#map.get(key);
    // "odśwież" — usuń i dodaj na koniec (= najnowszy)
    this.#map.delete(key);
    this.#map.set(key, value);
    return value;
  }

  put(key, value) {
    if (this.#map.has(key)) this.#map.delete(key); // usuń stary (by trafił na koniec)
    this.#map.set(key, value);

    if (this.#map.size > this.#capacity) {
      // najdawniej używany = pierwszy klucz w Map
      const oldestKey = this.#map.keys().next().value;
      this.#map.delete(oldestKey);
    }
  }
}

const cache = new LRUCache(2);
cache.put('a', 1);
cache.put('b', 2);
cache.get('a');      // 1 (a staje się "najnowszy")
cache.put('c', 3);   // pojemność przekroczona → usuwa 'b' (najdawniej użyty)
cache.get('b');      // undefined (wyrzucony)
cache.get('a');      // 1
```

> **MECHANIZM:** Sztuczka: `Map` w JS zachowuje kolejność wstawiania kluczy. Wykorzystujemy to jako kolejkę "od najdawniej do najnowszej". `get`/`put` przenoszą klucz na koniec (delete + set) = oznaczają jako "ostatnio użyty". Gdy przekroczona pojemność, usuwamy PIERWSZY klucz (`map.keys().next().value`) = najdawniej używany. Wszystko O(1) — `Map` ma O(1) dla has/get/set/delete, a iterator dla pierwszego klucza też O(1). Klasyczna implementacja bez Map wymaga doubly-linked-list + hashmap.

---

## 7. Kolejka z priorytetem (Priority Queue)

> **Zadanie:** Kolejka gdzie element z najwyższym priorytetem wychodzi pierwszy.

```javascript
// Wersja prosta (sortowanie) — O(n log n) na enqueue, czytelna
class PriorityQueue {
  #items = [];

  enqueue(value, priority) {
    this.#items.push({ value, priority });
    this.#items.sort((a, b) => b.priority - a.priority); // wyższy priorytet → przód
  }

  dequeue() {
    return this.#items.shift()?.value;
  }

  peek() { return this.#items[0]?.value; }
  get size() { return this.#items.length; }
  get isEmpty() { return this.#items.length === 0; }
}

// Wersja wydajna — binary heap (max-heap), enqueue/dequeue O(log n)
class PriorityQueueHeap {
  #heap = []; // [{value, priority}]

  #swap(i, j) { [this.#heap[i], this.#heap[j]] = [this.#heap[j], this.#heap[i]]; }

  enqueue(value, priority) {
    this.#heap.push({ value, priority });
    let i = this.#heap.length - 1;
    while (i > 0) {                              // bubble up
      const parent = (i - 1) >> 1;
      if (this.#heap[parent].priority >= this.#heap[i].priority) break;
      this.#swap(i, parent);
      i = parent;
    }
  }

  dequeue() {
    if (this.#heap.length === 0) return undefined;
    const top = this.#heap[0];
    const last = this.#heap.pop();
    if (this.#heap.length > 0) {
      this.#heap[0] = last;
      let i = 0;                                 // sift down
      const n = this.#heap.length;
      while (true) {
        const l = 2 * i + 1, r = 2 * i + 2;
        let largest = i;
        if (l < n && this.#heap[l].priority > this.#heap[largest].priority) largest = l;
        if (r < n && this.#heap[r].priority > this.#heap[largest].priority) largest = r;
        if (largest === i) break;
        this.#swap(i, largest);
        i = largest;
      }
    }
    return top.value;
  }
}

const pq = new PriorityQueue();
pq.enqueue('low', 1);
pq.enqueue('high', 10);
pq.enqueue('mid', 5);
pq.dequeue(); // 'high' → 'mid' → 'low'
```

> **MECHANIZM:** Wersja prosta sortuje przy każdym `enqueue` — O(n log n), ale jasna i wystarczająca dla małych kolejek. **Binary heap** to drzewo zapisane w tablicy: dziecko `i` → rodzic `(i-1)/2`, dzieci `i` → `2i+1`, `2i+2`. Max-heap utrzymuje invariant "rodzic ≥ dzieci". `enqueue` dodaje na koniec i "bubbluje w górę"; `dequeue` zdejmuje korzeń, przenosi ostatni na górę i "siftuje w dół" — oba O(log n). To struktura za `setTimeout` schedulerami i algorytmami (Dijkstra, A*).

---

## 8. `flattenObject` — zagnieżdżony obiekt → dot-notation

> **Zadanie:** `{ a: { b: { c: 1 } } }` → `{ 'a.b.c': 1 }` (i odwrotnie).

```javascript
function flattenObject(obj, prefix = '', result = {}) {
  for (const [key, value] of Object.entries(obj)) {
    const newKey = prefix ? `${prefix}.${key}` : key;
    if (
      value !== null &&
      typeof value === 'object' &&
      !Array.isArray(value) &&     // tablice traktujemy jako liść (zależnie od wymagań)
      !(value instanceof Date)
    ) {
      flattenObject(value, newKey, result); // rekurencja w głąb
    } else {
      result[newKey] = value;               // liść → zapisz z pełną ścieżką
    }
  }
  return result;
}

flattenObject({ a: { b: { c: 1 } }, d: 2, e: { f: [1, 2] } });
// { 'a.b.c': 1, 'd': 2, 'e.f': [1, 2] }

// Odwrotność — unflatten
function unflattenObject(flat) {
  const result = {};
  for (const [path, value] of Object.entries(flat)) {
    const keys = path.split('.');
    keys.reduce((acc, key, i) => {
      if (i === keys.length - 1) {
        acc[key] = value;                   // ostatni klucz → przypisz wartość
      } else {
        acc[key] ??= {};                    // utwórz zagnieżdżenie jeśli brak
      }
      return acc[key];
    }, result);
  }
  return result;
}

unflattenObject({ 'a.b.c': 1, 'd': 2 }); // { a: { b: { c: 1 } }, d: 2 }
```

> **MECHANIZM:** `flatten` rekurencyjnie schodzi w głąb, budując klucz przez konkatenację z `.`; gdy trafi na "liść" (prymityw, tablicę, Date) — zapisuje pełną ścieżkę. `unflatten` dzieli ścieżkę na klucze i `reduce` buduje strukturę zagnieżdżoną, tworząc brakujące poziomy przez `??= {}`. Decyzja "czy tablica to liść" zależy od kontekstu (i18n, form paths zwykle tak). Użycie: spłaszczanie configów, klucze tłumaczeń, ścieżki formularzy (React Hook Form).

---

## 9. Fibonacci z memoizacją

> **Zadanie:** Fibonacci — pokaż naiwną wersję (wolna) i z memoizacją (szybka).

```javascript
// ❌ Naiwna — O(2^n)! fib(40) liczy się sekundami
function fibNaive(n) {
  if (n < 2) return n;
  return fibNaive(n - 1) + fibNaive(n - 2); // te same wartości liczone wielokrotnie
}

// ✅ Memoizacja (top-down) — O(n)
function fibMemo(n, cache = new Map()) {
  if (n < 2) return n;
  if (cache.has(n)) return cache.get(n);
  const result = fibMemo(n - 1, cache) + fibMemo(n - 2, cache);
  cache.set(n, result);
  return result;
}

// ✅ Uniwersalny memoize jako HOF
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}
const fib = memoize(function f(n) {
  return n < 2 ? n : fib(n - 1) + fib(n - 2); // wywołuje zmemoizowaną wersję!
});

// ✅ Iteracyjna (bottom-up) — O(n) czas, O(1) pamięć (najlepsza)
function fibIter(n) {
  let [a, b] = [0, 1];
  for (let i = 0; i < n; i++) [a, b] = [b, a + b];
  return a;
}

fibIter(40); // 102334155 — natychmiast
```

> **MECHANIZM:** Naiwna rekurencja przelicza te same `fib(k)` wykładniczo wiele razy — drzewo wywołań ma 2^n węzłów. **Memoizacja** zapisuje wynik dla każdego `n` raz (`cache`) — drugi raz zwraca z cache → O(n). Kluczowe: zmemoizowana wersja musi wywoływać SIEBIE (`fib`, nie `f`), inaczej rekurencja omija cache. **Iteracyjna** wersja jest najlepsza — O(n) czasu i O(1) pamięci (trzyma tylko dwie ostatnie wartości), bez ryzyka stack overflow.

---

## 10. `Observable` (podstawy RxJS)

> **Zadanie:** Minimalna implementacja Observable z `subscribe` i operatorami `map`/`filter`.

```javascript
class Observable {
  constructor(subscribe) {
    this._subscribe = subscribe; // funkcja (observer) => cleanup
  }

  subscribe(observer) {
    // znormalizuj: pozwól na funkcję LUB obiekt { next, error, complete }
    const safe = typeof observer === 'function' ? { next: observer } : observer;
    const cleanup = this._subscribe({
      next: (v) => safe.next?.(v),
      error: (e) => safe.error?.(e),
      complete: () => safe.complete?.(),
    });
    return { unsubscribe: () => cleanup?.() };
  }

  map(fn) {
    return new Observable(observer =>
      this.subscribe({
        next: v => observer.next(fn(v)),
        error: e => observer.error(e),
        complete: () => observer.complete(),
      }).unsubscribe
    );
  }

  filter(predicate) {
    return new Observable(observer =>
      this.subscribe({
        next: v => predicate(v) && observer.next(v),
        error: e => observer.error(e),
        complete: () => observer.complete(),
      }).unsubscribe
    );
  }

  static fromEvent(target, eventName) {
    return new Observable(observer => {
      const handler = (e) => observer.next(e);
      target.addEventListener(eventName, handler);
      return () => target.removeEventListener(eventName, handler); // cleanup!
    });
  }

  static interval(ms) {
    return new Observable(observer => {
      let i = 0;
      const id = setInterval(() => observer.next(i++), ms);
      return () => clearInterval(id);
    });
  }
}

// Użycie
const sub = Observable.interval(1000)
  .filter(n => n % 2 === 0)
  .map(n => `even: ${n}`)
  .subscribe(console.log); // 'even: 0', 'even: 2', ...

setTimeout(() => sub.unsubscribe(), 5000); // zatrzymaj po 5s
```

> **MECHANIZM:** Observable to "leniwy" strumień — `_subscribe` (producent) odpala się DOPIERO przy `subscribe` (inaczej niż Promise, który jest eager). Każdy operator (`map`/`filter`) zwraca NOWY Observable który subskrybuje poprzedni i transformuje wartości w `next` — tworzy łańcuch. `subscribe` zwraca obiekt z `unsubscribe`, który wywołuje cleanup (np. `clearInterval`, `removeEventListener`) — fundament zarządzania zasobami. To uproszczony model RxJS (push-based, lazy, composable, cancelable).

---

## 11. `groupBy` od zera

> **Zadanie:** Grupuj tablicę po kluczu zwracanym przez funkcję.

```javascript
function groupBy(array, keyFn) {
  return array.reduce((groups, item) => {
    const key = keyFn(item);
    (groups[key] ??= []).push(item); // utwórz tablicę jeśli brak, potem push
    return groups;
  }, {});
}

const people = [
  { name: 'Alice', age: 30, dept: 'Eng' },
  { name: 'Bob', age: 25, dept: 'HR' },
  { name: 'Carol', age: 30, dept: 'Eng' },
];

groupBy(people, p => p.dept);
// { Eng: [Alice, Carol], HR: [Bob] }

groupBy(people, p => p.age >= 30 ? 'senior' : 'junior');
// { senior: [Alice, Carol], junior: [Bob] }

// Wersja z Map (zachowuje kolejność, klucze mogą być obiektami)
function groupByMap(array, keyFn) {
  const map = new Map();
  for (const item of array) {
    const key = keyFn(item);
    if (!map.has(key)) map.set(key, []);
    map.get(key).push(item);
  }
  return map;
}

// Natywne (ES2024): Object.groupBy(people, p => p.dept)
```

> **MECHANIZM:** `reduce` akumuluje obiekt grup. Dla każdego elementu obliczamy klucz, `(groups[key] ??= [])` tworzy tablicę przy pierwszym wystąpieniu klucza (`??=` = przypisz jeśli undefined), potem `push`. Pojedyncze przejście → O(n). Wersja z `Map` zachowuje kolejność wstawiania kluczy i pozwala na klucze nie-string (obiekty). ES2024 dodało natywne `Object.groupBy` i `Map.groupBy`.

---

## 12. `throttle` z leading/trailing edge

> **Zadanie:** Throttle z kontrolą czy wywoływać na początku (leading) i/lub końcu (trailing) okna.

```javascript
function throttle(fn, wait, { leading = true, trailing = true } = {}) {
  let lastCallTime = 0;
  let timeoutId = null;
  let lastArgs = null;

  return function throttled(...args) {
    const now = Date.now();

    // pierwszy raz bez leading → udawaj że "ostatnie wywołanie" było teraz
    if (lastCallTime === 0 && !leading) lastCallTime = now;

    const remaining = wait - (now - lastCallTime);
    lastArgs = args;

    if (remaining <= 0) {
      // okno minęło → wywołaj natychmiast (leading edge)
      if (timeoutId) { clearTimeout(timeoutId); timeoutId = null; }
      lastCallTime = now;
      fn.apply(this, args);
    } else if (trailing && !timeoutId) {
      // w środku okna → zaplanuj wywołanie na koniec (trailing edge)
      timeoutId = setTimeout(() => {
        lastCallTime = leading ? Date.now() : 0;
        timeoutId = null;
        fn.apply(this, lastArgs);
      }, remaining);
    }
  };
}

// leading only — odpala na początku, ignoruje resztę burst (scroll handler)
const onScroll = throttle(handleScroll, 200, { trailing: false });

// trailing only — odpala na końcu (jak debounce, ale gwarantuje rytm)
const onResize = throttle(handleResize, 200, { leading: false });

// Dla porównania — debounce (czeka aż "ucichnie")
function debounce(fn, wait, immediate = false) {
  let timeoutId;
  return function (...args) {
    const callNow = immediate && !timeoutId;
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      timeoutId = null;
      if (!immediate) fn.apply(this, args);
    }, wait);
    if (callNow) fn.apply(this, args);
  };
}
```

> **MECHANIZM:** Throttle gwarantuje MAX 1 wywołanie na `wait` ms. `leading` = wywołaj natychmiast gdy okno minęło (pierwszy event w burst). `trailing` = wywołaj na końcu okna z ostatnimi argumentami (łapie końcowy stan). Śledzimy `lastCallTime` — gdy `now - lastCallTime >= wait`, okno minęło → leading call. W środku okna planujemy trailing call przez `setTimeout(remaining)`. **Debounce vs throttle:** debounce resetuje timer przy każdym wywołaniu (czeka na ciszę — search input); throttle wymusza regularny rytm (scroll/resize). Leading-only throttle ignoruje końcówkę; trailing-only zachowuje się jak debounce z gwarancją rytmu.

---

## 13. `deepEqual` od zera

> **Zadanie:** Porównaj dwie wartości głęboko (struktura + wartości).

```javascript
function deepEqual(a, b) {
  // identyczna referencja lub prymitywy (z obsługą NaN przez Object.is)
  if (Object.is(a, b)) return true;

  // jeśli któreś nie jest obiektem (a nie były ===) → różne
  if (typeof a !== 'object' || a === null ||
      typeof b !== 'object' || b === null) {
    return false;
  }

  // różne konstruktory → różne (np. {} vs [])
  if (a.constructor !== b.constructor) return false;

  // Date
  if (a instanceof Date) return a.getTime() === b.getTime();

  // RegExp
  if (a instanceof RegExp) return a.source === b.source && a.flags === b.flags;

  // Map
  if (a instanceof Map) {
    if (a.size !== b.size) return false;
    for (const [key, val] of a) {
      if (!b.has(key) || !deepEqual(val, b.get(key))) return false;
    }
    return true;
  }

  // Set
  if (a instanceof Set) {
    if (a.size !== b.size) return false;
    for (const val of a) if (!b.has(val)) return false; // uproszczone (prymitywy)
    return true;
  }

  // tablice i obiekty — porównaj klucze i wartości
  const keysA = Reflect.ownKeys(a);
  const keysB = Reflect.ownKeys(b);
  if (keysA.length !== keysB.length) return false;

  return keysA.every(key =>
    Object.prototype.hasOwnProperty.call(b, key) && deepEqual(a[key], b[key])
  );
}

deepEqual({ a: 1, b: { c: [1, 2] } }, { a: 1, b: { c: [1, 2] } }); // true
deepEqual([1, 2, 3], [1, 2, 3]);   // true
deepEqual(NaN, NaN);               // true (Object.is)
deepEqual({ a: 1 }, { a: 1, b: 2 });// false (różna liczba kluczy)
```

> **MECHANIZM:** Najpierw `Object.is` — łapie identyczne referencje i prymitywy (z poprawnym `NaN === NaN` i `+0 ≠ -0`). Jeśli nie równe i któreś nie jest obiektem → różne. Porównanie konstruktorów odrzuca `{} vs []`. Typy specjalne (Date, RegExp, Map, Set) mają własną logikę równości. Dla obiektów/tablic: ta sama liczba kluczy + rekurencyjne porównanie każdej wartości. Produkcyjnie: lodash `isEqual` lub `fast-deep-equal`. Uwaga: ta wersja nie obsługuje cykli (dodaj `seen` WeakMap jak w `deepClone`).

---

## 14. `flatten` tablicy od zera

> **Zadanie:** Spłaszcz zagnieżdżoną tablicę (bez `Array.prototype.flat`).

```javascript
// Rekurencyjnie, dowolna głębokość
function flatten(arr) {
  return arr.reduce((acc, item) =>
    Array.isArray(item)
      ? acc.concat(flatten(item))  // rekurencja dla zagnieżdżonych
      : acc.concat(item),
    []
  );
}
flatten([1, [2, [3, [4, [5]]]]]); // [1, 2, 3, 4, 5]

// Z kontrolą głębokości (jak flat(depth))
function flattenDepth(arr, depth = 1) {
  if (depth < 1) return arr.slice();
  return arr.reduce((acc, item) =>
    Array.isArray(item)
      ? acc.concat(flattenDepth(item, depth - 1))
      : acc.concat(item),
    []
  );
}
flattenDepth([1, [2, [3, [4]]]], 1); // [1, 2, [3, [4]]]
flattenDepth([1, [2, [3, [4]]]], 2); // [1, 2, 3, [4]]

// Iteracyjnie (bez rekurencji — bezpieczne dla głębokich struktur, brak stack overflow)
function flattenIterative(arr) {
  const stack = [...arr];
  const result = [];
  while (stack.length) {
    const next = stack.pop();
    if (Array.isArray(next)) {
      stack.push(...next);    // rozwiń na stos
    } else {
      result.push(next);
    }
  }
  return result.reverse();    // pop odwraca kolejność → przywróć
}

// Generator (lazy — spłaszcza na żądanie)
function* flattenGen(arr) {
  for (const item of arr) {
    if (Array.isArray(item)) yield* flattenGen(item); // yield* deleguje do podgeneratora
    else yield item;
  }
}
[...flattenGen([1, [2, [3]]])]; // [1, 2, 3]
```

> **MECHANIZM:** Rekurencyjna wersja używa `reduce` + `concat`: gdy element to tablica, spłaszcz ją rekurencyjnie i dołącz; inaczej dołącz element. **Iteracyjna** używa stosu zamiast rekurencji — bezpieczna dla bardzo głębokich struktur (rekurencja przepełnia stos wywołań przy ~10k zagnieżdżeń). `pop` + `reverse` zachowuje kolejność. **Generator** z `yield*` (delegacja) jest leniwy — wartości produkowane na żądanie, oszczędza pamięć dla dużych struktur.

---

## SZYBKA ŚCIĄGA — Implementacje od Zera

```
Promise.all   → results[index], licznik completed, fail-fast .catch(reject)
EventEmitter  → Map<event, Set<listener>>; on zwraca unsubscribe; once = wrapper+off
curry         → fn.length (arity); zbieraj args aż >= arity → wywołaj
pipe/compose  → reduce / reduceRight; każda fn unary; acc płynie przez funkcje
deepClone     → WeakMap seen (cykle!); rejestruj PRZED rekurencją; Date/Map/Set osobno
LRU Cache     → Map (kolejność wstawiania); get/put: delete+set na koniec; usuń keys().next()
PriorityQueue → prosta: sort O(n log n); wydajna: binary heap O(log n) bubble/sift
flattenObject → rekurencja, klucz = prefix + '.'; unflatten: split + reduce + ??={}
fibonacci     → naiwna O(2^n); memo O(n); iteracyjna O(n)/O(1) — najlepsza
Observable    → lazy (subscribe odpala); operatory = nowy Observable; unsubscribe = cleanup
groupBy       → reduce; (groups[key] ??= []).push(item); ES2024: Object.groupBy
throttle      → leading (start) / trailing (koniec); lastCallTime + setTimeout(remaining)
deepEqual     → Object.is najpierw; constructor; Date/Map/Set; rekurencja po kluczach
flatten       → reduce+concat / stos iteracyjny / generator yield* (lazy)
```

---

## Najczęstsze "Zaimplementuj od Zera" (TOP 15)

```
1.  Promise.all (+ allSettled, race)
2.  debounce i throttle (z leading/trailing)
3.  curry / partial application
4.  pipe / compose
5.  deepClone (z obsługą cykli)
6.  deepEqual
7.  EventEmitter (on/off/emit/once)
8.  memoize (uniwersalny HOF)
9.  LRU Cache
10. flatten tablicy (+ flattenObject)
11. groupBy
12. Fibonacci z memoizacją
13. bind / call / apply (polyfill)
14. Observable (podstawy RxJS)
15. Priority Queue / Queue / Stack
```
