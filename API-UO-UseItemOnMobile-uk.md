# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Готує мету персонажа та використовує предмет.

## Точний синтаксис

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## Параметри

- `ItemSerial` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `TargetSerial` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteClientApiCompatibility спочатку викликає bridge.WaitTargetObject(TargetSerial), потім bridge.UseObject(ItemSerial). Аргументи не переставляються. Ці прямі виклики bridge не оновлюють runtime TicksTarget/TicksUse.
- Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість дії.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Готує мету персонажа та використовує предмет.

ExecuteClientApiCompatibility спочатку викликає bridge.WaitTargetObject(TargetSerial), потім bridge.UseObject(ItemSerial). Аргументи не переставляються. Ці прямі виклики bridge не оновлюють runtime TicksTarget/TicksUse.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility спочатку викликає bridge.WaitTargetObject(TargetSerial), потім bridge.UseObject(ItemSerial). Аргументи не переставляються. Ці прямі виклики bridge не оновлюють runtime TicksTarget/TicksUse.

Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість дії.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `WaitTargetObject`.

#### 3. UseObject

Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість дії.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseObject`.

Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість дії.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Готує мету персонажа та використовує предмет.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Готує мету персонажа та використовує предмет.

    # Готує мету персонажа та використовує предмет.
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**Пояснення параметрів і виконання:**

- Готує мету персонажа та використовує предмет.

### Явний варіант

```vb
# Явний варіант
#
# Готує мету персонажа та використовує предмет.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteClientApiCompatibility спочатку викликає bridge.WaitTargetObject(TargetSerial), потім
    # bridge.UseObject(ItemSerial). Аргументи не переставляються. Ці прямі bridge-дзвінки не
    # оновлюють runtime TicksTarget/TicksUse.

    # ExecuteClientApiCompatibility спочатку викликає bridge.WaitTargetObject(TargetSerial), потім bridge.UseObject(ItemSerial). Аргументи не переставляються. Ці прямі виклики bridge не оновлюють runtime TicksTarget/TicksUse.
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteClientApiCompatibility спочатку викликає bridge.WaitTargetObject(TargetSerial), потім bridge.UseObject(ItemSerial). Аргументи не переставляються. Ці прямі виклики bridge не оновлюють runtime TicksTarget/TicksUse.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Готує мету персонажа та використовує предмет.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання
    # запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість
    # дії.

    # Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість дії.
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість дії.

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
