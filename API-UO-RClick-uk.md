# UO.RClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Синтезує одиночний натиск миші: права кнопка.

## Точний синтаксис

```text
UO.RClick(x:Integer, y:Integer) -> Unit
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

#### 1. RClick

Синтезує одиночний натиск миші: права кнопка.

Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RClick`.

#### 2. RClick

Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RClick`.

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
# Синтезує одиночний натиск миші: права кнопка.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Синтезує одиночний натиск миші: права кнопка.

    # Синтезує одиночний натиск миші: права кнопка.
    UO.RClick(100, 100)
End Sub
```

**Пояснення параметрів і виконання:**

- Синтезує одиночний натиск миші: права кнопка.

### Явний варіант

```vb
# Явний варіант
#
# Синтезує одиночний натиск миші: права кнопка.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один
    # разів MouseButton down/up. Пауза між подвійними кліками не додається.

    # Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.
    Dim x = 120
    Dim y = 140
    UO.RClick(x, y)
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Синтезує одиночний натиск миші: права кнопка.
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
    UO.RClick(x, y)
End Sub
```

**Пояснення параметрів і виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

---

[ru](API-UO-RClick) · [en](API-UO-RClick-en) · [uk](API-UO-RClick-uk) · [de](API-UO-RClick-de) · [fr](API-UO-RClick-fr) · [it](API-UO-RClick-it) · [es](API-UO-RClick-es) · [zh-tw](API-UO-RClick-zh-tw) · [ja](API-UO-RClick-ja) · [ko](API-UO-RClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
