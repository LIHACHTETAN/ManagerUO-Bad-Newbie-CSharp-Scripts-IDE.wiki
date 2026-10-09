# UO.GetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает одно поле выбранного серверного гампа. Позволяет явно задать селектор окна.

## Точный синтаксис

```text
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
```

## Параметры

- `gumpId` — Необязательный первый Integer в формах (gumpId,identifier) и (gumpId,identifier,key). Integer или числовая строка: сначала ищется точное совпадение GumpID/serial, затем индекс с 0. -1 — выбранный этим скриптом гамп, а если его нет — последний в текущем списке. Другие отрицательные Integer сохраняют 32-битный ID. Это селектор, в отличие от строгого GumpIndex в NumGump*.
- `identifier` — String без учёта регистра. Все поддерживаемые значения и типы результатов перечислены в разделе «Возвращает». Неизвестное имя возвращает пустую строку.
- `key` — Необязательный Integer, по умолчанию -1. Индекс с 0 для button/text/object/command; это не ID контроля. Отрицательный индекс и выход за границу дают 0 для button или пустую строку для текстовых полей. Остальные identifier не используют key.

## Возвращает

Тип результата зависит от identifier. Integer: buttonlen — число обычных кнопок; button — ButtonID по индексу key; textlen — число доступных текстовых элементов; injid — текущий индекс окна; replyed — 0 (история ответов не хранится); inclient — 1 для найденного живого окна, 0 при отсутствии; objectcount — число живых контролов, включая вложенные. String: serial и gumpid — hex-строки 0xXXXXXXXX; text — текст элемента по индексу key; object — имя типа контрола; command — описание контрола (тип, page, ID, координаты, размеры и поддерживаемые поля). При отсутствии окна числовые identifier дают 0, строковые — пустую строку. injid=0 также является допустимым первым индексом: сам по себе 0 не доказывает отсутствие окна. Это не Array и не Pascal TGumpInfo.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- SelectGump/InfoGump задают выбранное окно только в текущем runtime. Если выбранное окно закрыто, используется последний элемент текущего списка, который не обязательно является самым новым по времени.
- textlen/text относятся к доступным текстовым контролам, а не исходному пулу строк серверного пакета. object/command относятся ко всему дереву живых контролов. Индексы разных списков нельзя смешивать.
- Каждый вызов читает текущее состояние отдельно. Для согласованных serial, GumpID и списков используйте GetGumpInfo.

### Внутренние функции: параметры, состояние и фактическая реализация

Ниже показаны реальные C#-методы и исполняемая ветка этой команды. BASIC-вызов использует контракт параметров выше; C#-имена приведены для проверки реализации и не являются дополнительными UO-командами.

#### 1. GetGump

Читает одно поле выбранного серверного гампа. Позволяет явно задать селектор окна. Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка. SelectGump/InfoGump задают выбранное окно только в текущем runtime. Если выбранное окно закрыто, используется последний элемент текущего списка, который не обязательно является самым новым по времени. textlen/text относятся к доступным текстовым контролам, а не исходному пулу строк серверного пакета. object/command относятся ко всему дереву живых контролов. Индексы разных списков нельзя смешивать. Каждый вызов читает текущее состояние отдельно. Для согласованных serial, GumpID и списков используйте GetGumpInfo.

```csharp
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetGump`.

#### 2. GetGump

Метод `GetGump` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetGump`.

#### 3. GetGump

Метод `GetGump` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetGump`.

#### 4. GetGump

Метод `GetGump` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде. В этой стадии вызываются `GetGumpValue`.

```csharp
public InjectionValue GetGump(int gumpId, string identifier, int key)
            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `GetGump`.

#### 5. GetGumpValue

Метод `GetGumpValue` выполняет следующий участок клиентской реализации; его аргументы и ветви результата видны в исходном коде.

```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetGumpValue`.

Итог внешней команды: Тип результата зависит от identifier. Integer: buttonlen — число обычных кнопок; button — ButtonID по индексу key; textlen — число доступных текстовых элементов; injid — текущий индекс окна; replyed — 0 (история ответов не хранится); inclient — 1 для найденного живого окна, 0 при отсутствии; objectcount — число живых контролов, включая вложенные. String: serial и gumpid — hex-строки 0xXXXXXXXX; text — текст элемента по индексу key; object — имя типа контрола; command — описание контрола (тип, page, ID, координаты, размеры и поддерживаемые поля). При отсутствии окна числовые identifier дают 0, строковые — пустую строку. injid=0 также является допустимым первым индексом: сам по себе 0 не доказывает отсутствие окна. Это не Array и не Pascal TGumpInfo.


## Примеры

### Прочитать ID выбранного окна

```vb
# Прочитать ID выбранного окна
#
# Читает одно поле выбранного серверного гампа. Позволяет явно задать селектор окна.
#
# Тип результата зависит от identifier. Integer: buttonlen — число обычных кнопок; button —
# ButtonID по индексу key; textlen — число доступных текстовых элементов; injid — текущий индекс
# окна; replyed — 0 (история ответов не хранится); inclient — 1 для найденного живого окна, 0
# при отсутствии; objectcount — число живых контролов, включая вложенные. String: serial и
# gumpid — hex-строки 0xXXXXXXXX; text — текст элемента по индексу key; object — имя типа
# контрола; command — описание контрола (тип, page, ID, координаты, размеры и поддерживаемые
# поля). При отсутствии окна числовые identifier дают 0, строковые — пустую строку. injid=0
# также является допустимым первым индексом: сам по себе 0 не доказывает отсутствие окна. Это не
# Array и не Pascal TGumpInfo.

SUB Main()
    # gumpid и serial возвращают строки, уже оформленные в hex; дополнительный Hex не нужен. Пустые
    # строки означают отсутствие окна при чтении.

    # gumpid и serial возвращают строки, уже оформленные в hex; дополнительный Hex не нужен. Пустые строки означают отсутствие окна при чтении.
    VAR id = UO.GetGump('gumpid')
    VAR serial = UO.GetGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Разбор параметров и выполнения:**

- gumpid и serial возвращают строки, уже оформленные в hex; дополнительный Hex не нужен. Пустые строки означают отсутствие окна при чтении.

### Перечислить ButtonID

```vb
# Перечислить ButtonID
#
# Читает одно поле выбранного серверного гампа. Позволяет явно задать селектор окна.
#
# Тип результата зависит от identifier. Integer: buttonlen — число обычных кнопок; button —
# ButtonID по индексу key; textlen — число доступных текстовых элементов; injid — текущий индекс
# окна; replyed — 0 (история ответов не хранится); inclient — 1 для найденного живого окна, 0
# при отсутствии; objectcount — число живых контролов, включая вложенные. String: serial и
# gumpid — hex-строки 0xXXXXXXXX; text — текст элемента по индексу key; object — имя типа
# контрола; command — описание контрола (тип, page, ID, координаты, размеры и поддерживаемые
# поля). При отсутствии окна числовые identifier дают 0, строковые — пустую строку. injid=0
# также является допустимым первым индексом: сам по себе 0 не доказывает отсутствие окна. Это не
# Array и не Pascal TGumpInfo.

SUB Main()
    # buttonlen — количество кнопок; i — индекс строки от 0 до count-1. button — ID для ответа, не
    # графика и не индекс. При изменении окон перечитайте список.

    # buttonlen — количество кнопок; i — индекс строки от 0 до count-1. button — ID для ответа, не графика и не индекс. При изменении окон перечитайте список.
    VAR count = UO.GetGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.GetGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**Разбор параметров и выполнения:**

- buttonlen — количество кнопок; i — индекс строки от 0 до count-1. button — ID для ответа, не графика и не индекс. При изменении окон перечитайте список.

### Прочитать текст после выбора

```vb
# Прочитать текст после выбора
#
# Читает одно поле выбранного серверного гампа. Позволяет явно задать селектор окна.
#
# Тип результата зависит от identifier. Integer: buttonlen — число обычных кнопок; button —
# ButtonID по индексу key; textlen — число доступных текстовых элементов; injid — текущий индекс
# окна; replyed — 0 (история ответов не хранится); inclient — 1 для найденного живого окна, 0
# при отсутствии; objectcount — число живых контролов, включая вложенные. String: serial и
# gumpid — hex-строки 0xXXXXXXXX; text — текст элемента по индексу key; object — имя типа
# контрола; command — описание контрола (тип, page, ID, координаты, размеры и поддерживаемые
# поля). При отсутствии окна числовые identifier дают 0, строковые — пустую строку. injid=0
# также является допустимым первым индексом: сам по себе 0 не доказывает отсутствие окна. Это не
# Array и не Pascal TGumpInfo.

SUB Main()
    # 0x12345678 — пример GumpID/serial, замените ID нужной формы. text с key=0 читает первый
    # доступный текстовый контроль; это другой список, чем button.
    # SelectGump сообщает об отсутствии указанного окна, но не блокирует последующее чтение: при
    # необходимости отдельно проверяйте возвращённый gumpid.

    # 0x12345678 — пример GumpID/serial, замените ID нужной формы. text с key=0 читает первый доступный текстовый контроль; это другой список, чем button.
    UO.SelectGump(0x12345678)
    IF UO.GetGump('inclient') THEN
        VAR count = UO.GetGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.GetGump('text',0))
        END IF
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- 0x12345678 — пример GumpID/serial, замените ID нужной формы. text с key=0 читает первый доступный текстовый контроль; это другой список, чем button.
- SelectGump сообщает об отсутствии указанного окна, но не блокирует последующее чтение: при необходимости отдельно проверяйте возвращённый gumpid.

---

[ru](API-UO-GetGump) · [en](API-UO-GetGump-en) · [uk](API-UO-GetGump-uk) · [de](API-UO-GetGump-de) · [fr](API-UO-GetGump-fr) · [it](API-UO-GetGump-it) · [es](API-UO-GetGump-es) · [zh-tw](API-UO-GetGump-zh-tw) · [ja](API-UO-GetGump-ja) · [ko](API-UO-GetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
