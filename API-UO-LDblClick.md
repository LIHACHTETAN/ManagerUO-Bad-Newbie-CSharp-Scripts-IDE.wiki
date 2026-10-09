# UO.LDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Синтезирует двойное нажатие мыши: левая кнопка.

## Точный синтаксис

```text
UO.LDblClick(x:Integer, y:Integer) -> Unit
```

## Параметры

- `x` — Integer X в пикселях окна ClassicUO, не мировая координата.
- `y` — Integer Y в пикселях окна ClassicUO, не мировая координата.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.
- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. LDblClick

Синтезирует двойное нажатие мыши: левая кнопка.

Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LDblClick`.

#### 2. LDblClick

Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.

Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `LDblClick`.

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
# Синтезирует двойное нажатие мыши: левая кнопка.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Синтезирует двойное нажатие мыши: левая кнопка.

    # Синтезирует двойное нажатие мыши: левая кнопка.
    UO.LDblClick(100, 100)
End Sub
```

**Разбор параметров и выполнения:**

- Синтезирует двойное нажатие мыши: левая кнопка.

### Явный вариант

```vb
# Явный вариант
#
# Синтезирует двойное нажатие мыши: левая кнопка.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два
    # раза MouseButton down/up. Пауза между двойными кликами не добавляется.

    # Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.
    Dim x = 120
    Dim y = 140
    UO.LDblClick(x, y)
End Sub
```

**Разбор параметров и выполнения:**

- Bridge вызывает WarpMouse(x,y), обновляет Mouse.Position и SDL_WarpMouseInWindow, затем два раза MouseButton down/up. Пауза между двойными кликами не добавляется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Синтезирует двойное нажатие мыши: левая кнопка.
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
    UO.LDblClick(x, y)
End Sub
```

**Разбор параметров и выполнения:**

- Требуется открытое графическое окно ClassicUO с фокусом ввода; иначе RequireGameInput бросает InvalidOperationException. user32 mouse_event доступен на Windows. Кнопка/объект под точкой зависит от текущего интерфейса.

---

[ru](API-UO-LDblClick) · [en](API-UO-LDblClick-en) · [uk](API-UO-LDblClick-uk) · [de](API-UO-LDblClick-de) · [fr](API-UO-LDblClick-fr) · [it](API-UO-LDblClick-it) · [es](API-UO-LDblClick-es) · [zh-tw](API-UO-LDblClick-zh-tw) · [ja](API-UO-LDblClick-ja) · [ko](API-UO-LDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
