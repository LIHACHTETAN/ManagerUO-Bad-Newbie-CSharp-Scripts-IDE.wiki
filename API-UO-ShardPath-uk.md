# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає шлях поточного профілю.

## Точний синтаксис

```text
UO.ShardPath() -> Any
```

## Параметри

Параметрів немає.

## Повертає

String - текст поля bridge.CurrentProfilePath; без доступних даних можливий порожній рядок. Це не ознака підключення і не цифровий ID.

## Поведінка

- ExecuteClientApiCompatibility повертає bridge.CurrentProfilePath без зміни вибору профілю або сервера.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає шлях поточного профілю.

String - текст поля bridge.CurrentProfilePath; без доступних даних можливий порожній рядок. Це не ознака підключення і не цифровий ID.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає шлях поточного профілю.
#
# String - текст поля bridge.CurrentProfilePath; без доступних даних можливий порожній рядок.
# Це не ознака підключення і не цифровий ID.

Sub Main()
    # Читає шлях поточного профілю.

    # Читає шлях поточного профілю.
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає шлях поточного профілю.

### Явний варіант

```vb
# Явний варіант
#
# Читає шлях поточного профілю.
#
# String - текст поля bridge.CurrentProfilePath; без доступних даних можливий порожній рядок.
# Це не ознака підключення і не цифровий ID.

Sub Main()
    # ExecuteClientApiCompatibility повертає bridge.CurrentProfilePath без зміни вибору
    # профілю або сервер.

    # ExecuteClientApiCompatibility повертає bridge.CurrentProfilePath без зміни вибору профілю або сервера.
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteClientApiCompatibility повертає bridge.CurrentProfilePath без зміни вибору профілю або сервера.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає шлях поточного профілю.
#
# String - текст поля bridge.CurrentProfilePath; без доступних даних можливий порожній рядок.
# Це не ознака підключення і не цифровий ID.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
