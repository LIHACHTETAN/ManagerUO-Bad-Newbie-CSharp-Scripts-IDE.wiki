# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает ChatManager.CurrentChannelName.

## Точный синтаксис

```text
UO.GlobalChatActiveChannel() -> Any
```

## Параметры

Параметров нет.

## Возвращает

String — CurrentChannelName либо пустая строка, если канал не выбран.

## Поведение

- Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в канал сам не выполняется.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Читает ChatManager.CurrentChannelName.

Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в канал сам не выполняется.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в канал сам не выполняется.

String — CurrentChannelName либо пустая строка, если канал не выбран.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GlobalChatActiveChannel`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает ChatManager.CurrentChannelName.
#
# String — CurrentChannelName либо пустая строка, если канал не выбран.

Sub Main()
    # Читает ChatManager.CurrentChannelName.

    # Читает ChatManager.CurrentChannelName.
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Разбор параметров и выполнения:**

- Читает ChatManager.CurrentChannelName.

### Явный вариант

```vb
# Явный вариант
#
# Читает ChatManager.CurrentChannelName.
#
# String — CurrentChannelName либо пустая строка, если канал не выбран.

Sub Main()
    # Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в
    # канал сам не выполняется.

    # Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в канал сам не выполняется.
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Читает ChatManager.CurrentChannelName. Пустая строка — отсутствие имени, не код ошибки; вход в канал сам не выполняется.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает ChatManager.CurrentChannelName.
#
# String — CurrentChannelName либо пустая строка, если канал не выбран.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
