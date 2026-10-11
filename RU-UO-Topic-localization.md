[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Локализация

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Получение локализованного текста cliloc и сведений о кодировке. Имена команд API при смене языка не переводятся.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Cliloc | [UO.GetCliloc](RU-UO-Topic-localization#uo-getcliloc) |
| Cliloc by ID | [UO.GetClilocByID](RU-UO-Topic-localization#uo-getclilocbyid) |
| Codepage | [UO.GetUserCodepage](RU-UO-Topic-localization#uo-getusercodepage) |

<a id="все-команды-темы"></a>
## Все команды темы

### Локализация

[UO.GetCliloc](RU-UO-Topic-localization#uo-getcliloc) · [UO.GetClilocByID](RU-UO-Topic-localization#uo-getclilocbyid) · [UO.GetUserCodepage](RU-UO-Topic-localization#uo-getusercodepage)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetCliloc

[Параметры, результат и все сценарии](RU-UO-Topic-localization#uo-getcliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Параметры, результат и все сценарии](RU-UO-Topic-localization#uo-getclilocbyid)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

## Полное описание команд

---

<a name="uo-getcliloc"></a>
## UO.GetCliloc

[Українська](UO-Topic-localization#uo-getcliloc) · [Русский](RU-UO-Topic-localization#uo-getcliloc) · [English](EN-UO-Topic-localization#uo-getcliloc) · [Deutsch](DE-UO-Topic-localization#uo-getcliloc) · [Français](FR-UO-Topic-localization#uo-getcliloc) · [Italiano](IT-UO-Topic-localization#uo-getcliloc) · [Español](ES-UO-Topic-localization#uo-getcliloc) · [繁體中文](ZH-TW-UO-Topic-localization#uo-getcliloc) · [日本語](JA-UO-Topic-localization#uo-getcliloc) · [한국어](KO-UO-Topic-localization#uo-getcliloc)

<a name="uo-getcliloc-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetCliloc(object? arg0);
```

Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.

<a name="uo-getcliloc-параметры"></a>
### Параметры

- `ObjID` — Обязательный serial/ID объекта, не type и не cliloc. Допускается int, десятичная/hex-строка, self, backpack, lasttarget, finditem или имя AddObject. 0 означает отсутствие объекта.

<a name="uo-getcliloc-возвращает"></a>
### Возвращает

string — имя и текст свойств, разделённые переводом строки, либо только непустая часть. Пустая строка при ObjID=0 или если свойства не получены. Это готовый текст; числовые ID cliloc и параметры возвращает GetTooltipRec.

<a name="uo-getcliloc-поведение"></a>
### Поведение

- Если запись уже есть в OPL, возвращается её текст сразу. При отсутствии записи отправляется запрос свойств и ожидается ответ до 200 мс с проверкой каждые 10 мс. Пауза не означает гарантированное получение ответа.
- Нужны доступный объект и поддержка свойств сервером. Пустой результат не является доказательством отсутствия объекта: используйте Exists отдельно.
- Текст может содержать разметку сервера. Не разбирайте числовые свойства по позиции строки; для этого используйте GetTooltipRec.

<a name="uo-getcliloc-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getcliloc-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetCliloc("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcliloc-1-свойства-предмета-в-рюкзаке--прямой-скрипт"></a>
#### 1. Свойства предмета в рюкзаке — прямой скрипт

**Параметры и ход выполнения:**

- FindType: золото 0x0EED, любой hue=-1, прямое содержимое backpack. ObjID=item — найденный serial.
- Результат getter — текст, а не количество золота. Для количества используйте FindCount(item).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcliloc-2-обработать-отсутствие-ответа--функция-сценария"></a>
#### 2. Обработать отсутствие ответа — функция сценария

**Параметры и ход выполнения:**

- ObjID=lasttarget должен указывать на нужный объект.
- Пустая строка обрабатывается отдельно; автоматически повторять запрос в бесконечном цикле не нужно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.GetCliloc("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcliloc-3-сохранить-текст-до-следующего-действия--класс-сценария"></a>
#### 3. Сохранить текст до следующего действия — класс сценария

**Параметры и ход выполнения:**

- id и saved — отдельные переменные: уникальный ID объекта и снимок его текста.
- saved не изменится автоматически, если свойства на сервере позже поменяются.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetCliloc(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

---

<a name="uo-getclilocbyid"></a>
## UO.GetClilocByID

[Українська](UO-Topic-localization#uo-getclilocbyid) · [Русский](RU-UO-Topic-localization#uo-getclilocbyid) · [English](EN-UO-Topic-localization#uo-getclilocbyid) · [Deutsch](DE-UO-Topic-localization#uo-getclilocbyid) · [Français](FR-UO-Topic-localization#uo-getclilocbyid) · [Italiano](IT-UO-Topic-localization#uo-getclilocbyid) · [Español](ES-UO-Topic-localization#uo-getclilocbyid) · [繁體中文](ZH-TW-UO-Topic-localization#uo-getclilocbyid) · [日本語](JA-UO-Topic-localization#uo-getclilocbyid) · [한국어](KO-UO-Topic-localization#uo-getclilocbyid)

<a name="uo-getclilocbyid-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

Переводит шаблон cliloc из игровых файлов и подставляет переданные параметры.

<a name="uo-getclilocbyid-параметры"></a>
### Параметры

- `ClilocID` — Обязательный int — ID локализованного сообщения, не serial объекта и не graphic. Например, номер из row[0] результата GetTooltipRec.
- `Params` — Обязательный Array<string> подстановок в порядке ~1_...~, ~2_...~. Допускается одно скалярное значение: оно превращается в массив из одной строки. Для шаблона без параметров можно передать пустую строку. Элемент #число ссылается на другой cliloc. Элементы преобразуются в строки; предпочтительнее передавать строки явно.

<a name="uo-getclilocbyid-возвращает"></a>
### Возвращает

string — переведённый шаблон с подстановками из Params. При отсутствии загрузчика cliloc возвращается пустая строка. При неизвестном ID загруженный ClilocLoader возвращает диагностический текст MegaCliloc: missing с этим номером и подставленными параметрами. Не возвращает cliloc ID или признак успеха.

<a name="uo-getclilocbyid-поведение"></a>
### Поведение

- Для свойств объекта сначала GetTooltipRec(ObjID): номер сообщения и объект — разные ID. Для готового текста всех свойств используйте GetTooltip(ObjID).

<a name="uo-getclilocbyid-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getclilocbyid-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetClilocByID(1042971, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getclilocbyid-1-шаблон-без-подстановок--прямой-скрипт"></a>
#### 1. Шаблон без подстановок — прямой скрипт

**Параметры и ход выполнения:**

- ClilocID=1042971 — пример номера; замените нужным. Params — пустая строка, переданная как единственное пустое значение.
- Для шаблона без маркеров подстановки пустой параметр не меняет текст. Если шаблон ожидает данные, передайте массив как в следующем примере.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

<a name="uo-getclilocbyid-2-передать-два-значения--функция-сценария"></a>
#### 2. Передать два значения — функция сценария

**Параметры и ход выполнения:**

- ClilocID=1042971 — пример шаблона. args[0] и args[1] занимают позиции первого и второго параметра.
- Индекс объявление переменной[1] создаёт два элемента: от 0 до 1. Используйте ID шаблона, который ожидает соответствующие параметры.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

<a name="uo-getclilocbyid-3-перевести-первое-реальное-свойство--класс-сценария"></a>
#### 3. Перевести первое реальное свойство — класс сценария

**Параметры и ход выполнения:**

- Первый аргумент — clilocID свойства; второй — его готовый массив Params.
- Проверяется наличие хотя бы одной записи. Все параметры получены от сервера и передаются вместе с их ID.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getusercodepage"></a>
## UO.GetUserCodepage

[Українська](UO-Topic-localization#uo-getusercodepage) · [Русский](RU-UO-Topic-localization#uo-getusercodepage) · [English](EN-UO-Topic-localization#uo-getusercodepage) · [Deutsch](DE-UO-Topic-localization#uo-getusercodepage) · [Français](FR-UO-Topic-localization#uo-getusercodepage) · [Italiano](IT-UO-Topic-localization#uo-getusercodepage) · [Español](ES-UO-Topic-localization#uo-getusercodepage) · [繁體中文](ZH-TW-UO-Topic-localization#uo-getusercodepage) · [日本語](JA-UO-Topic-localization#uo-getusercodepage) · [한국어](KO-UO-Topic-localization#uo-getusercodepage)

<a name="uo-getusercodepage-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetUserCodepage();
```

Возвращает Encoding.Default.CodePage без чтения настроек профиля.

<a name="uo-getusercodepage-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getusercodepage-возвращает"></a>
### Возвращает

int — Encoding.Default.CodePage текущего процесса. Это кодировка .NET, а не выбранная кодировка речи UO.

<a name="uo-getusercodepage-поведение"></a>
### Поведение

- Возвращает Encoding.Default.CodePage без чтения настроек профиля. Значение зависит от среды .NET; его нельзя считать гарантированно Windows ANSI.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="uo-getusercodepage-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getusercodepage-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="uo-getusercodepage-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Возвращает Encoding.Default.CodePage без чтения настроек профиля.

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="uo-getusercodepage-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Возвращает Encoding.Default.CodePage без чтения настроек профиля. Значение зависит от среды .NET; его нельзя считать гарантированно Windows ANSI.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getusercodepage-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
