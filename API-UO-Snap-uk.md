# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Зберігає фотографію графічного вікна клієнта.

## Точний синтаксис

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## Параметри

- `name` — Необов'язкове ім'я файлу. .jpg/.jpeg вибирає JPEG, інше/відсутність - PNG. Каталоги з імені видаляються; використовується лише базове ім'я.
- `file` — Необов'язкове ім'я файлу. .jpg/.jpeg вибирає JPEG, інше/відсутність - PNG. Каталоги з імені видаляються; використовується лише базове ім'я.
- `quality` — Необов'язковий Integer, за умовчанням 100, обмежується 1..100. Впливає на JPEG; PNG не використовує lossy quality.
- `includeUI` — Необов'язковий Boolean за замовчуванням TRUE. FALSE малює світ/освітлення без UI.

## Повертає

Integer Boolean: 1 – файл знімка збережений, 0 – помилка захоплення/запису. Без графічного вікна RequireGameView кидає помилку до TakeScreenshot.

## Поведінка

- TakeScreenshot пише в ExecutablePath/Data/Client/Screenshots, очищає неприпустимі символи імені, вибирає автоматично ім'я за датою при порожньому, додає _2/_3 при наявному файлі. Довільний абсолютний шлях не використовується.
- З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot логуються та дають 0.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. Snap

Зберігає фотографію графічного вікна клієнта.

TakeScreenshot пише в ExecutablePath/Data/Client/Screenshots, очищає неприпустимі символи імені, вибирає автоматично ім'я за датою при порожньому, додає _2/_3 при наявному файлі. Довільний абсолютний шлях не використовується.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `Snap`.

#### 2. Snap

TakeScreenshot пише в ExecutablePath/Data/Client/Screenshots, очищає неприпустимі символи імені, вибирає автоматично ім'я за датою при порожньому, додає _2/_3 при наявному файлі. Довільний абсолютний шлях не використовується.

З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot логуються та дають 0.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Snap`.

#### 3. TakeScreenshot

З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot логуються та дають 0.

Integer Boolean: 1 – файл знімка збережений, 0 – помилка захоплення/запису. Без графічного вікна RequireGameView кидає помилку до TakeScreenshot.

Вихідник проекту: `src/ClassicUO.Client/GameController.cs`; функція `TakeScreenshot`.

З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot логуються та дають 0.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Зберігає фотографію графічного вікна клієнта.
#
# Integer Boolean: 1 – файл знімка збережений, 0 – помилка захоплення/запису. Без графічного вікна
# RequireGameView кидає помилку до TakeScreenshot.

Sub Main()
    # Зберігає фотографію графічного вікна клієнта.

    # Зберігає фотографію графічного вікна клієнта.
    UO.Print(UO.Snap())
End Sub
```

**Пояснення параметрів і виконання:**

- Зберігає фотографію графічного вікна клієнта.

### Явний варіант

```vb
# Явний варіант
#
# Зберігає фотографію графічного вікна клієнта.
#
# Integer Boolean: 1 – файл знімка збережений, 0 – помилка захоплення/запису. Без графічного вікна
# RequireGameView кидає помилку до TakeScreenshot.

Sub Main()
    # TakeScreenshot пише в ExecutablePath/Data/Client/Screenshots, очищує неприпустимі символи
    # імені, вибирає автоматично ім'я за датою при порожньому, додає _2/_3 при наявному файлі.
    # Довільний абсолютний шлях не використовується.

    # TakeScreenshot пише в ExecutablePath/Data/Client/Screenshots, очищає неприпустимі символи імені, вибирає автоматично ім'я за датою при порожньому, додає _2/_3 при наявному файлі. Довільний абсолютний шлях не використовується.
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**Пояснення параметрів і виконання:**

- TakeScreenshot пише в ExecutablePath/Data/Client/Screenshots, очищає неприпустимі символи імені, вибирає автоматично ім'я за датою при порожньому, додає _2/_3 при наявному файлі. Довільний абсолютний шлях не використовується.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Зберігає фотографію графічного вікна клієнта.
#
# Integer Boolean: 1 – файл знімка збережений, 0 – помилка захоплення/запису. Без графічного вікна
# RequireGameView кидає помилку до TakeScreenshot.

Sub Main()
    # З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot
    # логуються та дають 0.

    # З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot логуються та дають 0.
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**Пояснення параметрів і виконання:**

- З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot логуються та дають 0.

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
