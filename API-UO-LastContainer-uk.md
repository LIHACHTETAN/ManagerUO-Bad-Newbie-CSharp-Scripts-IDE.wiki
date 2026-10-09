# UO.LastContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає serial останнього контейнера.

## Точний синтаксис

```text
UO.LastContainer() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не graphic/type; ненульовий ID може вже бути відсутнім у світі.

## Поведінка

- Джерело поля: _world.LastContainer. Команда не вибирає, не використовує та не атакує об'єкт.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає serial останнього контейнера.

Джерело поля: _world.LastContainer. Команда не вибирає, не використовує та не атакує об'єкт.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetLastContainer

Джерело поля: _world.LastContainer. Команда не вибирає, не використовує та не атакує об'єкт.

Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не graphic/type; ненульовий ID може вже бути відсутнім у світі.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLastContainer`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає serial останнього контейнера.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Читає serial останнього контейнера.

    # Читає serial останнього контейнера.
    Dim id = UO.LastContainer()
    UO.Print(Hex(id))
End Sub
```

**Пояснення параметрів і виконання:**

- Читає serial останнього контейнера.

### Явний варіант

```vb
# Явний варіант
#
# Читає serial останнього контейнера.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Джерело поля: _world.LastContainer. Команда не вибирає, не використовує та не атакує об'єкт.

    # Джерело поля: _world.LastContainer. Команда не вибирає, не використовує та не атакує об'єкт.
    Dim id = UO.LastContainer()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Джерело поля: _world.LastContainer. Команда не вибирає, не використовує та не атакує об'єкт.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає serial останнього контейнера.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.LastContainer()
    UO.Wait(500)
    Dim after = UO.LastContainer()
    UO.Print(before = after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-LastContainer) · [en](API-UO-LastContainer-en) · [uk](API-UO-LastContainer-uk) · [de](API-UO-LastContainer-de) · [fr](API-UO-LastContainer-fr) · [it](API-UO-LastContainer-it) · [es](API-UO-LastContainer-es) · [zh-tw](API-UO-LastContainer-zh-tw) · [ja](API-UO-LastContainer-ja) · [ko](API-UO-LastContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
