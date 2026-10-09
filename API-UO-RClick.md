# UO.RClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Синтезирует одиночное нажатие мыши: правая кнопка.

## Точный синтаксис

```text
UO.RClick(x:Integer, y:Integer) -> Unit
```

## Параметры

- `x` — Integer X в пикселях окна ClassicUO, не мировая координата.
- `y` — Integer Y в пикселях окна ClassicUO, не мировая координата.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем один раз MouseButton down/up. Пауза между двойными кликами не добавляется.
- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. RClick

Синтезирует одиночное нажатие мыши: правая кнопка.

Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем один раз MouseButton down/up. Пауза между двойными кликами не добавляется.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RClick`.

#### 2. RClick

Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем один раз MouseButton down/up. Пауза между двойными кликами не добавляется.

Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RClick`.

#### 3. WarpMouse

Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WarpMouse`.

#### 4. RequireGameInput

Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RequireGameInput`.

Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Синтезирует одиночное нажатие мыши: правая кнопка.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Синтезирует одиночное нажатие мыши: правая кнопка.

    # Синтезирует одиночное нажатие мыши: правая кнопка.
    UO.RClick(100, 100)
End Sub
```

**Разбор параметров и выполнения:**

- Синтезирует одиночное нажатие мыши: правая кнопка.

### Явный вариант

```vb
# Явный вариант
#
# Синтезирует одиночное нажатие мыши: правая кнопка.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем один
    # раз MouseButton down/up. Пауза между двойными кликами не добавляется.

    # Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем один раз MouseButton down/up. Пауза между двойными кликами не добавляется.
    Dim x = 120
    Dim y = 140
    UO.RClick(x, y)
End Sub
```

**Разбор параметров и выполнения:**

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем один раз MouseButton down/up. Пауза между двойными кликами не добавляется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Синтезирует одиночное нажатие мыши: правая кнопка.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает
    # InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой
    # зависит от текущего интерфейса.

    # Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y — пиксели окна, установите подходящую точку
    UO.RClick(x, y)
End Sub
```

**Разбор параметров и выполнения:**

- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

---

[ru](API-UO-RClick) · [en](API-UO-RClick-en) · [uk](API-UO-RClick-uk) · [de](API-UO-RClick-de) · [fr](API-UO-RClick-fr) · [it](API-UO-RClick-it) · [es](API-UO-RClick-es) · [zh-tw](API-UO-RClick-zh-tw) · [ja](API-UO-RClick-ja) · [ko](API-UO-RClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
