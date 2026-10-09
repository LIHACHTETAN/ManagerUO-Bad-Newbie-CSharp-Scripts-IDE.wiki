# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает настроенный адрес сервера из глобальных настроек клиента.

## Точный синтаксис

```text
UO.GameServerIPString() -> Any
```

## Параметры

Параметров нет.

## Возвращает

String — Settings.GlobalSettings.IP либо пустая строка, если значение отсутствует.

## Поведение

- GameServerAddress в текущем bridge читает глобальную настройку IP. Это не DNS/сетевой запрос и не проверка адреса фактического peer; менеджерская сессия может иметь собственные параметры соединения.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает настроенный адрес сервера из глобальных настроек клиента. GameServerAddress в текущем bridge читает глобальную настройку IP. Это не DNS/сетевой запрос и не проверка адреса фактического peer; менеджерская сессия может иметь собственные параметры соединения.

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Итог внешней команды: String — Settings.GlobalSettings.IP либо пустая строка, если значение отсутствует.


## Примеры

### Прочитать адрес

```vb
# Прочитать адрес
#
# Читает настроенный адрес сервера из глобальных настроек клиента.
#
# String — Settings.GlobalSettings.IP либо пустая строка, если значение отсутствует.

SUB Main()
    # Возвращается текущая глобальная настройка IP.

    # Возвращается текущая глобальная настройка IP.
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**Разбор параметров и выполнения:**

- Возвращается текущая глобальная настройка IP.

### Проверить пустой адрес

```vb
# Проверить пустой адрес
#
# Читает настроенный адрес сервера из глобальных настроек клиента.
#
# String — Settings.GlobalSettings.IP либо пустая строка, если значение отсутствует.

SUB Main()
    # Пустое значение означает отсутствие настройки, а не измеренный сетевой отказ.

    # Пустое значение означает отсутствие настройки, а не измеренный сетевой отказ.
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Пустое значение означает отсутствие настройки, а не измеренный сетевой отказ.

### Сохранить снимок

```vb
# Сохранить снимок
#
# Читает настроенный адрес сервера из глобальных настроек клиента.
#
# String — Settings.GlobalSettings.IP либо пустая строка, если значение отсутствует.

SUB Main()
    # Переменная сохраняет строку, полученную первым вызовом.

    # Переменная сохраняет строку, полученную первым вызовом.
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**Разбор параметров и выполнения:**

- Переменная сохраняет строку, полученную первым вызовом.

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
