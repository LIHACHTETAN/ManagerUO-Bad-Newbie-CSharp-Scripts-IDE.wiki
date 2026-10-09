# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает согласованный снимок идентификаторов и элементов одного серверного гампа.

## Точный синтаксис

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## Параметры

- `GumpIndex` — Обязательный Integer — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

## Возвращает

Array — ровно пять элементов: [0] Integer serial; [1] Integer GumpID; [2] Array<String> непустых текстов; [3] Array<String> описаний обычных кнопок; [4] Array<String> описаний всех живых элементов, включая вложенные. Недействительный/закрытый или игнорируемый этим скриптом гамп даёт пустой массив []. ID со старшим битом представлены отрицательным Integer. Пустой текстовый массив сам по себе не означает отсутствие окна.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Весь снимок копируется в одном запросе игрового потока. Изменения/закрытие окна после возврата не изменяют сохранённый массив.
- Это формат BASIC API проекта, а не Pascal TGumpInfo: именованные поля Pascal не поддерживаются. Элементы представлены строками описания текущих контролов, а не исходным пакетом разметки.
- В описании контроля указаны тип, страница, ID, X/Y, размеры. Кнопки дополнительно содержат ButtonID, action, toPage и graphic; переключатели — ID, checked, inactive/active. Тексты могут содержать пробелы и знаки =; строку нельзя безусловно разбирать по пробелам.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial скрывают результат только этого чтения в текущем скрипте; ClearGumpsIgnore снимает эти фильтры. GetGumpsCount не уменьшается.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Возвращает согласованный снимок идентификаторов и элементов одного серверного гампа. В этой стадии вызываются `GetGumpId`, `GetGumpSerial`, `GetGumpTextLines`, `GetGumpButtonsDescription`, `GetGumpFullLines`. Читается или изменяется состояние `IgnoredGumpIds`, `IgnoredGumpSerials`. Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка. Весь снимок копируется в одном запросе игрового потока. Изменения/закрытие окна после возврата не изменяют сохранённый массив. Это формат BASIC API проекта, а не Pascal TGumpInfo: именованные поля Pascal не поддерживаются. Элементы представлены строками описания текущих контролов, а не исходным пакетом разметки. В описании контроля указаны тип, страница, ID, X/Y, размеры. Кнопки дополнительно содержат ButtonID, action, toPage и graphic; переключатели — ID, checked, inactive/active. Тексты могут содержать пробелы и знаки =; строку нельзя безусловно разбирать по пробелам. AddGumpIgnoreByID/AddGumpIgnoreBySerial скрывают результат только этого чтения в текущем скрипте; ClearGumpsIgnore снимает эти фильтры. GetGumpsCount не уменьшается.

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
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

#### 4. GetGumpId

Метод `GetGumpId` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGumpId`.

#### 5. GetGumpSerial

Метод `GetGumpSerial` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGumpSerial`.

#### 6. GetGumpTextLines

Метод `GetGumpTextLines` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

Метод `GetGumpButtonsDescription` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

Метод `GetGumpFullLines` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGumpFullLines`.

Итог внешней команды: Array — ровно пять элементов: [0] Integer serial; [1] Integer GumpID; [2] Array<String> непустых текстов; [3] Array<String> описаний обычных кнопок; [4] Array<String> описаний всех живых элементов, включая вложенные. Недействительный/закрытый или игнорируемый этим скриптом гамп даёт пустой массив []. ID со старшим битом представлены отрицательным Integer. Пустой текстовый массив сам по себе не означает отсутствие окна.


## Примеры

### Прочитать оба ID

```vb
# Прочитать оба ID
#
# Возвращает согласованный снимок идентификаторов и элементов одного серверного гампа.
#
# Array — ровно пять элементов: [0] Integer serial; [1] Integer GumpID; [2] Array<String>
# непустых текстов; [3] Array<String> описаний обычных кнопок; [4] Array<String> описаний всех
# живых элементов, включая вложенные. Недействительный/закрытый или игнорируемый этим скриптом
# гамп даёт пустой массив []. ID со старшим битом представлены отрицательным Integer. Пустой
# текстовый массив сам по себе не означает отсутствие окна.

SUB Main()
    # GumpIndex=0 — первый серверный гамп. Проверка длины защищает доступ к полям отсутствующего
    # окна.
    # info[0] — serial, info[1] — GumpID; оба принадлежат одному снимку.

    # GumpIndex=0 — первый серверный гамп. Проверка длины защищает доступ к полям отсутствующего окна.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- GumpIndex=0 — первый серверный гамп. Проверка длины защищает доступ к полям отсутствующего окна.
- info[0] — serial, info[1] — GumpID; оба принадлежат одному снимку.

### Перечислить реальные ButtonID

```vb
# Перечислить реальные ButtonID
#
# Возвращает согласованный снимок идентификаторов и элементов одного серверного гампа.
#
# Array — ровно пять элементов: [0] Integer serial; [1] Integer GumpID; [2] Array<String>
# непустых текстов; [3] Array<String> описаний обычных кнопок; [4] Array<String> описаний всех
# живых элементов, включая вложенные. Недействительный/закрытый или игнорируемый этим скриптом
# гамп даёт пустой массив []. ID со старшим битом представлены отрицательным Integer. Пустой
# текстовый массив сам по себе не означает отсутствие окна.

SUB Main()
    # info[3] — массив описаний кнопок; поле ButtonID в строке задаёт ID для ответа. i — только
    # индекс строки, не ButtonID.
    # Радиокнопки относятся к переключателям и присутствуют в info[4], а не в списке обычных кнопок.

    # info[3] — массив описаний кнопок; поле ButtonID в строке задаёт ID для ответа. i — только индекс строки, не ButtonID.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- info[3] — массив описаний кнопок; поле ButtonID в строке задаёт ID для ответа. i — только индекс строки, не ButtonID.
- Радиокнопки относятся к переключателям и присутствуют в info[4], а не в списке обычных кнопок.

### Сохранить текст до закрытия

```vb
# Сохранить текст до закрытия
#
# Возвращает согласованный снимок идентификаторов и элементов одного серверного гампа.
#
# Array — ровно пять элементов: [0] Integer serial; [1] Integer GumpID; [2] Array<String>
# непустых текстов; [3] Array<String> описаний обычных кнопок; [4] Array<String> описаний всех
# живых элементов, включая вложенные. Недействительный/закрытый или игнорируемый этим скриптом
# гамп даёт пустой массив []. ID со старшим битом представлены отрицательным Integer. Пустой
# текстовый массив сам по себе не означает отсутствие окна.

SUB Main()
    # info[2] — копия текстов. Закрытие допускается только для окна без запрета NoClose.
    # Закрытие не очищает сохранённые texts; пустой массив текстов допустим и у существующего окна.

    # info[2] — копия текстов. Закрытие допускается только для окна без запрета NoClose.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- info[2] — копия текстов. Закрытие допускается только для окна без запрета NoClose.
- Закрытие не очищает сохранённые texts; пустой массив текстов допустим и у существующего окна.

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
