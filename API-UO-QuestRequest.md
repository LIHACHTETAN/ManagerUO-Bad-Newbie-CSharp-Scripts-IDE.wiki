# UO.QuestRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает серверное меню заданий.

## Точный синтаксис

```text
UO.QuestRequest() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- QuestRequest передаёт GameActions.RequestQuestMenu(_world) на игровой поток. Команда не читает и не создаёт задания.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Запрашивает серверное меню заданий.

QuestRequest передаёт GameActions.RequestQuestMenu(_world) на игровой поток. Команда не читает и не создаёт задания.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. QuestRequest

QuestRequest передаёт GameActions.RequestQuestMenu(_world) на игровой поток. Команда не читает и не создаёт задания.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `QuestRequest`.

В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает серверное меню заданий.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает серверное меню заданий.

    # Запрашивает серверное меню заданий.
    UO.QuestRequest()
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает серверное меню заданий.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает серверное меню заданий.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # QuestRequest передаёт GameActions.RequestQuestMenu(_world) на игровой поток. Команда не читает
    # и не создаёт задания.

    # QuestRequest передаёт GameActions.RequestQuestMenu(_world) на игровой поток. Команда не читает и не создаёт задания.
    If UO.IsOnline() Then
        UO.QuestRequest()
    End If
End Sub
```

**Разбор параметров и выполнения:**

- QuestRequest передаёт GameActions.RequestQuestMenu(_world) на игровой поток. Команда не читает и не создаёт задания.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает серверное меню заданий.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса
    # сервером.

    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
    UO.QuestRequest()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Разбор параметров и выполнения:**

- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

---

[ru](API-UO-QuestRequest) · [en](API-UO-QuestRequest-en) · [uk](API-UO-QuestRequest-uk) · [de](API-UO-QuestRequest-de) · [fr](API-UO-QuestRequest-fr) · [it](API-UO-QuestRequest-it) · [es](API-UO-QuestRequest-es) · [zh-tw](API-UO-QuestRequest-zh-tw) · [ja](API-UO-QuestRequest-ja) · [ko](API-UO-QuestRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
