# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.

## Точный синтаксис

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## Параметры

- `ID` — числовой ID gump, который возвращает `UO.GetGumpInfo`.

## Возвращает

`Unit`. Добавление ID не закрывает окно и не подтверждает его обработку сервером.

## Поведение

- Список хранится в состоянии текущего BASIC runtime. Если ID текущего gump совпадает, последующий `UO.GetGumpInfo(index)` возвращает пустой массив. Команда не закрывает gump и не изменяет список видимых окон. `UO.ClearGumpsIgnore()` очищает исключения и по ID, и по serial.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`. Читается или изменяется состояние `IgnoredGumpIds`. Список хранится в состоянии текущего BASIC runtime. Если ID текущего gump совпадает, последующий `UO.GetGumpInfo(index)` возвращает пустой массив. Команда не закрывает gump и не изменяет список видимых окон. `UO.ClearGumpsIgnore()` очищает исключения и по ID, и по serial.

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Итог внешней команды: `Unit`. Добавление ID не закрывает окно и не подтверждает его обработку сервером.


## Примеры

### Исключить gump с ID 123 из результата UO.GetGumpInfo.

```vb
# Исключить gump с ID 123 из результата UO.GetGumpInfo.
#
# Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.
#
# `Unit`. Добавление ID не закрывает окно и не подтверждает его обработку сервером.

SUB Main()
    # Исключить gump с ID 123 из результата UO.GetGumpInfo.

    # Исключить gump с ID 123 из результата UO.GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
END SUB
```

**Разбор параметров и выполнения:**

- Исключить gump с ID 123 из результата UO.GetGumpInfo.

### Хранить ID в переменной, прежде чем добавить исключение.

```vb
# Хранить ID в переменной, прежде чем добавить исключение.
#
# Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.
#
# `Unit`. Добавление ID не закрывает окно и не подтверждает его обработку сервером.

SUB Main()
    # Хранить ID в переменной, прежде чем добавить исключение.

    # Хранить ID в переменной, прежде чем добавить исключение.
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**Разбор параметров и выполнения:**

- Хранить ID в переменной, прежде чем добавить исключение.

### Добавить несколько ID; каждое исключение действует на GetGumpInfo.

```vb
# Добавить несколько ID; каждое исключение действует на GetGumpInfo.
#
# Добавляет числовой ID gump в локальный список исключений, используемый `UO.GetGumpInfo`.
#
# `Unit`. Добавление ID не закрывает окно и не подтверждает его обработку сервером.

SUB Main()
    # Добавить несколько ID; каждое исключение действует на GetGumpInfo.

    # Добавить несколько ID; каждое исключение действует на GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**Разбор параметров и выполнения:**

- Добавить несколько ID; каждое исключение действует на GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
