# UO.GetGumpFullLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Возвращает описания всех живых элементов, в том числе вложенных серверного гампа.

## Точный синтаксис

```text
UO.GetGumpFullLines(GumpIndex:Any) -> Array
```

## Параметры

- `GumpIndex` — Обязательный Integer — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

## Возвращает

Array<String> — описания всех живых элементов, в том числе вложенных. [] — недействительный индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID контроля.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Описания текущего дерева контролов: тип, page, ID, X/Y, размеры и поддерживаемые поля. Это не сырой пакет серверной разметки.
- При SilentMode=0 непустой результат также добавляется в текстовое окно и открывает его. SetSilentMode(1) оставляет только возврат массива.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. ExecuteClientApiCompatibility

Возвращает описания всех живых элементов, в том числе вложенных серверного гампа. В этой стадии вызываются `GetGumpFullLines`. Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка. Описания текущего дерева контролов: тип, page, ID, X/Y, размеры и поддерживаемые поля. Это не сырой пакет серверной разметки. При SilentMode=0 непустой результат также добавляется в текстовое окно и открывает его. SetSilentMode(1) оставляет только возврат массива.

```csharp
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Метод `GumpLinesResult` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `TextPrint`, `TextOpen`. Читается или изменяется состояние `SilentMode`.

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GumpLinesResult`.

#### 3. GetGumpFullLines

Метод `GetGumpFullLines` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGumpFullLines`.

#### 4. TextPrint

Метод `TextPrint` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TextPrint`.

#### 5. TextOpen

Метод `TextOpen` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TextOpen`.

Итог внешней команды: Array<String> — описания всех живых элементов, в том числе вложенных. [] — недействительный индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID контроля.


## Примеры

### Прочитать первую строку

```vb
# Прочитать первую строку
#
# Возвращает описания всех живых элементов, в том числе вложенных серверного гампа.
#
# Array<String> — описания всех живых элементов, в том числе вложенных. [] — недействительный
# индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID
# контроля.

SUB Main()
    # 0 — индекс окна. GetArrayLength проверяет наличие строки до обращения к lines[0].

    # 0 — индекс окна. GetArrayLength проверяет наличие строки до обращения к lines[0].
    VAR lines = UO.GetGumpFullLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0 — индекс окна. GetArrayLength проверяет наличие строки до обращения к lines[0].

### Обойти все строки без автоматического окна

```vb
# Обойти все строки без автоматического окна
#
# Возвращает описания всех живых элементов, в том числе вложенных серверного гампа.
#
# Array<String> — описания всех живых элементов, в том числе вложенных. [] — недействительный
# индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID
# контроля.

SUB Main()
    # SetSilentMode(1) отключает дополнительное текстовое окно. Явный Print в примере всё равно
    # выводит строки.
    # i — индекс массива; ID нужной кнопки/переключателя берите из соответствующего описания.

    # SetSilentMode(1) отключает дополнительное текстовое окно. Явный Print в примере всё равно выводит строки.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpFullLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Разбор параметров и выполнения:**

- SetSilentMode(1) отключает дополнительное текстовое окно. Явный Print в примере всё равно выводит строки.
- i — индекс массива; ID нужной кнопки/переключателя берите из соответствующего описания.

### Прочитать те же данные одним снимком

```vb
# Прочитать те же данные одним снимком
#
# Возвращает описания всех живых элементов, в том числе вложенных серверного гампа.
#
# Array<String> — описания всех живых элементов, в том числе вложенных. [] — недействительный
# индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID
# контроля.

SUB Main()
    # GetGumpInfo возвращает согласованные ID и три массива. Поле [4] содержит полные описания; [2]
    # — тексты, [3] — кнопки.

    # GetGumpInfo возвращает согласованные ID и три массива. Поле [4] содержит полные описания; [2] — тексты, [3] — кнопки.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- GetGumpInfo возвращает согласованные ID и три массива. Поле [4] содержит полные описания; [2] — тексты, [3] — кнопки.

---

[ru](API-UO-GetGumpFullLines) · [en](API-UO-GetGumpFullLines-en) · [uk](API-UO-GetGumpFullLines-uk) · [de](API-UO-GetGumpFullLines-de) · [fr](API-UO-GetGumpFullLines-fr) · [it](API-UO-GetGumpFullLines-it) · [es](API-UO-GetGumpFullLines-es) · [zh-tw](API-UO-GetGumpFullLines-zh-tw) · [ja](API-UO-GetGumpFullLines-ja) · [ko](API-UO-GetGumpFullLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
