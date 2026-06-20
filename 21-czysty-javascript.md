# Czysty JavaScript — Senior Level

> Format: pytanie → KOD → **MECHANIZM** (co się dzieje pod spodem) → "Co zwróci?"
>
> JavaScript to fundament. React to tylko abstrakcja na JS. Bez głębokiego rozumienia JS nie można być prawdziwym seniorem.

---

## 1. EVENT LOOP — Najważniejszy Temat

### Q: Opisz Event Loop. Czym różnią się microtaski od macrotasków?

```
┌─────────────────────────────────────────────────────────┐
│                    CALL STACK                           │
│  Synchroniczny kod wykonywany tutaj — LIFO (Last In    │
│  First Out). Gdy pusty → Event Loop bierze z kolejek.  │
└────────────────────────┬────────────────────────────────┘
                         │ gdy pusty
         ┌───────────────▼───────────────┐
         │         MICROTASK QUEUE        │  ← WYŻSZY priorytet
         │  Promise.then/catch/finally    │
         │  queueMicrotask()             │
         │  MutationObserver callback    │
         │  async/await (pod spodem)     │
         └───────────────┬───────────────┘
                         │ gdy pusta
         ┌───────────────▼───────────────┐
         │         MACROTASK QUEUE        │  ← NIŻSZY priorytet
         │  setTimeout / setInterval     │
         │  setImmediate (Node.js)       │
         │  I/O callbacks                │
         │  UI rendering (przeglądarka)  │
         └───────────────────────────────┘
```

**Zasada działania:**
```
1. Wykonaj WSZYSTKO co jest na Call Stack (synchroniczny kod)
2. Wykonaj WSZYSTKIE microtaski (opróżnij kolejkę — nawet nowo dodane!)
3. Przeglądarka renderuje (jeśli potrzeba)
4. Wykonaj JEDEN macrotask
5. Wróć do 2
```

### "Co zwróci?" — Klasyczne pytanie z Event Loop

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

queueMicrotask(() => console.log('4'));

console.log('5');
```

**Odpowiedź:** `1` → `5` → `3` → `4` → `2`

> **Mechanizm:**
> 1. `console.log('1')` → Call Stack → sync → `1`
> 2. `setTimeout` → rejestruje callback w Web APIs → po 0ms trafi do Macrotask Queue
> 3. `Promise.resolve().then(...)` → `.then` callback trafia do Microtask Queue
> 4. `queueMicrotask(...)` → trafia do Microtask Queue
> 5. `console.log('5')` → Call Stack → sync → `5`
> 6. Call Stack pusty → Event Loop bierze Microtask Queue: `3`, potem `4`
> 7. Microtask Queue pusta → Macrotask Queue: `2`
>
> **Dlaczego microtaski przed macrotaskami:** Microtaski to "natychmiastowe następstwo" — Promise to gwarancja asynchroniczności "jak najszybciej po bieżącym kodzie". Macrotaski to "osobne tury" — każda tura = szansa dla przeglądarki na render.

---

### "Co zwróci?" — Zagnieżdżone Promises i setTimeout

```javascript
console.log('start');

setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('promise in timeout'));
}, 0);

Promise.resolve()
  .then(() => {
    console.log('promise 1');
    setTimeout(() => console.log('timeout 2'), 0);
  })
  .then(() => console.log('promise 2'));

console.log('end');
```

**Odpowiedź:** `start` → `end` → `promise 1` → `promise 2` → `timeout 1` → `promise in timeout` → `timeout 2`

> **Mechanizm:** `timeout 2` pojawia się PO `promise in timeout` mimo że `setTimeout` był rejestrowany po `promise in timeout`. Kolejność: sync → wszystkie microtaski (w tym nowo dodane!) → jeden macrotask → znowu microtaski → następny macrotask. `promise in timeout` jest microtaskiem dodanym podczas wykonywania `timeout 1` (macrotask) — więc jest przed `timeout 2`.

---

## 2. CLOSURES — Fundament JS

### Q: Co to jest closure i dlaczego to ważne?

```javascript
function makeCounter(initial = 0) {
  let count = initial; // "zamknięta" zmienna

  return {
    increment: () => ++count,
    decrement: () => --count,
    getCount:  () => count,
    reset:     () => { count = initial; },
  };
}

const counter = makeCounter(10);
counter.increment(); // 11
counter.increment(); // 12
counter.decrement(); // 11
counter.getCount();  // 11
// count jest niedostępne z zewnątrz — prywatna zmienna!
```

> **Mechanizm:** Gdy `makeCounter` kończy działanie, `count` normalnie byłoby GC'owane. Ale funkcje `increment`, `decrement` itp. mają REFERENCJĘ do zakresu (scope) w którym zostały stworzone — ten zakres jest "żywy" dopóki istnieje jakakolwiek funkcja go referująca. To jest closure — funkcja + jej leksykalny zakres.
>
> **Dlaczego ważne:** Closures = prywatny state w JS (przed `#private fields`), module pattern, factory functions, partial application, memoization, event handlery z "zapamiętanym" kontekstem.

---

### "Co zwróci?" — Klasyczna pułapka z var i closures

```javascript
// ❌ Klasyczna pułapka — var w pętli
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// Co wypisze?
```

**Odpowiedź:** `3`, `3`, `3` — nie `0, 1, 2`!

> **Mechanizm:** `var` ma function scope (nie block scope). Jedna zmienna `i` jest dzielona przez wszystkie callbacks. Pętla kończy się zanim setTimeout odpali (Event Loop: najpierw sync). W momencie odpalenia callbacków, `i = 3` (warunek `i < 3` nie spełniony → pętla się skończyła).

```javascript
// ✅ Naprawienie 1: let (block scope — nowe i przy każdej iteracji)
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // 0, 1, 2
}

// ✅ Naprawienie 2: IIFE (closure przechwytuje wartość i)
for (var i = 0; i < 3; i++) {
  ((j) => {
    setTimeout(() => console.log(j), 0); // 0, 1, 2
  })(i);
}

// ✅ Naprawienie 3: bind
for (var i = 0; i < 3; i++) {
  setTimeout(console.log.bind(null, i), 0); // 0, 1, 2
}
```

> **Mechanizm `let`:** `let` tworzy nowe binding dla każdej iteracji pętli — specjalne zachowanie dla `for` loop z `let`. Każdy callback zamyka (close over) inną zmienną `i` ze swojej iteracji.

---

## 3. HOISTING i TDZ (Temporal Dead Zone)

### Q: Czym różni się hoisting var, let, const i function?

```javascript
// var — hoisted AND initialized (undefined)
console.log(x); // undefined (nie błąd!)
var x = 5;
console.log(x); // 5

// let/const — hoisted BUT NOT initialized (TDZ!)
console.log(y); // ❌ ReferenceError: Cannot access 'y' before initialization
let y = 5;

// function declaration — hoisted AND fully initialized
sayHello(); // ✅ "Hello!" — działa przed deklaracją!
function sayHello() { console.log('Hello!'); }

// function expression (var) — hoisted as undefined
greet(); // ❌ TypeError: greet is not a function
var greet = function() { console.log('Hi!'); };
// (var greet jest undefined, wywołanie undefined() → TypeError)
```

> **Mechanizm hoistingu:** JavaScript w fazie kompilacji (przed wykonaniem) "przenosi" deklaracje na górę scope'u. Ale TYLKO deklaracje — nie inicjalizacje.
> - `var x = 5` → hoist: `var x;` (undefined), potem `x = 5` w miejscu
> - `function foo() {}` → cała funkcja jest hoisted (dlatego można używać przed deklaracją)
> - `let/const` → są hoisted do TDZ — istnieją ale nie można ich użyć przed inicjalizacją
>
> **Temporal Dead Zone:** Czas między "wejściem w scope" a "inicjalizacją". `let y` jest "znane" scope'owi od początku bloku, ale dostęp przed `let y = 5;` rzuca ReferenceError. Zaprojektowane celowo — eliminuje błędy z var.

---

### "Co zwróci?" — TDZ i bloki

```javascript
let x = 'global';

{
  console.log(x); // Co tu?
  let x = 'block';
}
```

**Odpowiedź:** `ReferenceError` — nie `'global'`!

> **Mechanizm:** Wewnątrz bloku `{}` istnieje `let x`. Jest hoisted do TDZ na początku bloku. `console.log(x)` jest w TDZ dla lokalnego `x` — nie sięga do globalnego `x` mimo że jest zadeklarowane po nim. TDZ "blokuje" dostęp do zewnętrznego scope'u dla tej zmiennej.

---

## 4. `this` — Kontekst Wywołania

### Q: Wyjaśnij reguły wiązania `this`. Czym różni się arrow function?

```javascript
// REGUŁA 1: Implicit binding — this = obiekt przed kropką
const obj = {
  name: 'Alice',
  greet() {
    console.log(this.name); // 'Alice' — this = obj
  }
};
obj.greet(); // 'Alice'

// Pułapka: wyciągnięcie metody z obiektu
const greet = obj.greet;
greet(); // undefined (lub błąd w strict mode) — this = global/undefined
```

```javascript
// REGUŁA 2: Explicit binding — call/apply/bind
function greet(greeting) {
  console.log(`${greeting}, ${this.name}`);
}
const user = { name: 'Bob' };

greet.call(user, 'Hello');          // 'Hello, Bob' — this = user, args po przecinku
greet.apply(user, ['Hello']);       // 'Hello, Bob' — this = user, args w tablicy
const boundGreet = greet.bind(user); // zwraca NOWĄ funkcję z trwałym this
boundGreet('Hi');                   // 'Hi, Bob'

// call vs apply: call(thisArg, arg1, arg2), apply(thisArg, [arg1, arg2])
// Mnemotechnika: Apply = Array
```

```javascript
// REGUŁA 3: new binding — this = nowo tworzony obiekt
function Person(name) {
  this.name = name;     // this = nowy obiekt
  this.greet = function() { console.log(this.name); };
}
const alice = new Person('Alice');
alice.greet(); // 'Alice'

// Co robi new:
// 1. Tworzy pusty obiekt {}
// 2. Ustawia this = ten obiekt
// 3. Ustawia __proto__ = Person.prototype
// 4. Wykonuje ciało konstruktora
// 5. Zwraca this (chyba że konstruktor zwraca inny obiekt)
```

```javascript
// REGUŁA 4: Arrow function — this z LEKSYKALNEGO scope (brak własnego this)
const obj = {
  name: 'Charlie',
  greetLater() {
    setTimeout(() => {
      console.log(this.name); // 'Charlie' — arrow dziedziczy this z greetLater
    }, 100);
  },
  greetLaterBug() {
    setTimeout(function() {
      console.log(this.name); // undefined! — zwykła funkcja, this = global/undefined
    }, 100);
  }
};

// Arrow function NIE MA własnego this, arguments, super, new.target
// Dlatego: nie możesz użyć arrow jako metody obiektu jeśli potrzebujesz this
const obj2 = {
  name: 'Dan',
  greet: () => console.log(this.name), // ❌ this = global! (nie obj2)
};
obj2.greet(); // undefined
```

> **Priorytet reguł:** `new` > `call/apply/bind` > implicit (przed kropką) > default (global/undefined w strict)
>
> **Arrow function + React:** Event handlery w klasowych komponentach wymagały `this.handleClick = this.handleClick.bind(this)` lub arrow function jako class field. Z hooks — w ogóle nie ma `this`.

---

### "Co zwróci?" — this w różnych kontekstach

```javascript
const obj = {
  value: 42,
  getValue: function() { return this.value; },
  getValueArrow: () => this.value,
  nested: {
    value: 100,
    get: function() { return this.value; },
  }
};

console.log(obj.getValue());         // ?
console.log(obj.getValueArrow());    // ?
console.log(obj.nested.get());       // ?

const fn = obj.getValue;
console.log(fn());                   // ?
```

**Odpowiedź:** `42` → `undefined` → `100` → `undefined` (w strict mode: TypeError)

> `getValue` — implicit: `this = obj` → 42. `getValueArrow` — arrow: `this` z momentu DEFINICJI obiektu = globalny scope → `undefined`. `nested.get` — implicit: `this = obj.nested` → 100. `fn()` — wyrwana z kontekstu, `this = undefined` (strict) lub `window` (non-strict) → undefined/crash.

---

## 5. PROTOTYPY I DZIEDZICZENIE

### Q: Jak działa łańcuch prototypów (prototype chain)?

```javascript
// Każdy obiekt ma __proto__ wskazujący na prototyp
const animal = {
  breathe() { return 'breathing'; }
};

const dog = Object.create(animal); // dog.__proto__ === animal
dog.bark = function() { return 'woof'; };

const myDog = Object.create(dog);

// Łańcuch: myDog → dog → animal → Object.prototype → null
myDog.bark();    // ✅ znaleziony w dog
myDog.breathe(); // ✅ znaleziony w animal
myDog.toString();// ✅ znaleziony w Object.prototype
myDog.nonexist;  // undefined — null osiągnięty, nie ma właściwości

// Sprawdzanie właściwości
'bark' in myDog;               // true (sprawdza łańcuch)
myDog.hasOwnProperty('bark');  // false (tylko własne właściwości)
Object.prototype.hasOwnProperty.call(myDog, 'bark'); // false
Object.hasOwn(myDog, 'bark'); // false (nowoczesne API ES2022)
```

```javascript
// Function.prototype — konstruktory i prototype

function Animal(name) {
  this.name = name;
}
Animal.prototype.breathe = function() {
  return `${this.name} is breathing`;
};

function Dog(name, breed) {
  Animal.call(this, name); // Wywołaj konstruktor rodzica
  this.breed = breed;
}

// Ustaw łańcuch prototypów
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog; // Napraw constructor pointer

Dog.prototype.bark = function() { return 'Woof!'; };

const rex = new Dog('Rex', 'Labrador');
rex.breathe(); // 'Rex is breathing' (z Animal.prototype)
rex.bark();    // 'Woof!' (z Dog.prototype)
rex instanceof Dog;    // true
rex instanceof Animal; // true (sprawdza cały łańcuch)
```

```javascript
// ES6 class — syntactic sugar nad prototypami
class Animal {
  #name; // private field (ES2022)

  constructor(name) {
    this.#name = name;
  }

  get name() { return this.#name; }        // getter
  breathe() { return `${this.#name} breathes`; }
  static create(name) { return new Animal(name); } // static
}

class Dog extends Animal {
  #breed;

  constructor(name, breed) {
    super(name); // MUSI być przed this w konstruktorze
    this.#breed = breed;
  }

  // Polimorfizm — override
  breathe() {
    return `${super.breathe()} (dog style)`; // super.method()
  }

  bark() { return 'Woof!'; }
}

const d = new Dog('Rex', 'Lab');
d.breathe(); // 'Rex breathes (dog style)'
d.name;      // 'Rex' (przez getter)
// d.#name   // ❌ SyntaxError — prywatne pole!
```

> **Mechanizm `class`:** Class to "syntactic sugar" — pod spodem to ta sama prototypalna inheritancja. `extends` ustawia `Dog.prototype.__proto__ = Animal.prototype` i `Dog.__proto__ = Animal` (dla dziedziczenia statycznych metod). `super()` wywołuje konstruktor rodzica i ustawia `this`.
>
> **Private fields `#`:** Prawdziwa prywatność (nie konwencja `_`). Zaimplementowane przez WeakMap wewnętrznie — nie ma do nich dostępu nawet przez reflection/Proxy. `'#name' in obj` też rzuca błąd.

---

## 6. PROMISES — Głęboka Analiza

### Q: Jak działa Promise? Zaimplementuj uproszczoną wersję.

```javascript
// Stany Promise: pending → fulfilled | rejected (nieodwracalne!)

// Promise.all — wszystkie lub nic
const [users, products] = await Promise.all([
  fetchUsers(),
  fetchProducts(),
]);
// Jeśli KTÓRYKOLWIEK rzuci — całość rzuca (fail-fast)
// Wyniki w KOLEJNOŚCI argumentów (nie kolejności zakończenia)

// Promise.allSettled — czekaj na wszystkich, zbierz wyniki
const results = await Promise.allSettled([
  fetchUsers(),
  fetchProducts(),   // może się nie powieść
]);
results.forEach(result => {
  if (result.status === 'fulfilled') console.log(result.value);
  else console.log(result.reason); // błąd bez rzucania!
});
// Dobry gdy: N requestów niezależnych, chcesz wszystkie wyniki (sukcesy i błędy)

// Promise.race — pierwszy który się zakończy (sukces LUB błąd)
const result = await Promise.race([
  fetchWithTimeout(url),
  new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Timeout')), 5000)
  ),
]);
// Timeout pattern! Jeśli fetch trwa > 5s → reject

// Promise.any — pierwszy SUKCES (ignoruje błędy)
const fastest = await Promise.any([
  fetchFromCDN1(url),
  fetchFromCDN2(url),
  fetchFromCDN3(url),
]);
// Rzuca AggregateError jeśli WSZYSTKIE się nie powiodą
// Dobry gdy: parallel requests, chcesz najszybszego

// Promise.any vs Promise.race:
// race: pierwszy fulfilled LUB rejected
// any:  pierwszy fulfilled (ignoruje rejected)
```

```javascript
// Implementacja uproszczonego Promise (często na rozmowach!)
class MyPromise {
  #state = 'pending';
  #value;
  #callbacks = [];

  constructor(executor) {
    const resolve = (value) => {
      if (this.#state !== 'pending') return;
      this.#state = 'fulfilled';
      this.#value = value;
      this.#callbacks.forEach(cb => cb.onFulfilled?.(value));
    };

    const reject = (reason) => {
      if (this.#state !== 'pending') return;
      this.#state = 'rejected';
      this.#value = reason;
      this.#callbacks.forEach(cb => cb.onRejected?.(reason));
    };

    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }

  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      const handle = () => {
        try {
          if (this.#state === 'fulfilled' && onFulfilled) {
            resolve(onFulfilled(this.#value));
          } else if (this.#state === 'rejected' && onRejected) {
            resolve(onRejected(this.#value));
          } else if (this.#state === 'fulfilled') {
            resolve(this.#value);
          } else {
            reject(this.#value);
          }
        } catch (err) {
          reject(err);
        }
      };

      if (this.#state === 'pending') {
        this.#callbacks.push({ onFulfilled: handle, onRejected: handle });
      } else {
        // Microtask — .then jest zawsze async!
        queueMicrotask(handle);
      }
    });
  }

  catch(onRejected) {
    return this.then(undefined, onRejected);
  }
}
```

> **Mechanizm `.then` jest zawsze async:** Nawet `Promise.resolve(42).then(v => v)` — callback `v => v` nie wykona się synchronicznie. Jest dodany do Microtask Queue. To gwarantuje przewidywalne zachowanie.

---

## 7. ASYNC/AWAIT — Pułapki

### Q: Jakie są częste błędy przy async/await?

```javascript
// PUŁAPKA 1: await w pętli — sequential zamiast parallel!
// ❌ Sequential — każdy await czeka na poprzedni (3 × 1s = 3s total)
async function fetchAll(ids) {
  const results = [];
  for (const id of ids) {
    results.push(await fetchUser(id)); // Każdy await blokuje pętlę!
  }
  return results;
}

// ✅ Parallel — wszystkie fetche równolegle (max 1s total)
async function fetchAll(ids) {
  const promises = ids.map(id => fetchUser(id)); // Uruchom wszystkie
  return Promise.all(promises);                   // Poczekaj na wszystkie
}

// ✅ Lub zwięźlej:
const results = await Promise.all(ids.map(fetchUser));
```

```javascript
// PUŁAPKA 2: Nieobsłużony błąd w async funkcji = unhandled rejection
async function badFunction() {
  throw new Error('oops');
}

badFunction(); // ❌ Unhandled Promise Rejection!
// async function zawsze zwraca Promise — ignorując go, ignorujesz błąd

// ✅
try {
  await badFunction();
} catch (err) {
  console.error(err);
}
// lub
badFunction().catch(err => console.error(err));
```

```javascript
// PUŁAPKA 3: await w Promise constructor — anty-pattern
// ❌ "Explicit Promise Constructor" anty-pattern
function fetchData() {
  return new Promise(async (resolve, reject) => { // async executor!
    try {
      const data = await fetch('/api/data');
      resolve(data);
    } catch (err) {
      reject(err);
    }
    // Problem: jeśli executor rzuci przed reject, Promise nigdy nie się nie odrzuci!
  });
}

// ✅ Po prostu zwróć async function
async function fetchData() {
  const data = await fetch('/api/data');
  return data; // async function automatycznie opakowuje w Promise
}
```

```javascript
// PUŁAPKA 4: try/catch nie łapie błędów w non-await Promises
async function example() {
  try {
    fetchUser(id).then(u => {
      throw new Error('error in then'); // ❌ NIE złapane przez try/catch!
    });
  } catch (err) {
    // Nie trafi tutaj!
  }

  // ✅ await czyni Promise "widzialnym" dla try/catch
  try {
    const user = await fetchUser(id);
  } catch (err) {
    // Złapane!
  }
}
```

```javascript
// PUŁAPKA 5: Zwracanie vs await w return
async function withoutAwait() {
  try {
    return fetchUser(); // Promise wrócony — ale try/catch NIE łapie błędu!
  } catch (err) {
    // Nigdy nie trafi tutaj jeśli fetchUser() rzuci po return
  }
}

async function withAwait() {
  try {
    return await fetchUser(); // ✅ await "rozpakuje" Promise wewnątrz try/catch
  } catch (err) {
    // Złapane!
  }
}
// return await = konieczne gdy masz try/catch w async funkcji!
// Bez return await: Promise jest zwracany PRZED try/catch go "złapie"
```

> **Mechanizm `return await`:** `return fetchUser()` — funkcja kończy się i zwraca Promise. try/catch opuszcza swój kontekst. Gdy Promise się odrzuci — nie ma już try/catch do złapania. `return await fetchUser()` — `await` "rozpakowuje" Promise W scope'ie try/catch. Jeśli odrzucony — try/catch łapie. Minimalny overhead warty bezpieczeństwa.

---

## 8. GENERATORY I ITERATORY

### Q: Co to są generatory? Kiedy używasz?

```javascript
// Generator = funkcja która może być "wstrzymana" i wznawiana
function* counter(start = 0) {
  let i = start;
  while (true) {       // Nieskończona pętla — OK bo yield "wstrzymuje"
    const reset = yield i; // yield zwraca i "na zewnątrz", może też otrzymać wartość
    if (reset) {
      i = start;
    } else {
      i++;
    }
  }
}

const gen = counter(5);
gen.next();         // { value: 5,  done: false }
gen.next();         // { value: 6,  done: false }
gen.next(true);     // { value: 5,  done: false } — reset! (true przekazane do yield)
gen.next();         // { value: 6,  done: false }

// Iteracja po generatorze
function* range(start, end, step = 1) {
  for (let i = start; i < end; i += step) {
    yield i;
  }
}

[...range(0, 10, 2)]  // [0, 2, 4, 6, 8]
for (const n of range(1, 4)) console.log(n); // 1, 2, 3

// Symbol.iterator — uczyń obiekt iterowalnym
class LinkedList {
  constructor() { this.head = null; }

  add(value) { /* ... */ }

  [Symbol.iterator]() { // Implementuj iterator protocol
    let current = this.head;
    return {
      next() {
        if (current) {
          const value = current.value;
          current = current.next;
          return { value, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
}

const list = new LinkedList();
for (const item of list) { /* działa! */ }
[...list]; // działa!
```

> **Mechanizm:** Generator function (`function*`) zwraca Generator obiekt. Każde `next()` wykonuje kod do następnego `yield` — tam się zatrzymuje i zwraca `{ value, done }`. Stan (zmienne lokalne, miejsce wykonania) jest zachowany między `next()`. To korutyny (coroutines) w JS.
>
> **Zastosowania:** Lazy sequences (nieskończone ciągi), paginacja (pobieraj kolejne strony na żądanie), async control flow (starsze: redux-saga używa generatorów), custom iterables.

---

## 9. WeakMap, WeakRef i FinalizationRegistry

### Q: Czym WeakMap różni się od Map?

```javascript
// Map — silna referencja → zapobiega GC
const map = new Map();
let obj = { data: 'important' };
map.set(obj, 'metadata');
obj = null; // obj = null... ale Map NADAL trzyma referencję!
// { data: 'important' } NIE zostanie GC'owany

// WeakMap — słaba referencja → nie zapobiega GC
const weakMap = new WeakMap();
let obj = { data: 'important' };
weakMap.set(obj, 'metadata');
obj = null; // Gdy obj = null i brak innych referencji...
// { data: 'important' } MOŻE zostać GC'owany → wpis z WeakMap automatycznie usunięty

// WeakMap: klucze TYLKO obiekty, nie iterowalny, brak .size
// Map: klucze cokolwiek, iterowalny, ma .size

// Typowe użycie: przechowywanie metadanych dla obiektów bez memory leak
const cache = new WeakMap();

function processElement(element) {
  if (cache.has(element)) return cache.get(element);

  const result = heavyComputation(element);
  cache.set(element, result); // Gdy element jest usunięty z DOM → cache automatycznie czyszczony
  return result;
}
```

```javascript
// WeakRef — słaba referencja do obiektu
let obj = { big: new Array(1_000_000).fill(0) };
const ref = new WeakRef(obj);

// Odczyt: .deref() zwraca obiekt LUB undefined (jeśli GC go zebrał)
const derefed = ref.deref();
if (derefed) {
  // Obiekt nadal żyje
  derefed.big.length;
} else {
  // Został GC'owany
}

obj = null; // Zwolnij silną referencję → GC może teraz zebrać

// FinalizationRegistry — callback gdy obiekt zostanie GC'owany
const registry = new FinalizationRegistry((heldValue) => {
  console.log(`${heldValue} was garbage collected`);
});

let target = { data: 'example' };
registry.register(target, 'my-object-name');
target = null;
// Kiedyś (niedeterministycznie): "my-object-name was garbage collected"

// Uwaga: WeakRef + FinalizationRegistry — używaj ostrożnie!
// GC jest niedeterministyczny — nie buduj na nim logiki biznesowej
// Użycie: cache, memory-sensitive datastores, debugging memory leaks
```

> **Mechanizm GC:** JavaScript Garbage Collector zbiera obiekty gdy nie ma do nich ŻADNEJ "silnej" referencji (normalnej zmiennej). WeakMap/WeakSet/WeakRef trzymają "słabe" referencje — GC ignoruje je przy decydowaniu czy zbierać obiekt. Efekt: cache w WeakMap automatycznie usuwa martwe wpisy bez ręcznego sprzątania.

---

## 10. PROXY i REFLECT

### Q: Co to jest Proxy i do czego służy?

```javascript
// Proxy = "przechwytywacz" — interceptuje operacje na obiekcie
const handler = {
  get(target, prop, receiver) {
    console.log(`Getting ${prop}`);
    return Reflect.get(target, prop, receiver); // Delegate do oryginalnego obiektu
  },
  set(target, prop, value, receiver) {
    if (typeof value !== 'number') throw new TypeError('Value must be number');
    console.log(`Setting ${prop} = ${value}`);
    return Reflect.set(target, prop, value, receiver);
  },
  has(target, prop) {
    return prop in target; // 'prop' in proxy
  },
  deleteProperty(target, prop) {
    console.log(`Deleting ${prop}`);
    return Reflect.deleteProperty(target, prop);
  }
};

const target = { x: 1, y: 2 };
const proxy = new Proxy(target, handler);

proxy.x;          // "Getting x" → 1
proxy.z = 3;      // "Setting z = 3"
proxy.z = 'abc';  // ❌ TypeError: Value must be number
'x' in proxy;     // true
```

```javascript
// Zastosowanie 1: Walidacja / Type safety w runtime
function createValidated(schema) {
  return new Proxy({}, {
    set(target, prop, value) {
      const validator = schema[prop];
      if (validator && !validator(value)) {
        throw new Error(`Invalid value for ${prop}: ${value}`);
      }
      target[prop] = value;
      return true;
    }
  });
}

const user = createValidated({
  age: v => typeof v === 'number' && v >= 0 && v < 150,
  email: v => /\S+@\S+\.\S+/.test(v),
});
user.age = 25;       // ✅
user.age = -1;       // ❌ Error
user.email = 'test'; // ❌ Error

// Zastosowanie 2: Reactive data (jak Vue 3 reactivity!)
function reactive(obj, onChange) {
  return new Proxy(obj, {
    set(target, prop, value) {
      const old = target[prop];
      target[prop] = value;
      if (old !== value) onChange(prop, value, old);
      return true;
    }
  });
}

const state = reactive({ count: 0 }, (prop, newVal) => {
  console.log(`${prop} changed to ${newVal}`);
  renderUI(); // Re-render gdy state się zmienia
});

state.count++; // "count changed to 1" + renderUI()

// Zastosowanie 3: Memoization / lazy initialization
function lazyInit(factory) {
  let initialized = false;
  let instance;
  return new Proxy({}, {
    get(_, prop) {
      if (!initialized) {
        instance = factory();
        initialized = true;
      }
      return instance[prop];
    }
  });
}
```

> **Mechanizm Proxy:** Proxy przechwytuje 13 "traps" (pułapek): get, set, has, deleteProperty, apply, construct, getPrototypeOf, setPrototypeOf, isExtensible, preventExtensions, getOwnPropertyDescriptor, defineProperty, ownKeys. Każdy trap to interceptor dla konkretnej operacji JS. `Reflect` to "lustrzane API" — odpowiednik każdego trapu który deleguje do oryginalnego zachowania.
>
> **Vue 3 + Proxy:** Vue 3 zastąpiło `Object.defineProperty` (Vue 2) z Proxy dla reactivity. Efekt: Vue 3 może wykrywać dodawanie nowych właściwości, zmiany w tablicach (push, pop) — czego Vue 2 nie mogło.

---

## 11. COERCION — Pułapki Typów

### "Co zwróci?" — Typ Coercion

```javascript
// == vs ===
console.log(0 == false);    // true  — false → 0
console.log('' == false);   // true  — '' → 0, false → 0
console.log(null == 0);     // false — null == tylko null i undefined!
console.log(null == undefined); // true — jedyny wyjątek
console.log(NaN == NaN);    // false — NaN !== NaN zawsze!
console.log(NaN === NaN);   // false — użyj Number.isNaN()

// Dodawanie — string vs number
console.log(1 + '2');       // '12' — number → string (konkatenacja)
console.log('3' - 1);       // 2   — string → number (tylko + powoduje string coercion)
console.log(true + true);   // 2   — boolean → number
console.log([] + []);       // ''  — [] → '' (Array.toString())
console.log([] + {});       // '[object Object]'
console.log({} + []);       // '[object Object]' (jako wyrażenie) LUB 0 (jako statement!)

// typeof
console.log(typeof null);        // 'object' — bug w JS (historyczny!)
console.log(typeof undefined);   // 'undefined'
console.log(typeof function(){}); // 'function' (nie 'object'!)
console.log(typeof NaN);         // 'number'  — NaN to liczba "Not a Number"
console.log(typeof []);          // 'object'

// Sprawdzenie tablicy
Array.isArray([]);      // true — jedyna pewna metoda
[] instanceof Array;    // true — ale zawodzi przy cross-frame
Object.prototype.toString.call([]); // '[object Array]'
```

```javascript
// Falsy values (tylko te 8!):
// false, 0, -0, 0n (BigInt), '', "", ``, null, undefined, NaN

// Truthy: wszystko inne — w tym:
if ([]) console.log('array is truthy!');   // ✅ wypisze
if ({}) console.log('object is truthy!');  // ✅ wypisze
if ('0') console.log("'0' is truthy!");    // ✅ wypisze (string z jednym znakiem)
if (0) {}  // falsy
if ('') {} // falsy

// Nullish coalescing ?? vs || (kluczowa różnica!)
const a = 0 || 'default';   // 'default' — 0 jest falsy!
const b = 0 ?? 'default';   // 0         — ?? sprawdza tylko null/undefined

const c = '' || 'default';  // 'default' — '' jest falsy
const d = '' ?? 'default';  // ''        — '' nie jest null/undefined

// Logical Assignment (ES2021)
let x = null;
x ??= 'default';  // x = 'default' (przypisz jeśli null/undefined)

let y = 0;
y ||= 100;        // y = 100 (przypisz jeśli falsy)

let z = 1;
z &&= z * 2;      // z = 2 (przypisz jeśli truthy)
```

> **Mechanizm `==` (Abstract Equality):** JavaScript wykonuje Type Coercion gdy typy się różnią. Algorytm: jeśli jeden operand to string a drugi number → string → number. Jeśli boolean → number (true→1, false→0). `null == undefined` → wyjątek specjalny. `null/undefined == czegokolwiek-innego` → false.
>
> **Dlaczego `{} + []` daje różne wyniki:** Jako statement (pierwsza linia), `{}` jest interpretowane jako pusty blok kodu, a `+ []` to `+[]` = `+''` = `0`. Jako wyrażenie (w funkcji, po `=`), `{} + []` to `({}) + []` = `'[object Object]' + ''` = `'[object Object]'`.

---

## 12. DESTRUKTURYZACJA I SPREAD/REST

```javascript
// Destrukturyzacja z defaultami i renaming
const { name: userName = 'Anonymous', age = 0, ...rest } = user;
// rename: name → userName, default: 0 jeśli age === undefined

// Nested destructuring
const { address: { city, country = 'PL' } = {} } = user;
// = {} zapobiega błędowi gdy address jest undefined

// Array destructuring
const [first, , third, ...remaining] = [1, 2, 3, 4, 5];
// first=1, pomiń 2, third=3, remaining=[4,5]

// Swap bez temp
let a = 1, b = 2;
[a, b] = [b, a]; // a=2, b=1 — elegant!

// Function params destructuring
function createUser({
  name,
  email,
  role = 'user',
  permissions = [],
}: {
  name: string;
  email: string;
  role?: string;
  permissions?: string[];
}) {
  // Wyraźne API, wartości domyślne, TypeScript-friendly
}

// Spread — shallow copy
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5]; // [1, 2, 3, 4, 5] — nowa tablica

const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3, b: 99 }; // { a:1, b:99, c:3 } — b nadpisane

// UWAGA: spread to shallow copy!
const nested = { a: { b: 1 } };
const copy = { ...nested };
copy.a.b = 99;
console.log(nested.a.b); // 99 — shallow! To ta sama referencja {b:1}

// Deep clone (ES2022+)
const deepCopy = structuredClone(nested); // ✅ Prawdziwy deep clone
deepCopy.a.b = 99;
console.log(nested.a.b); // 1 — bezpieczny!
// structuredClone: klonuje Date, Map, Set, RegExp, ArrayBuffer
// NIE klonuje: Functions, DOM nodes, class instances (traci metody)
```

> **`structuredClone` vs `JSON.parse(JSON.stringify(obj))`:**
> JSON: nie obsługuje `undefined`, `Date` → string, `Map/Set` → `{}`, funkcje gubione, circular reference → błąd.
> `structuredClone`: obsługuje Date, Map, Set, ArrayBuffer, RegExp, circular references. Nie obsługuje funkcji.

---

## 13. MODUŁY — ES Modules vs CommonJS

```javascript
// ES Modules (ESM) — STATYCZNE, tree-shakeable
import { format } from 'date-fns';          // Named import
import defaultExport from './module';        // Default import
import * as all from './module';             // Namespace import
import type { User } from './types';         // TypeScript only — zero runtime

// Dynamic import (lazy)
const module = await import('./heavyModule');
const { heavyFn } = await import('./heavyModule');

// Export
export const PI = 3.14159;
export function add(a, b) { return a + b; }
export default class Calculator { }
export { PI, add }; // re-export po nazwie
export { PI as piValue }; // rename przy export

// CommonJS (Node.js, starszy kod)
const { format } = require('date-fns');   // DYNAMICZNY — może być warunkowy!
module.exports = { PI, add };

// Kluczowe różnice:
// ESM: statyczny (parsowany przed wykonaniem) → tree shaking, top-level await
// CJS: dynamiczny (ejecuted) → require() może być w if-ie, pętli
// ESM: 'use strict' domyślnie
// ESM: __dirname/__filename niedostępne (używaj import.meta.url)
// ESM: pliki .mjs lub "type": "module" w package.json

// Top-level await (tylko ESM!)
const data = await fetch('/api/config').then(r => r.json());
export const config = data; // Moduł "czeka" zanim będzie dostępny dla importerów
```

> **Mechanizm tree shaking:** ESM importy są statyczne — bundler (Webpack/Rollup/Vite) WIDZI dokładnie co jest importowane przed wykonaniem. Nieużywane exporty = "dead code" = usunięte z bundle. CJS `require()` jest dynamiczny — bundler nie może bezpiecznie usunąć bo może być używane warunkowo.

---

## 14. KLASY — Zaawansowane Wzorce

```javascript
// Mixins — kompozycja zachowań (alternatywa dla wielokrotnego dziedziczenia)
const Serializable = (Base) => class extends Base {
  serialize() {
    return JSON.stringify(this);
  }
  static deserialize(json) {
    return Object.assign(new this(), JSON.parse(json));
  }
};

const Validatable = (Base) => class extends Base {
  validate() {
    return Object.keys(this).every(key => this[key] !== null);
  }
};

class Entity {
  constructor(id) { this.id = id; }
}

class User extends Serializable(Validatable(Entity)) {
  constructor(id, name) {
    super(id);
    this.name = name;
  }
}

const user = new User(1, 'Alice');
user.serialize();  // '{"id":1,"name":"Alice"}'
user.validate();   // true

// Static fields i methods
class Config {
  static #instance = null;  // Singleton pattern

  static getInstance() {
    if (!Config.#instance) {
      Config.#instance = new Config();
    }
    return Config.#instance;
  }

  // Class fields (ES2022) — definicja poza konstruktorem
  apiUrl = import.meta.env.VITE_API_URL;
  timeout = 5000;

  // Private methods
  #validateUrl(url) { return url.startsWith('https'); }
}

// Abstract-like klasa
class AbstractShape {
  area() { throw new Error('area() must be implemented'); }

  // Template method pattern
  describe() {
    return `This shape has area: ${this.area()}`;
  }
}

class Circle extends AbstractShape {
  constructor(r) { super(); this.r = r; }
  area() { return Math.PI * this.r ** 2; }
}
```

---

## 15. ZAAWANSOWANE WZORCE FUNKCYJNE

### Currying, Partial Application, Compose/Pipe

```javascript
// Currying — funkcja N-arg → N jednoargowych funkcji
const curry = (fn) => {
  const arity = fn.length; // Liczba oczekiwanych argumentów

  return function curried(...args) {
    if (args.length >= arity) {
      return fn(...args); // Mamy wszystkie argumenty — wywołaj
    }
    return (...moreArgs) => curried(...args, ...moreArgs); // Poczekaj na resztę
  };
};

const add = curry((a, b, c) => a + b + c);
add(1)(2)(3);    // 6
add(1, 2)(3);    // 6
add(1)(2, 3);    // 6
add(1, 2, 3);    // 6

// Partial application — "zamroź" część argumentów
const multiply = (a, b) => a * b;
const double = multiply.bind(null, 2);   // a = 2, czekaj na b
const triple = multiply.bind(null, 3);
double(5);  // 10
triple(5);  // 15

// Bez bind — przez closure
const partial = (fn, ...presetArgs) =>
  (...laterArgs) => fn(...presetArgs, ...laterArgs);

const addTax = partial((tax, price) => price * (1 + tax), 0.23);
addTax(100); // 123

// Compose i Pipe
const compose = (...fns) => (x) => fns.reduceRight((v, f) => f(v), x);
const pipe    = (...fns) => (x) => fns.reduce((v, f) => f(v), x);

const transform = pipe(
  (x) => x.trim(),
  (x) => x.toLowerCase(),
  (x) => x.replace(/\s+/g, '-'),
);
transform('  Hello World  '); // 'hello-world'
```

```javascript
// Memoization — cache wyników funkcji
function memoize(fn) {
  const cache = new Map();

  return function(...args) {
    const key = JSON.stringify(args); // Uwaga: JSON.stringify nie jest O(1)!

    if (cache.has(key)) {
      return cache.get(key);
    }

    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

// Lub z WeakMap dla obiektów (automatyczny cleanup!)
function memoizeWeak(fn) {
  const cache = new WeakMap();

  return function(arg) { // Tylko 1 argument (object)
    if (cache.has(arg)) return cache.get(arg);
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}

// Implementacja debounce od podstaw (często pytane!)
function debounce(fn, delay) {
  let timeoutId;

  return function(...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  };
}

// Throttle — max 1 wywołanie na X ms
function throttle(fn, limit) {
  let inThrottle = false;

  return function(...args) {
    if (!inThrottle) {
      fn.apply(this, args);
      inThrottle = true;
      setTimeout(() => { inThrottle = false; }, limit);
    }
  };
}
```

> **Debounce vs Throttle:** Debounce = "poczekaj X ms po ostatnim wywołaniu" (szukarka, autosave). Throttle = "max 1 wywołanie na X ms" (scroll handler, resize). Debounce skupia burst aktywności w jedno wywołanie. Throttle gwarantuje regularny rytm.

---

## 16. NOWE API JAVASCRIPTU (ES2020–2024)

```javascript
// Optional chaining ?. (ES2020)
const city = user?.address?.city; // undefined zamiast TypeError
const fn = obj?.method?.();       // Wywołanie jeśli istnieje
const item = arr?.[0];            // Bezpieczny dostęp do tablicy

// Nullish coalescing ?? (ES2020) — TYLKO null i undefined
const name = user.name ?? 'Anonymous';
const count = 0 ?? 10;  // 0! (nie 10 — bo 0 nie jest null/undefined)

// globalThis (ES2020) — globalne this niezależnie od środowiska
// Browser: window, Node.js: global, Worker: self → globalThis = zawsze działa

// String.matchAll (ES2020) — wszystkie dopasowania z grupami
const text = 'cat bat sat fat';
const regex = /([cbsf]at)/g;
const matches = [...text.matchAll(regex)];
// [['cat', 'cat'], ['bat', 'bat'], ['sat', 'sat'], ['fat', 'fat']]
// Każde dopasowanie to tablica [fullMatch, group1, group2, ...]

// Promise.allSettled (ES2020) — patrz sekcja Promises

// Logical assignment (ES2021)
x ??= defaultValue;  // x = x ?? defaultValue
x ||= fallback;      // x = x || fallback
x &&= transform(x);  // x = x && transform(x)

// WeakRef, FinalizationRegistry (ES2021) — patrz sekcja WeakMap

// Array.at() (ES2022) — ujemne indeksy
[1, 2, 3].at(-1);   // 3 (ostatni)
[1, 2, 3].at(-2);   // 2
'hello'.at(-1);      // 'o'

// Object.hasOwn() (ES2022) — bezpieczniejszy niż hasOwnProperty
Object.hasOwn(obj, 'prop'); // Nie rzuca gdy prototype.hasOwnProperty jest nadpisany

// structuredClone (ES2022) — patrz sekcja Destrukturyzacja

// Error cause (ES2022)
try {
  await fetchUser(id);
} catch (err) {
  throw new Error('Failed to load user', { cause: err }); // Zachowaj oryginalny błąd
}
// err.cause → oryginalny błąd (stack trace chain)

// Array.findLast / findLastIndex (ES2023)
[1, 2, 3, 4].findLast(x => x % 2 === 0);      // 4 (od końca)
[1, 2, 3, 4].findLastIndex(x => x % 2 === 0); // 3

// Array.toSorted / toReversed / toSpliced / with (ES2023) — NIEMUTATUJĄCE!
const arr = [3, 1, 2];
arr.toSorted();           // [1, 2, 3] — NOWA tablica (arr niezmienione!)
arr.toReversed();         // [2, 1, 3] — NOWA tablica
arr.with(1, 99);          // [3, 99, 2] — NOWA tablica, zamień index 1 na 99

// Object.groupBy / Map.groupBy (ES2024)
const people = [
  { name: 'Alice', dept: 'Eng' },
  { name: 'Bob',   dept: 'HR' },
  { name: 'Carol', dept: 'Eng' },
];
const byDept = Object.groupBy(people, p => p.dept);
// { Eng: [Alice, Carol], HR: [Bob] }

// Promise.withResolvers (ES2024)
const { promise, resolve, reject } = Promise.withResolvers();
// Zamiast: let resolve, reject; const p = new Promise((res, rej) => { resolve=res; reject=rej; })
// Przydatne gdy chcesz resolve/reject poza konstruktorem

// Temporal (Stage 3) — zastąpi Date
// import { Temporal } from '@js-temporal/polyfill';
// const now = Temporal.Now.plainDateTimeISO();
// Date ma setki bugów — Temporal rozwiązuje timezone, DST, formatting

// using — explicit resource management (Stage 3, TS 5.2)
// {
//   using conn = getConnection(); // Automatyczny cleanup gdy scope kończy
//   conn.query('...');
// } // conn[Symbol.dispose]() wywoływane automatycznie
```

---

## 17. GARBAGE COLLECTION I MEMORY LEAKS (Pure JS)

```javascript
// Jak działa GC: Mark & Sweep
// 1. Mark: zacznij od "roots" (global, call stack)
// 2. Przejdź przez wszystkie referencje osiągalne z roots
// 3. Sweep: usuń wszystko co nie było osiągalne

// Memory Leak 1: Globalne zmienne (niezamierzony global scope)
function leaky() {
  // ❌ Brak var/let/const → window.accidentalGlobal!
  accidentalGlobal = 'this lives forever';
}

// Memory Leak 2: Closures trzymające duże dane
function createLeak() {
  const bigData = new Array(1_000_000).fill('🚨');

  return function tiny() {
    // tiny używa tylko "hello" — ale bigData jest w scope!
    // Garbage Collector nie może usunąć bigData dopóki tiny żyje
    return 'hello';
  };
}

// ✅ Naprawienie
function noLeak() {
  const bigData = new Array(1_000_000).fill('🚨');
  const result = process(bigData); // Użyj i zwolnij
  // bigData = null; // Opcjonalnie — ale po tym bloku i tak GC'owane

  return function tiny() { return result; }; // Tylko wynik, nie bigData
}

// Memory Leak 3: Usunięte elementy DOM nadal trzymane w JS
const elements = { button: document.getElementById('btn') };
document.body.removeChild(elements.button);
// DOM node usunięty z dokumentu, ALE elements.button nadal ma referencję!
// GC nie może zebrać → leak
elements.button = null; // ✅ Zwolnij referencję

// Memory Leak 4: Event listeners na globalnych obiektach
// ❌ window.addEventListener bez removeEventListener → leak
// (patrz 09-react-advanced.md sekcja Memory Leaks dla React-specific)

// Wykrywanie: Chrome DevTools → Memory tab → Take Heap Snapshot
// Różnica między snapshotami = obiekty które rosną = potencjalne leaki
```

---

## 18. "CO ZWRÓCI?" — 15 Klasycznych Pytań

```javascript
// 1. typeof
typeof undefined   // 'undefined'
typeof null        // 'object'  ← bug!
typeof []          // 'object'
typeof {}          // 'object'
typeof function(){} // 'function'
typeof NaN         // 'number'
typeof 42n         // 'bigint'
typeof Symbol()    // 'symbol'

// 2. Equality traps
null == undefined   // true
null === undefined  // false
NaN === NaN         // false
+0 === -0           // true  (ale Object.is(+0,-0) = false!)
[] == ![]           // true  (![] = false, [] == false → '' == 0 → true)

// 3. String/number coercion
+'3'           // 3     (unary + konwertuje)
+''            // 0
+null          // 0
+undefined     // NaN
+{}            // NaN
+[]            // 0
+[1]           // 1
+[1,2]         // NaN

// 4. Prototypy
[] instanceof Array        // true
[] instanceof Object       // true  (Array dziedziczy z Object!)
function(){} instanceof Function  // true
Function instanceof Object // true

// 5. Hoisting
var x = 1;
function foo() {
  console.log(x); // undefined — lokalne x hoisted, ale nie initialized
  var x = 2;
  console.log(x); // 2
}
foo();

// 6. this w metodach
const obj = {
  x: 42,
  getX() { return this.x; },
  getXArrow: () => this.x,
};
obj.getX();       // 42
obj.getXArrow();  // undefined (arrow this = module/global scope)

// 7. Closures i pętle
const fns = [];
for (var i = 0; i < 3; i++) fns.push(() => i);
fns[0](); fns[1](); fns[2](); // 3, 3, 3 (var!)

const fns2 = [];
for (let i = 0; i < 3; i++) fns2.push(() => i);
fns2[0](); fns2[1](); fns2[2](); // 0, 1, 2 (let!)

// 8. Promise ordering
async function main() {
  console.log('1');
  await Promise.resolve();
  console.log('2');
  await new Promise(r => setTimeout(r, 0));
  console.log('3');
}
main();
console.log('4');
// 1 → 4 → 2 → 3

// 9. Spread i mutowalność
const a = [1, [2, 3]];
const b = [...a];
b[0] = 99;
b[1][0] = 99;
console.log(a[0]); // 1   — prymityw skopiowany
console.log(a[1]); // [99, 3] — obiekt przez referencję!

// 10. Default parameters
function f(a, b = a * 2) { return [a, b]; }
f(3);      // [3, 6]
f(3, 0);   // [3, 0] (0 jest podane, nie undefined)
f(3, undefined); // [3, 6] (undefined triggeruje default)

// 11. Generator
function* gen() {
  const x = yield 1;  // yield 1, potem czeka na next(value)
  yield x + 10;
}
const g = gen();
g.next();     // { value: 1, done: false }
g.next(5);    // { value: 15, done: false } — 5 staje się x
g.next();     // { value: undefined, done: true }

// 12. class vs function
class Foo { }
typeof Foo;            // 'function' — class to function pod spodem
Foo();                 // ❌ TypeError — class bez new!
new Foo() instanceof Foo; // true

// 13. Object.keys vs for...in
const parent = { a: 1 };
const child = Object.create(parent);
child.b = 2;

Object.keys(child);   // ['b'] — tylko własne enumerable
for (const k in child) console.log(k); // 'b', 'a' — własne + prototype chain!

// 14. Nullish vs OR
undefined ?? 'default'  // 'default'
null ?? 'default'       // 'default'
0 ?? 'default'          // 0       ← różnica!
false ?? 'default'      // false   ← różnica!
'' ?? 'default'         // ''      ← różnica!

0 || 'default'  // 'default'
false || 'default' // 'default'
'' || 'default'    // 'default'

// 15. Array destructuring z iteratorem
const [a, b] = new Map([['x', 1], ['y', 2]]);
// a = ['x', 1], b = ['y', 2]
// Map jest iterowalny → destrukturyzacja działa!
```

---

## 19. OBSŁUGA BŁĘDÓW — Wzorce

```javascript
// Hierarchia błędów
class AppError extends Error {
  constructor(message, public code: string, options?: ErrorOptions) {
    super(message, options); // ES2022: { cause: originalError }
    this.name = 'AppError';
    // Fix stack trace w V8
    if (Error.captureStackTrace) {
      Error.captureStackTrace(this, this.constructor);
    }
  }
}

class NetworkError extends AppError {
  constructor(
    message: string,
    public statusCode: number,
    cause?: Error
  ) {
    super(message, 'NETWORK_ERROR', { cause });
    this.name = 'NetworkError';
  }
}

class ValidationError extends AppError {
  constructor(
    message: string,
    public fields: Record<string, string>
  ) {
    super(message, 'VALIDATION_ERROR');
    this.name = 'ValidationError';
  }
}

// Użycie
try {
  await fetchUser(id);
} catch (err) {
  if (err instanceof NetworkError) {
    if (err.statusCode === 401) redirect('/login');
    else showError(err.message);
  } else if (err instanceof ValidationError) {
    showFieldErrors(err.fields);
  } else {
    // Nieznany błąd — log i pokaż generic message
    console.error('Unexpected error:', err);
    showError('Something went wrong');
  }
}

// Result type pattern (bez wyjątków dla kontrolowanego flow)
type Result<T, E = Error> =
  | { ok: true;  value: T }
  | { ok: false; error: E };

async function safeAsync<T>(
  fn: () => Promise<T>
): Promise<Result<T>> {
  try {
    return { ok: true, value: await fn() };
  } catch (err) {
    return { ok: false, error: err instanceof Error ? err : new Error(String(err)) };
  }
}

// Użycie — bez try/catch w każdym miejscu
const result = await safeAsync(() => fetchUser(id));
if (!result.ok) {
  handleError(result.error);
  return;
}
const user = result.value; // TypeScript wie że to T, nie undefined
```

> **Mechanizm `Error.captureStackTrace`:** Metoda V8 która ustawia stack trace pomijając konstruktor błędu. Bez niej stack trace zawiera niepotrzebne linie konstruktora `AppError`. Z nią — stack zaczyna od miejsca `throw new AppError(...)`. Tylko V8 (Node.js, Chrome) — bezpieczne przez sprawdzenie `if (Error.captureStackTrace)`.

---

<div style="color: #9333ea; border-left: 4px solid #9333ea; padding-left: 1em;">

## 20. 🆕 `arguments` vs rest params — Pułapki

```javascript
// arguments — "array-like" obiekt (NIE tablica!) — dostępny w zwykłych funkcjach
function legacy() {
  console.log(arguments);        // [Arguments] { '0': 1, '1': 2 }
  console.log(arguments.length); // 2
  arguments.map(x => x * 2);     // ❌ TypeError: arguments.map is not a function!
  // arguments nie ma metod tablicy — trzeba konwertować:
  Array.from(arguments).map(x => x * 2);   // ✅
  [...arguments].map(x => x * 2);          // ✅
}
legacy(1, 2);

// rest params — PRAWDZIWA tablica
function modern(...args) {
  args.map(x => x * 2);   // ✅ działa od razu
  args.filter(Boolean);   // ✅ wszystkie metody Array
}

// PUŁAPKA 1: arrow function NIE MA arguments
const arrowFn = () => {
  console.log(arguments); // ❌ ReferenceError (lub arguments z zewnętrznej funkcji!)
};

// PUŁAPKA 2: arguments jest "live" w non-strict mode (sync z parametrami)
function sloppy(a) {
  arguments[0] = 99;
  return a; // 99! arguments[0] i a wskazują to samo (non-strict)
}
function strict(a) {
  'use strict';
  arguments[0] = 99;
  return a; // oryginalna wartość — strict mode rozłącza arguments od params
}

// rest MUSI być ostatni
function f(a, b, ...rest) {} // ✅
// function f(...rest, a) {} // ❌ SyntaxError
```

> **MECHANIZM:** `arguments` to obiekt z numerycznymi kluczami i `length` ale bez `[Symbol.iterator]`-owych metod Array (ma jednak iterator, więc spread działa). Rest params (`...args`) to syntactic feature ES6 tworzący prawdziwy `Array`. Arrow functions nie tworzą własnego `arguments` (jak nie tworzą własnego `this`) — sięgają do leksykalnego scope.
> **Co zwróci `strict(5)`?** `5` — w strict mode `arguments` jest "odłączony" od parametrów (kopia, nie alias).

---

## 21. 🆕 `Symbol.toPrimitive` i `Symbol.hasInstance`

```javascript
// Symbol.toPrimitive — kontroluj konwersję obiekt → prymityw
const money = {
  amount: 100,
  currency: 'PLN',
  [Symbol.toPrimitive](hint) {
    // hint: 'number' | 'string' | 'default'
    switch (hint) {
      case 'number': return this.amount;                       // +money, money * 2
      case 'string': return `${this.amount} ${this.currency}`; // `${money}`, String(money)
      default:       return `${this.amount} ${this.currency}`; // money + '', ==
    }
  }
};

+money;            // 100         (hint 'number')
`${money}`;        // '100 PLN'   (hint 'string')
money + '';        // '100 PLN'   (hint 'default')
money * 2;         // 200         (hint 'number')
String(money);     // '100 PLN'
Number(money);     // 100

// Symbol.hasInstance — kontroluj instanceof
class Even {
  static [Symbol.hasInstance](value) {
    return Number.isInteger(value) && value % 2 === 0;
  }
}
4 instanceof Even;   // true!  (nie sprawdza prototypu — używa hasInstance)
7 instanceof Even;   // false
'x' instanceof Even; // false
// instanceof normalnie sprawdza prototype chain — hasInstance to override
```

> **MECHANIZM toPrimitive:** Gdy JS potrzebuje prymitywu z obiektu (operator `+`, `==`, template literal, `Number()`), sprawdza najpierw `obj[Symbol.toPrimitive](hint)`. Jeśli nie ma — fallback do `valueOf()`/`toString()` (kolejność zależy od hint). To "master switch" dla coercion. `hint` mówi czego oczekuje kontekst.
> **MECHANIZM hasInstance:** `x instanceof C` jest cukrem dla `C[Symbol.hasInstance](x)`. Domyślnie `Function.prototype[Symbol.hasInstance]` przechodzi prototype chain. Nadpisanie pozwala na "duck typing instanceof".

---

## 22. 🆕 `Object.defineProperty` i Property Descriptors

```javascript
const obj = {};

// Property descriptor — pełna kontrola nad właściwością
Object.defineProperty(obj, 'name', {
  value: 'Alice',
  writable: false,    // czy można zmienić wartość (obj.name = ...)
  enumerable: false,  // czy widoczne w for...in, Object.keys, spread, JSON
  configurable: false,// czy można usunąć / ponownie defineProperty
});

obj.name = 'Bob';          // cicho ignorowane (TypeError w strict mode)
obj.name;                  // 'Alice'
Object.keys(obj);          // [] — enumerable: false → niewidoczne
delete obj.name;           // false — configurable: false → nie usuwa
JSON.stringify(obj);       // '{}' — nieenumerable nie trafia do JSON

// Domyślne wartości dla zwykłego przypisania obj.x = 1:
// writable: true, enumerable: true, configurable: true (wszystko true)
// Domyślne dla defineProperty (gdy pominięte): wszystko FALSE!

// Getter / setter (accessor descriptor)
const temperature = {
  _celsius: 0,
  get fahrenheit() { return this._celsius * 9/5 + 32; },
  set fahrenheit(f) { this._celsius = (f - 32) * 5/9; },
};
temperature.fahrenheit;       // 32 (getter)
temperature.fahrenheit = 212; // setter
temperature._celsius;         // 100

// To samo przez defineProperty
Object.defineProperty(obj, 'computed', {
  get() { return this._value ?? 'default'; },
  set(v) { this._value = v; },
  enumerable: true,
  // UWAGA: nie można mieć value/writable RAZEM z get/set!
});

// Odczyt deskryptora
Object.getOwnPropertyDescriptor(temperature, 'fahrenheit');
// { get: [Function], set: [Function], enumerable: true, configurable: true }
```

> **MECHANIZM:** Każda właściwość obiektu ma ukryty "descriptor" — albo **data descriptor** (`value` + `writable`) albo **accessor descriptor** (`get`/`set`). `enumerable` i `configurable` są wspólne. Zwykłe `obj.x = 1` ustawia wszystko na `true`. `Object.defineProperty` domyślnie ustawia wszystko na `false` (subtelna pułapka!). To fundament: `Object.freeze` ustawia writable+configurable=false, Vue 2 reactivity opiera się na getter/setter przez defineProperty.

---

## 23. 🆕 `Reflect` API — pełniejszy opis

```javascript
// Reflect = zbiór metod odpowiadających operacjom JS (lustro Proxy traps)
// Dlaczego istnieje: czytelniejsze, zwraca boolean zamiast rzucać, działa z receiver

const obj = { x: 1 };

Reflect.get(obj, 'x');                    // 1            (zamiast obj['x'])
Reflect.set(obj, 'y', 2);                 // true         (zamiast obj['y']=2, zwraca success!)
Reflect.has(obj, 'x');                    // true         (zamiast 'x' in obj)
Reflect.deleteProperty(obj, 'x');         // true         (zamiast delete obj.x, zwraca boolean)
Reflect.ownKeys(obj);                     // ['y']        (Object.keys + symbole + nieenumerable!)
Reflect.getPrototypeOf(obj);              // Object.prototype
Reflect.defineProperty(obj, 'z', { value: 3 }); // true (zwraca boolean zamiast rzucać)

// Reflect.apply — wywołaj funkcję z this i argumentami (zamiast fn.apply)
Reflect.apply(Math.max, null, [1, 2, 3]); // 3

// Reflect.construct — new przez funkcję (zamiast new Fn(...args))
class Point { constructor(x, y) { this.x = x; this.y = y; } }
const p = Reflect.construct(Point, [1, 2]); // new Point(1, 2)

// Reflect.set z receiver — kluczowe w Proxy (getter/setter na właściwym obiekcie)
const handler = {
  set(target, prop, value, receiver) {
    console.log(`set ${prop}`);
    return Reflect.set(target, prop, value, receiver); // deleguj zachowując receiver
  }
};
```

> **MECHANIZM:** `Reflect` ma 1:1 odpowiednik dla każdego z 13 Proxy traps. Trzy główne zalety nad starymi operatorami: (1) zwraca status (`Reflect.set` → boolean) zamiast cicho fail/rzucać, (2) `Reflect.ownKeys` widzi WSZYSTKO (symbole + nieenumerable), (3) parametr `receiver` poprawnie obsługuje getter/setter w inheritance/Proxy. W Proxy handlerze ZAWSZE deleguj przez `Reflect.*` z `receiver` — inaczej psujesz `this` w getterach.

---

## 24. 🆕 `AbortController` — cancellation

```javascript
// 1. Anulowanie fetch
const controller = new AbortController();

fetch('/api/data', { signal: controller.signal })
  .then(r => r.json())
  .catch(err => {
    if (err.name === 'AbortError') {
      console.log('Request anulowany');
    } else {
      throw err; // prawdziwy błąd
    }
  });

controller.abort(); // anuluje request → fetch rejectuje z AbortError

// 2. Timeout dla fetch (AbortSignal.timeout — ES2023)
fetch('/api/slow', { signal: AbortSignal.timeout(5000) })
  .catch(err => {
    if (err.name === 'TimeoutError') console.log('Timeout po 5s');
  });

// 3. Anulowanie event listenerów (jeden signal → wiele listenerów!)
const ac = new AbortController();

window.addEventListener('resize', onResize, { signal: ac.signal });
window.addEventListener('scroll', onScroll, { signal: ac.signal });
document.addEventListener('click', onClick, { signal: ac.signal });

ac.abort(); // usuwa WSZYSTKIE trzy listenery naraz! (zamiast 3x removeEventListener)

// 4. Łączenie sygnałów (AbortSignal.any — ES2024)
const combined = AbortSignal.any([
  AbortSignal.timeout(5000),  // timeout
  userController.signal,      // ręczne anulowanie
]);
fetch(url, { signal: combined }); // anuluj gdy KTÓRYKOLWIEK się odpali
```

> **MECHANIZM:** `AbortController` to para: `controller` (ma metodę `.abort()`) + `controller.signal` (przekazywany do API). `signal` to `EventTarget` emitujący event `'abort'`. Gdy `.abort()` → signal staje się `aborted` → API które go obserwuje (fetch, addEventListener) reaguje. Jeden signal może sterować wieloma operacjami. W React: `useEffect(() => { const ac = new AbortController(); fetch(url, {signal: ac.signal}); return () => ac.abort(); }, [url])` — anuluje request przy unmount/zmianie deps (rozwiązuje race condition).

---

## 25. 🆕 Tagged Template Literals (implementacja)

```javascript
// Tagged template — funkcja przetwarzająca template literal
function tag(strings, ...values) {
  // strings = tablica statycznych części (zawsze o 1 dłuższa niż values)
  // values  = tablica wstawionych wyrażeń ${...}
  console.log(strings); // ['Hello ', '! You are ', ' years old']
  console.log(values);  // ['Alice', 30]
  return 'result';
}

const name = 'Alice', age = 30;
tag`Hello ${name}! You are ${age} years old`;

// Praktyka 1: bezpieczne escapowanie HTML (zapobiega XSS)
function html(strings, ...values) {
  const escape = (s) => String(s)
    .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
  return strings.reduce((acc, str, i) =>
    acc + str + (i < values.length ? escape(values[i]) : ''), '');
}
const userInput = '<script>alert(1)</script>';
html`<div>${userInput}</div>`;
// '<div>&lt;script&gt;alert(1)&lt;/script&gt;</div>' — bezpieczne!

// Praktyka 2: styled-components działa DOKŁADNIE tak
// const Button = styled.button`color: ${props => props.color};`
// styled.button to tag function — parsuje CSS string + interpolacje

// strings.raw — surowy string (bez interpretacji \n itp.)
function raw(strings) {
  return strings.raw[0];
}
raw`line1\nline2`;     // 'line1\\nline2' (backslash-n, nie newline)
String.raw`C:\path`;   // 'C:\path' (wbudowany tag)
```

> **MECHANIZM:** `` tag`...` `` wywołuje `tag(strings, ...values)` gdzie `strings` to zamrożona tablica literalnych fragmentów, a `values` to wyniki obliczenia każdego `${...}`. `strings.length === values.length + 1` ZAWSZE (fragmenty otaczają wartości). `strings.raw` daje nieprzetworzone sekwencje escape. To podstawa styled-components, gql (GraphQL), sql (query builders) i bezpiecznego escapowania.

---

## 26. 🆕 Implementacja `Promise.all` od zera

```javascript
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let completed = 0;
    const total = promises.length;

    if (total === 0) {
      resolve([]); // pusta tablica → natychmiast resolve
      return;
    }

    promises.forEach((promise, index) => {
      // Promise.resolve() opakowuje — bo elementy mogą być nie-Promise (np. liczby)
      Promise.resolve(promise)
        .then((value) => {
          results[index] = value; // KLUCZOWE: zapisuj po INDEKSIE (kolejność argumentów!)
          completed++;
          if (completed === total) {
            resolve(results); // wszystkie gotowe → resolve całością
          }
        })
        .catch(reject); // PIERWSZY błąd → reject całości (fail-fast)
    });
  });
}

// Test
promiseAll([
  Promise.resolve(1),
  new Promise(r => setTimeout(() => r(2), 100)),
  3, // nie-Promise → Promise.resolve(3)
]).then(console.log); // [1, 2, 3] — kolejność argumentów, nie zakończenia!
```

> **MECHANIZM:** Kluczowe decyzje: (1) `results[index]` — zapisujemy po indeksie, nie `push`, bo wyniki muszą być w kolejności ARGUMENTÓW (nie kolejności zakończenia). (2) Licznik `completed` — gdy === total, resolve. (3) `Promise.resolve(promise)` — opakowuje wartości nie-Promise. (4) `.catch(reject)` — pierwszy reject odrzuca całość (fail-fast); kolejne `.catch` nie mają efektu bo Promise już settled (nieodwracalny).
> **Bonus — allSettled:** zamiast `.catch(reject)` użyj `.then(v => ({status:'fulfilled', value:v}), r => ({status:'rejected', reason:r}))` i zawsze inkrementuj licznik.

---

## 27. 🆕 Array methods — Deep Dive

```javascript
// reduce — PUŁAPKI
[1, 2, 3].reduce((acc, x) => acc + x);      // 6  — bez initial: pierwszy element = acc
[1, 2, 3].reduce((acc, x) => acc + x, 0);   // 6  — z initial 0
[].reduce((a, b) => a + b);                 // ❌ TypeError: Reduce of empty array with no initial value!
[].reduce((a, b) => a + b, 0);              // 0  — initial chroni przed pustą tablicą

// reduce jako "uniwersalny" — map, filter, groupBy przez reduce
const doubled = [1,2,3].reduce((acc, x) => [...acc, x*2], []); // [2,4,6] (jak map)

// flat / flatMap
[1, [2, [3, [4]]]].flat();      // [1, 2, [3, [4]]]  — domyślnie głębokość 1
[1, [2, [3, [4]]]].flat(2);     // [1, 2, 3, [4]]    — głębokość 2
[1, [2, [3, [4]]]].flat(Infinity); // [1, 2, 3, 4]   — pełne spłaszczenie
[1, 2, 3].flatMap(x => [x, x*2]);  // [1, 2, 2, 4, 3, 6] — map + flat(1)
[1, 2, 3].flatMap(x => x % 2 ? [x] : []); // [1, 3] — flatMap jako filter+map

// Array.from — z czego tworzy tablicę
Array.from('abc');                     // ['a', 'b', 'c'] — iterowalny string
Array.from({ length: 3 });             // [undefined, undefined, undefined] — array-like
Array.from({ length: 3 }, (_, i) => i);// [0, 1, 2] — z funkcją mapującą!
Array.from(new Set([1, 1, 2]));        // [1, 2] — z Set (deduplikacja)
Array.from(document.querySelectorAll('div')); // NodeList → Array
Array.from({ length: 5 }, (_, i) => i * i);    // [0, 1, 4, 9, 16]

// Array.of vs Array constructor (pułapka!)
Array(3);        // [empty × 3] — pojedynczy number = długość!
Array.of(3);     // [3]         — Array.of zawsze tworzy z elementów
Array(1, 2, 3);  // [1, 2, 3]   — wiele argumentów = elementy

// "Holes" (dziury) — sparse arrays
const sparse = [1, , 3];        // dziura na indeksie 1
sparse.length;                  // 3
sparse.forEach(x => console.log(x)); // 1, 3 — POMIJA dziury!
sparse.map(x => x * 2);         // [2, empty, 6] — zachowuje dziury
Array.from(sparse);             // [1, undefined, 3] — wypełnia dziury
```

> **MECHANIZM reduce:** Bez `initialValue`, `reduce` bierze `arr[0]` jako początkowy `acc` i startuje od `arr[1]` — dlatego pusta tablica rzuca błąd. ZAWSZE podawaj initial value. **flat/flatMap:** `flat(depth)` rekurencyjnie spłaszcza do podanej głębokości; `flatMap` = `map().flat(1)` w jednym przejściu (wydajniej). **Array.from:** działa na iterowalnych (string, Set, Map, NodeList) ORAZ array-like (`{length: n}`) — drugi argument to funkcja mapująca (bez tworzenia pośredniej tablicy jak `.map`).

---

## 28. 🆕 RegExp — named groups, lookbehind, dotAll

```javascript
// Named capture groups (?<name>...)
const date = '2026-06-20';
const match = date.match(/(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/);
match.groups.year;   // '2026'
match.groups.month;  // '06'
match.groups.day;    // '20'
// Destrukturyzacja
const { year, month, day } = match.groups;

// Named groups w replace
'2026-06-20'.replace(
  /(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})/,
  '$<d>/$<m>/$<y>'
); // '20/06/2026'

// Lookahead (?=...) i negative lookahead (?!...)
'price: 100 USD'.match(/\d+(?= USD)/)[0]; // '100' — liczba PRZED ' USD' (nie konsumuje USD)
'foo123'.match(/foo(?!bar)/);             // dopasuje 'foo' (po nim NIE 'bar')

// Lookbehind (?<=...) i negative lookbehind (?<!...) — ES2018
'$100'.match(/(?<=\$)\d+/)[0];   // '100' — liczba PO '$' (nie konsumuje $)
'100kg'.match(/(?<!\$)\d+/);     // dopasuje '100' (przed nim NIE '$')

// Flags
/abc/g;   // global — wszystkie dopasowania
/abc/i;   // ignore case
/abc/m;   // multiline — ^ $ działają per linia
/abc/s;   // dotAll — kropka . dopasowuje też \n!
/abc/u;   // unicode — poprawna obsługa emoji/surrogate pairs
/abc/y;   // sticky — dopasuj od lastIndex (bez przeskakiwania)

// dotAll przykład
/a.b/.test('a\nb');   // false — . NIE dopasowuje newline domyślnie
/a.b/s.test('a\nb');  // true  — flag 's' (dotAll) → . dopasowuje \n

// matchAll — wszystkie dopasowania z grupami
const text = 'a1b2c3';
[...text.matchAll(/(?<letter>[a-z])(?<num>\d)/g)]
  .map(m => m.groups); // [{letter:'a',num:'1'}, {letter:'b',num:'2'}, ...]
```

> **MECHANIZM:** **Named groups** `(?<name>...)` dają czytelny dostęp przez `.groups.name` zamiast `[1]`, `[2]`. **Lookahead/lookbehind** to "zero-width assertions" — sprawdzają kontekst BEZ konsumowania znaków (dopasowanie nie zawiera ich). **dotAll (`s`)** — domyślnie `.` pasuje do wszystkiego oprócz `\n`; flaga `s` to zmienia (przydatne dla multiline content). **sticky (`y`)** — dopasowuje dokładnie od `lastIndex` (parsery/tokenizery).

---

## 29. 🆕 `Map` vs `Object` — kiedy co

```javascript
// Object — klucze tylko string/symbol (number → string)
const obj = {};
obj[1] = 'a';
obj['1'] = 'b';
obj[1];        // 'b' — klucz 1 i '1' to ten sam klucz (number → string)!
Object.keys(obj); // ['1']

// Map — klucze DOWOLNE (obiekty, funkcje, NaN, number ≠ string)
const map = new Map();
map.set(1, 'a');
map.set('1', 'b');
map.get(1);    // 'a' — 1 (number) i '1' (string) to RÓŻNE klucze!
map.size;      // 2

const objKey = { id: 1 };
map.set(objKey, 'metadata'); // obiekt jako klucz!
map.get(objKey);             // 'metadata'
map.set(NaN, 'not a number');
map.get(NaN);                // 'not a number' — NaN jako klucz działa!

// Kolejność wstawiania — Map gwarantuje, Object częściowo
const m = new Map([['b', 1], ['a', 2], ['c', 3]]);
[...m.keys()]; // ['b', 'a', 'c'] — kolejność wstawiania, ZAWSZE

const o = { b: 1, a: 2, 2: 'x', 1: 'y' };
Object.keys(o); // ['1', '2', 'b', 'a'] — integer keys SORTOWANE pierwsze!

// size vs ręczne liczenie
map.size;                  // O(1) — Map ma .size
Object.keys(obj).length;   // O(n) — Object musi zbudować tablicę kluczy

// Iteracja
for (const [key, value] of map) { } // Map jest iterowalny bezpośrednio
for (const key in obj) { }          // Object — for...in (uwaga: prototype chain!)

// Konwersje
Object.fromEntries(map);   // Map → Object
new Map(Object.entries(obj)); // Object → Map
```

| Cecha | Map | Object |
|-------|-----|--------|
| Klucze | dowolne (obiekty, NaN, number) | string / symbol |
| Kolejność | gwarantowana (wstawiania) | integer keys sortowane |
| Rozmiar | `.size` (O(1)) | `Object.keys().length` (O(n)) |
| Iteracja | bezpośrednio iterowalny | `for...in` / `Object.keys` |
| Prototype | brak surprise keys | dziedziczy `Object.prototype` |
| Performance | szybkie częste add/delete | szybki dostęp do znanych pól |
| JSON | wymaga konwersji | natywne |

> **MECHANIZM:** `Object` używa kluczy string (number jest konwertowany do string przez `ToPropertyKey`). `Map` przechowuje klucze przez `SameValueZero` (jak `===` ale `NaN===NaN`) — dlatego obiekty (by reference), NaN, i number≠string działają. **Kiedy Map:** klucze dynamiczne/nie-string, częste add/delete, potrzeba `.size`, klucze-obiekty. **Kiedy Object:** znana struktura (record), serializacja JSON, klucze string.

---

## 30. 🆕 `Set` — operacje na zbiorach

```javascript
const set = new Set([1, 2, 3, 2, 1]); // {1, 2, 3} — automatyczna deduplikacja
set.size;          // 3
set.has(2);        // true
set.add(4);
set.delete(1);
[...set];          // [2, 3, 4] — Set → Array

// Deduplikacja tablicy
[...new Set([1, 1, 2, 3, 3])]; // [1, 2, 3]
Array.from(new Set(arr));

// Operacje na zbiorach — RĘCZNIE (klasyczne pytanie)
const a = new Set([1, 2, 3, 4]);
const b = new Set([3, 4, 5, 6]);

// Union (suma): elementy z A LUB B
const union = new Set([...a, ...b]);          // {1,2,3,4,5,6}

// Intersection (część wspólna): elementy w A I B
const intersection = new Set([...a].filter(x => b.has(x))); // {3,4}

// Difference (różnica): elementy w A ale NIE w B
const difference = new Set([...a].filter(x => !b.has(x)));   // {1,2}

// Symmetric difference: w A lub B, ale nie w obu
const symDiff = new Set([
  ...[...a].filter(x => !b.has(x)),
  ...[...b].filter(x => !a.has(x)),
]); // {1,2,5,6}

// isSubset
const isSubset = [...a].every(x => b.has(x));

// 🆕 Natywne metody Set (ES2024 / 2025 — najnowsze przeglądarki)
a.union(b);                // {1,2,3,4,5,6}
a.intersection(b);         // {3,4}
a.difference(b);           // {1,2}
a.symmetricDifference(b);  // {1,2,5,6}
a.isSubsetOf(b);           // false
a.isSupersetOf(b);         // false
a.isDisjointFrom(b);       // false (mają wspólne 3,4)
```

> **MECHANIZM:** `Set` przechowuje unikalne wartości (porównanie `SameValueZero`: `NaN` jest równe sobie, `+0`/`-0` to samo). Deduplikacja przez `new Set(arr)` jest najczęstszym zastosowaniem. Operacje zbiorów przez `filter` + `has` (`has` jest O(1)) — dlatego `[...a].filter(x => b.has(x))` jest wydajne. Nowe natywne metody (`union`, `intersection`...) eliminują ręczny kod ale wymagają świeżych przeglądarek.

---

## 31. 🆕 Scope Chain vs Closure — jasne rozróżnienie

```javascript
// SCOPE CHAIN — łańcuch zakresów do szukania zmiennych (statyczny, leksykalny)
const global = 'G';
function outer() {
  const outerVar = 'O';
  function inner() {
    const innerVar = 'I';
    console.log(innerVar, outerVar, global); // szuka: inner → outer → global
    // Scope chain: [inner scope] → [outer scope] → [global scope]
  }
  inner();
}

// CLOSURE — funkcja KTÓRA PRZETRWAŁA swój scope, trzymając referencję do niego
function makeAdder(x) {
  return function(y) {
    return x + y; // 'x' z scope makeAdder — który już się ZAKOŃCZYŁ!
  };
}
const add5 = makeAdder(5); // makeAdder się skończył, ale x=5 żyje w closure
add5(3); // 8

// Różnica:
// Scope chain = REGUŁA wyszukiwania zmiennych (gdzie szukać) — zawsze obecna
// Closure     = ZJAWISKO: funkcja zachowuje dostęp do scope po jego zakończeniu

// Każda funkcja MA scope chain. Closure powstaje gdy funkcja "wynosi" scope na zewnątrz.

// Pułapka: closure trzyma REFERENCJĘ, nie kopię (live binding)
function counter() {
  let count = 0;
  return {
    inc: () => ++count,  // ta sama zmienna count
    get: () => count,    // ta sama zmienna count
  };
}
const c = counter();
c.inc(); c.inc();
c.get(); // 2 — inc i get dzielą TĘ SAMĄ zmienną count (jedno closure)

// Pułapka: leksykalny, nie dynamiczny — liczy się GDZIE zdefiniowano, nie gdzie wywołano
const x = 'global';
function show() { console.log(x); }
function run() { const x = 'local'; show(); }
run(); // 'global'! — show patrzy gdzie była ZDEFINIOWANA (leksykalny scope)
```

> **MECHANIZM:** **Scope chain** to statyczna struktura ustalana przy DEFINICJI funkcji (leksykalnie) — gdy szukasz zmiennej, JS idzie w górę łańcucha: lokalny → otaczający → ... → globalny. **Closure** to konsekwencja: gdy funkcja wewnętrzna jest zwrócona/przekazana na zewnątrz, jej `[[Environment]]` (referencja do scope definicji) utrzymuje ten scope przy życiu (chroni przed GC). Closure trzyma LIVE referencję — wszystkie funkcje z tego samego scope widzą te same zmienne.

---

## 32. 🆕 `eval` i `with` — dlaczego złe

```javascript
// eval — wykonuje string jako kod JS
eval('2 + 2');           // 4
eval('var x = 10');      // tworzy zmienną x w bieżącym scope!

// DLACZEGO ZŁE:
// 1. BEZPIECZEŃSTWO — wykonanie dowolnego kodu (RCE jeśli string z usera!)
const userInput = 'fetch("/steal-cookies?c=" + document.cookie)';
// eval(userInput); // ❌ KATASTROFA

// 2. PERFORMANCE — silnik nie może zoptymalizować scope (eval może dodać zmienne)
//    Cały otaczający scope traci optymalizacje (deoptymalizacja)

// 3. DEBUGOWANIE — błędy w eval są nieczytelne, brak source maps

// 4. eval ma dostęp do lokalnego scope (bezpośredni eval)
function f() {
  const secret = 42;
  eval('console.log(secret)'); // 42 — widzi lokalne zmienne!
}

// with — rozszerza scope chain o obiekt (ZABRONIONY w strict mode)
const obj = { a: 1, b: 2 };
with (obj) {
  console.log(a, b); // 1, 2 — a/b szukane w obj
}
// DLACZEGO ZŁE:
// - Niejednoznaczność: 'a' to obj.a czy zmienna a? Silnik nie wie statycznie
// - Brak optymalizacji, brak strict mode, mylące
// 'use strict' → with rzuca SyntaxError

// ✅ Alternatywy zamiast eval:
JSON.parse(jsonString);              // zamiast eval dla JSON
new Function('a', 'b', 'return a+b'); // bezpieczniejsze (własny scope, nie lokalny)
obj['dynamicKey'];                   // dynamiczny dostęp do właściwości
const fn = { add, sub }[operation];  // mapa funkcji zamiast eval(operation)
```

> **MECHANIZM:** `eval` (bezpośredni) wykonuje kod w BIEŻĄCYM scope — może czytać/tworzyć lokalne zmienne, co uniemożliwia silnikowi statyczną analizę i optymalizację (musi założyć że scope może się zmienić). `with` dodaje obiekt na początek scope chain — każde odwołanie do zmiennej musi najpierw sprawdzić obiekt (run-time lookup, niejednoznaczność). Oba blokują optymalizacje JIT i otwierają wektory ataku. Strict mode zakazuje `with` i ogranicza `eval`.

---

## 33. 🆕 `Object.freeze` vs `Object.seal` vs `const`

```javascript
// const — wiązanie (binding), NIE wartość!
const arr = [1, 2, 3];
arr.push(4);      // ✅ działa! const chroni REFERENCJĘ, nie zawartość
arr;              // [1, 2, 3, 4]
// arr = [];      // ❌ TypeError — nie można PRZYPISAĆ nowej referencji

// Object.freeze — zamraża obiekt (read-only)
const frozen = Object.freeze({ a: 1, b: 2 });
frozen.a = 99;       // cicho ignorowane (TypeError w strict mode)
frozen.c = 3;        // nie dodaje
delete frozen.a;     // nie usuwa
frozen;              // { a: 1, b: 2 }
Object.isFrozen(frozen); // true

// Object.seal — zapieczętuje (można ZMIENIAĆ istniejące, ale nie dodawać/usuwać)
const sealed = Object.seal({ a: 1 });
sealed.a = 99;       // ✅ działa — zmiana istniejącego OK
sealed.b = 2;        // ❌ nie dodaje
delete sealed.a;     // ❌ nie usuwa
sealed;              // { a: 99 }
Object.isSealed(sealed); // true

// freeze i seal są PŁYTKIE (shallow)!
const obj = Object.freeze({ nested: { x: 1 } });
obj.nested.x = 99;   // ✅ działa! nested nie jest frozen
obj.nested;          // { x: 99 }

// Deep freeze — rekurencyjnie
function deepFreeze(obj) {
  Object.keys(obj).forEach(key => {
    if (typeof obj[key] === 'object' && obj[key] !== null) {
      deepFreeze(obj[key]);
    }
  });
  return Object.freeze(obj);
}
```

| | const | Object.seal | Object.freeze |
|-|-------|-------------|---------------|
| Reassign referencji | ❌ | ✅ | ✅ |
| Zmiana wartości pól | ✅ | ✅ | ❌ |
| Dodawanie pól | ✅ | ❌ | ❌ |
| Usuwanie pól | ✅ | ❌ | ❌ |
| Głębokość | — | shallow | shallow |

> **MECHANIZM:** `const` działa na poziomie BINDINGU (zmiennej) — blokuje przypisanie nowej wartości do nazwy, ale obiekt pod referencją jest mutowalny. `Object.seal` ustawia `configurable: false` na wszystkich polach (nie można dodać/usunąć), ale `writable` pozostaje. `Object.freeze` dodatkowo ustawia `writable: false` (nie można zmienić). Oba są płytkie — zagnieżdżone obiekty pozostają mutowalne (stąd `deepFreeze`).

---

## 34. 🆕 Tail Call Optimization (TCO)

```javascript
// Rekurencja BEZ TCO — każde wywołanie dodaje ramkę na stos
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1); // NIE tail call! mnożenie PO powrocie z rekurencji
}
factorial(100000); // ❌ RangeError: Maximum call stack size exceeded

// Tail call — rekurencyjne wywołanie to OSTATNIA operacja (nic po nim)
function factorialTCO(n, acc = 1) {
  if (n <= 1) return acc;
  return factorialTCO(n - 1, n * acc); // tail call! return = bezpośrednio wynik rekurencji
}
// Z TCO: silnik MOŻE reużyć ramkę stosu (nie rośnie) → brak stack overflow

// RZECZYWISTOŚĆ: tylko Safari/JavaScriptCore implementuje TCO!
// V8 (Chrome, Node), SpiderMonkey (Firefox) NIE — mimo że jest w specyfikacji ES6

// ✅ Praktyczne rozwiązanie — trampolina (symuluje TCO ręcznie)
function trampoline(fn) {
  return (...args) => {
    let result = fn(...args);
    while (typeof result === 'function') {
      result = result(); // rozwijaj "thunki" w pętli (nie rekurencyjnie)
    }
    return result;
  };
}
const factorialT = trampoline(function fact(n, acc = 1) {
  if (n <= 1) return acc;
  return () => fact(n - 1, n * acc); // zwraca FUNKCJĘ (thunk), nie wywołuje od razu
});
factorialT(100000); // ✅ działa! pętla zamiast rekurencji

// ✅ Lub po prostu pętla
function factorialLoop(n) {
  let acc = 1;
  for (let i = 2; i <= n; i++) acc *= i;
  return acc;
}
```

> **MECHANIZM:** Tail call = rekurencyjne wywołanie jest OSTATNIĄ czynnością funkcji (jego wynik jest bezpośrednio zwracany, bez dalszych operacji). Wtedy bieżąca ramka stosu nie jest już potrzebna — silnik MÓGŁBY ją zastąpić nową zamiast dodawać (stos się nie powiększa). ES6 to specyfikuje (PTC — Proper Tail Calls), ale praktycznie tylko Safari to robi. **Trampolina** symuluje to: funkcja zwraca "thunk" (funkcję do wywołania) zamiast się rekurencyjnie wołać, a pętla je rozwija — stos płaski.

---

## 35. 🆕 `setTimeout(0)` vs `queueMicrotask` vs `requestAnimationFrame`

```javascript
console.log('1: sync');

setTimeout(() => console.log('2: macrotask'), 0);
queueMicrotask(() => console.log('3: microtask'));
requestAnimationFrame(() => console.log('4: before next paint'));
Promise.resolve().then(() => console.log('5: microtask (promise)'));

console.log('6: sync');

// Kolejność: 1 → 6 → 3 → 5 → [4 przed renderem] → 2
// (microtaski przed macrotaskami; rAF przed paint)
```

```javascript
// KIEDY CO UŻYĆ:

// queueMicrotask — "natychmiast po bieżącym kodzie, przed renderem i timerami"
queueMicrotask(() => {
  // batch DOM reads, defer małej operacji bez czekania na render
  // wykonuje się PRZED setTimeout(0) i przed paint
});

// setTimeout(fn, 0) — "następna tura event loop, PO renderze"
setTimeout(() => {
  // odłóż ciężką pracę, daj przeglądarce szansę na render/input
  // minimalne opóźnienie ~4ms (clamp dla zagnieżdżonych timerów)
}, 0);

// requestAnimationFrame — "tuż przed następnym malowaniem (~16.7ms @ 60fps)"
requestAnimationFrame(() => {
  // animacje! synchronizuj zmiany DOM z cyklem renderowania przeglądarki
  element.style.transform = `translateX(${x}px)`;
  // gwarancja: wykonuje się raz na klatkę, przed paint → płynne animacje
});

// requestIdleCallback — "gdy przeglądarka jest bezczynna"
requestIdleCallback((deadline) => {
  // praca o niskim priorytecie (analytics, prefetch)
  while (deadline.timeRemaining() > 0 && tasks.length) doTask();
});
```

> **MECHANIZM kolejności:** Po każdym macrotasku event loop OPRÓŻNIA całą kolejkę microtasków (włącznie z nowo dodanymi). `queueMicrotask`/`Promise.then` → microtask queue (najwyższy priorytet, przed renderem). `requestAnimationFrame` → wywołane przez przeglądarkę tuż PRZED paint (~60x/s), idealne do animacji (synchronizacja z odświeżaniem). `setTimeout(0)` → macrotask (po renderze, ~4ms clamp). `requestIdleCallback` → tylko gdy główny wątek wolny. **Dla animacji ZAWSZE rAF** — setTimeout gubi klatki (nie zsynchronizowany z paint).

---

## 36. 🆕 `this` w class methods — pułapka przekazywania callbacka

```javascript
class Counter {
  count = 0;

  // Zwykła metoda — this zależy od SPOSOBU wywołania
  increment() {
    this.count++;
  }

  // Arrow jako class field — this ZWIĄZANY na stałe (z instancją)
  incrementArrow = () => {
    this.count++;
  };
}

const counter = new Counter();

// ❌ Przekazanie metody jako callback → traci this
const inc = counter.increment;
inc(); // ❌ TypeError: Cannot read properties of undefined (reading 'count')
       // this = undefined (metoda wyrwana z kontekstu)

setTimeout(counter.increment, 100); // ❌ this = undefined
button.addEventListener('click', counter.increment); // ❌ this = button (element!)

// ✅ Rozwiązania:
setTimeout(() => counter.increment(), 100);          // arrow zachowuje counter
setTimeout(counter.increment.bind(counter), 100);    // bind wiąże this
button.addEventListener('click', counter.incrementArrow); // arrow field — this związany

// To dlatego React class components wymagały:
class Component {
  constructor() {
    this.handleClick = this.handleClick.bind(this); // bind w konstruktorze
  }
  handleClick() { this.setState(...); }
  // LUB arrow class field: handleClick = () => { this.setState(...); }
}
```

> **MECHANIZM:** Metoda klasy żyje na `prototype` i jest "luźna" — `this` ustala się przy WYWOŁANIU (implicit binding: `obj.method()` → this=obj). Gdy wyrwiesz metodę (`const m = obj.method`), tracisz powiązanie `obj.` → `this` staje się `undefined` (klasy są zawsze strict mode). **Arrow jako class field** jest tworzona per-instancja z `this` związanym leksykalnie do instancji (nie zmienia się nigdy) — kosztem pamięci (kopia per obiekt, nie współdzielona na prototype). To źródło "is not a function"/"cannot read property of undefined" przy callbackach.

---

## 37. 🆕 `for...of` vs `for...in` vs `forEach` — pułapki

```javascript
const arr = ['a', 'b', 'c'];
arr.custom = 'X'; // dodatkowa właściwość

// for...in — iteruje po KLUCZACH (włącznie z dziedziczonymi enumerable!)
for (const key in arr) {
  console.log(key); // '0', '1', '2', 'custom' ← uwaga, też 'custom'!
}
// for...in dla TABLIC = ZŁE (klucze to stringi, łapie dodatkowe properties)
// for...in dla OBIEKTÓW = OK (ale uważaj na prototype chain → użyj hasOwnProperty)

// for...of — iteruje po WARTOŚCIACH (tylko iterowalne: Array, String, Map, Set...)
for (const value of arr) {
  console.log(value); // 'a', 'b', 'c' ← tylko elementy, bez 'custom'
}
// for...of dla obiektu → ❌ TypeError (obiekt nie jest iterowalny)
// Dla obiektu: for (const [k,v] of Object.entries(obj))

// PUŁAPKA 1: break/continue
for (const x of arr) {
  if (x === 'b') break;    // ✅ break działa
  if (x === 'a') continue; // ✅ continue działa
}
arr.forEach(x => {
  if (x === 'b') break;    // ❌ SyntaxError — break niedozwolony w forEach
  if (x === 'a') return;   // return = "continue" (przeskakuje do następnej iteracji)
});

// PUŁAPKA 2: async/await
async function process(items) {
  // ✅ for...of czeka sekwencyjnie
  for (const item of items) {
    await doAsync(item); // czeka na każdy po kolei
  }

  // ❌ forEach NIE czeka na await! callback async, ale forEach go nie awaitu je
  items.forEach(async (item) => {
    await doAsync(item); // wszystkie startują RÓWNOLEGLE, forEach kończy natychmiast
  });
  // "Done" wypisze się PRZED zakończeniem asynców
}

// PUŁAPKA 3: return z forEach nie przerywa pętli
[1, 2, 3].forEach(x => {
  if (x === 2) return; // tylko pomija tę iterację, NIE kończy forEach
  console.log(x);      // 1, 3
});
```

> **MECHANIZM:** **for...in** iteruje po enumerable kluczach (string) wzdłuż prototype chain — niebezpieczne dla tablic (klucze-stringi + dodatkowe properties). **for...of** używa protokołu iteracji (`Symbol.iterator`) — daje wartości, wspiera `break`/`continue`/`await`, działa tylko na iterowalnych. **forEach** to metoda przyjmująca callback — `break` jest niemożliwy (callback to osobna funkcja), `return` działa jak `continue`, a `async` callback NIE jest awaitowany (forEach ignoruje zwrócony Promise). Dla async sekwencyjnego → `for...of`; dla równoległego → `Promise.all(arr.map(...))`.

---

## 38. 🆕 Nullish coalescing assignment + destrukturyzacja w params

```javascript
// ??= przypisuje TYLKO gdy null/undefined
const config = { timeout: 0, retries: null };
config.timeout ??= 5000;  // pozostaje 0! (0 nie jest null/undefined)
config.retries ??= 3;     // → 3 (null)
config.cache ??= true;    // → true (undefined — nie istniało)

// vs ||= (przypisuje gdy falsy — UWAGA na 0, '', false)
config.timeout ||= 5000;  // → 5000! (0 jest falsy — często NIE to czego chcesz)

// &&= przypisuje gdy truthy
let user = { name: 'Alice' };
user &&= { ...user, active: true }; // user istnieje → rozszerz

// Praktyka: lazy init zagnieżdżonych
const cache = {};
(cache.users ??= []).push(newUser); // utwórz tablicę jeśli nie ma, potem push

// DESTRUKTURYZACJA W PARAMETRACH — pełny przykład
function createServer({
  port = 3000,                          // default
  host = 'localhost',
  options: { cors = false, timeout = 30000 } = {}, // nested + default dla całości
  middlewares = [],
  ...rest                               // reszta właściwości
} = {}) {                               // = {} → można wywołać bez argumentów!
  console.log(port, host, cors, timeout, middlewares, rest);
}

createServer();                         // wszystkie defaulty (dzięki = {})
createServer({ port: 8080 });           // port=8080, reszta default
createServer({ options: { cors: true } }); // cors=true, timeout=30000

// Bez = {} → createServer() rzuca: Cannot destructure property 'port' of undefined

// Destrukturyzacja w pętli/callbacku
const users = [{ id: 1, name: 'A' }, { id: 2, name: 'B' }];
users.forEach(({ id, name }) => console.log(id, name)); // destrukturyzacja arg
users.map(({ name }) => name);                          // ['A', 'B']
for (const { id, name } of users) { }

// Domyślne wartości odwołujące się do wcześniejszych params
function f(a, b = a * 2, c = a + b) {
  return [a, b, c];
}
f(5); // [5, 10, 15] — b i c używają wcześniejszych
```

> **MECHANIZM:** `??=` sprawdza `null`/`undefined` (nie falsy) — bezpieczne dla `0`, `''`, `false`. **Destrukturyzacja params** rozpakowuje argument na nazwane zmienne; `= {}` na końcu to default dla CAŁEGO argumentu (umożliwia wywołanie bez niego — inaczej destrukturyzacja `undefined` rzuca błąd). Defaulty są obliczane leniwie (tylko gdy wartość to `undefined`) i mogą odwoływać się do wcześniejszych parametrów (kolejność left-to-right).

---

## 39. 🆕 `JSON.parse` reviver, `JSON.stringify` replacer, `toJSON()`

```javascript
// toJSON() — obiekt kontroluje swoją serializację
class Money {
  constructor(amount, currency) { this.amount = amount; this.currency = currency; }
  toJSON() {
    return `${this.amount} ${this.currency}`; // własna reprezentacja w JSON
  }
}
JSON.stringify({ price: new Money(100, 'PLN') }); // '{"price":"100 PLN"}'
// Date ma wbudowany toJSON → ISO string
JSON.stringify({ d: new Date(0) }); // '{"d":"1970-01-01T00:00:00.000Z"}'

// replacer (funkcja) — transformuj/filtruj podczas stringify
const obj = { name: 'Alice', password: 'secret', age: 30 };
JSON.stringify(obj, (key, value) => {
  if (key === 'password') return undefined; // pomiń (undefined → klucz znika)
  if (typeof value === 'number') return value * 2;
  return value;
}); // '{"name":"Alice","age":60}'

// replacer (tablica) — whitelist kluczy
JSON.stringify(obj, ['name', 'age']); // '{"name":"Alice","age":30}'

// 3. argument — indentacja (pretty print)
JSON.stringify(obj, null, 2);  // wcięcie 2 spacje
JSON.stringify(obj, null, '\t'); // wcięcie tabami

// reviver — transformuj podczas parse (np. string → Date)
const json = '{"name":"Event","date":"2026-06-20T10:00:00.000Z"}';
const parsed = JSON.parse(json, (key, value) => {
  // ożyw daty ISO z powrotem do Date
  if (key === 'date' && typeof value === 'string') {
    return new Date(value);
  }
  return value;
});
parsed.date instanceof Date; // true!

// PUŁAPKI JSON.stringify
JSON.stringify({ a: undefined, b: () => {}, c: Symbol() }); // '{}' — pomija undefined/funkcje/symbole
JSON.stringify([undefined, () => {}, Symbol()]);            // '[null,null,null]' — w tablicy → null!
JSON.stringify({ a: NaN, b: Infinity });                   // '{"a":null,"b":null}' — NaN/Infinity → null
JSON.stringify({ a: 10n });                                // ❌ TypeError: BigInt nie serializuje się!
// Circular reference → TypeError: Converting circular structure to JSON
```

> **MECHANIZM:** Kolejność serializacji: (1) jeśli wartość ma `toJSON()`, użyj jej wyniku; (2) zastosuj `replacer`; (3) serializuj. `replacer` jako funkcja jest wywoływana dla KAŻDEGO klucza (rekurencyjnie, z `this` = obiekt rodzic); zwrócenie `undefined` usuwa klucz. `reviver` przy `parse` działa odwrotnie — bottom-up, pozwala "ożywić" typy (Date, Map) z ich serializacji. Pułapki: `undefined`/funkcje/symbole są pomijane w obiektach ale stają się `null` w tablicach; `NaN`/`Infinity` → `null`; BigInt rzuca; circular refs rzucają.

---

## 40. 🆕 BigInt — limitacje

```javascript
// BigInt — liczby całkowite o DOWOLNEJ precyzji (powyżej Number.MAX_SAFE_INTEGER)
const big = 9007199254740993n;        // sufiks n
const big2 = BigInt(9007199254740993); // konstruktor
const big3 = BigInt('123456789012345678901234567890');

// Dlaczego potrzebny:
Number.MAX_SAFE_INTEGER;              // 9007199254740991 (2^53 - 1)
9007199254740991 + 1;                 // 9007199254740992 ✓
9007199254740991 + 2;                 // 9007199254740992 ❌ (powinno być ...993!)
9007199254740993n;                    // 9007199254740993n ✓ — BigInt dokładny

// LIMITACJA 1: NIE można mieszać BigInt z Number
10n + 5;        // ❌ TypeError: Cannot mix BigInt and other types
10n + 5n;       // 15n ✓
10n + BigInt(5);// 15n ✓
Number(10n) + 5;// 15 ✓ (konwersja)

// LIMITACJA 2: porównania DZIAŁAJĄ między typami (==, <, >), ale === NIE
10n == 10;      // true  (luźne porównanie konwertuje)
10n === 10;     // false (różne typy: bigint vs number)
10n < 15;       // true
typeof 10n;     // 'bigint'

// LIMITACJA 3: brak ułamków — dzielenie ucina
10n / 3n;       // 3n (nie 3.33!) — BigInt to tylko integer
5n / 2n;        // 2n

// LIMITACJA 4: nie działa z Math
Math.sqrt(16n); // ❌ TypeError
Math.max(1n, 2n); // ❌ TypeError

// LIMITACJA 5: JSON nie serializuje
JSON.stringify({ x: 10n }); // ❌ TypeError
// Workaround: JSON.stringify({ x: 10n }, (k, v) => typeof v === 'bigint' ? v.toString() : v)

// Falsy: 0n jest falsy
if (0n) {} // nie wykona się
Boolean(0n); // false
```

> **MECHANIZM:** `Number` to 64-bit float (IEEE 754) — bezpieczne integery tylko do 2^53-1 (potem traci precyzję bo mantysa ma 52 bity). `BigInt` to osobny typ prymitywny dla integerów dowolnej wielkości. Nie wolno MIESZAĆ z Number w operacjach arytmetycznych (TypeError) — bo nie ma jednoznacznej reguły (utrata precyzji vs typu). Trzeba jawnie konwertować. Brak wsparcia dla ułamków, Math, JSON. Użycie: ID o dużej precyzji, kryptografia, timestampy nanosekundowe, finanse.

---

## 41. 🆕 `new.target` i `import.meta`

```javascript
// new.target — wykrywa czy funkcja wywołana z 'new'
function Person(name) {
  if (!new.target) {
    throw new Error('Person musi być wywołany z new!');
    // lub: return new Person(name); — auto-fix
  }
  this.name = name;
}
new Person('Alice'); // ✅ new.target = Person
Person('Alice');     // ❌ Error (new.target = undefined)

// Abstract class pattern
class AbstractBase {
  constructor() {
    if (new.target === AbstractBase) {
      throw new Error('AbstractBase jest abstrakcyjna — nie instancjonuj bezpośrednio');
    }
  }
}
class Concrete extends AbstractBase {}
new Concrete();    // ✅ new.target = Concrete (≠ AbstractBase)
new AbstractBase();// ❌ Error

// W klasie — new.target wskazuje najbardziej pochodną klasę
class A {
  constructor() { console.log(new.target.name); }
}
class B extends A {}
new A(); // 'A'
new B(); // 'B' — new.target = klasa użyta z new

// import.meta — metadane modułu (tylko ESM!)
console.log(import.meta.url);      // 'file:///path/to/module.js' — URL modułu
// import.meta.resolve('./other.js'); // rozwiązanie ścieżki względem modułu

// Vite/bundlery dodają własne właściwości:
// import.meta.env.MODE          // 'development' | 'production'
// import.meta.env.VITE_API_URL  // zmienne środowiskowe (prefiks VITE_)
// import.meta.hot               // HMR API (hot module replacement)
// import.meta.glob('./*.js')    // Vite: import wielu plików

// Zastąpienie __dirname/__filename w ESM
import { fileURLToPath } from 'url';
import { dirname } from 'path';
const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
```

> **MECHANIZM new.target:** Meta-property zwracająca referencję do konstruktora wywołanego przez `new` (lub `undefined` przy zwykłym wywołaniu). W dziedziczeniu wskazuje najbardziej pochodną klasę. Pozwala wymusić użycie `new` lub stworzyć "abstrakcyjne" klasy. **import.meta:** obiekt z metadanymi modułu, dostępny tylko w ESM (nie CJS). `import.meta.url` zastępuje `__dirname`. Bundlery (Vite) rozszerzają go o `env` (zmienne), `hot` (HMR), `glob`.

---

## 42. 🆕 IIFE — Immediately Invoked Function Expression

```javascript
// IIFE — funkcja zdefiniowana i wywołana natychmiast
(function() {
  const private1 = 'tajne';
  console.log('Wykonuje się od razu');
})();

// Wersja arrow
(() => {
  console.log('też IIFE');
})();

// DLACZEGO nawiasy? Bez nich silnik czyta 'function' jako DEKLARACJĘ (nie wyrażenie)
// function() {}();  ❌ SyntaxError — deklaracja nie może być anonimowa/wywołana
// (function(){})(); ✅ nawiasy → wyrażenie funkcyjne → można wywołać

// Zastosowanie 1: prywatny scope (przed ES6 modułami)
const counter = (function() {
  let count = 0; // prywatne — niedostępne z zewnątrz
  return {
    increment: () => ++count,
    get: () => count,
  };
})();
counter.increment();
counter.get(); // 1
// count nie istnieje w globalnym scope — enkapsulacja!

// Zastosowanie 2: uniknięcie zanieczyszczenia globalnego scope
(function() {
  var temp = compute(); // temp nie wycieka do window
  window.result = temp;
})();

// Zastosowanie 3: async IIFE — top-level await przed jego wsparciem
(async function() {
  const data = await fetch('/api').then(r => r.json());
  console.log(data);
})();

// Zastosowanie 4: przechwycenie wartości w pętli (przed let)
for (var i = 0; i < 3; i++) {
  (function(j) {
    setTimeout(() => console.log(j), 100); // 0, 1, 2 (j to kopia i)
  })(i);
}

// Module pattern (klasyczny, przed ES Modules)
const MyModule = (function() {
  const privateVar = 'private';
  function privateMethod() { return privateVar; }
  return {
    publicMethod: () => privateMethod(), // tylko to jest eksponowane
  };
})();
```

> **MECHANIZM:** IIFE to funkcja-wyrażenie wywołane natychmiast. Nawiasy `(function(){})` zamieniają deklarację w WYRAŻENIE (deklaracja funkcji nie może być wywołana inline, bo `function` na początku statementu = deklaracja). Tworzy własny scope → zmienne nie wyciekają do otaczającego scope (głównie globalnego). Przed ES6 to był GŁÓWNY sposób na: prywatność (module pattern), unikanie kolizji nazw, capture w pętlach. Dziś zastąpione przez ES Modules (własny scope) i `let`/`const` (block scope), ale wciąż używane dla async-IIFE i jednorazowej inicjalizacji.

</div>

---

## SZYBKA ŚCIĄGA — Czysty JavaScript

```
Event Loop     → sync → microtasks (promise.then, queueMicrotask) → render → macrotask (setTimeout)
               → microtask PRZED macrotask; microtaski opróżniane w całości (nowe też!)

Closure        → funkcja + leksykalny zakres; var w pętli = stale closure → użyj let lub IIFE
Hoisting       → var: undefined; let/const: TDZ (ReferenceError); function: pełna
this           → implicit (obj.fn), explicit (call/apply/bind), new, arrow (leksykalny)
               → wyciągnięcie metody z obiektu → this=undefined (strict)

Promise        → .all (fail-fast), .allSettled (zbierz wszystkie), .race (pierwszy), .any (pierwszy sukces)
async/await    → await w pętli = sequential! → Promise.all([...arr.map(fn)])
               → return await (wewnątrz try/catch); async/await w Promise executor = anty-pattern

Prototypy      → __proto__ → chain → Object.prototype → null
               → instanceof sprawdza cały łańcuch; hasOwnProperty vs 'in'
               → class = syntactic sugar; extends = ustawia __proto__

Coercion       → == wykonuje konwersję; === porównuje typy; NaN !== NaN (użyj Number.isNaN)
               → typeof null = 'object' (bug!); ?? vs || (null/undefined vs falsy)

WeakMap        → słaba referencja; GC może zebrać klucz; nie iterowalny; cache bez leaka
Proxy          → interceptuje 13 operacji; Reflect deleguje do oryginału; Vue 3 reactivity
Generatory     → function*; yield wstrzymuje; next(value) wznawia i przekazuje wartość

structuredClone → deep clone; obsługuje Date/Map/Set/RegExp; nie Functions/DOM
ES2022+        → Array.at(-1), Object.hasOwn(), Error cause, #private fields
ES2023+        → Array.toSorted/toReversed (niemutatujące!), findLast
ES2024+        → Object.groupBy, Promise.withResolvers

— UZUPEŁNIENIA (🆕) —
arguments      → array-like (nie Array!), brak w arrow; rest = prawdziwa tablica
toPrimitive    → master switch coercion; hasInstance → override instanceof
defineProperty → writable/enumerable/configurable; defaults=false; getter/setter
Reflect        → lustro Proxy traps; zwraca boolean; ownKeys widzi symbole; receiver
AbortController→ signal anuluje fetch + listenery (1 signal → wiele); ES2024 any/timeout
tagged template→ tag(strings, ...values); strings.length = values.length+1; styled-comp
Promise.all    → results[index] (kolejność arg!), licznik, fail-fast .catch(reject)
reduce         → bez initial + pusta tablica = TypeError; ZAWSZE initial value
flat/flatMap   → flat(depth/Infinity); flatMap = map+flat(1)
Map vs Object  → Map: dowolne klucze, .size O(1), kolejność; Object: string keys, JSON
Set            → dedup; union/intersection/difference przez filter+has (O(1))
scope vs closure→ scope chain = reguła lookup; closure = scope przeżył swoją funkcję
eval/with      → deoptymalizacja + XSS; with zakazany w strict; użyj JSON.parse/mapy
freeze/seal    → const=binding; seal=no add/del; freeze=read-only; OBA shallow
TCO            → tylko Safari; użyj trampoliny lub pętli
microtask order→ queueMicrotask < rAF(przed paint) < setTimeout; animacje = rAF
this w class   → metoda wyrwana = this undefined; arrow field = this związany
for...of/in    → in=klucze(+proto!), of=wartości(iter), forEach: brak break, async!≠await
??=            → tylko null/undefined (nie 0/''/false); destr. params: =  {} dla braku arg
JSON           → toJSON()→replacer→stringify; reviver przy parse; undef/fn pomijane
BigInt         → nie mieszaj z Number (TypeError); brak ułamków/Math/JSON; 10n===10 false
new.target     → wykrywa new; import.meta.url/env (tylko ESM)
IIFE           → (fn)() → wyrażenie; prywatny scope; module pattern (pre-ES6)
```

---

## Najczęstsze Pytania Rekrutacyjne z Czystego JS (TOP 20)

```
1.  Wyjaśnij Event Loop i różnicę microtask/macrotask
2.  Co to jest closure? Pokaż przykład z pułapką var w pętli
3.  Wyjaśnij hoisting — var vs let vs const vs function
4.  Reguły wiązania this — kiedy co?
5.  Czym różni się prototype od __proto__?
6.  Promise.all vs allSettled vs race vs any — kiedy co?
7.  Co to jest TDZ (Temporal Dead Zone)?
8.  Zaimplementuj debounce od podstaw
9.  Zaimplementuj memoize od podstaw
10. Co zwróci: typeof null, typeof [], typeof NaN?
11. Różnica == vs === — pokaż pułapki
12. Co to są Generatory? Symbol.iterator?
13. Czym WeakMap różni się od Map?
14. Co to jest Proxy i do czego służy?
15. Shallow vs deep copy — structuredClone vs spread vs JSON
16. Async/await pułapki — sequential w pętli, return vs return await
17. Co to jest currying i partial application?
18. Czym różni się for...in od Object.keys()?
19. Co to są nullish coalescing ?? i logical assignment ??=?
20. Nowe metody ES2022-2024: Array.at(), toSorted(), Object.groupBy()
```
