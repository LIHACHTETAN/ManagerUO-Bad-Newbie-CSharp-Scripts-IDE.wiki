# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет правило паузы скриптов при потере соединения.

## Точный синтаксис

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## Параметры

- `Value` — 0 выключает; любое ненулевое целое включает.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже запущенные скрипты не получают здесь команду PauseResumeScript.
- Меняет настройку клиента. Значение не является результатом проверки соединения и не подтверждает обработку сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Меняет правило паузы скриптов при потере соединения.

SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже запущенные скрипты не получают здесь команду PauseResumeScript.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже запущенные скрипты не получают здесь команду PauseResumeScript.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetPauseScriptOnDisconnectStatus`.

Меняет настройку клиента. Значение не является результатом проверки соединения и не подтверждает обработку сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Меняет правило паузы скриптов при потере соединения.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Меняет правило паузы скриптов при потере соединения.

    # Меняет правило паузы скриптов при потере соединения.
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**Разбор параметров и выполнения:**

- Меняет правило паузы скриптов при потере соединения.

### Явный вариант

```vb
# Явный вариант
#
# Меняет правило паузы скриптов при потере соединения.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже
    # запущенные скрипты не получают здесь команду PauseResumeScript.

    # SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже запущенные скрипты не получают здесь команду PauseResumeScript.
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**Разбор параметров и выполнения:**

- SetPauseScriptOnDisconnectStatus задаёт _manager.PauseScriptsOnDisconnect = enabled != 0. Уже запущенные скрипты не получают здесь команду PauseResumeScript.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Меняет правило паузы скриптов при потере соединения.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Меняет настройку клиента. Значение не является результатом проверки соединения и не
    # подтверждает обработку сервером.

    # Меняет настройку клиента. Значение не является результатом проверки соединения и не подтверждает обработку сервером.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode передаётся отдельным аргументом
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**Разбор параметров и выполнения:**

- Меняет настройку клиента. Значение не является результатом проверки соединения и не подтверждает обработку сервером.

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
