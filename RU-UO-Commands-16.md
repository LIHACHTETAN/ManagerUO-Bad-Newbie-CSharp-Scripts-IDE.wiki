# Команды UO 16

<a name="entry-api-uo-getscriptname"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptname) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptname) · [English](EN-UO-Commands-12#entry-api-uo-getscriptname) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptname) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptname) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptname) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptname) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptname) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptname) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptname)

<a name="entry-api-uo-getscriptname-uogetscriptname"></a>
## UO.GetScriptName

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getscriptname-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetScriptName(object? scriptIndex);
```

Читает отображаемое имя активного запуска.

<a name="entry-api-uo-getscriptname-параметры"></a>
### Параметры

- `scriptIndex` — Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

<a name="entry-api-uo-getscriptname-возвращает"></a>
### Возвращает

string: отображаемое имя либо "", если индекса нет. У существующего запуска имя тоже может быть явно установлено в пустую строку.

<a name="entry-api-uo-getscriptname-поведение"></a>
### Поведение

- Учитываются выполняющиеся и приостановленные запуски; завершённые и получившие запрос отмены исключаются. Работающий скрипт обычно учитывает и себя. Просто загруженная вкладка IDE запуском не считается.
- Индексы — текущие позиции в порядке запуска. Запуск/остановка скриптов могут сдвинуть позиции. Разные вызовы не образуют общий атомарный снимок; перед последующей командой управления перечитайте список.
- GetScriptsList даёт индексы, GetScriptsCount — количество, GetScriptState — код из трёх состояний. Не подменяйте одно другим и не считайте любой ненулевой результат значением true.
- ScriptIndex=0 — первый текущий запуск, не обязательно вызывающий скрипт. SetScriptName меняет отображаемое имя, не переименовывая файл.

<a name="entry-api-uo-getscriptname-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getscriptname-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetScriptName(0);
UO.Print("GetScriptName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptname-1-первый-вызов-и-результат--прямой-скрипт"></a>
#### 1. Первый вызов и результат — прямой скрипт

**Параметры и ход выполнения:**

- Запускайте приведённый C#-скрипт. Число 0, где оно передано, обозначает индекс; пустые скобки означают отсутствие аргументов. Текст Print — только сообщение примера.
- ScriptIndex=0 — первый текущий запуск, не обязательно вызывающий скрипт. SetScriptName меняет отображаемое имя, не переименовывая файл.
- string: отображаемое имя либо "", если индекса нет. У существующего запуска имя тоже может быть явно установлено в пустую строку.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
var index = 0;
var name = UO.GetScriptName(index);
UO.Print(name);
```

<a name="entry-api-uo-getscriptname-2-использование-в-цикле-или-условии--функция-сценария"></a>
#### 2. Использование в цикле или условии — функция сценария

**Параметры и ход выполнения:**

- Это отдельный пример совместного использования команд. Индексация массива начинается с нуля; перед обращением проверяйте длину. UO.Wait(250), где он используется, ждёт 250 миллисекунд.
- ScriptIndex=0 — первый текущий запуск, не обязательно вызывающий скрипт. SetScriptName меняет отображаемое имя, не переименовывая файл.
- string: отображаемое имя либо "", если индекса нет. У существующего запуска имя тоже может быть явно установлено в пустую строку.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        var name = UO.GetScriptName(index);
        UO.Print(Convert.ToString(index) + " = " + name);
    }

    return null;
}
```

<a name="entry-api-uo-getscriptname-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Под Main приведена функция целиком. Её параметры и результат объясняются отдельно от API-команды, которую она вызывает.
- DescribeScript проверяет состояние и объединяет имя с путём. Между вызовами возможна остановка; "missing" — значение нашей функции, а не результат GetScriptName.
- string: отображаемое имя либо "", если индекса нет. У существующего запуска имя тоже может быть явно установлено в пустую строку.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Print(DescribeScript(0));
        return null;
    }

    dynamic DescribeScript(dynamic index)
    {
        if (Truth(UO.GetScriptState(index) == 0))
        {
            return "missing";
        }

        return UO.GetScriptName(index) + " | " + UO.GetScriptPath(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptname-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getscriptname-uogetscriptnamescriptindex--uogetscriptnameany"></a>
#### `UO.GetScriptName(scriptIndex)` — `UO.GetScriptName(Any)`

**Параметры:** `scriptIndex` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-1e01ecd282c95acb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`](RU-Runtime-Helpers-9#helper-979764bb197ce411): `bridge.GetScriptName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptname": return new InjectionValue(bridge.GetScriptName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptpath"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptpath) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptpath) · [English](EN-UO-Commands-12#entry-api-uo-getscriptpath) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptpath) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptpath) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptpath) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptpath) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptpath) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptpath) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptpath)

<a name="entry-api-uo-getscriptpath-uogetscriptpath"></a>
## UO.GetScriptPath

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getscriptpath-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetScriptPath(object? scriptIndex);
```

Читает путь исходного файла активного запуска.

<a name="entry-api-uo-getscriptpath-параметры"></a>
### Параметры

- `scriptIndex` — Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

<a name="entry-api-uo-getscriptpath-возвращает"></a>
### Возвращает

string: сохранённый путь исходного файла либо "", если индекса нет. При запуске файла это обычно полный путь; у команды или исходника в памяти обычного файла может не быть.

<a name="entry-api-uo-getscriptpath-поведение"></a>
### Поведение

- Учитываются выполняющиеся и приостановленные запуски; завершённые и получившие запрос отмены исключаются. Работающий скрипт обычно учитывает и себя. Просто загруженная вкладка IDE запуском не считается.
- Индексы — текущие позиции в порядке запуска. Запуск/остановка скриптов могут сдвинуть позиции. Разные вызовы не образуют общий атомарный снимок; перед последующей командой управления перечитайте список.
- GetScriptsList даёт индексы, GetScriptsCount — количество, GetScriptState — код из трёх состояний. Не подменяйте одно другим и не считайте любой ненулевой результат значением true.
- ScriptIndex=0 выбирает первый текущий запуск. Результат указывает его исходник; команда не открывает, не сохраняет и не запускает этот файл.

<a name="entry-api-uo-getscriptpath-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getscriptpath-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetScriptPath(0);
UO.Print("GetScriptPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptpath-1-первый-вызов-и-результат--прямой-скрипт"></a>
#### 1. Первый вызов и результат — прямой скрипт

**Параметры и ход выполнения:**

- Запускайте приведённый C#-скрипт. Число 0, где оно передано, обозначает индекс; пустые скобки означают отсутствие аргументов. Текст Print — только сообщение примера.
- ScriptIndex=0 выбирает первый текущий запуск. Результат указывает его исходник; команда не открывает, не сохраняет и не запускает этот файл.
- string: сохранённый путь исходного файла либо "", если индекса нет. При запуске файла это обычно полный путь; у команды или исходника в памяти обычного файла может не быть.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptpath-2-использование-в-цикле-или-условии--функция-сценария"></a>
#### 2. Использование в цикле или условии — функция сценария

**Параметры и ход выполнения:**

- Это отдельный пример совместного использования команд. Индексация массива начинается с нуля; перед обращением проверяйте длину. UO.Wait(250), где он используется, ждёт 250 миллисекунд.
- ScriptIndex=0 выбирает первый текущий запуск. Результат указывает его исходник; команда не открывает, не сохраняет и не запускает этот файл.
- string: сохранённый путь исходного файла либо "", если индекса нет. При запуске файла это обычно полный путь; у команды или исходника в памяти обычного файла может не быть.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

<a name="entry-api-uo-getscriptpath-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Под Main приведена функция целиком. Её параметры и результат объясняются отдельно от API-команды, которую она вызывает.
- ReadScriptPath подставляет параметр fallback только при пустом пути. Это отдельная функция, а не новая перегрузка GetScriptPath.
- string: сохранённый путь исходного файла либо "", если индекса нет. При запуске файла это обычно полный путь; у команды или исходника в памяти обычного файла может не быть.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptpath-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getscriptpath-uogetscriptpathscriptindex--uogetscriptpathany"></a>
#### `UO.GetScriptPath(scriptIndex)` — `UO.GetScriptPath(Any)`

**Параметры:** `scriptIndex` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-2#helper-21f819697225012f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`](RU-Runtime-Helpers-6#helper-6f6c1fa4aa5de610): `bridge.GetScriptPath(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptpath": return new InjectionValue(bridge.GetScriptPath(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptstate"></a>

[Українська](UO-Commands-15#entry-api-uo-getscriptstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptstate) · [English](EN-UO-Commands-12#entry-api-uo-getscriptstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptstate) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptstate) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptstate) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptstate) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptstate)

<a name="entry-api-uo-getscriptstate-uogetscriptstate"></a>
## UO.GetScriptState

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getscriptstate-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetScriptState(object? scriptIndex);
```

Читает состояние выполнения по индексу.

<a name="entry-api-uo-getscriptstate-параметры"></a>
### Параметры

- `scriptIndex` — Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

<a name="entry-api-uo-getscriptstate-возвращает"></a>
### Возвращает

int — код состояния: 0 = нет/неизвестно, 1 = выполняется, 2 = пауза. Это не bool: явно сравнивайте с 1 или 2.

<a name="entry-api-uo-getscriptstate-поведение"></a>
### Поведение

- Учитываются выполняющиеся и приостановленные запуски; завершённые и получившие запрос отмены исключаются. Работающий скрипт обычно учитывает и себя. Просто загруженная вкладка IDE запуском не считается.
- Индексы — текущие позиции в порядке запуска. Запуск/остановка скриптов могут сдвинуть позиции. Разные вызовы не образуют общий атомарный снимок; перед последующей командой управления перечитайте список.
- GetScriptsList даёт индексы, GetScriptsCount — количество, GetScriptState — код из трёх состояний. Не подменяйте одно другим и не считайте любой ненулевой результат значением true.
- Учитывается ручная/отладочная пауза и настроенная пауза при отключении. Состояние 1 не гарантирует, что скрипт прямо сейчас расходует процессор или получает данные сервера.

<a name="entry-api-uo-getscriptstate-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getscriptstate-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetScriptState(0);
UO.Print("GetScriptState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptstate-1-первый-вызов-и-результат--прямой-скрипт"></a>
#### 1. Первый вызов и результат — прямой скрипт

**Параметры и ход выполнения:**

- Запускайте приведённый C#-скрипт. Число 0, где оно передано, обозначает индекс; пустые скобки означают отсутствие аргументов. Текст Print — только сообщение примера.
- Учитывается ручная/отладочная пауза и настроенная пауза при отключении. Состояние 1 не гарантирует, что скрипт прямо сейчас расходует процессор или получает данные сервера.
- int — код состояния: 0 = нет/неизвестно, 1 = выполняется, 2 = пауза. Это не bool: явно сравнивайте с 1 или 2.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

<a name="entry-api-uo-getscriptstate-2-использование-в-цикле-или-условии--функция-сценария"></a>
#### 2. Использование в цикле или условии — функция сценария

**Параметры и ход выполнения:**

- Это отдельный пример совместного использования команд. Индексация массива начинается с нуля; перед обращением проверяйте длину. UO.Wait(250), где он используется, ждёт 250 миллисекунд.
- Учитывается ручная/отладочная пауза и настроенная пауза при отключении. Состояние 1 не гарантирует, что скрипт прямо сейчас расходует процессор или получает данные сервера.
- int — код состояния: 0 = нет/неизвестно, 1 = выполняется, 2 = пауза. Это не bool: явно сравнивайте с 1 или 2.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptstate-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Под Main приведена функция целиком. Её параметры и результат объясняются отдельно от API-команды, которую она вызывает.
- IsScriptActive преобразует 1 и 2 в true, а 0 в false. Сама GetScriptState по-прежнему возвращает числовой код состояния.
- int — код состояния: 0 = нет/неизвестно, 1 = выполняется, 2 = пауза. Это не bool: явно сравнивайте с 1 или 2.
- Обязательный ScriptIndex — целое число, индекс с нуля из свежего GetScriptsList. Для отрицательного или отсутствующего индекса возвращается описанный пустой/неизвестный результат. Не передавайте serial предмета, имя процедуры или ID запуска из IDE.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptstate-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getscriptstate-uogetscriptstatescriptindex--uogetscriptstateany"></a>
#### `UO.GetScriptState(scriptIndex)` — `UO.GetScriptState(Any)`

**Параметры:** `scriptIndex` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-9499adacc04b2f7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`](RU-Runtime-Helpers-A#helper-ad680e5140d33730): `bridge.GetScriptState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptstate": return new InjectionValue(bridge.GetScriptState(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptscount"></a>

[Українська](UO-Commands-16#entry-api-uo-getscriptscount) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptscount) · [English](EN-UO-Commands-12#entry-api-uo-getscriptscount) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptscount) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptscount) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptscount) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptscount) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptscount) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptscount) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptscount)

<a name="entry-api-uo-getscriptscount-uogetscriptscount"></a>
## UO.GetScriptsCount

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getscriptscount-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetScriptsCount();
```

Считает активные запуски в этом клиенте.

<a name="entry-api-uo-getscriptscount-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getscriptscount-возвращает"></a>
### Возвращает

int >= 0: число активных запусков, включая приостановленные. Это количество, а не bool и не индекс скрипта.

<a name="entry-api-uo-getscriptscount-поведение"></a>
### Поведение

- Учитываются выполняющиеся и приостановленные запуски; завершённые и получившие запрос отмены исключаются. Работающий скрипт обычно учитывает и себя. Просто загруженная вкладка IDE запуском не считается.
- Индексы — текущие позиции в порядке запуска. Запуск/остановка скриптов могут сдвинуть позиции. Разные вызовы не образуют общий атомарный снимок; перед последующей командой управления перечитайте список.
- GetScriptsList даёт индексы, GetScriptsCount — количество, GetScriptState — код из трёх состояний. Не подменяйте одно другим и не считайте любой ненулевой результат значением true.
- Аргументов нет. Подсчёт не сортирует список и не меняет состояние запусков.

<a name="entry-api-uo-getscriptscount-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getscriptscount-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetScriptsCount();
UO.Print("GetScriptsCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getscriptscount-1-первый-вызов-и-результат--прямой-скрипт"></a>
#### 1. Первый вызов и результат — прямой скрипт

**Параметры и ход выполнения:**

- Запускайте приведённый C#-скрипт. Число 0, где оно передано, обозначает индекс; пустые скобки означают отсутствие аргументов. Текст Print — только сообщение примера.
- Аргументов нет. Подсчёт не сортирует список и не меняет состояние запусков.
- int >= 0: число активных запусков, включая приостановленные. Это количество, а не bool и не индекс скрипта.

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

<a name="entry-api-uo-getscriptscount-2-использование-в-цикле-или-условии--функция-сценария"></a>
#### 2. Использование в цикле или условии — функция сценария

**Параметры и ход выполнения:**

- Это отдельный пример совместного использования команд. Индексация массива начинается с нуля; перед обращением проверяйте длину. UO.Wait(250), где он используется, ждёт 250 миллисекунд.
- Аргументов нет. Подсчёт не сортирует список и не меняет состояние запусков.
- int >= 0: число активных запусков, включая приостановленные. Это количество, а не bool и не индекс скрипта.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getscriptscount-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Под Main приведена функция целиком. Её параметры и результат объясняются отдельно от API-команды, которую она вызывает.
- HasOtherScripts сравнивает количество с 1: вызывающий скрипт обычно занимает одну запись. В отличие от GetScriptsCount, вспомогательная функция возвращает true/false.
- int >= 0: число активных запусков, включая приостановленные. Это количество, а не bool и не индекс скрипта.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptscount-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getscriptscount-uogetscriptscount--uogetscriptscount"></a>
#### `UO.GetScriptsCount()` — `UO.GetScriptsCount()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-9de90986fa11e19a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount`](RU-Runtime-Helpers-D#helper-d51576b6e7175e89): `bridge.GetScriptsCount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptscount": return new InjectionValue(bridge.GetScriptsCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getscriptslist"></a>

[Українська](UO-Commands-16#entry-api-uo-getscriptslist) · [Русский](RU-UO-Commands-16#entry-api-uo-getscriptslist) · [English](EN-UO-Commands-12#entry-api-uo-getscriptslist) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getscriptslist) · [Français](FR-UO-Commands-13#entry-api-uo-getscriptslist) · [Italiano](IT-UO-Commands-13#entry-api-uo-getscriptslist) · [Español](ES-UO-Commands-13#entry-api-uo-getscriptslist) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getscriptslist) · [日本語](JA-UO-Commands-14#entry-api-uo-getscriptslist) · [한국어](KO-UO-Commands-13#entry-api-uo-getscriptslist)

<a name="entry-api-uo-getscriptslist-uogetscriptslist"></a>
## UO.GetScriptsList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getscriptslist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetScriptsList();
```

Возвращает текущие числовые индексы скриптов.

<a name="entry-api-uo-getscriptslist-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getscriptslist-возвращает"></a>
### Возвращает

Array из int: индексы 0..N-1 либо пустой массив. Элементы — числа, а не имена и не текстовые записи.

<a name="entry-api-uo-getscriptslist-поведение"></a>
### Поведение

- Учитываются выполняющиеся и приостановленные запуски; завершённые и получившие запрос отмены исключаются. Работающий скрипт обычно учитывает и себя. Просто загруженная вкладка IDE запуском не считается.
- Индексы — текущие позиции в порядке запуска. Запуск/остановка скриптов могут сдвинуть позиции. Разные вызовы не образуют общий атомарный снимок; перед последующей командой управления перечитайте список.
- GetScriptsList даёт индексы, GetScriptsCount — количество, GetScriptState — код из трёх состояний. Не подменяйте одно другим и не считайте любой ненулевой результат значением true.
- Аргументов нет. Каждое число передавайте в соответствующий getter имени, пути или состояния. Полученный массив — отдельный снимок; его изменение не управляет скриптами.

<a name="entry-api-uo-getscriptslist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getscriptslist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetScriptsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getscriptslist-1-первый-вызов-и-результат--прямой-скрипт"></a>
#### 1. Первый вызов и результат — прямой скрипт

**Параметры и ход выполнения:**

- Запускайте приведённый C#-скрипт. Число 0, где оно передано, обозначает индекс; пустые скобки означают отсутствие аргументов. Текст Print — только сообщение примера.
- Аргументов нет. Каждое число передавайте в соответствующий getter имени, пути или состояния. Полученный массив — отдельный снимок; его изменение не управляет скриптами.
- Array из int: индексы 0..N-1 либо пустой массив. Элементы — числа, а не имена и не текстовые записи.

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

<a name="entry-api-uo-getscriptslist-2-использование-в-цикле-или-условии--функция-сценария"></a>
#### 2. Использование в цикле или условии — функция сценария

**Параметры и ход выполнения:**

- Это отдельный пример совместного использования команд. Индексация массива начинается с нуля; перед обращением проверяйте длину. UO.Wait(250), где он используется, ждёт 250 миллисекунд.
- Аргументов нет. Каждое число передавайте в соответствующий getter имени, пути или состояния. Полученный массив — отдельный снимок; его изменение не управляет скриптами.
- Array из int: индексы 0..N-1 либо пустой массив. Элементы — числа, а не имена и не текстовые записи.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var indices = UO.GetScriptsList();
    if (Truth(ArrayLength(indices) > 0))
    {
        var firstIndex = indices[0];
        UO.Print(UO.GetScriptPath(firstIndex));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getscriptslist-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Под Main приведена функция целиком. Её параметры и результат объясняются отдельно от API-команды, которую она вызывает.
- FindNamedScript перебирает текущие индексы и возвращает первое точное совпадение отображаемого имени либо -1. Имена могут повторяться, индексы могут позже сдвинуться.
- Array из int: индексы 0..N-1 либо пустой массив. Элементы — числа, а не имена и не текстовые записи.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var index = FindNamedScript("Mining");
        if (Truth(index >= 0))
        {
            UO.Print(Convert.ToString(index));
        }
        else
        {
            UO.Print("Name not found");
        }

        return null;
    }

    dynamic FindNamedScript(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getscriptslist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getscriptslist-uogetscriptslist--uogetscriptslist"></a>
#### `UO.GetScriptsList()` — `UO.GetScriptsList()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-2#helper-29d518509a5bdef2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`](RU-Runtime-Helpers-8#helper-81fff8c572040f2d): `bridge.GetScriptsList()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptslist": return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getserial"></a>

[Українська](UO-Commands-16#entry-api-uo-getserial) · [Русский](RU-UO-Commands-16#entry-api-uo-getserial) · [English](EN-UO-Commands-12#entry-api-uo-getserial) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getserial) · [Français](FR-UO-Commands-13#entry-api-uo-getserial) · [Italiano](IT-UO-Commands-13#entry-api-uo-getserial) · [Español](ES-UO-Commands-13#entry-api-uo-getserial) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getserial) · [日本語](JA-UO-Commands-14#entry-api-uo-getserial) · [한국어](KO-UO-Commands-13#entry-api-uo-getserial)

<a name="entry-api-uo-getserial-uogetserial"></a>
## UO.GetSerial

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getserial-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetSerial();
string UO.GetSerial(object? id);
```

Разрешает имя объекта в его serial и форматирует serial как hex-строку.

<a name="entry-api-uo-getserial-параметры"></a>
### Параметры

- `id` — Необязательная строка: стандартный алиас, имя AddObject или числовой текст (десятичный/hex). Без аргумента используется serial текущего персонажа.

<a name="entry-api-uo-getserial-возвращает"></a>
### Возвращает

string вида "0x40001234" — уникальный serial/ID объекта, восемь hex-цифр после 0x. Неразрешённое имя даёт "0x00000000". Это не type. Числовой текст форматируется даже если такой объект не загружен; GetSerial сам по себе не проверяет Exists.

<a name="entry-api-uo-getserial-поведение"></a>
### Поведение

- Имена алиасов читаются из текущего состояния скрипта/клиента. Сохранённая строка serial не меняется автоматически, если алиас впоследствии указывает на другой объект.

<a name="entry-api-uo-getserial-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getserial-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getserial-1-получить-id-своего-персонажа--прямой-скрипт"></a>
#### 1. Получить ID своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет, выбран self.
- serial — hex-строка. Значение 0x00000000 означает отсутствие serial персонажа.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="entry-api-uo-getserial-2-безопасно-использовать-последнее-выбранное-имя--функция-сценария"></a>
#### 2. Безопасно использовать последнее выбранное имя — функция сценария

**Параметры и ход выполнения:**

- id="lasttarget" разрешается в serial последней цели.
- Exists проверяет наличие объекта, GetName читает его известное клиенту имя.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getserial-3-сравнить-числовые-представления--класс-сценария"></a>
#### 3. Сравнить числовые представления — класс сценария

**Параметры и ход выполнения:**

- id — строка с десятичным serial 1073746484.
- Результат 0x40001234 показывает форматирование. Это пример числа, он не создаёт объект и не гарантирует его наличие.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getserial-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getserial-uogetserial--uogetserial"></a>
#### `UO.GetSerial()` — `UO.GetSerial()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](RU-Runtime-Helpers-0#helper-07f22fdbc32123e6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

<a name="entry-api-uo-getserial-uogetserialid--uogetserialstring"></a>
#### `UO.GetSerial(id)` — `UO.GetSerial(String)`

**Параметры:** `id` (String)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](RU-Runtime-Helpers-F#helper-f6aaa9b12f9ebb7d).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsex"></a>

[Українська](UO-Commands-16#entry-api-uo-getsex) · [Русский](RU-UO-Commands-16#entry-api-uo-getsex) · [English](EN-UO-Commands-12#entry-api-uo-getsex) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getsex) · [Français](FR-UO-Commands-13#entry-api-uo-getsex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getsex) · [Español](ES-UO-Commands-13#entry-api-uo-getsex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsex) · [日本語](JA-UO-Commands-14#entry-api-uo-getsex) · [한국어](KO-UO-Commands-13#entry-api-uo-getsex)

<a name="entry-api-uo-getsex-uogetsex"></a>
## UO.GetSex

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getsex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetSex();
```

Читает код пола и расы из модели клиента.

<a name="entry-api-uo-getsex-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getsex-возвращает"></a>
### Возвращает

int — совместимый код: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Без персонажа также 0, поэтому для наличия проверяйте Exists(self). Это не простой bool female.

<a name="entry-api-uo-getsex-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getsex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getsex-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getsex-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Код пола и расы сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.GetSex();
UO.Print("GetSex: " + Convert.ToString(value));
```

<a name="entry-api-uo-getsex-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Код пола и расы используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetSex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsex-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: код пола и расы. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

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
        var before = UO.GetSex();
        await Delay(1000);
        var after = UO.GetSex();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsex-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getsex-uogetsex--uogetsex"></a>
#### `UO.GetSex()` — `UO.GetSex()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetSex]`](RU-Runtime-Helpers-9#helper-9df7e57821925d77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](RU-Runtime-Helpers-1#helper-1d76d6b205b0b213): `bridge.Sex`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Sex
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getshoplist"></a>

[Українська](UO-Commands-16#entry-api-uo-getshoplist) · [Русский](RU-UO-Commands-16#entry-api-uo-getshoplist) · [English](EN-UO-Commands-12#entry-api-uo-getshoplist) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getshoplist) · [Français](FR-UO-Commands-14#entry-api-uo-getshoplist) · [Italiano](IT-UO-Commands-13#entry-api-uo-getshoplist) · [Español](ES-UO-Commands-13#entry-api-uo-getshoplist) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getshoplist) · [日本語](JA-UO-Commands-14#entry-api-uo-getshoplist) · [한국어](KO-UO-Commands-14#entry-api-uo-getshoplist)

<a name="entry-api-uo-getshoplist-uogetshoplist"></a>
## UO.GetShopList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getshoplist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetShopList();
```

Читает товары последнего активного предложения NPC-продавца. Позволяет проверить тип, количество и цену перед покупкой или продажей.

<a name="entry-api-uo-getshoplist-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getshoplist-возвращает"></a>
### Возвращает

Array of string — массив строк, индексы от 0. Каждая строка: serial|graphic|hue|amount|price|name. Serial — ID конкретной позиции, graphic — тип, hue — цвет; первые три поля записаны в 0x-формате. Amount — доступные единицы за вычетом черновика в окне, price — цена одной единицы, name — имя. Это не список serial и не bool. Если предложения нет, массив пуст. Имя может содержать |: первые пять разделителей задают поля, остальное является именем.

<a name="entry-api-uo-getshoplist-поведение"></a>
### Поведение

- Сначала обычным игровым действием откройте покупку или продажу у нужного NPC и дождитесь предложения сервера. Эти команды сами не ищут продавца, не открывают торговлю, не задают цену личному vendor и не переносят вещи между сундуками. ID продавца параметром не передаётся: при нескольких предложениях используется последнее.
- В менеджере предложение хранится в игровом сеансе. Закрытие графического клиента сохраняет предложение и черновик, открытие восстанавливает окно. Закрытие самого магазина, ответ, закрытие сервером или разрыв соединения убирают предложение. Автопокупка/автопродажа BadNewbie может обработать его раньше скрипта.
- Чтение не отправляет запросов серверу. Это снимок уже полученного предложения, не гарантия текущего запаса NPC. Поле количества отражает единицы, а не число строк/стопок. ArrayLength(rows) считает позиции. Цены здесь читает GetShopList; SendShopReply не принимает цену.
- Явный список заменяет черновик, не прибавляется к нему. Повтор одного serial суммирует количество; итог ограничен полным количеством позиции в предложении. Неизвестный serial, неверное или неположительное количество отклоняют весь ответ до отправки, сохраняя предложение. При отсутствии предложения SendShopReply сообщает об ошибке. Строка "0" не является командой отмены; используйте "".

<a name="entry-api-uo-getshoplist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getshoplist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getshoplist-1-разобрать-первую-позицию--прямой-скрипт"></a>
#### 1. Разобрать первую позицию — прямой скрипт

**Параметры и ход выполнения:**

- GetWord использует индекс от 0: 0 — serial, 1 — graphic, 2 — hue, 3 — количество, 4 — цена. Перед rows[0] проверяется длина массива.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="entry-api-uo-getshoplist-2-купить-до-десяти-бинтов-по-ограниченной-цене--функция-сценария"></a>
#### 2. Купить до десяти бинтов по ограниченной цене — функция сценария

**Параметры и ход выполнения:**

- Только для заранее открытого предложения ПОКУПКИ. 0x0E21 — бинты, 5 — максимальная цена единицы, 10 — нужное количество. Берётся первая подходящая позиция; точный serial читается из предложения. Код не начинает покупку сам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="entry-api-uo-getshoplist-3-посчитать-доступный-запас-выбранного-типа--класс-сценария"></a>
#### 3. Посчитать доступный запас выбранного типа — класс сценария

**Параметры и ход выполнения:**

- Вспомогательная функция приведена полностью: суммирует поле amount всех позиций указанного типа. При пустом предложении возвращает 0; это количество доступных единиц, не число животных или предметов на персонаже.

<a name="entry-api-uo-getshoplist-shop-lists--списки-покупки-и-продажи"></a>
### Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](RU-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getshoplist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](RU-Runtime-Helpers-3#helper-379443e621178acc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](RU-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillcap"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillcap) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillcap) · [English](EN-UO-Commands-12#entry-api-uo-getskillcap) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillcap) · [Français](FR-UO-Commands-14#entry-api-uo-getskillcap) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillcap) · [Español](ES-UO-Commands-13#entry-api-uo-getskillcap) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillcap) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillcap) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillcap)

<a name="entry-api-uo-getskillcap-uogetskillcap"></a>
## UO.GetSkillCap

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getskillcap-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
double UO.GetSkillCap(object? skillName);
```

Читает предел навыка, полученный от сервера.

<a name="entry-api-uo-getskillcap-параметры"></a>
### Параметры

- `skillName` — Обязательный навык: имя из данных клиента, например "Mining" или "Animal Lore", либо десятичный индекс от 0 до Skills.Length−1, числом или строкой. Регистр имени не важен, крайние пробелы удаляются, _ заменяется пробелом. Индекс не является ID предмета или индексом от 1. Числовая строка всегда означает индекс.

<a name="entry-api-uo-getskillcap-возвращает"></a>
### Возвращает

double (Double) — очки навыка с шагом 0,1, например 95,1, а не 951. Поле CapFixed делится на 10 непосредственно в Double. 0 означает нулевой навык либо отсутствие персонажа/навыка. Результат не bool. Legacy SkillVal/BaseVal имеют другой масштаб — не смешивайте эти семейства.

<a name="entry-api-uo-getskillcap-поведение"></a>
### Поведение

- Чтение выполняется через Invoke на игровом потоке по уже полученным данным; сетевые пакеты не отправляются. Навык не используется и не тренируется. Два запроса — два отдельных снимка.
- Обязательный навык: имя из данных клиента, например "Mining" или "Animal Lore", либо десятичный индекс от 0 до Skills.Length−1, числом или строкой. Регистр имени не важен, крайние пробелы удаляются, _ заменяется пробелом. Индекс не является ID предмета или индексом от 1. Числовая строка всегда означает индекс.
- ExecuteClientApiCompatibility выбирает ветку команды. Text читает селектор навыка, Arg — числовые номера и режимы. Непреобразуемый аргумент может завершить вызов ошибкой преобразования.

<a name="entry-api-uo-getskillcap-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getskillcap-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetSkillCap("Mining");
UO.Print("GetSkillCap: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillcap-1-прочитать-и-вывести--прямой-скрипт"></a>
#### 1. Прочитать и вывести — прямой скрипт

**Параметры и ход выполнения:**

- В примере явно заданы selector и, при записи, mode. Первая строка выбирает навык по имени или характеристику по номеру. Print только выводит результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillCap(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillcap-2-применить-в-условии-или-сравнении--функция-сценария"></a>
#### 2. Применить в условии или сравнении — функция сценария

**Параметры и ход выполнения:**

- Порог 95.1 и режимы 0/1/2 заданы для примера. −1 проверяется до изменения режима. После записи читается только локальная копия; это не ожидание ответа сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCap("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillcap-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Весь код помощника приведён ниже Main. selector выбирает навык/характеристику, mode задаёт режим записи. ReadValue/ReadMode возвращают исходное число; ApplyMode проверяет аргументы, выполняет действие и не возвращает значение. UO.Wait(1000) в примере чтения разделяет два снимка.

<a name="entry-api-uo-getskillcap-skills--навыки"></a>
### Skills / Навыки

[Skills / Навыки](RU-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCap(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillcap-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getskillcap-uogetskillcapskillname--uogetskillcapany"></a>
#### `UO.GetSkillCap(skillName)` — `UO.GetSkillCap(Any)`

**Параметры:** `skillName` (Any)

**Результат:** `double` / `Decimal`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-41bd3a14bc8cc243).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](RU-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillcurrentvalue"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillcurrentvalue) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillcurrentvalue) · [English](EN-UO-Commands-12#entry-api-uo-getskillcurrentvalue) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [Français](FR-UO-Commands-14#entry-api-uo-getskillcurrentvalue) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [Español](ES-UO-Commands-13#entry-api-uo-getskillcurrentvalue) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillcurrentvalue) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillcurrentvalue) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillcurrentvalue)

<a name="entry-api-uo-getskillcurrentvalue-uogetskillcurrentvalue"></a>
## UO.GetSkillCurrentValue

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getskillcurrentvalue-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
double UO.GetSkillCurrentValue(object? skillName);
```

Читает эффективное значение навыка с модификаторами.

<a name="entry-api-uo-getskillcurrentvalue-параметры"></a>
### Параметры

- `skillName` — Обязательный навык: имя из данных клиента, например "Mining" или "Animal Lore", либо десятичный индекс от 0 до Skills.Length−1, числом или строкой. Регистр имени не важен, крайние пробелы удаляются, _ заменяется пробелом. Индекс не является ID предмета или индексом от 1. Числовая строка всегда означает индекс.

<a name="entry-api-uo-getskillcurrentvalue-возвращает"></a>
### Возвращает

double (Double) — очки навыка с шагом 0,1, например 95,1, а не 951. Поле ValueFixed делится на 10 непосредственно в Double. 0 означает нулевой навык либо отсутствие персонажа/навыка. Результат не bool. Legacy SkillVal/BaseVal имеют другой масштаб — не смешивайте эти семейства.

<a name="entry-api-uo-getskillcurrentvalue-поведение"></a>
### Поведение

- Чтение выполняется через Invoke на игровом потоке по уже полученным данным; сетевые пакеты не отправляются. Навык не используется и не тренируется. Два запроса — два отдельных снимка.
- Обязательный навык: имя из данных клиента, например "Mining" или "Animal Lore", либо десятичный индекс от 0 до Skills.Length−1, числом или строкой. Регистр имени не важен, крайние пробелы удаляются, _ заменяется пробелом. Индекс не является ID предмета или индексом от 1. Числовая строка всегда означает индекс.
- ExecuteClientApiCompatibility выбирает ветку команды. Text читает селектор навыка, Arg — числовые номера и режимы. Непреобразуемый аргумент может завершить вызов ошибкой преобразования.

<a name="entry-api-uo-getskillcurrentvalue-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getskillcurrentvalue-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetSkillCurrentValue("Mining");
UO.Print("GetSkillCurrentValue: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillcurrentvalue-1-прочитать-и-вывести--прямой-скрипт"></a>
#### 1. Прочитать и вывести — прямой скрипт

**Параметры и ход выполнения:**

- В примере явно заданы selector и, при записи, mode. Первая строка выбирает навык по имени или характеристику по номеру. Print только выводит результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillcurrentvalue-2-применить-в-условии-или-сравнении--функция-сценария"></a>
#### 2. Применить в условии или сравнении — функция сценария

**Параметры и ход выполнения:**

- Порог 95.1 и режимы 0/1/2 заданы для примера. −1 проверяется до изменения режима. После записи читается только локальная копия; это не ожидание ответа сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillcurrentvalue-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Весь код помощника приведён ниже Main. selector выбирает навык/характеристику, mode задаёт режим записи. ReadValue/ReadMode возвращают исходное число; ApplyMode проверяет аргументы, выполняет действие и не возвращает значение. UO.Wait(1000) в примере чтения разделяет два снимка.

<a name="entry-api-uo-getskillcurrentvalue-skills--навыки"></a>
### Skills / Навыки

[Skills / Навыки](RU-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillcurrentvalue-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getskillcurrentvalue-uogetskillcurrentvalueskillname--uogetskillcurrentvalueany"></a>
#### `UO.GetSkillCurrentValue(skillName)` — `UO.GetSkillCurrentValue(Any)`

**Параметры:** `skillName` (Any)

**Результат:** `double` / `Decimal`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-1cc8aa1bae70065b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](RU-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskilllockstate"></a>

[Українська](UO-Commands-16#entry-api-uo-getskilllockstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getskilllockstate) · [English](EN-UO-Commands-12#entry-api-uo-getskilllockstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskilllockstate) · [Français](FR-UO-Commands-14#entry-api-uo-getskilllockstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskilllockstate) · [Español](ES-UO-Commands-13#entry-api-uo-getskilllockstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskilllockstate) · [日本語](JA-UO-Commands-14#entry-api-uo-getskilllockstate) · [한국어](KO-UO-Commands-14#entry-api-uo-getskilllockstate)

<a name="entry-api-uo-getskilllockstate-uogetskilllockstate"></a>
## UO.GetSkillLockState

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getskilllockstate-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetSkillLockState(object? skillName);
```

Читает локальный режим изменения навыка.

<a name="entry-api-uo-getskilllockstate-параметры"></a>
### Параметры

- `skillName` — Обязательный навык: имя из данных клиента, например "Mining" или "Animal Lore", либо десятичный индекс от 0 до Skills.Length−1, числом или строкой. Регистр имени не важен, крайние пробелы удаляются, _ заменяется пробелом. Индекс не является ID предмета или индексом от 1. Числовая строка всегда означает индекс.

<a name="entry-api-uo-getskilllockstate-возвращает"></a>
### Возвращает

int: 0 — повышение, 1 — понижение, 2 — блокировка. Это код режима, не true/false. Для неизвестного навыка или отсутствующего персонажа возвращается −1.

<a name="entry-api-uo-getskilllockstate-поведение"></a>
### Поведение

- Чтение выполняется через Invoke на игровом потоке по уже полученным данным; сетевые пакеты не отправляются. Навык не используется и не тренируется. Два запроса — два отдельных снимка.
- Обязательный навык: имя из данных клиента, например "Mining" или "Animal Lore", либо десятичный индекс от 0 до Skills.Length−1, числом или строкой. Регистр имени не важен, крайние пробелы удаляются, _ заменяется пробелом. Индекс не является ID предмета или индексом от 1. Числовая строка всегда означает индекс.
- ExecuteClientApiCompatibility выбирает ветку команды. Text читает селектор навыка, Arg — числовые номера и режимы. Непреобразуемый аргумент может завершить вызов ошибкой преобразования.

<a name="entry-api-uo-getskilllockstate-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getskilllockstate-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetSkillLockState("Mining");
UO.Print("GetSkillLockState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskilllockstate-1-прочитать-и-вывести--прямой-скрипт"></a>
#### 1. Прочитать и вывести — прямой скрипт

**Параметры и ход выполнения:**

- В примере явно заданы selector и, при записи, mode. Первая строка выбирает навык по имени или характеристику по номеру. Print только выводит результат.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="entry-api-uo-getskilllockstate-2-применить-в-условии-или-сравнении--функция-сценария"></a>
#### 2. Применить в условии или сравнении — функция сценария

**Параметры и ход выполнения:**

- Порог 95.1 и режимы 0/1/2 заданы для примера. −1 проверяется до изменения режима. После записи читается только локальная копия; это не ожидание ответа сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetSkillLockState("Mining");
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskilllockstate-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Весь код помощника приведён ниже Main. selector выбирает навык/характеристику, mode задаёт режим записи. ReadValue/ReadMode возвращают исходное число; ApplyMode проверяет аргументы, выполняет действие и не возвращает значение. UO.Wait(1000) в примере чтения разделяет два снимка.

<a name="entry-api-uo-getskilllockstate-skills--навыки"></a>
### Skills / Навыки

[Skills / Навыки](RU-Skill-Catalog)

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskilllockstate-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getskilllockstate-uogetskilllockstateskillname--uogetskilllockstateany"></a>
#### `UO.GetSkillLockState(skillName)` — `UO.GetSkillLockState(Any)`

**Параметры:** `skillName` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e84fb89f2c16a4fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](RU-Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getskillvalue"></a>

[Українська](UO-Commands-16#entry-api-uo-getskillvalue) · [Русский](RU-UO-Commands-16#entry-api-uo-getskillvalue) · [English](EN-UO-Commands-12#entry-api-uo-getskillvalue) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getskillvalue) · [Français](FR-UO-Commands-14#entry-api-uo-getskillvalue) · [Italiano](IT-UO-Commands-13#entry-api-uo-getskillvalue) · [Español](ES-UO-Commands-13#entry-api-uo-getskillvalue) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getskillvalue) · [日本語](JA-UO-Commands-14#entry-api-uo-getskillvalue) · [한국어](KO-UO-Commands-14#entry-api-uo-getskillvalue)

<a name="entry-api-uo-getskillvalue-uogetskillvalue"></a>
## UO.GetSkillValue

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getskillvalue-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
double UO.GetSkillValue(object? skillName);
```

Читает базовое значение навыка без модификаторов.

<a name="entry-api-uo-getskillvalue-параметры"></a>
### Параметры

- `skillName` — Обязательный навык: имя из данных клиента, например "Mining" или "Animal Lore", либо десятичный индекс от 0 до Skills.Length−1, числом или строкой. Регистр имени не важен, крайние пробелы удаляются, _ заменяется пробелом. Индекс не является ID предмета или индексом от 1. Числовая строка всегда означает индекс.

<a name="entry-api-uo-getskillvalue-возвращает"></a>
### Возвращает

double (Double) — очки навыка с шагом 0,1, например 95,1, а не 951. Поле BaseFixed делится на 10 непосредственно в Double. 0 означает нулевой навык либо отсутствие персонажа/навыка. Результат не bool. Legacy SkillVal/BaseVal имеют другой масштаб — не смешивайте эти семейства.

<a name="entry-api-uo-getskillvalue-поведение"></a>
### Поведение

- Чтение выполняется через Invoke на игровом потоке по уже полученным данным; сетевые пакеты не отправляются. Навык не используется и не тренируется. Два запроса — два отдельных снимка.
- Обязательный навык: имя из данных клиента, например "Mining" или "Animal Lore", либо десятичный индекс от 0 до Skills.Length−1, числом или строкой. Регистр имени не важен, крайние пробелы удаляются, _ заменяется пробелом. Индекс не является ID предмета или индексом от 1. Числовая строка всегда означает индекс.
- ExecuteClientApiCompatibility выбирает ветку команды. Text читает селектор навыка, Arg — числовые номера и режимы. Непреобразуемый аргумент может завершить вызов ошибкой преобразования.

<a name="entry-api-uo-getskillvalue-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getskillvalue-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetSkillValue("Mining");
UO.Print("GetSkillValue: " + Convert.ToString(result));
```

<a name="entry-api-uo-getskillvalue-1-прочитать-и-вывести--прямой-скрипт"></a>
#### 1. Прочитать и вывести — прямой скрипт

**Параметры и ход выполнения:**

- В примере явно заданы selector и, при записи, mode. Первая строка выбирает навык по имени или характеристику по номеру. Print только выводит результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-getskillvalue-2-применить-в-условии-или-сравнении--функция-сценария"></a>
#### 2. Применить в условии или сравнении — функция сценария

**Параметры и ход выполнения:**

- Порог 95.1 и режимы 0/1/2 заданы для примера. −1 проверяется до изменения режима. После записи читается только локальная копия; это не ожидание ответа сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getskillvalue-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Весь код помощника приведён ниже Main. selector выбирает навык/характеристику, mode задаёт режим записи. ReadValue/ReadMode возвращают исходное число; ApplyMode проверяет аргументы, выполняет действие и не возвращает значение. UO.Wait(1000) в примере чтения разделяет два снимка.

<a name="entry-api-uo-getskillvalue-skills--навыки"></a>
### Skills / Навыки

[Skills / Навыки](RU-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getskillvalue-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getskillvalue-uogetskillvalueskillname--uogetskillvalueany"></a>
#### `UO.GetSkillValue(skillName)` — `UO.GetSkillValue(Any)`

**Параметры:** `skillName` (Any)

**Результат:** `double` / `Decimal`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-587fbf94ab7ebb1c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](RU-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstam"></a>

[Українська](UO-Commands-16#entry-api-uo-getstam) · [Русский](RU-UO-Commands-16#entry-api-uo-getstam) · [English](EN-UO-Commands-12#entry-api-uo-getstam) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstam) · [Français](FR-UO-Commands-14#entry-api-uo-getstam) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstam) · [Español](ES-UO-Commands-13#entry-api-uo-getstam) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstam) · [日本語](JA-UO-Commands-14#entry-api-uo-getstam) · [한국어](KO-UO-Commands-14#entry-api-uo-getstam)

<a name="entry-api-uo-getstam-uogetstam"></a>
## UO.GetStam

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstam-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetStam();
dynamic UO.GetStam(object? objID);
```

Читает текущую выносливость из локальной модели.

<a name="entry-api-uo-getstam-параметры"></a>
### Параметры

- `objID` — Необязательный объект в показанных формах: serial числом/hex-строкой, self, lasttarget или зарегистрированное имя AddObject. Это не type. Без аргумента читается self. Неизвестный текст в некоторых формах вызывает ошибку преобразования; проверяйте имя перед вызовом.

<a name="entry-api-uo-getstam-возвращает"></a>
### Возвращает

int — значение поля Stamina, не процент и не bool. 0 бывает настоящим значением или признаком отсутствующих данных. Нулевой максимум нельзя использовать как делитель. У чужого mobile значения могут быть неизвестны. HP/HitsMax могут содержать относительную шкалу сервера вместо точных очков. HP=0 не доказывает смерть; для этого есть Dead/IsDead.

<a name="entry-api-uo-getstam-поведение"></a>
### Поведение

- Команда не открывает status и не запрашивает обновление сервера. Клиент только читает уже загруженные данные. Не меняет характеристики и не отправляет пакеты.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.
- При чтении объекта World.Get отвергает отсутствующий или IsDestroyed и получается 0. HP/HitsMax читаются у Entity, включая предметы с этими полями; Mana/Stamina — только у Mobile. Без аргумента читается self. Одноимённый вариант без параметров не обязательно имеет вариант с ID: смотрите сигнатуры.
- Чтение без аргументов тоже возвращает 0 для отсутствующего или уничтоженного Player. Это относится и к прямым Mana/Stamina и их максимумам, а не только к формам через World.Get. Присутствующий мёртвый персонаж может сохранять значения.

<a name="entry-api-uo-getstam-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstam-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetStam();
UO.Print("GetStam: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstam-1-вывести-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов читает self. value сохраняет одно число, Convert.ToString преобразует его только для сообщения.

```csharp
var value = UO.GetStam();
UO.Print("GetStam: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstam-2-применить-значение-в-проверке-или-расчёте--функция-сценария"></a>
#### 2. Применить значение в проверке или расчёте — функция сценария

**Параметры и ход выполнения:**

- Показан прикладной порог или расчёт для этого поля. Числа в условии — настройки примера, не пределы сервера. Перед делением на максимум проверяется его положительность.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetStam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstam-3-полная-вспомогательная-функция-readvalue--класс-сценария"></a>
#### 3. Полная вспомогательная функция ReadValue — класс сценария

**Параметры и ход выполнения:**

- lasttarget — ранее выбранный объект; Exists проверяет наличие. obj — единственный параметр ReadValue. Функция возвращает число команды без изменений и приведена целиком.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Exists("lasttarget")))
        {
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetStam(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstam-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstam-uogetstam--uogetstam"></a>
#### `UO.GetStam()` — `UO.GetStam()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStam]`](RU-Runtime-Helpers-1#helper-1e33f9c4cfea6f7f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](RU-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstam-uogetstamobjid--uogetstamany"></a>
#### `UO.GetStam(objID)` — `UO.GetStam(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-fd4389d20cfb353e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`](RU-Runtime-Helpers-B#helper-bb0f8ec9e3c6066a): `bridge.GetStamina(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](RU-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstam": return new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstamina"></a>

[Українська](UO-Commands-16#entry-api-uo-getstamina) · [Русский](RU-UO-Commands-16#entry-api-uo-getstamina) · [English](EN-UO-Commands-12#entry-api-uo-getstamina) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstamina) · [Français](FR-UO-Commands-14#entry-api-uo-getstamina) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstamina) · [Español](ES-UO-Commands-13#entry-api-uo-getstamina) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstamina) · [日本語](JA-UO-Commands-14#entry-api-uo-getstamina) · [한국어](KO-UO-Commands-14#entry-api-uo-getstamina)

<a name="entry-api-uo-getstamina-uogetstamina"></a>
## UO.GetStamina

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstamina-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetStamina();
```

Читает текущую выносливость из локальной модели.

<a name="entry-api-uo-getstamina-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getstamina-возвращает"></a>
### Возвращает

int — значение поля Stamina, не процент и не bool. 0 бывает настоящим значением или признаком отсутствующих данных. Нулевой максимум нельзя использовать как делитель. У чужого mobile значения могут быть неизвестны. HP/HitsMax могут содержать относительную шкалу сервера вместо точных очков. HP=0 не доказывает смерть; для этого есть Dead/IsDead.

<a name="entry-api-uo-getstamina-поведение"></a>
### Поведение

- Команда не открывает status и не запрашивает обновление сервера. Клиент только читает уже загруженные данные. Не меняет характеристики и не отправляет пакеты.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.
- При чтении объекта World.Get отвергает отсутствующий или IsDestroyed и получается 0. HP/HitsMax читаются у Entity, включая предметы с этими полями; Mana/Stamina — только у Mobile. Без аргумента читается self. Одноимённый вариант без параметров не обязательно имеет вариант с ID: смотрите сигнатуры.
- Чтение без аргументов тоже возвращает 0 для отсутствующего или уничтоженного Player. Это относится и к прямым Mana/Stamina и их максимумам, а не только к формам через World.Get. Присутствующий мёртвый персонаж может сохранять значения.

<a name="entry-api-uo-getstamina-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstamina-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetStamina();
UO.Print("GetStamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstamina-1-вывести-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов читает self. value сохраняет одно число, Convert.ToString преобразует его только для сообщения.

```csharp
var value = UO.GetStamina();
UO.Print("GetStamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstamina-2-применить-значение-в-проверке-или-расчёте--функция-сценария"></a>
#### 2. Применить значение в проверке или расчёте — функция сценария

**Параметры и ход выполнения:**

- Показан прикладной порог или расчёт для этого поля. Числа в условии — настройки примера, не пределы сервера. Перед делением на максимум проверяется его положительность.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetStamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstamina-3-полная-вспомогательная-функция-readvalue--класс-сценария"></a>
#### 3. Полная вспомогательная функция ReadValue — класс сценария

**Параметры и ход выполнения:**

- У этого имени нет формы с ID. ReadValue без параметров читает self; два вызова разделены UO.Wait(1000). Сравнение двух снимков может пропустить промежуточные изменения.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.GetStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstamina-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstamina-uogetstamina--uogetstamina"></a>
#### `UO.GetStamina()` — `UO.GetStamina()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStamina]`](RU-Runtime-Helpers-6#helper-6620a19ea778dc7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](RU-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatlockstate"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatlockstate) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatlockstate) · [English](EN-UO-Commands-12#entry-api-uo-getstatlockstate) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatlockstate) · [Français](FR-UO-Commands-14#entry-api-uo-getstatlockstate) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatlockstate) · [Español](ES-UO-Commands-13#entry-api-uo-getstatlockstate) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatlockstate) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatlockstate) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatlockstate)

<a name="entry-api-uo-getstatlockstate-uogetstatlockstate"></a>
## UO.GetStatLockState

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstatlockstate-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetStatLockState(object? statNum);
```

Читает локальный режим изменения характеристики.

<a name="entry-api-uo-getstatlockstate-параметры"></a>
### Параметры

- `statNum` — Обязательный номер характеристики: 0 — STR, 1 — DEX, 2 — INT. Это не её текущее значение и не название строкой.

<a name="entry-api-uo-getstatlockstate-возвращает"></a>
### Возвращает

int: 0 — повышение, 1 — понижение, 2 — блокировка. Это код режима, не true/false. Для номера вне 0..2 возвращается −1. Если персонаж отсутствует, допустимый номер возвращает 0 по умолчанию; это не подтверждение состояния сервера.

<a name="entry-api-uo-getstatlockstate-поведение"></a>
### Поведение

- Чтение выполняется через Invoke на игровом потоке по уже полученным данным; сетевые пакеты не отправляются. Навык не используется и не тренируется. Два запроса — два отдельных снимка.
- Обязательный номер характеристики: 0 — STR, 1 — DEX, 2 — INT. Это не её текущее значение и не название строкой.
- ExecuteClientApiCompatibility выбирает ветку команды. Text читает селектор навыка, Arg — числовые номера и режимы. Непреобразуемый аргумент может завершить вызов ошибкой преобразования.

<a name="entry-api-uo-getstatlockstate-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstatlockstate-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetStatLockState(0);
UO.Print("GetStatLockState: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstatlockstate-1-прочитать-и-вывести--прямой-скрипт"></a>
#### 1. Прочитать и вывести — прямой скрипт

**Параметры и ход выполнения:**

- В примере явно заданы selector и, при записи, mode. Первая строка выбирает навык по имени или характеристику по номеру. Print только выводит результат.

```csharp
var selector = 0;
var mode = UO.GetStatLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="entry-api-uo-getstatlockstate-2-применить-в-условии-или-сравнении--функция-сценария"></a>
#### 2. Применить в условии или сравнении — функция сценария

**Параметры и ход выполнения:**

- Порог 95.1 и режимы 0/1/2 заданы для примера. −1 проверяется до изменения режима. После записи читается только локальная копия; это не ожидание ответа сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetStatLockState(0);
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatlockstate-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Весь код помощника приведён ниже Main. selector выбирает навык/характеристику, mode задаёт режим записи. ReadValue/ReadMode возвращают исходное число; ApplyMode проверяет аргументы, выполняет действие и не возвращает значение. UO.Wait(1000) в примере чтения разделяет два снимка.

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
        var before = ReadMode(0);
        await Delay(1000);
        var after = ReadMode(0);
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetStatLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatlockstate-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstatlockstate-uogetstatlockstatestatnum--uogetstatlockstateany"></a>
#### `UO.GetStatLockState(statNum)` — `UO.GetStatLockState(Any)`

**Параметры:** `statNum` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-413947896508f798).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](RU-Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstaticart"></a>

[Українська](UO-Commands-16#entry-api-uo-getstaticart) · [Русский](RU-UO-Commands-16#entry-api-uo-getstaticart) · [English](EN-UO-Commands-13#entry-api-uo-getstaticart) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstaticart) · [Français](FR-UO-Commands-14#entry-api-uo-getstaticart) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstaticart) · [Español](ES-UO-Commands-13#entry-api-uo-getstaticart) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstaticart) · [日本語](JA-UO-Commands-15#entry-api-uo-getstaticart) · [한국어](KO-UO-Commands-14#entry-api-uo-getstaticart)

<a name="entry-api-uo-getstaticart-uogetstaticart"></a>
## UO.GetStaticArt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstaticart-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetStaticArt(object? objType, object? hue);
```

Получает изображение одного Graphic из установленных файлов графики Ultima Online и возвращает его в памяти в формате BMP. Пригодится для проверки своих игровых ресурсов, размеров иконки, чтения цвета пикселя и сравнения окрашенных вариантов предмета. Команда сама не открывает окно, не сохраняет файл и не ищет предметы в мире.

<a name="entry-api-uo-getstaticart-параметры"></a>
### Параметры

- `objType` — Обязательный Graphic/type из раздела static art: целое 0..65535, строка с таким числом или сохранённое имя AddType. Например 0x0EED — арт стопки золота. Это не serial предмета, не map/tile координата и не номер анимации тела. Чтобы получить арт загруженного предмета, передайте UO.GetType(item), где item — его serial. При числовом type вне диапазона получается пустой массив; неизвестное строковое имя вызывает ошибку преобразования.
- `hue` — Обязательное целое значение окраски: 0 — исходные цвета арта; положительное значение — hue из файлов клиента. Числовые строки допустимы, в том числе результат UO.GetColor(item). Значение ограничивается диапазоном 0..65535: отрицательное превращается в 0, слишком большое — в 65535. Здесь -1 НЕ означает любой цвет. Для арта с флагом PartialHue используется частичное окрашивание; для остальных — полное. Результат конкретного hue зависит от загруженной таблицы цветов.

<a name="entry-api-uo-getstaticart-возвращает"></a>
### Возвращает

Array — одномерный массив int, каждый элемент 0..255 представляет один байт полного BMP-файла, начиная с заголовка. Индексация с 0. Это не bool, не ID, не путь, не объект Bitmap и не массив цветов RGB. Пустой массив означает, что числовой type недопустим, арт отсутствует или необходимые игровые файлы не загружены. Перед чтением заголовка проверяйте ArrayLength; пустой массив не равен числу 0.

<a name="entry-api-uo-getstaticart-поведение"></a>
### Поведение

- Нужно ровно два аргумента. Чтение выполняется из локальных ресурсов клиента, без запроса к серверу. Существование предмета в мире не требуется. Для mobile число из GetType означает body; здесь то же число адресует другой раздел ресурсов и не даёт изображение анимации персонажа.
- Формат результата: несжатый 24-bit BMP. Байты [0]=66 и [1]=77 — BM; [2..5] — размер всего файла; [10..13] — начало пикселей, сейчас 54; [14..17] — размер DIB-заголовка, сейчас 40; [18..21] — ширина; [22..25] — положительная высота; [26..27] — 1 плоскость; [28..29] — 24 бита. Многобайтовые числа записаны little-endian.
- Каждый пиксель занимает три байта в порядке B, G, R. Строки идут снизу вверх и дополняются нулевыми байтами до кратности 4. Длина строки = Int((width * 3 + 3) / 4) * 4. Для координат x,y от левого верхнего угла смещение = 54 + (height - 1 - y) * stride + x * 3. Перед доступом проверяйте границы и размер массива.
- Прозрачность исходного арта не сохраняется: BMP здесь не содержит alpha. Прозрачный фон становится чёрным, и отличить его от исходного чёрного пикселя по результату нельзя. Скриншот экрана, масштабирование игрового окна, свет, дальность видимости и координаты предмета не участвуют.
- На каждый вызов формируется массив изображения. Если арт нужен много раз, сохраните результат в переменную и обрабатывайте его повторно. Не вызывайте загрузку/окрашивание для каждого пикселя внутри цикла. Одинаковые параметры и неизменные файлы дают одинаковый результат; разные hue не обязаны менять каждый пиксель, особенно при PartialHue.
- Для реального .bmp нужен двоичный вывод точных байтов без текстового кодирования. Обычный File.WriteLine или JsonSave не создаёт BMP. Примеры ниже обрабатывают массив в памяти и не обещают наличие несуществующего File.WriteBytes.

<a name="entry-api-uo-getstaticart-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstaticart-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstaticart-1-проверить-размер-иконки-перед-собственной-обработкой--прямой-скрипт"></a>
#### 1. Проверить размер иконки перед собственной обработкой — прямой скрипт

**Параметры и ход выполнения:**

- ObjType=0x0EED выбирает ресурс, Hue=0 оставляет исходные цвета. Массив проверяется до чтения смещений 18 и 22. 64 — собственный предел примера, не ограничение команды.
- ArtSizeField — пользовательская функция C#, не команда UO. Складывает четыре байта с весами 1, 256, 65536, 16777216. Скрипт помогает выбрать размер своей ячейки; автоматически гамп не создаёт.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstaticart-2-вычислить-rgb-пикселя-с-учётом-перевёрнутых-строк-bmp--функция-сценария"></a>
#### 2. Вычислить RGB пикселя с учётом перевёрнутых строк BMP — функция сценария

**Параметры и ход выполнения:**

- GetStaticArt возвращает BMP; ArtPixelRGB — отдельная функция примера для этого формата. x=0,y=0 означает левый верхний пиксель изображения, а не координаты мира. Замена height-1-y обязательна из-за порядка строк снизу вверх.
- Функция возвращает RGB int 0..16777215, а -1 использует только как свой признак отсутствия пикселя. Чёрный 0 — действительный цвет, не false и не ошибка. Поэтому проверка if rgb < 0 отделена от if rgb = 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstaticart-3-сравнить-исходную-и-окрашенную-версию-одного-арта--класс-сценария"></a>
#### 3. Сравнить исходную и окрашенную версию одного арта — класс сценария

**Параметры и ход выполнения:**

- 0x1F03 — Graphic робы; 0 и 0x0044 — исходный и выбранный hue. Одинаковый Graphic даёт одинаковые размеры. При пустом результате сравнение не начинается.
- changed считает различающиеся байты цветовых каналов, а не предметы и не число пикселей. Один пиксель может изменить до трёх байтов. PartialHue, таблица цветов и исходные цвета могут оставить часть или всё изображение прежним; это не доказательство ошибки команды.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstaticart-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstaticart-uogetstaticartobjtype-hue--uogetstaticartanyany"></a>
#### `UO.GetStaticArt(objType, hue)` — `UO.GetStaticArt(Any,Any)`

**Параметры:** `objType` (Any), `hue` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-B#helper-bcd5ce84ba1f03d7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](RU-Runtime-Helpers-9#helper-92a5b4644f4a3adb): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictileat"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictileat) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictileat) · [English](EN-UO-Commands-13#entry-api-uo-getstatictileat) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictileat) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictileat) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictileat) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictileat) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictileat) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictileat) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictileat)

<a name="entry-api-uo-getstatictileat-uogetstatictileat"></a>
## UO.GetStaticTileAt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstatictileat-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetStaticTileAt(object? x, object? y, object? index);
dynamic UO.GetStaticTileAt(object? x, object? y, object? map, object? index);
```

Возвращает расширенную запись одной записи над землёй выбранной клетки.

<a name="entry-api-uo-getstatictileat-параметры"></a>
### Параметры

- `x` — X клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `y` — Y клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `map` — Номер карты. Если этот аргумент отсутствует в выбранной форме, используется текущая карта. Реальный клиент читает тайлы только текущей загруженной карты.
- `index` — Порядковый номер записи в результатах GetStaticTiles, начиная с 0. Это не graphic, не Z и не слой экипировки. В форме из 3 аргументов index стоит третьим; в форме из 4 аргументов map третий, index четвёртый.

<a name="entry-api-uo-getstatictileat-возвращает"></a>
### Возвращает

Array из 11 полей одной записи; индексы начинаются с 0:

- `[0] kind` — string: "land", "static" либо "object".
- `[1] serial` — int: serial динамического предмета; для land/static равен 0.
- `[2] graphic` — int: type графики.
- `[3] x`, `[4] y` — int: мировые координаты клетки.
- `[5] z` — int: высота основания в мире.
- `[6] hue` — int: цвет, у земли 0.
- `[7] flags` — int: младшие 32 бита флагов tiledata.
- `[8] name` — string: название из tiledata.
- `[9] layer` — int: слой экипировки из tiledata, у земли 0; не индекс статики.
- `[10] height` — int: высота graphic из tiledata, у земли 0; не координата Z.

Пустой массив `[]` означает отсутствие записи или недоступную карту/клетку. Для GetStaticTileAt отрицательный/слишком большой index также даёт `[]`; переполнение индекса не выбирает чужую запись.

<a name="entry-api-uo-getstatictileat-поведение"></a>
### Поведение

- Данные относятся к текущей загруженной карте. Другая карта или недоступная клетка дают пустой массив. Прямые запросы тайлов могут дополнительно сообщать о несовпадении карты; GetWorldCell и GetWorldTilesArray сразу возвращают пустой массив без такого сообщения.
- Индексы массивов начинаются с 0. Перед чтением поля проверяйте ArrayLength. Z означает высоту в мире; layer — свойство экипировки из tiledata, а index — порядковый номер записи клетки.

<a name="entry-api-uo-getstatictileat-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstatictileat-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictileat-1-раздельно-прочитать-type-z-и-слой--прямой-скрипт"></a>
#### 1. Раздельно прочитать type, Z и слой — прямой скрипт

**Параметры и ход выполнения:**

- x/y — положение персонажа; карта опущена и выбирается автоматически. Для GetStaticTileAt index=0 означает первую запись.
- Поля [2], [5], [9] имеют разный смысл; все читаются только после проверки длины 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-2-получить-имя-и-высоту-graphic--функция-сценария"></a>
#### 2. Получить имя и высоту graphic — функция сценария

**Параметры и ход выполнения:**

- Используются те же координаты; GetStaticTileAt читает index=0.
- tile[8] — строка названия, tile[10] — размер по высоте из tiledata, а не Z основания.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictileat-3-подготовить-цель-по-type-и-координатам--класс-сценария"></a>
#### 3. Подготовить цель по type и координатам — класс сценария

**Параметры и ход выполнения:**

- WaitTargetTile получает graphic, x, y, z из полей 2…5.
- Это только подготовка следующего target. Пример не запускает применение инструмента или заклинание. serial=0 для статики не следует передавать как ID предмета.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictileat-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-index--uogetstatictileatanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, index)` — `UO.GetStaticTileAt(Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `index` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](RU-Runtime-Helpers-1#helper-152c28cc9470f65f).
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](RU-Runtime-Helpers-4#helper-46d993294172dfa2): `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

<a name="entry-api-uo-getstatictileat-uogetstatictileatx-y-map-index--uogetstatictileatanyanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, map, index)` — `UO.GetStaticTileAt(Any,Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `map` (Any), `index` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](RU-Runtime-Helpers-4#helper-46d993294172dfa2).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](RU-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](RU-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();

            int tileIndex = NumberConversions.ToInt(index);

            if (tileIndex < 0 || tileIndex >= statics.Length / 3)

                return new InjectionValue(Array.Empty<InjectionValue>());

            int offset = tileIndex * 3;

            return offset + 2 < statics.Length

                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiledata"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiledata) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiledata) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiledata) · [Deutsch](DE-UO-Commands-13#entry-api-uo-getstatictiledata) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiledata) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiledata) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiledata) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiledata) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiledata) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiledata)

<a name="entry-api-uo-getstatictiledata-uogetstatictiledata"></a>
## UO.GetStaticTileData

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstatictiledata-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetStaticTileData(object? tile);
```

Читает расширенную справочную запись static graphic из tiledata.

<a name="entry-api-uo-getstatictiledata-параметры"></a>
### Параметры

- `tile` — Graphic/type записи, не serial и не индекс внутри клетки. Таблица статики выбрана самим именем команды.

<a name="entry-api-uo-getstatictiledata-возвращает"></a>
### Возвращает

Array из 17 полей для допустимого graphic. Все поля int, кроме name (string):

- `[0] graphic` — graphic/type записи.
- `[1] flags` — младшие 32 бита флагов.
- `[2] name` — название из tiledata (string).
- `[3] weight` — вес из tiledata.
- `[4] layer` — номер слоя экипировки.
- `[5] count` — поле Count из tiledata, не количество предметов в мире.
- `[6] animId` — ID анимации.
- `[7] hue` — hue из tiledata.
- `[8] lightIndex` — индекс источника света.
- `[9] height` — высота graphic, не мировая Z.
- `[10] wet` — 1 если установлен wet, иначе 0.
- `[11] impassable` — 1 если impassable, иначе 0.
- `[12] surface` — 1 если surface, иначе 0.
- `[13] foliage` — 1 если foliage, иначе 0.
- `[14] door` — 1 если door, иначе 0.
- `[15] wall` — 1 если wall, иначе 0.
- `[16] container` — 1 если container, иначе 0.

Для недопустимого graphic справочные свойства отсутствуют: возвращается короткий массив `[переданный graphic, 0, ""]`. Проверяйте полную длину перед чтением свойств. Это не Pascal record и не список объектов.

<a name="entry-api-uo-getstatictiledata-поведение"></a>
### Поведение

- Команда читает tiledata и не требует предмета с этим graphic в мире. Флаги описывают ресурс; результат не заменяет полноценную проверку маршрута.

<a name="entry-api-uo-getstatictiledata-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstatictiledata-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiledata-1-прочитать-имя-записи--прямой-скрипт"></a>
#### 1. Прочитать имя записи — прямой скрипт

**Параметры и ход выполнения:**

- Tile — числовой graphic выбранной таблицы.
- data[2] содержит имя. Проверка длины отделяет полноценную запись от короткой записи недопустимого graphic.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-2-проверить-отдельный-логический-флаг--функция-сценария"></a>
#### 2. Проверить отдельный логический флаг — функция сценария

**Параметры и ход выполнения:**

- data[11] — отдельное поле impassable: 1 (условие выполнено), 0 (условие не выполнено).
- Эта проверка не учитывает другие объекты в клетке или способности персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiledata-3-вывести-graphic-и-общую-маску-флагов--класс-сценария"></a>
#### 3. Вывести graphic и общую маску флагов — класс сценария

**Параметры и ход выполнения:**

- data[0] повторяет переданный graphic, data[1] — общая маска флагов.
- Маска может содержать одновременно несколько битов; её численное значение не является serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiledata-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstatictiledata-uogetstatictiledatatile--uogetstatictiledataany"></a>
#### `UO.GetStaticTileData(tile)` — `UO.GetStaticTileData(Any)`

**Параметры:** `tile` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-ab74fdfd527bab1a).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](RU-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(1, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatictiledata":

                    return BuildTileData(1, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictiles"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiles) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiles) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiles) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictiles) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiles) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiles) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiles) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiles) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiles) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiles)

<a name="entry-api-uo-getstatictiles-uogetstatictiles"></a>
## UO.GetStaticTiles

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstatictiles-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetStaticTiles(object? x, object? y, object? map);
```

Читает записи над землёй в одной клетке текущей карты.

<a name="entry-api-uo-getstatictiles-параметры"></a>
### Параметры

- `x` — X клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `y` — Y клетки текущей загруженной карты; мировая координата, не позиция внутри гампа.
- `map` — Номер карты. Если этот аргумент отсутствует в выбранной форме, используется текущая карта. Реальный клиент читает тайлы только текущей загруженной карты.

<a name="entry-api-uo-getstatictiles-возвращает"></a>
### Возвращает

Array — плоская последовательность int-троек `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Число записей равно длине массива / 3. Для записи i graphic находится в `[i*3]`, Z в `[i*3+1]`, hue в `[i*3+2]`. Пустой массив означает отсутствие записей или недоступную карту/клетку. Serial и номер слоя здесь не возвращаются.

<a name="entry-api-uo-getstatictiles-поведение"></a>
### Поведение

- Данные относятся к текущей загруженной карте. Другая карта или недоступная клетка дают пустой массив. Прямые запросы тайлов могут дополнительно сообщать о несовпадении карты; GetWorldCell и GetWorldTilesArray сразу возвращают пустой массив без такого сообщения.
- Индексы массивов начинаются с 0. Перед чтением поля проверяйте ArrayLength. Z означает высоту в мире; layer — свойство экипировки из tiledata, а index — порядковый номер записи клетки.
- В текущем bridge перечисляются Static, Multi и мировые Item в цепочке клетки. Название команды не ограничивает результат исключительно записями statics.mul. Порядок цепочки не гарантирует сортировку по Z.

<a name="entry-api-uo-getstatictiles-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstatictiles-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiles-1-посчитать-записи-клетки--прямой-скрипт"></a>
#### 1. Посчитать записи клетки — прямой скрипт

**Параметры и ход выполнения:**

- x/y/map выбирают текущую клетку.
- Длина массива — число полей. Деление на 3 даёт число записей.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictiles-2-перебрать-graphic-и-высоту-всех-записей--функция-сценария"></a>
#### 2. Перебрать graphic и высоту всех записей — функция сценария

**Параметры и ход выполнения:**

- offset — индекс первого поля очередной тройки, увеличивается на 3.
- Проверка offset+2 защищает чтение всей записи.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiles-3-прочитать-hue-первой-записи--класс-сценария"></a>
#### 3. Прочитать hue первой записи — класс сценария

**Параметры и ход выполнения:**

- x+1 выбирает соседнюю клетку.
- tiles[2] — цвет первой записи; это не третий тайл.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiles-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstatictiles-uogetstatictilesx-y-map--uogetstatictilesanyanyany"></a>
#### `UO.GetStaticTiles(x, y, map)` — `UO.GetStaticTiles(Any,Any,Any)`

**Параметры:** `x` (Any), `y` (Any), `map` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`](RU-Runtime-Helpers-0#helper-0c0c22656f1f763f).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](RU-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](RU-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarray"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarray) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictilesarray) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarray) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarray) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarray)

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarray"></a>
## UO.GetStaticTilesArray

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getstatictilesarray-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetStaticTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Ищет записи Static/Multi/Item по graphic/type в прямоугольнике.

<a name="entry-api-uo-getstatictilesarray-параметры"></a>
### Параметры

- `xmin` — Мировые координаты двух углов, включительно; 0..65535. Переставленные углы нормализуются. Область не более 1 000 000 клеток; недопустимые границы вызывают ошибку скрипта до чтения карты.
- `ymin` — Мировые координаты двух углов, включительно; 0..65535. Переставленные углы нормализуются. Область не более 1 000 000 клеток; недопустимые границы вызывают ошибку скрипта до чтения карты.
- `xmax` — Мировые координаты двух углов, включительно; 0..65535. Переставленные углы нормализуются. Область не более 1 000 000 клеток; недопустимые границы вызывают ошибку скрипта до чтения карты.
- `ymax` — Мировые координаты двух углов, включительно; 0..65535. Переставленные углы нормализуются. Область не более 1 000 000 клеток; недопустимые границы вызывают ошибку скрипта до чтения карты.
- `worldNum` — Карта/фасет 0..255; используйте UO.WorldNum(). Другая карта даёт пустой Array. Если карта меняется между порциями, частичный результат отбрасывается.
- `tileType` — Один graphic/type тайла, обычно 0..65535; это не serial. 0 — точный graphic 0, -1 не означает любой type. Несовпадающий type даёт пустой результат.

<a name="entry-api-uo-getstatictilesarray-возвращает"></a>
### Возвращает

Array записей [graphic, X, Y, Z, hue]; все поля int. graphic — type, Z — основание, hue — цвет. Несколько записей клетки остаются отдельными. Нет совпадений: пустой Array. Количество — ArrayLength(result), не сам результат. Индексы начинаются с 0. Это не bool, serial или Pascal record; седьмого выходного параметра нет.

<a name="entry-api-uo-getstatictilesarray-поведение"></a>
### Поведение

- Читаются локальные данные. Поиск не меняет FindItem/FindCount и не выполняет движение, target или сетевую команду.
- Порядок: X по возрастанию, внутри X — Y по возрастанию. Записи одной клетки сохраняют порядок bridge; это не сортировка по расстоянию или высоте.
- Поиск обрабатывается порциями до 32 клеток с мягким бюджетом около 1 мс. Отмена проверяется между порциями. Сложная клетка или холодное чтение могут превысить бюджет. Большую область лучше делить; мир может меняться во время чтения.
- Static-ветка текущего клиента включает Static, Multi и Item из клетки, включая загруженные предметы на земле; Land и Mobile не включаются. Она шире классической выборки только статик из файлов.

<a name="entry-api-uo-getstatictilesarray-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getstatictilesarray-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarray-1-поиск-рядом-с-персонажем--прямой-скрипт"></a>
#### 1. Поиск рядом с персонажем — прямой скрипт

**Параметры и ход выполнения:**

- x/y — позиция self, map — текущая карта. Область 3×3 включает границы. В Ex передаются два type, в обычной форме один. Измените образцы под свои ресурсы; это graphic, не ID объекта.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarray-2-переставленные-углы-и-вывод-всех-полей--функция-сценария"></a>
#### 2. Переставленные углы и вывод всех полей — функция сценария

**Параметры и ход выполнения:**

- Область 2×2 передана от большего угла к меньшему. Алгоритм сам нормализует границы. row — одна запись; PrintTile объявлена целиком и только форматирует числа, ничего не перемещая. graphic — type, x/y — координаты, z — высота, hue — цвет. Для земли передан условный hue=0: в записи земли нет поля цвета.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarray-3-повторный-опрос-с-ограничением-попыток--класс-сценария"></a>
#### 3. Повторный опрос с ограничением попыток — класс сценария

**Параметры и ход выполнения:**

- Не более трёх поисков одной клетки; между попытками WaitAsync(250). Каждый вызов создаёт новый результат. Нулевая длина означает отсутствие совпадений сейчас, а не постоянное отсутствие объекта на сервере.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarray-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetstatictilesarrayanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetStaticTilesArray(Any,Any,Any,Any,Any,Any)`

**Параметры:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e29857bed1c7116f).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](RU-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


