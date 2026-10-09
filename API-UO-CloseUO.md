# UO.CloseUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает выход текущего приложения клиента через Client.Game.Exit.

## Точный синтаксис

```text
UO.CloseUO() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- CloseUO направляется в тот же bridge.CloseHandle. Exit выполняется на игровом потоке; если Client.Game отсутствует, действие отсутствует. Команда не является закрытием отдельного gump.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Запрашивает выход текущего приложения клиента через Client.Game.Exit. В этой стадии вызываются `CloseHandle`. CloseUO направляется в тот же bridge.CloseHandle. Exit выполняется на игровом потоке; если Client.Game отсутствует, действие отсутствует. Команда не является закрытием отдельного gump.

```csharp
case "closeuo": bridge.CloseHandle(); break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. CloseHandle

Метод `CloseHandle` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseHandle`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Завершить клиент

```vb
# Завершить клиент
#
# Запрашивает выход текущего приложения клиента через Client.Game.Exit.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Вызов запрашивает завершение приложения клиента.

    # Вызов запрашивает завершение приложения клиента.
    UO.CloseUO()
END SUB
```

**Разбор параметров и выполнения:**

- Вызов запрашивает завершение приложения клиента.

### Явное условие завершения

```vb
# Явное условие завершения
#
# Запрашивает выход текущего приложения клиента через Client.Game.Exit.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Пример показывает управляемое условие; значение 0 сохраняет клиент открытым.

    # Пример показывает управляемое условие; значение 0 сохраняет клиент открытым.
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseUO()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Пример показывает управляемое условие; значение 0 сохраняет клиент открытым.

### Процедура завершения

```vb
# Процедура завершения
#
# Запрашивает выход текущего приложения клиента через Client.Game.Exit.
#
# Unit — возвращаемого значения нет.

SUB FinishClient(enabled)
    # Выход отправляется только при ненулевом enabled.
    IF enabled THEN
        UO.CloseUO()
    END IF
END SUB

SUB Main()
    # Полностью объявленный helper допускает явное включение выхода.

    FinishClient(0)
END SUB
```

**Разбор параметров и выполнения:**

- Полностью объявленный helper допускает явное включение выхода.

---

[ru](API-UO-CloseUO) · [en](API-UO-CloseUO-en) · [uk](API-UO-CloseUO-uk) · [de](API-UO-CloseUO-de) · [fr](API-UO-CloseUO-fr) · [it](API-UO-CloseUO-it) · [es](API-UO-CloseUO-es) · [zh-tw](API-UO-CloseUO-zh-tw) · [ja](API-UO-CloseUO-ja) · [ko](API-UO-CloseUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
