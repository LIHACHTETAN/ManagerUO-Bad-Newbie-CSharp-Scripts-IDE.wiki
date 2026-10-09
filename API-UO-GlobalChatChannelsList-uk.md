# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).

## Точний синтаксис

```text
UO.GlobalChatChannelsList() -> Any
```

## Параметри

Параметрів немає.

## Повертає

Array - рядок імен каналів, відсортований на ім'я. Порожня локальна таблиця дає порожній масив.

## Поведінка

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).

Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.

Array - рядок імен каналів, відсортований на ім'я. Порожня локальна таблиця дає порожній масив.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GlobalChatChannels`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array - рядок імен каналів, відсортований на ім'я. Порожня локальна таблиця дає порожній
# масив.

Sub Main()
    # Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).

    # Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).

### Явний варіант

```vb
# Явний варіант
#
# Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array - рядок імен каналів, відсортований на ім'я. Порожня локальна таблиця дає порожній
# масив.

Sub Main()
    # Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та
    # може бути неповним до серверного оновлення.

    # Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array - рядок імен каналів, відсортований на ім'я. Порожня локальна таблиця дає порожній
# масив.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
