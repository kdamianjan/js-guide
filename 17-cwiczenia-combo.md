# Ćwiczenia Combo — Łączenie Technologii (Real-World Scenarios)

> Każde ćwiczenie łączy React + TypeScript + React Query/RHF + Router.
> Właśnie takie zadania dostajesz w rozmowach Senior-level.

---

## COMBO-1 — Shopping Cart: Context + useReducer + localStorage (30 min)

> **Zadanie:** Koszyk zakupowy który:
> - Persystuje w localStorage
> - Synchronizuje między zakładkami
> - Optymalny re-render (nie cały app przy każdej zmianie)
> - Typed API: add, remove, updateQuantity, clear
> - Oblicza total, count automatycznie

<details>
<summary>ROZWIĄZANIE + DLACZEGO TAK</summary>

```tsx
// Typy
interface CartItem {
  productId: string;
  name: string;
  price: number;
  quantity: number;
}

interface CartState {
  items: CartItem[];
}

type CartAction =
  | { type: 'ADD'; item: Omit<CartItem, 'quantity'> }
  | { type: 'REMOVE'; productId: string }
  | { type: 'UPDATE_QUANTITY'; productId: string; quantity: number }
  | { type: 'CLEAR' };

// Reducer — czysta funkcja, łatwa do testowania
function cartReducer(state: CartState, action: CartAction): CartState {
  switch (action.type) {
    case 'ADD': {
      const existing = state.items.find(i => i.productId === action.item.productId);
      if (existing) {
        return {
          items: state.items.map(i =>
            i.productId === action.item.productId
              ? { ...i, quantity: i.quantity + 1 }
              : i
          ),
        };
      }
      return { items: [...state.items, { ...action.item, quantity: 1 }] };
    }
    case 'REMOVE':
      return { items: state.items.filter(i => i.productId !== action.productId) };

    case 'UPDATE_QUANTITY':
      if (action.quantity <= 0) {
        return { items: state.items.filter(i => i.productId !== action.productId) };
      }
      return {
        items: state.items.map(i =>
          i.productId === action.productId ? { ...i, quantity: action.quantity } : i
        ),
      };

    case 'CLEAR':
      return { items: [] };

    default:
      return state;
  }
}

// Dwa konteksty — oddziel wartości od akcji (re-render optimization!)
// Dlaczego: komponenty używające tylko dispatch NIE re-renderują gdy items się zmieniają
const CartStateContext = createContext<CartState | null>(null);
const CartDispatchContext = createContext<React.Dispatch<CartAction> | null>(null);

// Derived state context (memoizowane)
const CartSummaryContext = createContext<{
  totalItems: number;
  totalPrice: number;
} | null>(null);

function CartProvider({ children }: { children: React.ReactNode }) {
  const [state, dispatch] = useReducer(
    cartReducer,
    undefined,
    // Lazy init z localStorage
    () => {
      try {
        const saved = localStorage.getItem('cart');
        return saved ? JSON.parse(saved) : { items: [] };
      } catch {
        return { items: [] };
      }
    }
  );

  // Synchronizuj z localStorage przy każdej zmianie
  useEffect(() => {
    localStorage.setItem('cart', JSON.stringify(state));
  }, [state]);

  // Synchronizuj między zakładkami
  useEffect(() => {
    const handleStorage = (e: StorageEvent) => {
      if (e.key !== 'cart' || !e.newValue) return;
      try {
        const newState = JSON.parse(e.newValue);
        dispatch({ type: 'CLEAR' });
        newState.items.forEach((item: CartItem) =>
          dispatch({ type: 'ADD', item })
        );
      } catch { /* ignore */ }
    };
    window.addEventListener('storage', handleStorage);
    return () => window.removeEventListener('storage', handleStorage);
  }, []);

  // Memoizuj summary (derived state)
  const summary = useMemo(() => ({
    totalItems: state.items.reduce((sum, i) => sum + i.quantity, 0),
    totalPrice: state.items.reduce((sum, i) => sum + i.price * i.quantity, 0),
  }), [state.items]);

  return (
    <CartStateContext.Provider value={state}>
      <CartDispatchContext.Provider value={dispatch}>
        <CartSummaryContext.Provider value={summary}>
          {children}
        </CartSummaryContext.Provider>
      </CartDispatchContext.Provider>
    </CartStateContext.Provider>
  );
}

// Hooks — public API
function useCartState(): CartState {
  const ctx = useContext(CartStateContext);
  if (!ctx) throw new Error('useCartState must be inside CartProvider');
  return ctx;
}

function useCartDispatch(): React.Dispatch<CartAction> {
  const ctx = useContext(CartDispatchContext);
  if (!ctx) throw new Error('useCartDispatch must be inside CartProvider');
  return ctx;
}

function useCartSummary() {
  const ctx = useContext(CartSummaryContext);
  if (!ctx) throw new Error('useCartSummary must be inside CartProvider');
  return ctx;
}

// Convenience hook — enkapsuluje dispatch w czytelnych akcjach
function useCart() {
  const dispatch = useCartDispatch();
  return {
    addItem: (item: Omit<CartItem, 'quantity'>) => dispatch({ type: 'ADD', item }),
    removeItem: (productId: string) => dispatch({ type: 'REMOVE', productId }),
    updateQuantity: (productId: string, quantity: number) =>
      dispatch({ type: 'UPDATE_QUANTITY', productId, quantity }),
    clearCart: () => dispatch({ type: 'CLEAR' }),
  };
}

// Komponenty — każdy re-renderuje tylko gdy "jego" dane się zmieniają

// NavCart — re-renderuje TYLKO gdy zmienia się total/count
function NavCart() {
  const { totalItems, totalPrice } = useCartSummary(); // Nie subscribuje do items!
  return (
    <div>
      🛒 {totalItems} items — {totalPrice.toFixed(2)} PLN
    </div>
  );
}

// CartList — re-renderuje gdy items się zmieniają
function CartList() {
  const { items } = useCartState();
  const { removeItem, updateQuantity } = useCart();

  if (items.length === 0) return <p>Your cart is empty</p>;

  return (
    <ul>
      {items.map(item => (
        <li key={item.productId}>
          <span>{item.name}</span>
          <input
            type="number"
            min={0}
            value={item.quantity}
            onChange={e => updateQuantity(item.productId, +e.target.value)}
          />
          <span>{(item.price * item.quantity).toFixed(2)} PLN</span>
          <button onClick={() => removeItem(item.productId)}>Remove</button>
        </li>
      ))}
    </ul>
  );
}

// AddToCart button — używa TYLKO dispatch (nie re-renderuje przy zmianach koszyka!)
function AddToCartButton({ product }: { product: Product }) {
  const { addItem } = useCart(); // useCart zwraca dispatch wrapper — stable!
  return (
    <button onClick={() => addItem({ productId: product.id, name: product.name, price: product.price })}>
      Add to Cart
    </button>
  );
}
```

**Kluczowe decyzje projektowe na rozmowie:**
- Trzy oddzielne contexty → żaden komponent nie re-renderuje bez potrzeby
- Lazy init → nie parsuj localStorage co render, tylko raz przy mount
- Reducer → atomowa aktualizacja, testowalna czysta funkcja
- Storage event → synchronizacja między zakładkami

> **Mechanizm 3 kontekstów:** Jeden context `{ state, dispatch, summary }` → zmiana `state` (items) re-renderuje WSZYSTKO. Oddzielenie: `CartStateContext` (items), `CartDispatchContext` (dispatch), `CartSummaryContext` (totalItems, totalPrice). `AddToCartButton` subskrybuje tylko `CartDispatchContext` (stable — dispatch się nie zmienia). Kliknięcie "Add to Cart" → items się zmieniają → tylko `CartList` i `NavCart` re-renderują, nie `AddToCartButton`.
> **Mechanizm lazy init:** `useReducer(reducer, undefined, () => parsuj localStorage)` — trzeci argument to "init function". Wywołana TYLKO raz przy mount, nie przy każdym renderze. Bez lazy init: `useState(JSON.parse(localStorage.getItem('cart')))` = parse przy każdym renderze (choć i tak tylko raz się montuje) — ale z SSR byłby problem.
</details>

---

## COMBO-2 — File Upload z Progress + React Query (25 min)

> **Zadanie:** Upload pliku z:
> - Progress bar (percent complete)
> - Drag & drop strefa
> - Walidacja: typ (image/*), rozmiar (max 5MB)
> - Retry przy błędzie
> - Podgląd po upload

<details>
<summary>ROZWIĄZANIE + DLACZEGO TAK</summary>

```tsx
// Dlaczego XMLHttpRequest zamiast fetch dla progress?
// fetch nie wspiera native progress events
// XMLHttpRequest ma onprogress → możemy śledzić upload progress

function uploadFile(file: File, onProgress: (percent: number) => void): Promise<{ url: string }> {
  return new Promise((resolve, reject) => {
    const formData = new FormData();
    formData.append('file', file);

    const xhr = new XMLHttpRequest();

    xhr.upload.addEventListener('progress', (e) => {
      if (e.lengthComputable) {
        onProgress(Math.round((e.loaded / e.total) * 100));
      }
    });

    xhr.addEventListener('load', () => {
      if (xhr.status >= 200 && xhr.status < 300) {
        resolve(JSON.parse(xhr.responseText));
      } else {
        reject(new Error(`Upload failed: ${xhr.status}`));
      }
    });

    xhr.addEventListener('error', () => reject(new Error('Network error')));
    xhr.addEventListener('abort', () => reject(new Error('Upload aborted')));

    xhr.open('POST', '/api/upload');
    xhr.send(formData);
  });
}

// Walidacja pliku
const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/webp', 'image/gif'];
const MAX_SIZE_MB = 5;

function validateFile(file: File): string | null {
  if (!ALLOWED_TYPES.includes(file.type)) {
    return `File type ${file.type} not allowed. Use: ${ALLOWED_TYPES.join(', ')}`;
  }
  if (file.size > MAX_SIZE_MB * 1024 * 1024) {
    return `File too large (${(file.size / 1024 / 1024).toFixed(1)}MB). Max: ${MAX_SIZE_MB}MB`;
  }
  return null;
}

// Komponent
function FileUploader() {
  const [progress, setProgress] = useState(0);
  const [isDragging, setIsDragging] = useState(false);
  const [validationError, setValidationError] = useState<string | null>(null);
  const [preview, setPreview] = useState<string | null>(null);
  const fileInputRef = useRef<HTMLInputElement>(null);
  const queryClient = useQueryClient();

  const uploadMutation = useMutation({
    mutationFn: (file: File) => uploadFile(file, setProgress),
    onSuccess: (data) => {
      setPreview(data.url);
      queryClient.invalidateQueries({ queryKey: ['userFiles'] });
    },
    onError: () => setProgress(0),
  });

  const handleFile = (file: File) => {
    const error = validateFile(file);
    if (error) {
      setValidationError(error);
      return;
    }
    setValidationError(null);
    setProgress(0);

    // Lokalne preview zanim upload się skończy
    const objectUrl = URL.createObjectURL(file);
    setPreview(objectUrl);

    uploadMutation.mutate(file);

    // Cleanup object URL gdy upload skończy
    return () => URL.revokeObjectURL(objectUrl);
  };

  const handleDrop = (e: React.DragEvent) => {
    e.preventDefault();
    setIsDragging(false);
    const file = e.dataTransfer.files[0];
    if (file) handleFile(file);
  };

  const handleInputChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (file) handleFile(file);
  };

  return (
    <div>
      <div
        onDragOver={e => { e.preventDefault(); setIsDragging(true); }}
        onDragLeave={() => setIsDragging(false)}
        onDrop={handleDrop}
        onClick={() => fileInputRef.current?.click()}
        style={{
          border: `2px dashed ${isDragging ? '#007bff' : '#ccc'}`,
          borderRadius: 8,
          padding: 32,
          textAlign: 'center',
          cursor: 'pointer',
          background: isDragging ? '#f0f8ff' : 'white',
          transition: 'all 0.2s',
        }}
        role="button"
        aria-label="Upload file — click or drag and drop"
        tabIndex={0}
        onKeyDown={e => e.key === 'Enter' && fileInputRef.current?.click()}
      >
        <input
          ref={fileInputRef}
          type="file"
          accept={ALLOWED_TYPES.join(',')}
          onChange={handleInputChange}
          style={{ display: 'none' }}
        />
        📁 Drop image here or click to upload
        <br />
        <small>JPG, PNG, WebP, GIF — max {MAX_SIZE_MB}MB</small>
      </div>

      {validationError && <p role="alert" style={{ color: 'red' }}>{validationError}</p>}

      {uploadMutation.isPending && (
        <div>
          <progress value={progress} max={100} style={{ width: '100%' }} />
          <p>{progress}% uploaded</p>
        </div>
      )}

      {uploadMutation.isError && (
        <div>
          <p role="alert">Upload failed: {uploadMutation.error.message}</p>
          <button onClick={() => uploadMutation.reset()}>Try again</button>
        </div>
      )}

      {preview && (
        <div>
          <img src={preview} alt="Upload preview" style={{ maxWidth: 300, marginTop: 16 }} />
          {uploadMutation.isSuccess && <p>✅ Upload complete!</p>}
        </div>
      )}
    </div>
  );
}
```

> **Mechanizm File Upload:** `URL.createObjectURL(file)` = natychmiastowy lokalny URL do pliku (bez uploadu) → preview od razu. Po zakończeniu uploadu zastąpiony rzeczywistym URL. `URL.revokeObjectURL()` = zwolnij pamięć (object URL trzyma plik w pamięci). `onDragOver: e.preventDefault()` = KONIECZNE żeby `onDrop` działał (domyślnie przeglądarka otwiera plik). XHR `onprogress` = zdarzenie podczas uploadu z `loaded`/`total`.
> **Dlaczego `useMutation` a nie własny `useState` + `useEffect`?** Mutation zarządza: `isPending`, `isError`, `error`, `reset()`, `retry`. Czyste `useState` = ręczne zarządzanie każdym stanem.
</details>

---

## COMBO-3 — Batch Operations: Select All + Delete (20 min)

> **Zadanie:** Lista z możliwością zaznaczenia wielu elementów i usunięcia ich naraz.
> Checkbox "zaznacz wszystkie", counter wybranych, bulk delete z optimistic update.

<details>
<summary>ROZWIĄZANIE + DLACZEGO TAK</summary>

```tsx
// Dlaczego Set zamiast array dla selectedIds?
// Set.has() = O(1), Array.includes() = O(n) — lepsza wydajność dla dużych list
// Set eliminuje duplikaty automatycznie — nie możesz zaznaczyć tego samego ID dwa razy

function UserListWithBatch() {
  const queryClient = useQueryClient();
  const [selectedIds, setSelectedIds] = useState<Set<string>>(new Set());

  const { data: users = [], isLoading } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  });

  // Derived state
  const allSelected = users.length > 0 && selectedIds.size === users.length;
  const someSelected = selectedIds.size > 0 && !allSelected;

  const toggleOne = useCallback((id: string) => {
    setSelectedIds(prev => {
      const next = new Set(prev);
      next.has(id) ? next.delete(id) : next.add(id);
      return next;
    });
  }, []);

  const toggleAll = useCallback(() => {
    setSelectedIds(
      allSelected
        ? new Set() // Odznacz wszystkie
        : new Set(users.map(u => u.id)) // Zaznacz wszystkie
    );
  }, [allSelected, users]);

  const bulkDelete = useMutation({
    mutationFn: (ids: string[]) =>
      Promise.all(ids.map(id => fetch(`/api/users/${id}`, { method: 'DELETE' }))),

    onMutate: async (ids) => {
      await queryClient.cancelQueries({ queryKey: ['users'] });
      const previousUsers = queryClient.getQueryData<User[]>(['users']);

      // Optimistic: usuń zaznaczone z UI natychmiast
      queryClient.setQueryData<User[]>(['users'], old =>
        (old ?? []).filter(u => !ids.includes(u.id))
      );
      setSelectedIds(new Set()); // Wyczyść selekcję

      return { previousUsers };
    },

    onError: (error, ids, context) => {
      queryClient.setQueryData(['users'], context?.previousUsers);
      toast.error(`Failed to delete ${ids.length} users`);
    },

    onSettled: () => queryClient.invalidateQueries({ queryKey: ['users'] }),
  });

  // > Mechanizm `indeterminate` checkbox:
  // > Natywny HTML atrybut (nie wartość) — tylko przez JS/ref.
  // > Wizualnie: "-" (dash) gdy część zaznaczona. Czytelny sygnał dla użytkownika.

  if (isLoading) return <Spinner />;

  return (
    <div>
      {/* Bulk action toolbar — pojawia się gdy coś zaznaczone */}
      {selectedIds.size > 0 && (
        <div role="toolbar" style={{ background: '#f0f0f0', padding: 8, borderRadius: 4, marginBottom: 8 }}>
          <span>{selectedIds.size} selected</span>
          <button
            onClick={() => bulkDelete.mutate([...selectedIds])}
            disabled={bulkDelete.isPending}
            style={{ marginLeft: 8, color: 'red' }}
          >
            {bulkDelete.isPending ? 'Deleting...' : `Delete ${selectedIds.size}`}
          </button>
          <button onClick={() => setSelectedIds(new Set())} style={{ marginLeft: 8 }}>
            Cancel
          </button>
        </div>
      )}

      <table>
        <thead>
          <tr>
            <th>
              {/* Indeterminate state dla częściowego zaznaczenia */}
              <input
                type="checkbox"
                checked={allSelected}
                ref={el => { if (el) el.indeterminate = someSelected; }}
                onChange={toggleAll}
                aria-label="Select all users"
              />
            </th>
            <th>Name</th>
            <th>Email</th>
          </tr>
        </thead>
        <tbody>
          {users.map(user => (
            <tr
              key={user.id}
              style={{ background: selectedIds.has(user.id) ? '#e8f0fe' : 'white' }}
            >
              <td>
                <input
                  type="checkbox"
                  checked={selectedIds.has(user.id)}
                  onChange={() => toggleOne(user.id)}
                  aria-label={`Select ${user.name}`}
                />
              </td>
              <td>{user.name}</td>
              <td>{user.email}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

> **Mechanizm Batch Operations:** `Set<string>` dla selekcji: `has()` = O(1) lookup (szybkie sprawdzenie czy zaznaczony). `toggleOne` używa functional update (`prev => new Set(prev)`) — immutable update (wymagane przez React do detekcji zmian — Set mutation nie triggeruje re-render). `[...selectedIds]` spread do array przy mutacji (Promise.all przyjmuje array). Optimistic: usuń z UI zanim serwer odpowie → lepszy UX przy wolnej sieci.

---

## COMBO-4 — CRUD: Lista + Formularz + Detail w jednym widoku (30 min)

> **Zadanie:** Klasyczny Master-Detail pattern z inline editing:
> - Lista produktów po lewej
> - Form po prawej (create lub edit)
> - URL odzwierciedla stan: `/products` (lista) / `/products/new` (tworzenie) / `/products/:id` (edycja)
> - React Query + React Hook Form + React Router

<details>
<summary>ROZWIĄZANIE + DLACZEGO TAK</summary>

```tsx
// Routing
const router = createBrowserRouter([
  {
    path: '/products',
    element: <ProductsLayout />,
    children: [
      { index: true, element: <ProductPlaceholder /> },
      { path: 'new', element: <ProductForm mode="create" /> },
      { path: ':id', element: <ProductDetail /> },
      { path: ':id/edit', element: <ProductForm mode="edit" /> },
    ],
  },
]);

// Layout — Master-Detail
function ProductsLayout() {
  return (
    <div style={{ display: 'grid', gridTemplateColumns: '300px 1fr', height: '100vh' }}>
      <aside style={{ borderRight: '1px solid #eee', overflow: 'auto' }}>
        <ProductList />
      </aside>
      <main>
        <Outlet /> {/* Tu renderuje się child route */}
      </main>
    </div>
  );
}

// Lista (LEFT panel)
function ProductList() {
  const navigate = useNavigate();
  const { id } = useParams();
  const queryClient = useQueryClient();

  const { data: products = [], isLoading } = useQuery({
    queryKey: ['products'],
    queryFn: fetchProducts,
  });

  // Prefetch przy hover — dane gotowe zanim kliknie
  const prefetchProduct = useCallback((productId: string) => {
    queryClient.prefetchQuery({
      queryKey: ['products', productId],
      queryFn: () => fetchProduct(productId),
    });
  }, [queryClient]);

  if (isLoading) return <Spinner />;

  return (
    <div>
      <div style={{ padding: 16, borderBottom: '1px solid #eee' }}>
        <button onClick={() => navigate('/products/new')} style={{ width: '100%' }}>
          + New Product
        </button>
      </div>
      <ul style={{ listStyle: 'none', padding: 0 }}>
        {products.map(product => (
          <li
            key={product.id}
            onClick={() => navigate(`/products/${product.id}`)}
            onMouseEnter={() => prefetchProduct(product.id)}
            style={{
              padding: '12px 16px',
              cursor: 'pointer',
              background: id === product.id ? '#e8f0fe' : 'white',
              borderBottom: '1px solid #f0f0f0',
            }}
          >
            <strong>{product.name}</strong>
            <br />
            <small>{product.price.toFixed(2)} PLN</small>
          </li>
        ))}
      </ul>
    </div>
  );
}

// Detail view
function ProductDetail() {
  const { id } = useParams<{ id: string }>();
  const navigate = useNavigate();
  const queryClient = useQueryClient();

  const { data: product, isLoading } = useQuery({
    queryKey: ['products', id],
    queryFn: () => fetchProduct(id!),
    enabled: !!id,
  });

  const deleteMutation = useMutation({
    mutationFn: () => deleteProduct(id!),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['products'] });
      navigate('/products');
    },
  });

  if (isLoading) return <Spinner />;
  if (!product) return <div>Product not found</div>;

  return (
    <div style={{ padding: 24 }}>
      <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'start' }}>
        <h1>{product.name}</h1>
        <div>
          <button onClick={() => navigate(`/products/${id}/edit`)}>Edit</button>
          <button
            onClick={() => { if (confirm('Delete?')) deleteMutation.mutate(); }}
            disabled={deleteMutation.isPending}
            style={{ marginLeft: 8, color: 'red' }}
          >
            Delete
          </button>
        </div>
      </div>
      <p>{product.description}</p>
      <p><strong>Price:</strong> {product.price.toFixed(2)} PLN</p>
    </div>
  );
}

// Form (CREATE lub EDIT)
interface ProductFormValues {
  name: string;
  description: string;
  price: number;
}

function ProductForm({ mode }: { mode: 'create' | 'edit' }) {
  const { id } = useParams<{ id: string }>();
  const navigate = useNavigate();
  const queryClient = useQueryClient();
  const isEdit = mode === 'edit';

  // Pobierz istniejący produkt dla edycji
  const { data: existingProduct } = useQuery({
    queryKey: ['products', id],
    queryFn: () => fetchProduct(id!),
    enabled: isEdit && !!id,
  });

  const { register, handleSubmit, reset, formState: { errors, isDirty } } = useForm<ProductFormValues>({
    defaultValues: { name: '', description: '', price: 0 },
  });

  // Wypełnij form gdy dane przyszły (dla edycji)
  useEffect(() => {
    if (existingProduct) {
      reset({
        name: existingProduct.name,
        description: existingProduct.description,
        price: existingProduct.price,
      });
    }
  }, [existingProduct, reset]);

  const saveMutation = useMutation({
    mutationFn: (data: ProductFormValues) =>
      isEdit
        ? updateProduct(id!, data)
        : createProduct(data),

    onSuccess: (savedProduct) => {
      queryClient.invalidateQueries({ queryKey: ['products'] });
      // Zaktualizuj cache dla tego produktu
      queryClient.setQueryData(['products', savedProduct.id], savedProduct);
      navigate(`/products/${savedProduct.id}`);
    },
  });

  return (
    <div style={{ padding: 24 }}>
      <h1>{isEdit ? 'Edit Product' : 'New Product'}</h1>

      <form onSubmit={handleSubmit(data => saveMutation.mutate(data))}>
        <label>
          Name
          <input {...register('name', { required: 'Name is required' })} />
          {errors.name && <span role="alert">{errors.name.message}</span>}
        </label>

        <label>
          Description
          <textarea {...register('description')} rows={4} />
        </label>

        <label>
          Price (PLN)
          <input
            type="number"
            step="0.01"
            min="0"
            {...register('price', {
              required: 'Price is required',
              valueAsNumber: true,
              min: { value: 0, message: 'Price must be positive' },
            })}
          />
          {errors.price && <span role="alert">{errors.price.message}</span>}
        </label>

        <div>
          <button type="button" onClick={() => navigate(-1)}>Cancel</button>
          <button
            type="submit"
            disabled={saveMutation.isPending || (isEdit && !isDirty)}
          >
            {saveMutation.isPending ? 'Saving...' : isEdit ? 'Update' : 'Create'}
          </button>
        </div>

        {/* Blokuj nawigację gdy są niezapisane zmiany */}
        {isDirty && !saveMutation.isPending && (
          <p>⚠️ You have unsaved changes</p>
        )}
      </form>
    </div>
  );
}
```
</details>

---

## COMBO-5 — Data Table z Sortowaniem + Filtrowaniem + URL Params (25 min)

> **Zadanie:** Tabela która persystuje state w URL (przeładowanie = ten sam widok).
> Sortowanie, filtrowanie, paginacja — wszystko w URL query params.
> React Router useSearchParams + React Query + useMemo.

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
type SortField = 'name' | 'price' | 'createdAt';
type SortOrder = 'asc' | 'desc';

function ProductTable() {
  const [searchParams, setSearchParams] = useSearchParams();

  // Stan z URL
  const page     = Number(searchParams.get('page') ?? '1');
  const perPage  = Number(searchParams.get('perPage') ?? '10');
  const search   = searchParams.get('search') ?? '';
  const sortField = (searchParams.get('sort') ?? 'name') as SortField;
  const sortOrder = (searchParams.get('order') ?? 'asc') as SortOrder;
  const category  = searchParams.get('category') ?? '';

  // Helper — aktualizuj jeden param, zachowaj resztę
  const updateParam = useCallback((key: string, value: string) => {
    setSearchParams(prev => {
      const next = new URLSearchParams(prev);
      if (value) next.set(key, value);
      else next.delete(key);
      if (key !== 'page') next.set('page', '1'); // Reset page przy zmianie filtrów
      return next;
    });
  }, [setSearchParams]);

  const toggleSort = useCallback((field: SortField) => {
    if (sortField === field) {
      updateParam('order', sortOrder === 'asc' ? 'desc' : 'asc');
    } else {
      setSearchParams(prev => {
        const next = new URLSearchParams(prev);
        next.set('sort', field);
        next.set('order', 'asc');
        next.set('page', '1');
        return next;
      });
    }
  }, [sortField, sortOrder, updateParam, setSearchParams]);

  // Debounce search
  const debouncedSearch = useDebounce(search, 300);

  const { data, isLoading, isFetching } = useQuery({
    queryKey: ['products', { page, perPage, search: debouncedSearch, sortField, sortOrder, category }],
    queryFn: () => fetchProducts({ page, perPage, search: debouncedSearch, sortField, sortOrder, category }),
    placeholderData: keepPreviousData,
    staleTime: 1000 * 30,
  });

  const SortIcon = ({ field }: { field: SortField }) => {
    if (sortField !== field) return <span style={{ opacity: 0.3 }}>↕</span>;
    return <span>{sortOrder === 'asc' ? '↑' : '↓'}</span>;
  };

  return (
    <div>
      {/* Filters */}
      <div style={{ display: 'flex', gap: 8, marginBottom: 16 }}>
        <input
          placeholder="Search products..."
          value={search}
          onChange={e => updateParam('search', e.target.value)}
        />
        <select value={category} onChange={e => updateParam('category', e.target.value)}>
          <option value="">All categories</option>
          <option value="electronics">Electronics</option>
          <option value="books">Books</option>
        </select>
        <select value={perPage} onChange={e => updateParam('perPage', e.target.value)}>
          <option value="10">10 per page</option>
          <option value="25">25 per page</option>
          <option value="50">50 per page</option>
        </select>
        {isFetching && <span>↻</span>}
      </div>

      {/* Table */}
      <table>
        <thead>
          <tr>
            <th onClick={() => toggleSort('name')} style={{ cursor: 'pointer' }}>
              Name <SortIcon field="name" />
            </th>
            <th onClick={() => toggleSort('price')} style={{ cursor: 'pointer' }}>
              Price <SortIcon field="price" />
            </th>
            <th onClick={() => toggleSort('createdAt')} style={{ cursor: 'pointer' }}>
              Created <SortIcon field="createdAt" />
            </th>
          </tr>
        </thead>
        <tbody>
          {isLoading
            ? Array.from({ length: perPage }).map((_, i) => (
                <tr key={i}><td colSpan={3}><SkeletonRow /></td></tr>
              ))
            : data?.items.map(product => (
                <tr key={product.id}>
                  <td>{product.name}</td>
                  <td>{product.price.toFixed(2)} PLN</td>
                  <td>{new Date(product.createdAt).toLocaleDateString()}</td>
                </tr>
              ))
          }
        </tbody>
      </table>

      {/* Pagination */}
      {data && (
        <div style={{ display: 'flex', gap: 8, justifyContent: 'center', marginTop: 16 }}>
          <button onClick={() => updateParam('page', '1')} disabled={page === 1}>«</button>
          <button onClick={() => updateParam('page', String(page - 1))} disabled={page === 1}>‹</button>
          <span>Page {page} of {Math.ceil(data.total / perPage)}</span>
          <button onClick={() => updateParam('page', String(page + 1))} disabled={page >= Math.ceil(data.total / perPage)}>›</button>
          <button onClick={() => updateParam('page', String(Math.ceil(data.total / perPage)))} disabled={page >= Math.ceil(data.total / perPage)}>»</button>
        </div>
      )}
    </div>
  );
}
```
</details>

---

## COMBO-6 — Theme Switcher z CSS Variables + localStorage (15 min)

> **Zadanie:** Dark/Light mode który:
> - Persystuje w localStorage
> - Używa CSS custom properties (performance!)
> - Szanuje `prefers-color-scheme` systemowe
> - Nie powoduje "flash of wrong theme" przy SSR

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
type Theme = 'light' | 'dark' | 'system';

// Inline script w <head> — zapobiega flash (FOUC)
// Musi być synchroniczny, zanim React się załaduje!
const THEME_SCRIPT = `
  (function() {
    const saved = localStorage.getItem('theme');
    const system = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    const theme = saved === 'dark' || saved === 'light' ? saved : system;
    document.documentElement.setAttribute('data-theme', theme);
  })();
`;

// W index.html: <script>${THEME_SCRIPT}</script> przed bundle

function useTheme() {
  const [theme, setTheme] = useState<Theme>(() => {
    const saved = localStorage.getItem('theme') as Theme | null;
    return saved ?? 'system';
  });

  const systemTheme = useMediaQuery('(prefers-color-scheme: dark)') ? 'dark' : 'light';
  const resolvedTheme: 'light' | 'dark' = theme === 'system' ? systemTheme : theme;

  useEffect(() => {
    document.documentElement.setAttribute('data-theme', resolvedTheme);
    localStorage.setItem('theme', theme);
  }, [theme, resolvedTheme]);

  return { theme, resolvedTheme, setTheme };
}

// Użycie w CSS:
// [data-theme='light'] { --bg: #fff; --text: #333; }
// [data-theme='dark']  { --bg: #1a1a1a; --text: #eee; }

function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  return (
    <select value={theme} onChange={e => setTheme(e.target.value as Theme)}>
      <option value="system">System</option>
      <option value="light">Light</option>
      <option value="dark">Dark</option>
    </select>
  );
}
```
</details>

---

## COMBO-7 — Keyboard Shortcuts System (15 min)

> **Zadanie:** Globalny system skrótów klawiszowych:
> - `useKeyboardShortcut(keys, callback)` hook
> - Obsługa Ctrl/Cmd+K, Escape, itp.
> - Disable gdy focus jest w input/textarea

<details>
<summary>ROZWIĄZANIE</summary>

```tsx
interface ShortcutOptions {
  ctrl?: boolean;
  alt?: boolean;
  shift?: boolean;
  meta?: boolean;
  disabledInInput?: boolean; // Wyłącz gdy focus w polu tekstowym
}

function useKeyboardShortcut(
  key: string,
  callback: (e: KeyboardEvent) => void,
  options: ShortcutOptions = {}
) {
  const {
    ctrl = false, alt = false, shift = false, meta = false,
    disabledInInput = true,
  } = options;

  const callbackRef = useRef(callback);
  useEffect(() => { callbackRef.current = callback; });

  useEffect(() => {
    const handler = (e: KeyboardEvent) => {
      // Czy focus jest w elemencie tekstowym?
      if (disabledInInput) {
        const target = e.target as HTMLElement;
        if (
          target.tagName === 'INPUT' ||
          target.tagName === 'TEXTAREA' ||
          target.isContentEditable
        ) return;
      }

      const modifiersMatch =
        e.ctrlKey === ctrl &&
        e.altKey === alt &&
        e.shiftKey === shift &&
        e.metaKey === meta;

      if (e.key === key && modifiersMatch) {
        e.preventDefault();
        callbackRef.current(e);
      }
    };

    window.addEventListener('keydown', handler);
    return () => window.removeEventListener('keydown', handler);
  }, [key, ctrl, alt, shift, meta, disabledInInput]);
}

// Użycie
function App() {
  const [searchOpen, setSearchOpen] = useState(false);
  const [helpOpen, setHelpOpen] = useState(false);

  useKeyboardShortcut('k', () => setSearchOpen(o => !o), { ctrl: true });
  useKeyboardShortcut('/', () => setSearchOpen(o => !o), { disabledInInput: false }); // Slash
  useKeyboardShortcut('?', () => setHelpOpen(o => !o), { shift: true });
  useKeyboardShortcut('Escape', () => {
    setSearchOpen(false);
    setHelpOpen(false);
  });

  return (
    <>
      <nav>
        <kbd>Ctrl+K</kbd> to search
        <kbd>?</kbd> for help
      </nav>
      {searchOpen && <SearchModal onClose={() => setSearchOpen(false)} />}
      {helpOpen && <HelpModal onClose={() => setHelpOpen(false)} />}
    </>
  );
}
```
</details>

---

## COMBO-8 — "Co jest nie tak?" — Złożone Scenariusze

### Scenariusz: Dashboard który laguje

```tsx
// ❌ Znajdź WSZYSTKIE problemy wydajnościowe (jest ich 6)
function Dashboard({ userId }: { userId: string }) {
  const [data, setData] = useState(null);
  const [filter, setFilter] = useState('');

  useEffect(() => {
    fetch(`/api/dashboard/${userId}`).then(r => r.json()).then(setData);
  }, [userId]);

  const widgets = [
    { id: 1, title: 'Revenue' },
    { id: 2, title: 'Users' },
  ];

  const handleFilterChange = (value: string) => {
    setFilter(value);
  };

  const filteredData = data?.items.filter(i => i.name.includes(filter));

  const formatCurrency = (amount: number) => {
    return new Intl.NumberFormat('pl-PL', { style: 'currency', currency: 'PLN' }).format(amount);
  };

  return (
    <div>
      <input onChange={e => handleFilterChange(e.target.value)} />
      {filteredData?.map((item, index) => (
        <div key={index}>
          {item.name}: {formatCurrency(item.amount)}
        </div>
      ))}
      {widgets.map(w => <Widget key={w.id} data={data} title={w.title} />)}
    </div>
  );
}
```

<details>
<summary>ODPOWIEDŹ — 6 problemów</summary>

```
1. key={index} → key={item.id}

2. Brak React Query → useState+useEffect bez caching, retry, error handling

3. handleFilterChange to niepotrzebny wrapper → usuń, inline onChange bezpośrednio
   (minor, ale pokazuje brak potrzebnych abstrakcji)

4. filteredData bez useMemo → obliczana przy każdym renderze
   ✅ const filteredData = useMemo(
        () => data?.items.filter(i => i.name.includes(filter)),
        [data?.items, filter]
      );

5. formatCurrency tworzy NOWY Intl.NumberFormat przy każdym renderze każdego elementu
   ✅ const formatter = useMemo(
        () => new Intl.NumberFormat('pl-PL', { style: 'currency', currency: 'PLN' }),
        []
      );
   Lub: wynieś poza komponent (singleton)

6. Widget dostaje data (cały obiekt) — re-renderuje przy KAŻDEJ zmianie data
   Nawet gdy Widget używa tylko data.revenue
   ✅ Przekaż tylko potrzebne dane: <Widget revenue={data?.revenue} title={w.title} />
   ✅ Lub React.memo + select w useQuery
```
</details>
