# UO.LastObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає serial останнього використаного об'єкта.

## Точний синтаксис

```text
UO.LastObject() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не graphic/type; ненульовий ID може вже бути відсутнім у світі.

## Поведінка

- Джерело поля: _world.LastObject. Команда не вибирає, не використовує та не атакує об'єкт.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає serial останнього використаного об'єкта.

Джерело поля: _world.LastObject. Команда не вибирає, не використовує та не атакує об'єкт.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GetLastObject

Джерело поля: _world.LastObject. Команда не вибирає, не використовує та не атакує об'єкт.

Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не graphic/type; ненульовий ID може вже бути відсутнім у світі.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GetLastObject`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає serial останнього використаного об'єкта.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Читає serial останнього використаного об'єкта.

    # Читає serial останнього використаного об'єкта.
    Dim id = UO.LastObject()
    UO.Print(Hex(id))
End Sub
```

**Пояснення параметрів і виконання:**

- Читає serial останнього використаного об'єкта.

### Явний варіант

```vb
# Явний варіант
#
# Читає serial останнього використаного об'єкта.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Джерело поля: _world.LastObject. Команда не вибирає, не використовує та не атакує об'єкт.

    # Джерело поля: _world.LastObject. Команда не вибирає, не використовує та не атакує об'єкт.
    Dim id = UO.LastObject()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Джерело поля: _world.LastObject. Команда не вибирає, не використовує та не атакує об'єкт.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає serial останнього використаного об'єкта.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.LastObject()
    UO.Wait(500)
    Dim after = UO.LastObject()
    UO.Print(before = after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-LastObject) · [en](API-UO-LastObject-en) · [uk](API-UO-LastObject-uk) · [de](API-UO-LastObject-de) · [fr](API-UO-LastObject-fr) · [it](API-UO-LastObject-it) · [es](API-UO-LastObject-es) · [zh-tw](API-UO-LastObject-zh-tw) · [ja](API-UO-LastObject-ja) · [ko](API-UO-LastObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
