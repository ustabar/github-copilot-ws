# Edit Device Feature - Pseudocode Proposal (Sonnet Model)

## 1. Data Layer

```
// Mevcut device şekli (depolama şemasında değişiklik yok)
Device {
  id: string | number
  name: string
  category: string
  isActive: boolean
}

// Frontend-only geçici state (persist edilmiyor)
EditFormData {
  id: string | number
  name: string
  category: string
  isActive: boolean
}

EditFormErrors {
  name: string | null
  category: string | null
}
```

## 2. API Layer

```
// PUT /api/devices/:id zaten mevcut - yeni endpoint gerekli değil

FUNCTION updateDevice(id, payload):
  RESPONSE = PUT `/api/devices/${id}`
    BODY: { name, category, isActive }
  IF RESPONSE.ok:
    RETURN RESPONSE.json()  // güncellenen device nesnesi
  ELSE:
    THROW ApiError(RESPONSE.status, RESPONSE.body.message)

// OPSIYONEL: hafif backend güçlendirilmesi (zorunlu değil, önerilir)
// - name boş olmadığını doğrula
// - category izin verilen değerlerden biri olduğunu doğrula
// - id bulunamadığında 404 dön
// - güncellenmiş device nesnesi response body'de dön
```

## 3. UI Layer

```
COMPONENT DeviceTable:
  RENDERS device listesi
  HER SATIR "Edit" button/icon'u içerir
  ON edit click -> openEditModal(device)

COMPONENT EditDeviceModal (props: device, isOpen, onClose, onSaved):
  RENDERS:
    - Modal/Dialog wrapper (overlay + close button)
    - Form:
        Input[type=text]    -> name
        Select/Dropdown     -> category
        Toggle/Checkbox     -> isActive
        ErrorMessage (her field için, varsa)
        Buttons: [Cancel] [Save]
    - Kaydediliyorken loading spinner overlay

COMPONENT DeviceDashboard (parent/container):
  HOLDS: devices listesi, selectedDevice, isModalOpen
  RENDERS: DeviceTable + EditDeviceModal
```

## 4. State Management

```
// DeviceDashboard'da (parent)
STATE devices = []                      // tam device listesi
STATE selectedDeviceForEdit = null      // düzenlenecek device nesnesi
STATE isEditModalOpen = false
STATE isRefreshing = false              // liste-seviyesi loading

// EditDeviceModal'da (veya parent'a taşınabilir)
STATE formData = { name, category, isActive }   // selectedDeviceForEdit'ten başlatılır
STATE formErrors = { name: null, category: null }
STATE isSaving = false
STATE saveError = null                  // üst-seviye API/ağ hata banner'ı

HOOKS:
  useEffect(() => {
    IF selectedDeviceForEdit değişti VE modal açıldı:
      formData = copy(selectedDeviceForEdit)
      formErrors = {}
      saveError = null
  }, [selectedDeviceForEdit, isEditModalOpen])
```

## 5. Event Flow

```
ADIM 1: Kullanıcı device satırında "Edit" icon'ına tıklar
  -> handleEditClick(device):
       selectedDeviceForEdit = device
       isEditModalOpen = true

ADIM 2: Modal açılır, form mevcut değerlerle doldurulur
  -> formData useEffect'te başlatılır (State Management'e bak)

ADIM 3: Kullanıcı field'ları düzenler
  -> handleFieldChange(fieldName, value):
       formData[fieldName] = value
       formErrors[fieldName] = null   // edit sırasında hatayı temizle

ADIM 4: Kullanıcı "Save" tıklar
  -> handleSaveClick():
       errors = validateForm(formData)
       IF hatalar varsa:
         formErrors = errors
         RETURN  // dur, API çağrısı yapma

       isSaving = true
       saveError = null
       TRY:
         updatedDevice = AWAIT updateDevice(formData.id, formData)
         isSaving = false
         isEditModalOpen = false
         onSaved(updatedDevice)   // parent'a gönder
       CATCH (err):
         isSaving = false
         saveError = err.message  // modal'de banner'da göster

ADIM 5: Kullanıcı "Cancel" tıklar veya overlay/close button'ı
  -> handleCancelClick():
       isEditModalOpen = false
       selectedDeviceForEdit = null
       formData = {}
       formErrors = {}
       saveError = null

ADIM 6: Parent onSaved(updatedDevice) alır
  -> handleDeviceSaved(updatedDevice):
       refreshDeviceList()   // Refresh Logic'e bak
       selectedDeviceForEdit = null
```

## 6. Error Handling

```
FUNCTION validateForm(formData):
  errors = {}
  IF formData.name boş VEYA sadece whitespace:
    errors.name = "Ad gerekli"
  IF formData.name.length > MAX_NAME_LENGTH:
    errors.name = "Ad çok uzun"
  IF formData.category izin verilen CATEGORIES'de değil:
    errors.category = "Geçerli bir kategori seç"
  RETURN errors

HATA SENARYOLARI:
  - Client-side validation başarısız:
      -> submit engelle, field-level hata göster, API çağrısı yapma
  - Ağ/API başarısız (500, timeout):
      -> modal'de non-blocking banner göster: "Değişiklikler kaydedilemedi. Tekrar dene."
      -> modal açık tut, formData bak (kullanıcı değişiklikleri kaybetmesin)
      -> Save button'ı yeniden aktifleştir (isSaving = false)
  - 404 Not Found (device başka session'da silinmişse):
      -> banner göster: "Bu cihaz artık mevcut değil."
      -> modal kapat, refreshDeviceList() çağır UI'ı senkronize et
  - 409 Conflict / stale data (opsiyonel, ileride optimistic locking eklenirse):
      -> banner göster: "Cihaz başka yerde değişti. Yenile ve tekrar dene."
  - Duplicate name conflict (backend uniqueness'i zorlarsa):
      -> API error response'ı formErrors.name'e map et
```

## 7. Refresh Logic

```
FUNCTION refreshDeviceList():
  SEÇENEK A (basit, her zaman doğru): tüm listeyi yeniden getir
    isRefreshing = true
    devices = AWAIT GET /api/devices
    isRefreshing = false

  SEÇENEK B (optimistic, daha hızlı UX): inline patch yap, refetch yapma
    devices = devices.map(d =>
      d.id === updatedDevice.id ? updatedDevice : d
    )
    // Bu doğrudan handleDeviceSaved'de kullan,
    // PUT response zaten güncellenmiş device döndürdüğünden.

ÖNERİ: Hızlı UX için Seçenek B (full refetch/flicker'dan kaçın),
  session'lar arası data drift için periyodik background sync 
  veya manual "Refresh" button fallback ile Seçenek A.
```
