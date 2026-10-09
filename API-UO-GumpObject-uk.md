# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Вибір існуючого серверного gump для подальших звернень.

## Точний синтаксис

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## Параметри

- `id` — Integer: спочатку зіставляється LocalSerial або ServerSerial, потім нульовий індекс у поточному списку gumps. Це не кнопки ID.
- `gumpId` — Integer: спочатку зіставляється LocalSerial або ServerSerial, потім нульовий індекс у поточному списку gumps. Це не кнопки ID.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.SelectGump зберігає _selectedServerGump. Якщо serial не збігся, приймає індекс 0..count-1. Не знайдено - вибраний gump стає null і виводиться повідомлення.
- Gump не відкривається і відповідь серверу не надсилається. Індекси змінюються під час відкриття/закриття вікон; для stable вибору використовуйте актуальний serial/id.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Вибір існуючого серверного gump для подальших звернень.

Bridge.SelectGump зберігає _selectedServerGump. Якщо serial не збігся, приймає індекс 0..count-1. Не знайдено - вибраний gump стає null і виводиться повідомлення.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump зберігає _selectedServerGump. Якщо serial не збігся, приймає індекс 0..count-1. Не знайдено - вибраний gump стає null і виводиться повідомлення.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SelectGump`.

Gump не відкривається і відповідь серверу не надсилається. Індекси змінюються під час відкриття/закриття вікон; для stable вибору використовуйте актуальний serial/id.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Вибір існуючого серверного gump для подальших звернень.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Вибір існуючого серверного gump для подальших звернень.

    # Вибір існуючого серверного gump для подальших звернень.
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Вибір існуючого серверного gump для подальших звернень.

### Явний варіант

```vb
# Явний варіант
#
# Вибір існуючого серверного gump для подальших звернень.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge.SelectGump зберігає _selectedServerGump. Якщо serial не збігся, приймає індекс
    # 0..count-1. Не знайдено - вибраний gump стає null і виводиться повідомлення.

    # Bridge.SelectGump зберігає _selectedServerGump. Якщо serial не збігся, приймає індекс 0..count-1. Не знайдено - вибраний gump стає null і виводиться повідомлення.
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge.SelectGump зберігає _selectedServerGump. Якщо serial не збігся, приймає індекс 0..count-1. Не знайдено - вибраний gump стає null і виводиться повідомлення.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Вибір існуючого серверного gump для подальших звернень.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Gump не відкривається і відповідь серверу не надсилається. Індекси змінюються при відкритті/закритті
    # вікон; для stable вибору використовуйте актуальний serial/id.

    # Gump не відкривається і відповідь серверу не надсилається. Індекси змінюються під час відкриття/закриття вікон; для stable вибору використовуйте актуальний serial/id.
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Gump не відкривається і відповідь серверу не надсилається. Індекси змінюються під час відкриття/закриття вікон; для stable вибору використовуйте актуальний serial/id.

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
