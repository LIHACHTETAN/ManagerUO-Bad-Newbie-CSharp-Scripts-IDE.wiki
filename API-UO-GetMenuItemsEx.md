# UO.GetMenuItemsEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает пункты уже открытого старого серверного меню.

## Точный синтаксис

```text
UO.GetMenuItemsEx(Caption:Any) -> Any
```

## Параметры

- `Caption` — Подстрока заголовка старого серверного меню; поиск OrdinalIgnoreCase. Пустая строка соответствует любому заголовку.

## Возвращает

Array строк. Строки graphicHex|hueHex|index|name, например 0x0001|0x0000|1|choice. Отсутствующее подходящее меню даёт пустой массив.

## Поведение

- Выбирается последнее не-Disposed меню с совпавшей подстрокой заголовка. Команда не открывает меню, не ставит hook и не выбирает пункт. Это не контекстное меню и не обычный серверный gump.
- Порядок соответствует пунктам модели. Список является снимком; последующие изменения меню не обновляют сохранённый массив.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Читает пункты уже открытого старого серверного меню. В этой стадии вызываются `GetMenuItems`. Выбирается последнее не-Disposed меню с совпавшей подстрокой заголовка. Команда не открывает меню, не ставит hook и не выбирает пункт. Это не контекстное меню и не обычный серверный gump. Порядок соответствует пунктам модели. Список является снимком; последующие изменения меню не обновляют сохранённый массив.

```csharp
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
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

#### 5. GetYokoItemsEx

Метод `GetYokoItemsEx` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
internal string[] GetYokoItemsEx() => Items.Select(i => $"0x{i.Graphic:X4}|0x{i.Hue:X4}|{i.Index}|{i.Name}").ToArray();
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; функция `GetYokoItemsEx`.

Итог внешней команды: Array строк. Строки graphicHex|hueHex|index|name, например 0x0001|0x0000|1|choice. Отсутствующее подходящее меню даёт пустой массив.


## Примеры

### Вывести все пункты

```vb
# Вывести все пункты
#
# Читает пункты уже открытого старого серверного меню.
#
# Array строк. Строки graphicHex|hueHex|index|name, например 0x0001|0x0000|1|choice.
# Отсутствующее подходящее меню даёт пустой массив.

SUB Main()
    # Пустой массив безопасно обрабатывается циклом.

    # Пустой массив безопасно обрабатывается циклом.
    VAR items = UO.GetMenuItemsEx('')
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
# Array строк. Строки graphicHex|hueHex|index|name, например 0x0001|0x0000|1|choice.
# Отсутствующее подходящее меню даёт пустой массив.

SUB Main()
    # Индекс 0 читается только после проверки размера.

    # Индекс 0 читается только после проверки размера.
    VAR items = UO.GetMenuItemsEx('')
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
# Array строк. Строки graphicHex|hueHex|index|name, например 0x0001|0x0000|1|choice.
# Отсутствующее подходящее меню даёт пустой массив.

SUB Main()
    # Массив остаётся доступен после отмены серверного меню.

    # Массив остаётся доступен после отмены серверного меню.
    VAR items = UO.GetMenuItemsEx('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Разбор параметров и выполнения:**

- Массив остаётся доступен после отмены серверного меню.

---

[ru](API-UO-GetMenuItemsEx) · [en](API-UO-GetMenuItemsEx-en) · [uk](API-UO-GetMenuItemsEx-uk) · [de](API-UO-GetMenuItemsEx-de) · [fr](API-UO-GetMenuItemsEx-fr) · [it](API-UO-GetMenuItemsEx-it) · [es](API-UO-GetMenuItemsEx-es) · [zh-tw](API-UO-GetMenuItemsEx-zh-tw) · [ja](API-UO-GetMenuItemsEx-ja) · [ko](API-UO-GetMenuItemsEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
