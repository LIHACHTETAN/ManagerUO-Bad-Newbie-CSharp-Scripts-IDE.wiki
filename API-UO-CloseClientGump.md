# UO.CloseClientGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.

## Точный синтаксис

```text
UO.CloseClientGump(ID:Any) -> Unit
```

## Параметры

- `ID` — Integer/числовой ID gump, сравниваемый с ServerSerial. Это не индекс списка и не local serial.

## Возвращает

Unit — возвращаемого значения нет.

## Поведение

- Перебирает ServerGumpsUnsafe, создаёт снимок всех совпадений и вызывает Dispose. Не отправляет кнопку 0 или результат формы серверу. Если совпадений нет, ничего не меняет.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID. В этой стадии вызываются `CloseClientGump`. Перебирает ServerGumpsUnsafe, создаёт снимок всех совпадений и вызывает Dispose. Не отправляет кнопку 0 или результат формы серверу. Если совпадений нет, ничего не меняет.

```csharp
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientGump

Метод `CloseClientGump` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                gump.Dispose();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientGump`.

Итог внешней команды: Unit — возвращаемого значения нет.


## Примеры

### Закрыть первый gump по ID

```vb
# Закрыть первый gump по ID
#
# Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # GetGumpID предоставляет server ID; CloseClientGump удаляет совпавшие локальные окна.

    # GetGumpID предоставляет server ID; CloseClientGump удаляет совпавшие локальные окна.
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- GetGumpID предоставляет server ID; CloseClientGump удаляет совпавшие локальные окна.

### ID из переменной

```vb
# ID из переменной
#
# Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # Укажите ID нужного серверного gump; отсутствие совпадений допустимо.

    # Укажите ID нужного серверного gump; отсутствие совпадений допустимо.
    VAR id = 0x12345678
    UO.CloseClientGump(id)
END SUB
```

**Разбор параметров и выполнения:**

- Укажите ID нужного серверного gump; отсутствие совпадений допустимо.

### Повторное закрытие

```vb
# Повторное закрытие
#
# Удаляет локальные серверные gump, чей ServerSerial совпадает с переданным ID.
#
# Unit — возвращаемого значения нет.

SUB Main()
    # После первого Dispose второе закрытие обычно уже не находит окно.

    # После первого Dispose второе закрытие обычно уже не находит окно.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CloseClientGump(id)
        UO.CloseClientGump(id)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- После первого Dispose второе закрытие обычно уже не находит окно.

---

[ru](API-UO-CloseClientGump) · [en](API-UO-CloseClientGump-en) · [uk](API-UO-CloseClientGump-uk) · [de](API-UO-CloseClientGump-de) · [fr](API-UO-CloseClientGump-fr) · [it](API-UO-CloseClientGump-it) · [es](API-UO-CloseClientGump-es) · [zh-tw](API-UO-CloseClientGump-zh-tw) · [ja](API-UO-CloseClientGump-ja) · [ko](API-UO-CloseClientGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
