# UO.ProfileShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає ім'я шарда.

## Точний синтаксис

```text
UO.ProfileShardName() -> Any
```

## Параметри

Параметрів немає.

## Повертає

String - текст поля bridge.ShardName; без доступних даних можливий порожній рядок. Це не ознака підключення і не цифровий ID.

## Поведінка

- ExecuteClientApiCompatibility повертає bridge.ShardName без зміни вибору профілю або сервера.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає ім'я шарда.

String - текст поля bridge.ShardName; без доступних даних можливий порожній рядок. Це не ознака підключення і не цифровий ID.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає ім'я шарда.
#
# String - текст поля bridge.ShardName; без доступних даних можливий порожній рядок. Це не
# ознака підключення та не числовий ID.

Sub Main()
    # Читає ім'я шарда.

    # Читає ім'я шарда.
    Dim value = UO.ProfileShardName()
    UO.Print(value)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає ім'я шарда.

### Явний варіант

```vb
# Явний варіант
#
# Читає ім'я шарда.
#
# String - текст поля bridge.ShardName; без доступних даних можливий порожній рядок. Це не
# ознака підключення та не числовий ID.

Sub Main()
    # ExecuteClientApiCompatibility повертає bridge.ShardName без зміни вибору профілю або
    # сервера.

    # ExecuteClientApiCompatibility повертає bridge.ShardName без зміни вибору профілю або сервера.
    Dim value = UO.ProfileShardName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteClientApiCompatibility повертає bridge.ShardName без зміни вибору профілю або сервера.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає ім'я шарда.
#
# String - текст поля bridge.ShardName; без доступних даних можливий порожній рядок. Це не
# ознака підключення та не числовий ID.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.ProfileShardName()
    UO.Wait(500)
    Dim after = UO.ProfileShardName()
    UO.Print(before = after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-ProfileShardName) · [en](API-UO-ProfileShardName-en) · [uk](API-UO-ProfileShardName-uk) · [de](API-UO-ProfileShardName-de) · [fr](API-UO-ProfileShardName-fr) · [it](API-UO-ProfileShardName-it) · [es](API-UO-ProfileShardName-es) · [zh-tw](API-UO-ProfileShardName-zh-tw) · [ja](API-UO-ProfileShardName-ja) · [ko](API-UO-ProfileShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
