# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`.

## Точный синтаксис

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## Параметры

- `Serial` — числовой serial gump, который возвращает `UO.GetGumpInfo`.

## Возвращает

`Unit`. Добавление serial не закрывает окно и не подтверждает его обработку сервером.

## Поведение

- Список хранится в состоянии текущего BASIC runtime. Если serial текущего gump совпадает, последующий `UO.GetGumpInfo(index)` возвращает пустой массив. Команда не закрывает gump и не изменяет список видимых окон. `UO.ClearGumpsIgnore()` очищает исключения и по serial, и по ID.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`. Читается или изменяется состояние `IgnoredGumpSerials`. Список хранится в состоянии текущего BASIC runtime. Если serial текущего gump совпадает, последующий `UO.GetGumpInfo(index)` возвращает пустой массив. Команда не закрывает gump и не изменяет список видимых окон. `UO.ClearGumpsIgnore()` очищает исключения и по serial, и по ID.

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Итог внешней команды: `Unit`. Добавление serial не закрывает окно и не подтверждает его обработку сервером.


## Примеры

### Исключить gump с serial 1073741824 из результата UO.GetGumpInfo.

```vb
# Исключить gump с serial 1073741824 из результата UO.GetGumpInfo.
#
# Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`.
#
# `Unit`. Добавление serial не закрывает окно и не подтверждает его обработку сервером.

SUB Main()
    # Исключить gump с serial 1073741824 из результата UO.GetGumpInfo.

    # Исключить gump с serial 1073741824 из результата UO.GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**Разбор параметров и выполнения:**

- Исключить gump с serial 1073741824 из результата UO.GetGumpInfo.

### Передать serial из переменной.

```vb
# Передать serial из переменной.
#
# Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`.
#
# `Unit`. Добавление serial не закрывает окно и не подтверждает его обработку сервером.

SUB Main()
    # Передать serial из переменной.

    # Передать serial из переменной.
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**Разбор параметров и выполнения:**

- Передать serial из переменной.

### Исключить два serial gump из выдачи GetGumpInfo.

```vb
# Исключить два serial gump из выдачи GetGumpInfo.
#
# Добавляет serial gump в локальный список исключений, используемый `UO.GetGumpInfo`.
#
# `Unit`. Добавление serial не закрывает окно и не подтверждает его обработку сервером.

SUB Main()
    # Исключить два serial gump из выдачи GetGumpInfo.

    # Исключить два serial gump из выдачи GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**Разбор параметров и выполнения:**

- Исключить два serial gump из выдачи GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
