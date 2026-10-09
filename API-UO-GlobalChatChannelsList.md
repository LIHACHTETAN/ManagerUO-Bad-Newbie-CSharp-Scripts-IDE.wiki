# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).

## Точный синтаксис

```text
UO.GlobalChatChannelsList() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Array строк имён каналов, отсортированный по имени. Пустая локальная таблица даёт пустой массив.

## Поведение

- Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и может быть неполным до серверного обновления.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).

Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и может быть неполным до серверного обновления.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и может быть неполным до серверного обновления.

Array строк имён каналов, отсортированный по имени. Пустая локальная таблица даёт пустой массив.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GlobalChatChannels`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array строк имён каналов, отсортированный по имени. Пустая локальная таблица даёт пустой
# массив.

Sub Main()
    # Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).

    # Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**Разбор параметров и выполнения:**

- Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).

### Явный вариант

```vb
# Явный вариант
#
# Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array строк имён каналов, отсортированный по имени. Пустая локальная таблица даёт пустой
# массив.

Sub Main()
    # Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и
    # может быть неполным до серверного обновления.

    # Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и может быть неполным до серверного обновления.
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name). Список известен клиенту и может быть неполным до серверного обновления.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Bridge возвращает ChatManager.Channels.Keys.OrderBy(name => name).
#
# Array строк имён каналов, отсортированный по имени. Пустая локальная таблица даёт пустой
# массив.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
