# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает флаг автоматического переподключения текущей менеджерской сессии или глобального клиента.

## Точный синтаксис

```text
UO.GetARStatus() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Integer 1 — автоматический reconnect включён; 0 — выключен.

## Поведение

- SessionControl.AutoReconnect имеет приоритет. При отсутствии SessionControl используется Settings.GlobalSettings.Reconnect. Это настройка, а не состояние текущего соединения или число попыток.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает флаг автоматического переподключения текущей менеджерской сессии или глобального клиента. В этой стадии вызываются `GetAutoReconnect`. SessionControl.AutoReconnect имеет приоритет. При отсутствии SessionControl используется Settings.GlobalSettings.Reconnect. Это настройка, а не состояние текущего соединения или число попыток.

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

Метод `GetAutoReconnect` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetAutoReconnect`.

Итог внешней команды: Integer 1 — автоматический reconnect включён; 0 — выключен.


## Примеры

### Прочитать настройку

```vb
# Прочитать настройку
#
# Читает флаг автоматического переподключения текущей менеджерской сессии или глобального
# клиента.
#
# Integer 1 — автоматический reconnect включён; 0 — выключен.

SUB Main()
    # Чтение не выполняет подключение.

    # Чтение не выполняет подключение.
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**Разбор параметров и выполнения:**

- Чтение не выполняет подключение.

### Сопоставить с соединением

```vb
# Сопоставить с соединением
#
# Читает флаг автоматического переподключения текущей менеджерской сессии или глобального
# клиента.
#
# Integer 1 — автоматический reconnect включён; 0 — выключен.

SUB Main()
    # Настройка AR и фактическое соединение — два отдельных значения.

    # Настройка AR и фактическое соединение — два отдельных значения.
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**Разбор параметров и выполнения:**

- Настройка AR и фактическое соединение — два отдельных значения.

### Подключение вручную при выключенном AR

```vb
# Подключение вручную при выключенном AR
#
# Читает флаг автоматического переподключения текущей менеджерской сессии или глобального
# клиента.
#
# Integer 1 — автоматический reconnect включён; 0 — выключен.

SUB Main()
    # Connect вручную допускается при выключенном автоматическом reconnect.

    # Connect вручную допускается при выключенном автоматическом reconnect.
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Connect вручную допускается при выключенном автоматическом reconnect.

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
