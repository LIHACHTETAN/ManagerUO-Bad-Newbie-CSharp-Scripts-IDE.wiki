# UO.LastAttack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає serial останньої мети атаки.

## Точний синтаксис

```text
UO.LastAttack() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не graphic/type; ненульовий ID може вже бути відсутнім у світі.

## Поведінка

- Джерело поля: bridge.LastAttack. Команда не вибирає, не використовує та не атакує об'єкт.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає serial останньої мети атаки.

Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не graphic/type; ненульовий ID може вже бути відсутнім у світі.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає serial останньої мети атаки.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Читає serial останньої мети атаки.

    # Читає serial останньої мети атаки.
    Dim id = UO.LastAttack()
    UO.Print(Hex(id))
End Sub
```

**Пояснення параметрів і виконання:**

- Читає serial останньої мети атаки.

### Явний варіант

```vb
# Явний варіант
#
# Читає serial останньої мети атаки.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Джерело поля: bridge.LastAttack. Команда не вибирає, не використовує та не атакує об'єкт.

    # Джерело поля: bridge.LastAttack. Команда не вибирає, не використовує та не атакує об'єкт.
    Dim id = UO.LastAttack()
    If id <> 0 And UO.Exists(id) Then
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Джерело поля: bridge.LastAttack. Команда не вибирає, не використовує та не атакує об'єкт.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає serial останньої мети атаки.
#
# Integer - збережений serial; 0 означає, що serial не встановлено. Це не Boolean і не
# graphic/type; ненульовий ID може вже бути відсутнім у світі.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.LastAttack()
    UO.Wait(500)
    Dim after = UO.LastAttack()
    UO.Print(before = after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-LastAttack) · [en](API-UO-LastAttack-en) · [uk](API-UO-LastAttack-uk) · [de](API-UO-LastAttack-de) · [fr](API-UO-LastAttack-fr) · [it](API-UO-LastAttack-it) · [es](API-UO-LastAttack-es) · [zh-tw](API-UO-LastAttack-zh-tw) · [ja](API-UO-LastAttack-ja) · [ko](API-UO-LastAttack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
