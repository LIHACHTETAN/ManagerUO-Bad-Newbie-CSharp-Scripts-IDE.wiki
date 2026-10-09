# UO.Snap

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Сохраняет снимок графического окна клиента.

## Точный синтаксис

```text
UO.Snap() -> Integer
UO.Snap(file:Any, quality:Any, includeUI:Any) -> Integer
UO.Snap(name:String) -> Integer
UO.Snap(name:String, quality:Integer) -> Integer
```

## Параметры

- `name` — Необязательное имя файла. .jpg/.jpeg выбирает JPEG, прочее/отсутствие — PNG. Каталоги из имени удаляются; используется только базовое имя.
- `file` — Необязательное имя файла. .jpg/.jpeg выбирает JPEG, прочее/отсутствие — PNG. Каталоги из имени удаляются; используется только базовое имя.
- `quality` — Необязательный Integer, по умолчанию 100, ограничивается 1..100. Влияет на JPEG; PNG не использует lossy quality.
- `includeUI` — Необязательный Boolean, по умолчанию TRUE. FALSE рисует мир/освещение без UI.

## Возвращает

Integer Boolean: 1 — файл снимка сохранён, 0 — ошибка захвата/записи. Без графического окна RequireGameView бросает ошибку до TakeScreenshot.

## Поведение

- TakeScreenshot пишет в ExecutablePath/Data/Client/Screenshots, очищает недопустимые символы имени, выбирает автоматически имя по дате при пустом, добавляет _2/_3 при существующем файле. Произвольный абсолютный путь не используется.
- С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot логируются и дают 0.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. Snap

Сохраняет снимок графического окна клиента.

TakeScreenshot пишет в ExecutablePath/Data/Client/Screenshots, очищает недопустимые символы имени, выбирает автоматически имя по дате при пустом, добавляет _2/_3 при существующем файле. Произвольный абсолютный путь не используется.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Snap`.

#### 2. Snap

TakeScreenshot пишет в ExecutablePath/Data/Client/Screenshots, очищает недопустимые символы имени, выбирает автоматически имя по дате при пустом, добавляет _2/_3 при существующем файле. Произвольный абсолютный путь не используется.

С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot логируются и дают 0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Snap`.

#### 3. TakeScreenshot

С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot логируются и дают 0.

Integer Boolean: 1 — файл снимка сохранён, 0 — ошибка захвата/записи. Без графического окна RequireGameView бросает ошибку до TakeScreenshot.

Исходник проекта: `src/ClassicUO.Client/GameController.cs`; функция `TakeScreenshot`.

С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot логируются и дают 0.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Сохраняет снимок графического окна клиента.
#
# Integer Boolean: 1 — файл снимка сохранён, 0 — ошибка захвата/записи. Без графического окна
# RequireGameView бросает ошибку до TakeScreenshot.

Sub Main()
    # Сохраняет снимок графического окна клиента.

    # Сохраняет снимок графического окна клиента.
    UO.Print(UO.Snap())
End Sub
```

**Разбор параметров и выполнения:**

- Сохраняет снимок графического окна клиента.

### Явный вариант

```vb
# Явный вариант
#
# Сохраняет снимок графического окна клиента.
#
# Integer Boolean: 1 — файл снимка сохранён, 0 — ошибка захвата/записи. Без графического окна
# RequireGameView бросает ошибку до TakeScreenshot.

Sub Main()
    # TakeScreenshot пишет в ExecutablePath/Data/Client/Screenshots, очищает недопустимые символы
    # имени, выбирает автоматически имя по дате при пустом, добавляет _2/_3 при существующем файле.
    # Произвольный абсолютный путь не используется.

    # TakeScreenshot пишет в ExecutablePath/Data/Client/Screenshots, очищает недопустимые символы имени, выбирает автоматически имя по дате при пустом, добавляет _2/_3 при существующем файле. Произвольный абсолютный путь не используется.
    UO.Print(UO.Snap("manual-example.jpg", 85))
End Sub
```

**Разбор параметров и выполнения:**

- TakeScreenshot пишет в ExecutablePath/Data/Client/Screenshots, очищает недопустимые символы имени, выбирает автоматически имя по дате при пустом, добавляет _2/_3 при существующем файле. Произвольный абсолютный путь не используется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Сохраняет снимок графического окна клиента.
#
# Integer Boolean: 1 — файл снимка сохранён, 0 — ошибка захвата/записи. Без графического окна
# RequireGameView бросает ошибку до TakeScreenshot.

Sub Main()
    # С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт
    # FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot
    # логируются и дают 0.

    # С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot логируются и дают 0.
    UO.Print(UO.Snap("manual-world.png", 100, False))
End Sub
```

**Разбор параметров и выполнения:**

- С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot логируются и дают 0.

---

[ru](API-UO-Snap) · [en](API-UO-Snap-en) · [uk](API-UO-Snap-uk) · [de](API-UO-Snap-de) · [fr](API-UO-Snap-fr) · [it](API-UO-Snap-it) · [es](API-UO-Snap-es) · [zh-tw](API-UO-Snap-zh-tw) · [ja](API-UO-Snap-ja) · [ko](API-UO-Snap-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
