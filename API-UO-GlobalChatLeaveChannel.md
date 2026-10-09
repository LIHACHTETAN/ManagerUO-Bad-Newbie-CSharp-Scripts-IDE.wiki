# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает выход из канала глобального чата.

## Точный синтаксис

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- GlobalChatLeave отправляет Send_ChatLeaveChannelCommand. Локальное имя канала изменится после обработки данных чата.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Запрашивает выход из канала глобального чата.

GlobalChatLeave отправляет Send_ChatLeaveChannelCommand. Локальное имя канала изменится после обработки данных чата.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave отправляет Send_ChatLeaveChannelCommand. Локальное имя канала изменится после обработки данных чата.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GlobalChatLeave`.

В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает выход из канала глобального чата.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает выход из канала глобального чата.

    # Запрашивает выход из канала глобального чата.
    UO.GlobalChatLeaveChannel()
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает выход из канала глобального чата.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает выход из канала глобального чата.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # GlobalChatLeave отправляет Send_ChatLeaveChannelCommand. Локальное имя канала изменится после
    # обработки данных чата.

    # GlobalChatLeave отправляет Send_ChatLeaveChannelCommand. Локальное имя канала изменится после обработки данных чата.
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**Разбор параметров и выполнения:**

- GlobalChatLeave отправляет Send_ChatLeaveChannelCommand. Локальное имя канала изменится после обработки данных чата.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает выход из канала глобального чата.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса
    # сервером.

    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**Разбор параметров и выполнения:**

- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
