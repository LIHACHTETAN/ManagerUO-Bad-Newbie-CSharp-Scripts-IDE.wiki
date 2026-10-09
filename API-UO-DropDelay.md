# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает или меняет задержку GrabDelay runtime, используемую переносами предметов.

## Точный синтаксис

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## Параметры

- `value` — Необязательная задержка в миллисекундах; bridge ограничивает до 50..10000.

## Возвращает

Без аргумента Integer с текущей GrabDelay. Форма записи возвращает Unit, хотя метаданные обеих форм содержат Any.

## Поведение

- SetDropDelay и GetDropDelay используют State.GrabDelay. Настройка задаёт клиентскую задержку переносов, а не подтверждение их завершения сервером.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает или меняет задержку GrabDelay runtime, используемую переносами предметов. В этой стадии вызываются `SetDropDelay`, `GetDropDelay`. SetDropDelay и GetDropDelay используют State.GrabDelay. Настройка задаёт клиентскую задержку переносов, а не подтверждение их завершения сервером.

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

Метод `SetDropDelay` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Читается или изменяется состояние `GrabDelay`.

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetDropDelay`.

#### 3. GetDropDelay

Метод `GetDropDelay` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. Читается или изменяется состояние `GrabDelay`.

```csharp
public int GetDropDelay() => State.GrabDelay;
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetDropDelay`.

Итог внешней команды: Без аргумента Integer с текущей GrabDelay. Форма записи возвращает Unit, хотя метаданные обеих форм содержат Any.


## Примеры

### Прочитать задержку

```vb
# Прочитать задержку
#
# Читает или меняет задержку GrabDelay runtime, используемую переносами предметов.
#
# Без аргумента Integer с текущей GrabDelay. Форма записи возвращает Unit, хотя метаданные обеих
# форм содержат Any.

SUB Main()
    # Чтение возвращает миллисекунды.

    # Чтение возвращает миллисекунды.
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**Разбор параметров и выполнения:**

- Чтение возвращает миллисекунды.

### Установить задержку

```vb
# Установить задержку
#
# Читает или меняет задержку GrabDelay runtime, используемую переносами предметов.
#
# Без аргумента Integer с текущей GrabDelay. Форма записи возвращает Unit, хотя метаданные обеих
# форм содержат Any.

SUB Main()
    # Запись устанавливает 250 мс.

    # Запись устанавливает 250 мс.
    UO.DropDelay(250)
END SUB
```

**Разбор параметров и выполнения:**

- Запись устанавливает 250 мс.

### Граница снизу

```vb
# Граница снизу
#
# Читает или меняет задержку GrabDelay runtime, используемую переносами предметов.
#
# Без аргумента Integer с текущей GrabDelay. Форма записи возвращает Unit, хотя метаданные обеих
# форм содержат Any.

SUB Main()
    # Ноль ограничивается до 50 мс, после чего восстанавливается прежнее значение.

    # Ноль ограничивается до 50 мс, после чего восстанавливается прежнее значение.
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**Разбор параметров и выполнения:**

- Ноль ограничивается до 50 мс, после чего восстанавливается прежнее значение.

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
