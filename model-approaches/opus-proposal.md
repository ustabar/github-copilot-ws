# Edit Device — Implementation Proposal (Opus)

> Pseudocode-only proposal for adding "edit device" to the Node/Express + React
> device inventory app.
> Grounded in the real files: `Demo-Repo/Demo5-VibeCoding/src/**` (API) and
> `Demo6-ImageToCode/src/DeviceInventoryDashboard.jsx` (UI).

---

## 0. Findings That Shape This Design

Three facts from the existing code drive the decisions below:

1. **`PUT /api/devices/:id` is NOT safely partial.** `deviceController.update`
   calls `validateDevice({ name: name || "", category: category || "tv", isActive })`.
   Sending only `{ isActive: false }` produces `name: ""` → validation fails → **400**.
   → *Design decision:* the client always sends the **full object** (name, category, isActive).
   This makes the edit feature work with **zero backend changes**.
2. **Stats live behind a second endpoint** (`/api/devices/stats/summary`) and are
   held in separate React state. Editing `isActive` or `category` invalidates the
   KPI cards and the category chart → **refresh must cover stats, not just the row**.
3. **The dashboard has an offline fallback.** On fetch failure it renders hard-coded
   mock devices. Edit must be **disabled in fallback mode**, otherwise the user edits
   a phantom row and gets a 404.

---

## 1. Data Layer

Shape is unchanged — no new persisted fields. We only add client-side view models.

```
// Existing server entity (store.js) — DO NOT CHANGE
Device := {
  id:        int          // immutable, primary key
  name:      string       // min 3 chars, unique case-insensitive
  category:  enum         // "tv" | "whitegoods" | "accessory"
  isActive:  bool
  createdAt: ISO string   // set once at create, never touched by update
}

// New client-side form model (transient, modal-scoped)
DeviceDraft := {
  id:       int    // which device is being edited
  name:     string
  category: string
  isActive: bool
}

// New client-side error model
FieldErrors := { name?: string, category?: string, form?: string }

CONSTANT CATEGORIES = ["tv", "whitegoods", "accessory"]   // mirror of Device.js
CONSTANT MIN_NAME_LENGTH = 3
```

```
FUNCTION toDraft(device) -> DeviceDraft
    RETURN { id: device.id, name: device.name,
             category: device.category, isActive: device.isActive }

FUNCTION isDirty(draft, original) -> bool
    RETURN draft.name     != original.name
        OR draft.category != original.category
        OR draft.isActive != original.isActive
```

---

## 2. API Layer

**Required backend changes: none.** `PUT /api/devices/:id` already handles
update + 400 / 404 / 409. We add a thin client wrapper only.

```
FUNCTION updateDevice(id, draft) -> Promise<Device>
    response = AWAIT fetch("/api/devices/" + id, {
        method:  "PUT",
        headers: { "Content-Type": "application/json" },
        // send ALL THREE fields — see Finding #1
        body:    JSON({ name:     trim(draft.name),
                        category: draft.category,
                        isActive: draft.isActive })
    })
    payload = AWAIT response.json()

    IF NOT response.ok THEN
        THROW ApiError({ status:  response.status,
                         message: payload.error OR "Güncelleme başarısız" })
    RETURN payload.data
```

```
FUNCTION fetchDevicesAndStats() -> Promise<{ devices, stats }>
    // extracted from the existing useEffect so it is callable on demand
    [d, s] = AWAIT Promise.all([ fetch("/api/devices"),
                                 fetch("/api/devices/stats/summary") ])
    IF NOT d.ok OR NOT s.ok THEN THROW Error("Failed to fetch data")
    RETURN { devices: (AWAIT d.json()).data, stats: (AWAIT s.json()).data }
```

**Optional backend hardening (nice-to-have, not required):**

```
// deviceController.update — make partial updates genuinely safe
existing = store.getById(req.params.id)
IF NOT existing THEN RETURN 404
merged = { name:     body.name     ?? existing.name,
           category: body.category ?? existing.category,
           isActive: body.isActive ?? existing.isActive }
error = validateDevice(merged)         // validate the MERGED result, not the patch
IF error THEN RETURN 400 { error }
store.update(id, merged)

// store.update — case-insensitive self-comparison so "Klima" -> "klima"
// does not 409 against itself
IF lower(newName) != lower(device.name) AND anyOtherDeviceHas(lower(newName))
    THROW "Device with this name already exists"
```

---

## 3. UI Layer

Two new components plus one new table column. Modal is rendered by the dashboard,
not by the row, so only one modal exists at a time.

```
DeviceInventoryDashboard
├── <table "Son Cihazlar">
│     └── <th>İşlem</th>                          // NEW column
│           └── <button "Düzenle" onClick={openEditModal(device)}
│                       disabled={isFallbackMode}
│                       aria-label={"Düzenle: " + device.name} />
└── <EditDeviceModal />                           // NEW, rendered when isOpen
```

```
COMPONENT EditDeviceModal(props: { isOpen, draft, errors, saving,
                                   onChange, onSubmit, onClose })
    IF NOT isOpen THEN RETURN null

    RENDER <div role="dialog" aria-modal="true" aria-labelledby="edit-title"
                onKeyDown={ IF key == "Escape" AND NOT saving THEN onClose() }>
      <backdrop onClick={ IF NOT saving THEN onClose() } />

      <h2 id="edit-title">Cihazı Düzenle</h2>

      <form onSubmit={ preventDefault THEN onSubmit() }>

        <label for="name">Cihaz Adı</label>
        <input id="name" value={draft.name} autoFocus
               aria-invalid={errors.name ? true : false}
               aria-describedby={errors.name ? "name-err" : undefined}
               onChange={ v => onChange("name", v) } />
        IF errors.name THEN <p id="name-err" role="alert">{errors.name}</p>

        <label for="category">Kategori</label>
        <select id="category" value={draft.category}
                onChange={ v => onChange("category", v) }>
          FOR EACH c IN CATEGORIES
            <option value={c}>{getCategoryLabel(c)}</option>   // reuse existing helper
        </select>
        IF errors.category THEN <p role="alert">{errors.category}</p>

        <checkbox id="isActive" checked={draft.isActive}
                  onChange={ v => onChange("isActive", v) } />
        <label for="isActive">Aktif</label>

        IF errors.form THEN <div role="alert">{errors.form}</div>   // 404 / 409 / network

        <button type="button" onClick={onClose} disabled={saving}>İptal</button>
        <button type="submit" disabled={saving OR NOT isDirty(draft, original)}>
          { saving ? "Kaydediliyor..." : "Kaydet" }
        </button>
      </form>
    </div>
```

Accessibility: trap focus inside the dialog while open, restore focus to the
triggering "Düzenle" button on close, and keep the existing `role="grid"` table
semantics intact.

---

## 4. State Management

All new state is local to `DeviceInventoryDashboard` — no context/reducer needed
at this size. Existing `devices`, `stats`, `loading`, `error` are reused.

```
// --- NEW state ---
[editingDevice, setEditingDevice] = useState(null)    // original Device or null; null == modal closed
[draft,         setDraft]         = useState(null)    // DeviceDraft being edited
[errors,        setErrors]        = useState({})      // FieldErrors
[saving,        setSaving]        = useState(false)   // in-flight PUT guard

// --- DERIVED ---
isModalOpen    = editingDevice != null
isFallbackMode = error != null        // existing `error` state already signals mock data

// --- REFS ---
triggerRef = useRef(null)             // button that opened the modal, for focus restore
```

```
FUNCTION openEditModal(device)
    triggerRef.current = document.activeElement
    setEditingDevice(device)
    setDraft(toDraft(device))
    setErrors({})

FUNCTION closeEditModal()
    IF saving THEN RETURN                  // don't discard an in-flight save
    setEditingDevice(null); setDraft(null); setErrors({})
    triggerRef.current?.focus()

FUNCTION onFieldChange(field, value)
    setDraft({ ...draft, [field]: value })
    setErrors({ ...errors, [field]: undefined, form: undefined })   // clear as user types
```

> The existing `useEffect(fetchData, [])` should be refactored to call the shared
> `fetchDevicesAndStats()` so both initial load and post-edit refresh use one path.

---

## 5. Event Flow

```
 1. User clicks "Düzenle" on row X
       -> openEditModal(deviceX): editingDevice = X, draft = copy of X, errors = {}
       -> modal mounts, focus moves to the name input

 2. User edits fields
       -> onFieldChange updates draft, clears that field's error
       -> "Kaydet" stays disabled while !isDirty(draft, editingDevice)

 3. User clicks "Kaydet"
       -> onSubmit()

 4. onSubmit():
       clientErrors = validateDraft(draft)
       IF clientErrors is not empty:
             setErrors(clientErrors); focus first invalid field; STOP     // no network call

       setSaving(true); setErrors({})
       TRY
             updated = AWAIT updateDevice(draft.id, draft)                // PUT, full object
             applyOptimisticRowUpdate(updated)                            // instant row repaint
             closeEditModal()
             AWAIT refreshAfterEdit()                                     // Section 7
       CATCH e
             setErrors(mapApiErrorToFields(e))                            // Section 6
             keep modal OPEN so the user can correct and retry
       FINALLY
             setSaving(false)

 5. User clicks "İptal" / backdrop / Escape
       -> closeEditModal(), draft discarded, no request sent
       -> ignored while saving == true
```

---

## 6. Error Handling

### 6a. Client-side validation (mirrors `models/Device.js`)

```
FUNCTION validateDraft(draft) -> FieldErrors
    e = {}
    name = trim(draft.name)
    IF name is empty
        e.name = "Cihaz adı zorunludur"
    ELSE IF length(name) < MIN_NAME_LENGTH
        e.name = "Cihaz adı en az 3 karakter olmalıdır"

    IF draft.category NOT IN CATEGORIES
        e.category = "Geçersiz kategori"

    IF typeof draft.isActive != "boolean"
        e.form = "Durum değeri geçersiz"

    RETURN e
```

Client validation is a UX shortcut only — the server remains the source of truth.

### 6b. Server error mapping

```
FUNCTION mapApiErrorToFields(err) -> FieldErrors
    SWITCH err.status
      CASE 400: RETURN { name: err.message }        // validation string from validateDevice
      CASE 404: RETURN { form: "Cihaz bulunamadı. Liste yenileniyor." }
                // ALSO: trigger refreshAfterEdit() and close the modal —
                // the row was deleted by someone else / server restarted
      CASE 409: RETURN { name: "Bu isimde bir cihaz zaten var" }
      CASE 500: RETURN { form: "Sunucu hatası. Lütfen tekrar deneyin." }
      DEFAULT:  RETURN { form: "Bağlantı hatası. Ağınızı kontrol edin." }  // fetch threw
```

### 6c. Scenario matrix

| Scenario | Handling |
| --- | --- |
| Empty / <3 char name | Blocked client-side, no request |
| Duplicate name (409) | Inline error on name field, modal stays open |
| Rename to same name, different case | Backend may 409 (see §2 hardening); surfaced as duplicate error |
| Device deleted concurrently (404) | Toast + close modal + full refresh |
| Network down / API unreachable | Form-level error, draft preserved for retry |
| Double-click "Kaydet" | `saving` flag disables the button; guard at top of `onSubmit` |
| App is in mock/fallback mode | "Düzenle" buttons rendered `disabled` — no edit path at all |
| `isActive` toggled to `false` only | Works, because the client sends name+category too (Finding #1) |
| `createdAt` | Never sent; the store's update never touches it |

---

## 7. Refresh Logic

Two-phase: optimistic for perceived speed, authoritative refetch for correctness
(the KPI cards and category chart are computed server-side and cannot be derived
reliably on the client).

```
FUNCTION applyOptimisticRowUpdate(updated)
    // Phase 1 — instant. Replace by id, preserve list order so the row
    // does not jump within the `devices.slice(0, 5)` view.
    setDevices( devices.map(d => d.id == updated.id ? updated : d) )

FUNCTION refreshAfterEdit()
    // Phase 2 — authoritative. Stats MUST be refetched: editing isActive or
    // category changes total/active/inactive and byCategory (Finding #2).
    TRY
        { devices, stats } = AWAIT fetchDevicesAndStats()
        setDevices(devices)
        setStats(stats)
        setError(null)
    CATCH
        // Keep the optimistic row rather than reverting to mock data —
        // the PUT already succeeded, only the read-back failed.
        showToast("Liste yenilenemedi, görüntülenen veriler eski olabilir.")
```

Notes:
- Do **not** set the global `loading` flag during `refreshAfterEdit()` — that would
  unmount the whole dashboard body and cause a visible flash. Use a subtle
  `refreshing` indicator or nothing at all.
- Do **not** reuse the initial-load `catch` branch here; that branch installs mock
  data and would silently discard a successful edit.
- On success show a transient confirmation, e.g. `"{name} güncellendi"`, via an
  `aria-live="polite"` region so screen readers announce it.

---

## 8. Implementation Order

1. Extract `fetchDevicesAndStats()` out of the existing `useEffect` (no behavior change).
2. Add the `İşlem` column + "Düzenle" button (disabled while `isFallbackMode`).
3. Add edit state, `openEditModal` / `closeEditModal` / `onFieldChange`.
4. Build `EditDeviceModal` (presentational, fully controlled).
5. Wire `updateDevice()` + `onSubmit` + error mapping.
6. Add optimistic update + `refreshAfterEdit()`.
7. *(Optional)* Apply the backend partial-update and case-insensitive-rename hardening from §2.

**Files touched:** `Demo6-ImageToCode/src/DeviceInventoryDashboard.jsx` (+ a new
`EditDeviceModal.jsx`). Backend untouched unless step 7 is taken.
