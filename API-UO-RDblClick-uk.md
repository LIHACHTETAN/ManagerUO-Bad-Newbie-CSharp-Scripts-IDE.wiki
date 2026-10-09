# UO.RDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Синтезує подвійне натискання миші: права кнопка.

## Точний синтаксис

```text
UO.RDblClick(x:Integer, y:Integer) -> Unit
```

## Параметри

- `x` — Integer X у пікселях вікна ClassicUO, не світова координата.
- `y` — Integer Y у пікселях вікна ClassicUO, не світова координата.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position і SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.
- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. RDblClick

Синтезує подвійне натискання миші: права кнопка.

Bridge викликає WarpMouse(x,y), оновлює Mouse.Position і SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RDblClick`.

#### 2. RDblClick

Bridge викликає WarpMouse(x,y), оновлює Mouse.Position і SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.

Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RDblClick`.

#### 3. WarpMouse

Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WarpMouse`.

#### 4. RequireGameInput

Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RequireGameInput`.

Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Синтезує подвійне натискання миші: права кнопка.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Синтезує подвійне натискання миші: права кнопка.

    # Синтезує подвійне натискання миші: права кнопка.
    UO.RDblClick(100, 100)
End Sub
```

**Пояснення параметрів і виконання:**

- Синтезує подвійне натискання миші: права кнопка.

### Явний варіант

```vb
# Явний варіант
#
# Синтезує подвійне натискання миші: права кнопка.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge викликає WarpMouse(x,y), оновлює Mouse.Position і SDL_WarpMouseInWindow, потім два
    # рази MouseButton down/up. Пауза між подвійними кліками не додається.

    # Bridge викликає WarpMouse(x,y), оновлює Mouse.Position і SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.
    Dim x = 120
    Dim y = 140
    UO.RDblClick(x, y)
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position і SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Синтезує подвійне натискання миші: права кнопка.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає
    # InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою
    # залежить від поточного інтерфейсу.

    # Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y - пікселі вікна, встановіть відповідну точку
    UO.RDblClick(x, y)
End Sub
```

**Пояснення параметрів і виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

---

[ru](API-UO-RDblClick) · [en](API-UO-RDblClick-en) · [uk](API-UO-RDblClick-uk) · [de](API-UO-RDblClick-de) · [fr](API-UO-RDblClick-fr) · [it](API-UO-RDblClick-it) · [es](API-UO-RDblClick-es) · [zh-tw](API-UO-RDblClick-zh-tw) · [ja](API-UO-RDblClick-ja) · [ko](API-UO-RDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
