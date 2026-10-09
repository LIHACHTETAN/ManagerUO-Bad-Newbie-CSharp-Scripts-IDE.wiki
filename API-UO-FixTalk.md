# UO.FixTalk

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Печатает уведомление, что устаревший патч нативного клиента FixTalk не требуется ClassicUO.

## Точный синтаксис

```text
UO.FixTalk() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Ветка ExecuteLegacyManualAlias только вызывает SystemMessage. Она не исправляет движение, речь, контейнеры или сетевой протокол.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteLegacyManualAlias

Печатает уведомление, что устаревший патч нативного клиента FixTalk не требуется ClassicUO. Ветка ExecuteLegacyManualAlias только вызывает SystemMessage. Она не исправляет движение, речь, контейнеры или сетевой протокол.

```csharp
case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Уведомление о совместимости

```vb
# Уведомление о совместимости
#
# Печатает уведомление, что устаревший патч нативного клиента FixTalk не требуется ClassicUO.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Сообщение описывает отсутствие необходимости в старом патче.

    # Сообщение описывает отсутствие необходимости в старом патче.
    UO.FixTalk()
END SUB
```

**Разбор параметров и выполнения:**

- Сообщение описывает отсутствие необходимости в старом патче.

### Вызов в процедуре

```vb
# Вызов в процедуре
#
# Печатает уведомление, что устаревший патч нативного клиента FixTalk не требуется ClassicUO.
#
# Unit — возвращаемого значения нет.

SUB CompatibilityNotice()
    # Совместимый вызов только печатает сообщение.
    UO.FixTalk()
END SUB

SUB Main()
    # Процедура совместимости не изменяет игровой мир.

    CompatibilityNotice()
END SUB
```

**Разбор параметров и выполнения:**

- Процедура совместимости не изменяет игровой мир.

### Продолжение скрипта

```vb
# Продолжение скрипта
#
# Печатает уведомление, что устаревший патч нативного клиента FixTalk не требуется ClassicUO.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # После диагностического сообщения выполнение продолжается.

    # После диагностического сообщения выполнение продолжается.
    UO.FixTalk()
    UO.Print('continued')
END SUB
```

**Разбор параметров и выполнения:**

- После диагностического сообщения выполнение продолжается.

---

[ru](API-UO-FixTalk) · [en](API-UO-FixTalk-en) · [uk](API-UO-FixTalk-uk) · [de](API-UO-FixTalk-de) · [fr](API-UO-FixTalk-fr) · [it](API-UO-FixTalk-it) · [es](API-UO-FixTalk-es) · [zh-tw](API-UO-FixTalk-zh-tw) · [ja](API-UO-FixTalk-ja) · [ko](API-UO-FixTalk-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
