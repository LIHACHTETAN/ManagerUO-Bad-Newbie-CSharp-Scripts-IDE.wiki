# UO.GetMenuItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает пункты уже открытого старого серверного меню.

## Точный синтаксис

```text
UO.GetMenuItems(Caption:Any) -> Any
```

## Параметры

- `Caption` — Подстрока заголовка старого серверного меню; поиск OrdinalIgnoreCase. Пустая строка соответствует любому заголовку.

## Возвращает

Array строк. Строки имён/описаний пунктов GetYokoItems. Отсутствующее подходящее меню даёт пустой массив.

## Поведение

- Выбирается последнее не-Disposed меню с совпавшей подстрокой заголовка. Команда не открывает меню, не ставит hook и не выбирает пункт. Это не контекстное меню и не обычный серверный gump.
- Порядок соответствует пунктам модели. Список является снимком; последующие изменения меню не обновляют сохранённый массив.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает пункты уже открытого старого серверного меню. В этой стадии вызываются `GetMenuItems`. Выбирается последнее не-Disposed меню с совпавшей подстрокой заголовка. Команда не открывает меню, не ставит hook и не выбирает пункт. Это не контекстное меню и не обычный серверный gump. Порядок соответствует пунктам модели. Список является снимком; последующие изменения меню не обновляют сохранённый массив.

```csharp
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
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

#### 4. GetMenuItems

Метод `GetMenuItems` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>
        {
            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed
                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);
            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMenuItems`.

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

Итог внешней команды: Array строк. Строки имён/описаний пунктов GetYokoItems. Отсутствующее подходящее меню даёт пустой массив.


## Примеры

### Вывести все пункты

```vb
# Вывести все пункты
#
# Читает пункты уже открытого старого серверного меню.
#
# Array строк. Строки имён/описаний пунктов GetYokoItems. Отсутствующее подходящее меню даёт
# пустой массив.

SUB Main()
    # Пустой массив безопасно обрабатывается циклом.

    # Пустой массив безопасно обрабатывается циклом.
    VAR items = UO.GetMenuItems('')
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**Разбор параметров и выполнения:**

- Пустой массив безопасно обрабатывается циклом.

### Первый пункт

```vb
# Первый пункт
#
# Читает пункты уже открытого старого серверного меню.
#
# Array строк. Строки имён/описаний пунктов GetYokoItems. Отсутствующее подходящее меню даёт
# пустой массив.

SUB Main()
    # Индекс 0 читается только после проверки размера.

    # Индекс 0 читается только после проверки размера.
    VAR items = UO.GetMenuItems('')
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Индекс 0 читается только после проверки размера.

### Сохранить снимок перед закрытием

```vb
# Сохранить снимок перед закрытием
#
# Читает пункты уже открытого старого серверного меню.
#
# Array строк. Строки имён/описаний пунктов GetYokoItems. Отсутствующее подходящее меню даёт
# пустой массив.

SUB Main()
    # Массив остаётся доступен после отмены серверного меню.

    # Массив остаётся доступен после отмены серверного меню.
    VAR items = UO.GetMenuItems('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Разбор параметров и выполнения:**

- Массив остаётся доступен после отмены серверного меню.

---

[ru](API-UO-GetMenuItems) · [en](API-UO-GetMenuItems-en) · [uk](API-UO-GetMenuItems-uk) · [de](API-UO-GetMenuItems-de) · [fr](API-UO-GetMenuItems-fr) · [it](API-UO-GetMenuItems-it) · [es](API-UO-GetMenuItems-es) · [zh-tw](API-UO-GetMenuItems-zh-tw) · [ja](API-UO-GetMenuItems-ja) · [ko](API-UO-GetMenuItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
