# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает настройку паузы скриптов при отключении менеджера.

## Точный синтаксис

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer 1 — PauseScriptsOnDisconnect включён; 0 — выключен.

## Поведение

- Читает флаг менеджера, не текущую паузу отдельного скрипта. Сам вызов не ставит и не снимает паузу.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает настройку паузы скриптов при отключении менеджера. В этой стадии вызываются `GetPauseScriptOnDisconnectStatus`. Читает флаг менеджера, не текущую паузу отдельного скрипта. Сам вызов не ставит и не снимает паузу.

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

Метод `GetPauseScriptOnDisconnectStatus` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetPauseScriptOnDisconnectStatus`.

Итог внешней команды: Integer 1 — PauseScriptsOnDisconnect включён; 0 — выключен.


## Примеры

### Прочитать настройку

```vb
# Прочитать настройку
#
# Читает настройку паузы скриптов при отключении менеджера.
#
# Integer 1 — PauseScriptsOnDisconnect включён; 0 — выключен.

SUB Main()
    # Значение описывает настройку менеджера.

    # Значение описывает настройку менеджера.
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**Разбор параметров и выполнения:**

- Значение описывает настройку менеджера.

### Отдельно проверить соединение

```vb
# Отдельно проверить соединение
#
# Читает настройку паузы скриптов при отключении менеджера.
#
# Integer 1 — PauseScriptsOnDisconnect включён; 0 — выключен.

SUB Main()
    # Флаг настройки и соединение читаются независимо.

    # Флаг настройки и соединение читаются независимо.
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**Разбор параметров и выполнения:**

- Флаг настройки и соединение читаются независимо.

### Сохранить значение

```vb
# Сохранить значение
#
# Читает настройку паузы скриптов при отключении менеджера.
#
# Integer 1 — PauseScriptsOnDisconnect включён; 0 — выключен.

SUB Main()
    # Переменная содержит снимок настройки на момент чтения.

    # Переменная содержит снимок настройки на момент чтения.
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**Разбор параметров и выполнения:**

- Переменная содержит снимок настройки на момент чтения.

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
