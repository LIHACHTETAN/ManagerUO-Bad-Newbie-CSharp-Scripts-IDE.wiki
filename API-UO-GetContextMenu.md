# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает строки пунктов текущей модели контекстного меню.

## Точный синтаксис

```text
UO.GetContextMenu() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Array строк из ServerMenus.Context.GetYokoItems(); при отсутствии модели — пустой массив.

## Поведение

- Не отправляет RequestContextMenu и не ждёт серверный ответ. Чтобы получить новое меню, сначала отдельно запросите его и дождитесь появления модели. ClearContextMenu удаляет модель после чтения.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает строки пунктов текущей модели контекстного меню. В этой стадии вызываются `GetContextMenu`. Не отправляет RequestContextMenu и не ждёт серверный ответ. Чтобы получить новое меню, сначала отдельно запросите его и дождитесь появления модели. ClearContextMenu удаляет модель после чтения.

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. StringArray

Метод `StringArray` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `StringArray`.

#### 3. StringArray

Метод `StringArray` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `StringArray`.

#### 4. GetContextMenu

Метод `GetContextMenu` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetContextMenu`.

#### 5. GetYokoItems

Метод `GetYokoItems` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; функция `GetYokoItems`.

#### 6. GetYokoItems

Метод `GetYokoItems` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; функция `GetYokoItems`.

Итог внешней команды: Array строк из ServerMenus.Context.GetYokoItems(); при отсутствии модели — пустой массив.


## Примеры

### Прочитать текущее меню

```vb
# Прочитать текущее меню
#
# Читает строки пунктов текущей модели контекстного меню.
#
# Array строк из ServerMenus.Context.GetYokoItems(); при отсутствии модели — пустой массив.

SUB Main()
    # Читается уже имеющаяся модель.

    # Читается уже имеющаяся модель.
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**Разбор параметров и выполнения:**

- Читается уже имеющаяся модель.

### Запросить и прочитать позже

```vb
# Запросить и прочитать позже
#
# Читает строки пунктов текущей модели контекстного меню.
#
# Array строк из ServerMenus.Context.GetYokoItems(); при отсутствии модели — пустой массив.

SUB Main()
    # 500 мс — пауза примера, не гарантия ответа сервера; пустой массив допустим.

    # 500 мс — пауза примера, не гарантия ответа сервера; пустой массив допустим.
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Разбор параметров и выполнения:**

- 500 мс — пауза примера, не гарантия ответа сервера; пустой массив допустим.

### Снимок перед очисткой

```vb
# Снимок перед очисткой
#
# Читает строки пунктов текущей модели контекстного меню.
#
# Array строк из ServerMenus.Context.GetYokoItems(); при отсутствии модели — пустой массив.

SUB Main()
    # Сохранённый массив не исчезает после очистки модели меню.

    # Сохранённый массив не исчезает после очистки модели меню.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Разбор параметров и выполнения:**

- Сохранённый массив не исчезает после очистки модели меню.

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
