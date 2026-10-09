# UO.LClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Синтезує поодиноке натискання миші: ліва кнопка.

## Точний синтаксис

```text
UO.LClick(x:Integer, y:Integer) -> Unit
```

## Параметри

- `x` — Integer X у пікселях вікна ClassicUO, не світова координата.
- `y` — Integer Y у пікселях вікна ClassicUO, не світова координата.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.
- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. LClick

Синтезує поодиноке натискання миші: ліва кнопка.

Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `LClick`.

#### 2. LClick

Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `LClick`.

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
# Синтезує поодиноке натискання миші: ліва кнопка.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Синтезує поодиноке натискання миші: ліва кнопка.

    # Синтезує поодиноке натискання миші: ліва кнопка.
    UO.LClick(100, 100)
End Sub
```

**Пояснення параметрів і виконання:**

- Синтезує поодиноке натискання миші: ліва кнопка.

### Явний варіант

```vb
# Явний варіант
#
# Синтезує поодиноке натискання миші: ліва кнопка.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один
    # разів MouseButton down/up. Пауза між подвійними кліками не додається.

    # Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.
    Dim x = 120
    Dim y = 140
    UO.LClick(x, y)
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Синтезує поодиноке натискання миші: ліва кнопка.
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
    UO.LClick(x, y)
End Sub
```

**Пояснення параметрів і виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

---

[ru](API-UO-LClick) · [en](API-UO-LClick-en) · [uk](API-UO-LClick-uk) · [de](API-UO-LClick-de) · [fr](API-UO-LClick-fr) · [it](API-UO-LClick-it) · [es](API-UO-LClick-es) · [zh-tw](API-UO-LClick-zh-tw) · [ja](API-UO-LClick-ja) · [ko](API-UO-LClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
