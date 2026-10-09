# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає ChatManager.CurrentChannelName.

## Точний синтаксис

```text
UO.GlobalChatActiveChannel() -> Any
```

## Параметри

Параметрів немає.

## Повертає

String - CurrentChannelName або порожній рядок, якщо канал не вибраний.

## Поведінка

- Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.
- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає ChatManager.CurrentChannelName.

Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.

String - CurrentChannelName або порожній рядок, якщо канал не вибраний.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `GlobalChatActiveChannel`.

Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає ChatManager.CurrentChannelName.
#
# String - CurrentChannelName або порожній рядок, якщо канал не вибраний.

Sub Main()
    # Читає ChatManager.CurrentChannelName.

    # Читає ChatManager.CurrentChannelName.
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Пояснення параметрів і виконання:**

- Читає ChatManager.CurrentChannelName.

### Явний варіант

```vb
# Явний варіант
#
# Читає ChatManager.CurrentChannelName.
#
# String - CurrentChannelName або порожній рядок, якщо канал не вибраний.

Sub Main()
    # Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід до
    # канал сам не виконується.

    # Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає ChatManager.CurrentChannelName.
#
# String - CurrentChannelName або порожній рядок, якщо канал не вибраний.

Sub Main()
    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі
    # Читання можуть бачити різні стани.

    # Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Пояснення параметрів і виконання:**

- Читає поточний локальний стан. Пакета, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
