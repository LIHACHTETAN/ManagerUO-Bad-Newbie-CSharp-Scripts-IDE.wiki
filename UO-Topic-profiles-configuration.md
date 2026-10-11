[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Профілі та налаштування

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Вибір профілю, збереження налаштувань, гарячі клавіші та спільні значення. Профіль зберігає налаштування персонажа; спільне значення середовища скриптів і локальна змінна у функції мають різний час життя.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Дані профілю | [UO.GetProfile](UO-Topic-profiles-configuration#uo-getprofile) |
| Назва профілю | [UO.ProfileName](UO-Topic-profiles-configuration#uo-profilename) |
| Сервер профілю | [UO.ProfileShardName](UO-Topic-profiles-configuration#uo-profileshardname) |
| Зміна профілю | [UO.ChangeProfile](UO-Topic-profiles-configuration#uo-changeprofile) |
| Зміна профілю з параметрами | [UO.ExtChangeProfile](UO-Topic-profiles-configuration#uo-extchangeprofile) |
| Скидання профілю | [UO.ResetProfile](UO-Topic-profiles-configuration#uo-resetprofile) |
| Збереження налаштувань | [UO.SaveConfig](UO-Topic-profiles-configuration#uo-saveconfig) |
| Спільні значення | [UO.GetGlobal](UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](UO-Topic-profiles-configuration#uo-glistget) · [UO.GListSet](UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](UO-Topic-profiles-configuration#uo-glistsize) |
| Значення для сумісності з EasyUO | [UO.GetEasyUO](UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](UO-Topic-profiles-configuration#uo-seteasyuo) |
| Каталог ігрових даних | [UO.SetMulPath](UO-Topic-profiles-configuration#uo-setmulpath) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Профілі

[UO.GetProfile](UO-Topic-profiles-configuration#uo-getprofile) · [UO.ProfileName](UO-Topic-profiles-configuration#uo-profilename) · [UO.ProfileShardName](UO-Topic-profiles-configuration#uo-profileshardname) · [UO.ChangeProfile](UO-Topic-profiles-configuration#uo-changeprofile) · [UO.ExtChangeProfile](UO-Topic-profiles-configuration#uo-extchangeprofile) · [UO.ResetProfile](UO-Topic-profiles-configuration#uo-resetprofile) · [UO.SaveConfig](UO-Topic-profiles-configuration#uo-saveconfig) · [UO.ReqProfile](UO-Topic-profiles-configuration#uo-reqprofile) · [UO.ClientProfilePath](UO-Topic-profiles-configuration#uo-clientprofilepath) · [UO.ClientPath](UO-Topic-profiles-configuration#uo-clientpath) · [UO.SetMulPath](UO-Topic-profiles-configuration#uo-setmulpath)

### Спільні значення

[UO.GetGlobal](UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](UO-Topic-profiles-configuration#uo-setglobal) · [UO.GetEasyUO](UO-Topic-profiles-configuration#uo-geteasyuo) · [UO.SetEasyUO](UO-Topic-profiles-configuration#uo-seteasyuo) · [UO.GListClear](UO-Topic-profiles-configuration#uo-glistclear) · [UO.GListGet](UO-Topic-profiles-configuration#uo-glistget) · [UO.GListPosName](UO-Topic-profiles-configuration#uo-glistposname) · [UO.GListPosValue](UO-Topic-profiles-configuration#uo-glistposvalue) · [UO.GListSet](UO-Topic-profiles-configuration#uo-glistset) · [UO.GListSize](UO-Topic-profiles-configuration#uo-glistsize)

### Гарячі клавіші та налаштування

[UO.LoadHotkeys](UO-Topic-profiles-configuration#uo-loadhotkeys) · [UO.SaveHotkeys](UO-Topic-profiles-configuration#uo-savehotkeys) · [UO.Set](UO-Topic-profiles-configuration#uo-set) · [UO.SetDefault](UO-Topic-profiles-configuration#uo-setdefault)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.GetGlobal

[Параметри, результат та всі сценарії](UO-Topic-profiles-configuration#uo-getglobal)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[Параметри, результат та всі сценарії](UO-Topic-profiles-configuration#uo-setglobal)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

## Повний опис команд

---

<a name="uo-changeprofile"></a>
## UO.ChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-changeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-changeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-changeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-changeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-changeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-changeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-changeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-changeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-changeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-changeprofile)

<a name="uo-changeprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ChangeProfile(object? arg0);
```

Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.

<a name="uo-changeprofile-параметри"></a>
### Параметри

- `ProfileName` — Ім'я збереженого профілю/персонажу, що дозволяється TryResolveProfileCharacter для вибраного shard. Порожнє/невідоме ім'я дає -4.
- `Name` — Ім'я збереженого профілю/персонажу, що дозволяється TryResolveProfileCharacter для вибраного shard. Порожнє/невідоме ім'я дає -4.

<a name="uo-changeprofile-повернене-значення"></a>
### Повернене значення

int: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ активні; -3 - виконується більше одного скрипта; -4 - ім'я профілю/shard не дозволяється.

<a name="uo-changeprofile-поведінка"></a>
### Поведінка

- ChangeProfile передає порожні shard/character; ExtChangeProfile допускає явний shard та character. У менеджерській сесії потрібно вибрати іншу сесію в ClassicUO Manager — сесія, що працює, зберігає свій профіль.
- При успіху зберігає та вивантажує поточний профіль, змінює LastServerName, зберігає налаштування та призначає наступний character. Саме підключення не починається; для нього окремо викликається Connect.

<a name="uo-changeprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-changeprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-changeprofile-1-перевірити-код-відмови---прямий-скрипт"></a>
#### 1. Перевірити код відмови - прямий скрипт

**Параметри та порядок виконання:**

- Використовуйте збережене ім'я профілю; негативний код визначає відмову.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-changeprofile-2-порожнє-імя--функція-сценарію"></a>
#### 2. Порожнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відключений standalone клієнт без іншого порушення повертає -4 для порожнього імені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-changeprofile-3-підключення-після-успішного-вибору--клас-сценарію"></a>
#### 3. Підключення після успішного вибору – клас сценарію

**Параметри та порядок виконання:**

- Connect викликається лише після коду 0; відповідь сервера ще не підтверджена.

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clientpath"></a>
## UO.ClientPath

[Українська](UO-Topic-profiles-configuration#uo-clientpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientpath) · [English](EN-UO-Topic-profiles-configuration#uo-clientpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientpath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientpath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientpath)

<a name="uo-clientpath-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.ClientPath();
```

Повертає каталог установки/виконуваних файлів клієнта.

<a name="uo-clientpath-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clientpath-повернене-значення"></a>
### Повернене значення

string – шлях до каталогу. Це не bool, не масив і не ID. Порожній шлях означає, що значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

<a name="uo-clientpath-поведінка"></a>
### Поведінка

- Читається CUOEnviroment. ExecutablePath. Це не маршрут руху, не перелік точок, не папка скрипта і не шлях до даних гри.
- Команда лише читає шлях, нічого не відкриває, не створює та не зберігає. Кінцевий роздільник не слід припускати; приклад helper додає його за необхідності.
- Ім'я є ігровим/клієнтським API і пишеться з UO. ClientPath повертає каталог клієнта, ClientProfilePath — каталог активного профілю.

<a name="uo-clientpath-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clientpath-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="uo-clientpath-1-прочитати-шлях---прямий-скрипт"></a>
#### 1. Прочитати шлях - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає. folder - рядок; порожнє значення обробляється окремо.

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-2-порівняти-папку-клієнта-з-папкою-профілю--функція-сценарію"></a>
#### 2. Порівняти папку клієнта з папкою профілю – функція сценарію

**Параметри та порядок виконання:**

- Ці папки мають різне призначення. Скрипт виводить обидва рядки, не змінюючи конфігурацію чи профіль.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-3-повна-функція-побудови-шляху-до-свого-файлу--клас-сценарію"></a>
#### 3. Повна функція побудови шляху до свого файлу – клас сценарію

**Параметри та порядок виконання:**

- ChildPath показана повністю: folder - отриманий каталог, leaf - ім'я файлу. Це з'єднання рядків заданого імені, не універсальний нормалізатор шляхів.
- Файл не створюється та не читається; спочатку можна перевірити отриманий рядок.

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
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clientprofilepath"></a>
## UO.ClientProfilePath

[Українська](UO-Topic-profiles-configuration#uo-clientprofilepath) · [Русский](RU-UO-Topic-profiles-configuration#uo-clientprofilepath) · [English](EN-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Français](FR-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-clientprofilepath) · [Español](ES-UO-Topic-profiles-configuration#uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-clientprofilepath) · [日本語](JA-UO-Topic-profiles-configuration#uo-clientprofilepath) · [한국어](KO-UO-Topic-profiles-configuration#uo-clientprofilepath)

<a name="uo-clientprofilepath-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.ClientProfilePath();
```

Повертає поточний каталог профілю клієнта.

<a name="uo-clientprofilepath-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clientprofilepath-повернене-значення"></a>
### Повернене значення

string – шлях до каталогу. Це не bool, не масив і не ID. Порожній шлях означає, що значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

<a name="uo-clientprofilepath-поведінка"></a>
### Поведінка

- Читається ProfileManager.ProfilePath; якщо профіль ще не вибрано, повертається порожній рядок. Сам виклик не створює профіль та не переносить налаштування.
- Команда лише читає шлях, нічого не відкриває, не створює та не зберігає. Кінцевий роздільник не слід припускати; приклад helper додає його за необхідності.
- Ім'я є ігровим/клієнтським API і пишеться з UO. ClientPath повертає каталог клієнта, ClientProfilePath — каталог активного профілю.

<a name="uo-clientprofilepath-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clientprofilepath-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="uo-clientprofilepath-1-прочитати-шлях---прямий-скрипт"></a>
#### 1. Прочитати шлях - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає. folder - рядок; порожнє значення обробляється окремо.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-2-порівняти-папку-клієнта-з-папкою-профілю--функція-сценарію"></a>
#### 2. Порівняти папку клієнта з папкою профілю – функція сценарію

**Параметри та порядок виконання:**

- Ці папки мають різне призначення. Скрипт виводить обидва рядки, не змінюючи конфігурацію чи профіль.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-3-повна-функція-побудови-шляху-до-свого-файлу--клас-сценарію"></a>
#### 3. Повна функція побудови шляху до свого файлу – клас сценарію

**Параметри та порядок виконання:**

- ChildPath показана повністю: folder - отриманий каталог, leaf - ім'я файлу. Це з'єднання рядків заданого імені, не універсальний нормалізатор шляхів.
- Файл не створюється та не читається; спочатку можна перевірити отриманий рядок.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-extchangeprofile"></a>
## UO.ExtChangeProfile

[Українська](UO-Topic-profiles-configuration#uo-extchangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-extchangeprofile) · [English](EN-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-extchangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-extchangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-extchangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-extchangeprofile)

<a name="uo-extchangeprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ExtChangeProfile(object? arg0);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1, object? arg2);
```

Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.

<a name="uo-extchangeprofile-параметри"></a>
### Параметри

- `ProfileName` — Ім'я збереженого профілю/персонажу, що дозволяється TryResolveProfileCharacter для вибраного shard. Порожнє/невідоме ім'я дає -4.
- `ShardName` — Необов'язкове ім'я shard. Порожнє значення використовує CurrentProfile.ServerName, World.ServerName або LastServerName.
- `CharName` - Необов'язкове ім'я персонажа. Порожнє значення використовує збережене ім'я профілю.

<a name="uo-extchangeprofile-повернене-значення"></a>
### Повернене значення

int: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ активні; -3 - виконується більше одного скрипта; -4 - ім'я профілю/shard не дозволяється.

<a name="uo-extchangeprofile-поведінка"></a>
### Поведінка

- ChangeProfile передає порожні shard/character; ExtChangeProfile допускає явний shard та character. У менеджерській сесії потрібно вибрати іншу сесію в ClassicUO Manager — сесія, що працює, зберігає свій профіль.
- При успіху зберігає та вивантажує поточний профіль, змінює LastServerName, зберігає налаштування та призначає наступний character. Саме підключення не починається; для нього окремо викликається Connect.

<a name="uo-extchangeprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-extchangeprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extchangeprofile-1-перевірити-код-відмови---прямий-скрипт"></a>
#### 1. Перевірити код відмови - прямий скрипт

**Параметри та порядок виконання:**

- Використовуйте збережене ім'я профілю; негативний код визначає відмову.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-extchangeprofile-2-порожнє-імя--функція-сценарію"></a>
#### 2. Порожнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відключений standalone клієнт без іншого порушення повертає -4 для порожнього імені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-extchangeprofile-3-підключення-після-успішного-вибору--клас-сценарію"></a>
#### 3. Підключення після успішного вибору – клас сценарію

**Параметри та порядок виконання:**

- Connect викликається лише після коду 0; відповідь сервера ще не підтверджена.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-glistclear"></a>
## UO.GListClear

[Українська](UO-Topic-profiles-configuration#uo-glistclear) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistclear) · [English](EN-UO-Topic-profiles-configuration#uo-glistclear) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistclear) · [Français](FR-UO-Topic-profiles-configuration#uo-glistclear) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistclear) · [Español](ES-UO-Topic-profiles-configuration#uo-glistclear) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistclear) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistclear) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistclear)

<a name="uo-glistclear-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GListClear();
```

Очищає весь тимчасовий перелік перед новою серією дій.

<a name="uo-glistclear-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-glistclear-повернене-значення"></a>
### Повернене значення

void - результату немає. Після очищення GListSize() повертає 0.

<a name="uo-glistclear-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="uo-glistclear-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-glistclear-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="uo-glistclear-1-glistclear---1---прямий-скрипт"></a>
#### 1. GListClear - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Clear видаляє обидва правила, Size підтверджує порожнечу. Предмети персонажа залишаються дома.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-2-glistclear--2--функція-сценарію"></a>
#### 2. GListClear — 2 — функція сценарію

**Параметри та порядок виконання:**

- Старі правила видаляються перед додаванням ore; перебір показує лише нове правило з graphic 0x19B9.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-3-glistclear---3---клас-сценарію"></a>
#### 3. GListClear - 3 - клас сценарію

**Параметри та порядок виконання:**

- Число, раніше прочитане в retained, залишається доступним після очищення списку. Список містить 0 записів.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

---

<a name="uo-glistget"></a>
## UO.GListGet

[Українська](UO-Topic-profiles-configuration#uo-glistget) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistget) · [English](EN-UO-Topic-profiles-configuration#uo-glistget) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistget) · [Français](FR-UO-Topic-profiles-configuration#uo-glistget) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistget) · [Español](ES-UO-Topic-profiles-configuration#uo-glistget) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistget) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistget) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-glistget-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GListGet(object? arg0);
```

Читає значення з тимчасового списку на ім'я правила або лічильника.

<a name="uo-glistget-параметри"></a>
### Параметри

- `nameValue` - object? перетворюється на рядок. Імена порівнюються без урахування регістру: "bandage" та "BANDAGE" - один ключ. Рекомендується непусте рядкове ім'я; порожнє ім'я також припустимо.

<a name="uo-glistget-повернене-значення"></a>
### Повернене значення

object? - Збережене значення з колишнім типом. Якщо ключа немає, int 0. Збережений 0 не відрізняється від відсутності по одному GListGet; перевіряйте імена.

<a name="uo-glistget-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="uo-glistget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-glistget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistget-1-glistget---1---прямий-скрипт"></a>
#### 1. GListGet - 1 - прямий скрипт

**Параметри та порядок виконання:**

- BANDAGE знаходить ключ bandage. 0x0E21 - graphic бинта, не його унікальний serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-2-glistget--2--функція-сценарію"></a>
#### 2. GListGet — 2 — функція сценарію

**Параметри та порядок виконання:**

- Повна функція HasEntry перебирає імена; так 0 у processed відрізняється від відсутнього missing. Для власних ключів тут використані ASCII-імена.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-3-glistget---3---клас-сценарію"></a>
#### 3. GListGet - 3 - клас сценарію

**Параметри та порядок виконання:**

- delay - Число мілісекунд; UO.Wait викликається тільки для значення в діапазоні 50–5000. Приклад чекає 350 мс.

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-glistposname"></a>
## UO.GListPosName

[Українська](UO-Topic-profiles-configuration#uo-glistposname) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposname) · [English](EN-UO-Topic-profiles-configuration#uo-glistposname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposname) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposname) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposname) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposname) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposname)

<a name="uo-glistposname-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GListPosName(object? arg0);
```

Читає ім'я запису за її позицією для перебору правил.

<a name="uo-glistposname-параметри"></a>
### Параметри

- `index` — int: індекс від 0 до GListSize()-1 включно. Це не serial, graphic або кількість одиниць у стопці.

<a name="uo-glistposname-повернене-значення"></a>
### Повернене значення

string - ім'я в останній записаній формі регістру. Неприпустимий індекс повертає ""; порожній ключ теж повертає "".

<a name="uo-glistposname-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="uo-glistposname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-glistposname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="uo-glistposname-1-glistposname---1---прямий-скрипт"></a>
#### 1. GListPosName - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Індекс 0 означає перше правило. Перед читанням перевіряється, що список не порожній.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-2-glistposname--2--функція-сценарію"></a>
#### 2. GListPosName — 2 — функція сценарію

**Параметри та порядок виконання:**

- HasEntry повертає true для записаного нульового лічильника та false для відсутнього імені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-3-glistposname---3---клас-сценарію"></a>
#### 3. GListPosName - 3 - клас сценарію

**Параметри та порядок виконання:**

- Повторний запис BANDAGE змінює написання імені на першій позиції; gold залишається другий.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-glistposvalue"></a>
## UO.GListPosValue

[Українська](UO-Topic-profiles-configuration#uo-glistposvalue) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistposvalue) · [English](EN-UO-Topic-profiles-configuration#uo-glistposvalue) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistposvalue) · [Français](FR-UO-Topic-profiles-configuration#uo-glistposvalue) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistposvalue) · [Español](ES-UO-Topic-profiles-configuration#uo-glistposvalue) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistposvalue) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistposvalue) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistposvalue)

<a name="uo-glistposvalue-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GListPosValue(object? arg0);
```

Читає значення запису за позицією, наприклад graphic із заздалегідь заповненого списку.

<a name="uo-glistposvalue-параметри"></a>
### Параметри

- `index` — int: індекс від 0 до GListSize()-1 включно. Це не serial, graphic або кількість одиниць у стопці.

<a name="uo-glistposvalue-повернене-значення"></a>
### Повернене значення

object? - Значення зі збереженим типом; неприпустимий індекс повертає int 0. Перевіряйте межі, оскільки справжній 0 допустимо.

<a name="uo-glistposvalue-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="uo-glistposvalue-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-glistposvalue-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistposvalue-1-glistposvalue---1---прямий-скрипт"></a>
#### 1. GListPosValue - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Індекс 1 вибирає друге правило gold. Перевірка кордонів передує читання значення.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-2-glistposvalue--2--функція-сценарію"></a>
#### 2. GListPosValue — 2 — функція сценарію

**Параметри та порядок виконання:**

- Перебір шукає graphic бинта у правилах, а не предмет у світі; жодних ігрових запитів не надсилається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-3-glistposvalue---3---клас-сценарію"></a>
#### 3. GListPosValue - 3 - клас сценарію

**Параметри та порядок виконання:**

- Індекс 0 існує, тому значення 0 є дійсним лічильником; перевірка значення на ненульове тут була б помилкою.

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
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-glistset"></a>
## UO.GListSet

[Українська](UO-Topic-profiles-configuration#uo-glistset) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistset) · [English](EN-UO-Topic-profiles-configuration#uo-glistset) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistset) · [Français](FR-UO-Topic-profiles-configuration#uo-glistset) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistset) · [Español](ES-UO-Topic-profiles-configuration#uo-glistset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistset) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistset) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistset)

<a name="uo-glistset-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GListSet(object? arg0, object? arg1);
```

Записує іменоване значення у тимчасовий список: наприклад, graphic правила лута чи лічильник оброблених предметів.

<a name="uo-glistset-параметри"></a>
### Параметри

- `nameValue` - object? перетворюється на рядок. Імена порівнюються без урахування регістру: "bandage" та "BANDAGE" - один ключ. Рекомендується непусте рядкове ім'я; порожнє ім'я також припустимо.

<a name="uo-glistset-повернене-значення"></a>
### Повернене значення

void - результату немає; окрема команда, без присвоєння.

<a name="uo-glistset-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="uo-glistset-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-glistset-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="uo-glistset-1-glistset---1---прямий-скрипт"></a>
#### 1. GListSet - 1 - прямий скрипт

**Параметри та порядок виконання:**

- bandage та gold - імена правил, числа - graphic. BANDAGE замінює перший запис, не створює третій; висновок показує порядок.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistset-2-glistset--2--функція-сценарію"></a>
#### 2. GListSet — 2 — функція сценарію

**Параметри та порядок виконання:**

- processed починається з 0. Три кроки збільшують збережений лічильник до 3; ігрові предмети тут не переміщуються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="uo-glistset-3-glistset---3---клас-сценарію"></a>
#### 3. GListSet - 3 - клас сценарію

**Параметри та порядок виконання:**

- mode – рядок, limit – число 2. Режим вибирає гілку, число обмежує обробку двома кроками.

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
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-glistsize"></a>
## UO.GListSize

[Українська](UO-Topic-profiles-configuration#uo-glistsize) · [Русский](RU-UO-Topic-profiles-configuration#uo-glistsize) · [English](EN-UO-Topic-profiles-configuration#uo-glistsize) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-glistsize) · [Français](FR-UO-Topic-profiles-configuration#uo-glistsize) · [Italiano](IT-UO-Topic-profiles-configuration#uo-glistsize) · [Español](ES-UO-Topic-profiles-configuration#uo-glistsize) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-glistsize) · [日本語](JA-UO-Topic-profiles-configuration#uo-glistsize) · [한국어](KO-UO-Topic-profiles-configuration#uo-glistsize)

<a name="uo-glistsize-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GListSize();
```

Вважає іменовані записи тимчасового списку, щоб перевірити порожнечу або обмежити перебір.

<a name="uo-glistsize-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-glistsize-повернене-значення"></a>
### Повернене значення

int >= 0 — кількість унікальних імен, не кількість предметів чи одиниць у стосах.

<a name="uo-glistsize-поведінка"></a>
### Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

<a name="uo-glistsize-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-glistsize-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="uo-glistsize-1-glistsize---1---прямий-скрипт"></a>
#### 1. GListSize - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Порожній набір припиняє процедуру до обробки правил.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-2-glistsize--2--функція-сценарію"></a>
#### 2. GListSize — 2 — функція сценарію

**Параметри та порядок виконання:**

- Два правила перебираються за індексами 0 та 1; умова i < Size не допускає звернення до індексу 2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-3-glistsize---3---клас-сценарію"></a>
#### 3. GListSize - 3 - клас сценарію

**Параметри та порядок виконання:**

- Заміна BANDAGE не збільшує кількість імен; до та після Size дорівнює 2.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-geteasyuo"></a>
## UO.GetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-geteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-geteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-geteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-geteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-geteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-geteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-geteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-geteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-geteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-geteasyuo)

<a name="uo-geteasyuo-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetEasyUO(object? arg0);
```

Читає рядок з користувача Windows registry EasyUO.

<a name="uo-geteasyuo-параметри"></a>
### Параметри

- `number` — int/значення, що перетворюється NumberConversions.ToInt. Формує десяткове ім'я registry value.

<a name="uo-geteasyuo-повернене-значення"></a>
### Повернене значення

string - значення HKCU\Software\EasyUO\<number>; якщо її немає, перевіряється ім'я *<number>. За відсутності ключа/значення або поза Windows повертається порожній рядок.

<a name="uo-geteasyuo-поведінка"></a>
### Поведінка

- Читання не створює ключа і не звертається до ігрового світу. Застарілий інтерфейс registry відрізняється від GetGlobal. Системна помилка доступу registry може поширитись; окремого catch у bridge немає.

<a name="uo-geteasyuo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-geteasyuo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="uo-geteasyuo-1-прочитати-запис-1--прямий-скрипт"></a>
#### 1. Прочитати запис 1 — прямий скрипт

**Параметри та порядок виконання:**

- Спочатку читається ім'я 1, потім * 1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="uo-geteasyuo-2-перевірити-порожній-результат--функція-сценарію"></a>
#### 2. Перевірити порожній результат – функція сценарію

**Параметри та порядок виконання:**

- Порожній рядок може бути відсутністю значення або пустим текстом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-geteasyuo-3-збережений-номер--клас-сценарію"></a>
#### 3. Збережений номер – клас сценарію

**Параметри та порядок виконання:**

- Номер визначає registry value, а чи не serial об'єкта.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

---

<a name="uo-getglobal"></a>
## UO.GetGlobal

[Українська](UO-Topic-profiles-configuration#uo-getglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-getglobal) · [English](EN-UO-Topic-profiles-configuration#uo-getglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-getglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-getglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-getglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-getglobal)

<a name="uo-getglobal-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetGlobal(object? arg0);
dynamic UO.GetGlobal(object? arg0, object? arg1);
```

<a name="uo-getglobal-параметри"></a>
### Параметри

- `name` - Ім'я в короткій формі. Регістр важливий: "Loot" та "loot" - різні ключі. Це не шлях до файлу.
- `GlobalRegion` - GlobalRegion - користувальницька мітка області, VarName - ім'я всередині неї; обидва перетворюються на рядки. У цій формі регістр обох частин не є важливим. Мітки 0 та 1 допустимі, але НЕ включають обмін між профілями та НЕ вибирають серверне сховище. Не використовуйте роздільник U+001F у цих іменах.
- `VarName` - GlobalRegion - користувальницька мітка області, VarName - ім'я всередині неї; обидва перетворюються на рядки. У цій формі регістр обох частин не є важливим. Мітки 0 та 1 допустимі, але НЕ включають обмін між профілями та НЕ вибирають серверне сховище. Не використовуйте роздільник U+001F у цих іменах.

<a name="uo-getglobal-повернене-значення"></a>
### Повернене значення

Завжди string: GetGlobal(name) повертає збережений рядок або "N/A", якщо ключ відсутній. GetGlobal(GlobalRegion, VarName) фактично повертає рядок або "" за відсутності, хоча зареєстрована як object?. Це не bool та не автоматично відновлене число.

<a name="uo-getglobal-поведінка"></a>
### Поведінка

- Коротка форма та форма з регіоном — два незалежні сховища у поточному стані runtime. SetGlobal("x", value) не записує в GetGlobal(0, "x"). Знімок стану включає обидва сховища, однак сам виклик не зберігає файл: запис на диск виконує механізм збереження профілю. Інший профіль не одержує ці значення автоматично. Глобальні var/оголошення змінної та GList - окремі механізми.
- Збережені "N/A" (коротка форма) та "" (форма з регіоном) не відрізняються від відсутності по одному GetGlobal. Для налаштувань виберіть допустимі значення, відмінні від маркера відсутності, або заведіть окремий ключ наявності. Спочатку перевіряйте рядок, а потім перетворіть число.
- [UO.GetGlobal](UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](UO-Topic-profiles-configuration#uo-glistget)

<a name="uo-getglobal-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getglobal-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetGlobal("manual.delay");
UO.Print("GetGlobal: " + Convert.ToString(result));
```

<a name="uo-getglobal-1-getglobal---1---прямий-скрипт"></a>
#### 1. GetGlobal - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Затримка: manual.delay - ім'я; 350/600 - мілісекунди. GetGlobal читає рядок, IsNumeric перевіряє його перед Val. UO.Wait призупиняє лише цей скрипт. Приклад не змінює швидкість мережі.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-getglobal-2-getglobal--2--функція-сценарію"></a>
#### 2. GetGlobal — 2 — функція сценарію

**Параметри та порядок виконання:**

- Режим: manual та gather - різні мітки області; mode – ключ. Читання MANUAL/MODE знаходить manual/mode. Тільки режим hide викликає навичку Hiding; сам SetGlobal нічого у грі не виконує.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getglobal-3-getglobal---3---клас-сценарію"></a>
#### 3. GetGlobal - 3 - клас сценарію

**Параметри та порядок виконання:**

- ReadDelay(name, fallback) показана цілком: повертає запасні 350 мс за відсутнього, нечислового або вихідного за діапазон 50–5000 налаштування. Цикл обмежений трьома спробами очікування, нескінченний.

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
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

---

<a name="uo-getprofile"></a>
## UO.GetProfile

[Українська](UO-Topic-profiles-configuration#uo-getprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-getprofile) · [English](EN-UO-Topic-profiles-configuration#uo-getprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-getprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-getprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-getprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-getprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-getprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-getprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-getprofile)

<a name="uo-getprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.GetProfile(object? arg0);
```

Читає публічний опис персонажа, який сервер надсилає вікна Profile. Корисно для читання нотаток або пошуку тексту в описі вибраного персонажа. Це не налаштування профілю менеджера.

<a name="uo-getprofile-параметри"></a>
### Параметри

- `serial` — serial персонажа: число, рядок з ID 0x… або селектор об’єкта, наприклад "self" чи "lasttarget". Це не тип тіла, не ім’я файлу й не профіль менеджера.

<a name="uo-getprofile-повернене-значення"></a>
### Повернене значення

string - текст основного опису, без заголовка та підпису. Порожній опис є законним; порожній результат також можливий за відсутності відповіді за 3 секунди. Це не true/false. Запит надсилається при кожному виклику; якщо опис вже збережено в сеансі, він повертається відразу, включаючи чернетку відкритого вікна. Це не гарантія свіжої відповіді сервера.

<a name="uo-getprofile-поведінка"></a>
### Поведінка

- Опис та його чернетка належать сеансу. Закриття вікна гри зберігає їх без публікації, відкриття відновлює вікно Profile. Явне закриття власного Profile відправляє змінений текст один раз; чужий текст не вирушає. Нова відповідь сервера замінює старі дані, розрив їх з'єднання очищає. GetProfile сам нічого не редагує.

<a name="uo-getprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="uo-getprofile-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- "self" - опис свого персонажа; не конфігурація облікового запису. Відображається текст, отриманий від сервера або вже збережений у сеансі.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprofile-2-ігрова-умова--функція-сценарію"></a>
#### 2. Ігрова умова – функція сценарію

**Параметри та порядок виконання:**

- Потрібен існуючий lasttarget. FindText шукає регістрозалежне слово "Healer" у довільному тексті. При збігу AddObject зберігає вибраний serial під ім'ям healerNote. Це нотатка користувача, не доказ професії NPC.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="uo-getprofile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Вся функція HasPublicNote наведена нижче. Перевіряє існування об'єкта та підрядок, повертає true/false. "Guild" - демонстраційний текст; пуста відповідь не підтверджує відсутність такого запису на сервері.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

---

<a name="uo-loadhotkeys"></a>
## UO.LoadHotkeys

[Українська](UO-Topic-profiles-configuration#uo-loadhotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-loadhotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-loadhotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-loadhotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-loadhotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-loadhotkeys)

<a name="uo-loadhotkeys-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.LoadHotkeys();
```

Завантажує збережені макроси та гарячі клавіші.

<a name="uo-loadhotkeys-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-loadhotkeys-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-loadhotkeys-поведінка"></a>
### Поведінка

- LoadHotkeys викликає _world.Macros.Load через Invoke. Поточна таблиця макросів замінюється даними локального профілю.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

<a name="uo-loadhotkeys-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-loadhotkeys-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Завантажує збережені макроси та гарячі клавіші.

```csharp
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- LoadHotkeys викликає _world.Macros.Load через Invoke. Поточна таблиця макросів замінюється даними локального профілю.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="uo-loadhotkeys-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

---

<a name="uo-profilename"></a>
## UO.ProfileName

[Українська](UO-Topic-profiles-configuration#uo-profilename) · [Русский](RU-UO-Topic-profiles-configuration#uo-profilename) · [English](EN-UO-Topic-profiles-configuration#uo-profilename) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profilename) · [Français](FR-UO-Topic-profiles-configuration#uo-profilename) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profilename) · [Español](ES-UO-Topic-profiles-configuration#uo-profilename) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profilename) · [日本語](JA-UO-Topic-profiles-configuration#uo-profilename) · [한국어](KO-UO-Topic-profiles-configuration#uo-profilename)

<a name="uo-profilename-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ProfileName();
```

Читає ім'я поточного профілю.

<a name="uo-profilename-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-profilename-повернене-значення"></a>
### Повернене значення

string - текст поля bridge. ProfileName; без доступних даних можливий порожній рядок. Це не ознака підключення і не числової ID.

<a name="uo-profilename-поведінка"></a>
### Поведінка

- ExecuteClientApiCompatibility повертає bridge.ProfileName без зміни вибору профілю або сервера.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-profilename-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-profilename-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profilename-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає ім'я поточного профілю.

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

<a name="uo-profilename-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteClientApiCompatibility повертає bridge.ProfileName без зміни вибору профілю або сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profilename-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-profileshardname"></a>
## UO.ProfileShardName

[Українська](UO-Topic-profiles-configuration#uo-profileshardname) · [Русский](RU-UO-Topic-profiles-configuration#uo-profileshardname) · [English](EN-UO-Topic-profiles-configuration#uo-profileshardname) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-profileshardname) · [Français](FR-UO-Topic-profiles-configuration#uo-profileshardname) · [Italiano](IT-UO-Topic-profiles-configuration#uo-profileshardname) · [Español](ES-UO-Topic-profiles-configuration#uo-profileshardname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-profileshardname) · [日本語](JA-UO-Topic-profiles-configuration#uo-profileshardname) · [한국어](KO-UO-Topic-profiles-configuration#uo-profileshardname)

<a name="uo-profileshardname-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ProfileShardName();
```

Читає ім'я шарда.

<a name="uo-profileshardname-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-profileshardname-повернене-значення"></a>
### Повернене значення

string - текст поля bridge. ShardName; без доступних даних можливий порожній рядок. Це не ознака підключення і не числової ID.

<a name="uo-profileshardname-поведінка"></a>
### Поведінка

- ExecuteClientApiCompatibility повертає bridge.ShardName без зміни вибору профілю або сервера.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-profileshardname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-profileshardname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ProfileShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profileshardname-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає ім'я шарда.

```csharp
var value = UO.ProfileShardName();
UO.Print(value);
```

<a name="uo-profileshardname-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteClientApiCompatibility повертає bridge.ShardName без зміни вибору профілю або сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.ProfileShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profileshardname-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.ProfileShardName();
        UO.Wait(500);
        var after = UO.ProfileShardName();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-reqprofile"></a>
## UO.ReqProfile

[Українська](UO-Topic-profiles-configuration#uo-reqprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-reqprofile) · [English](EN-UO-Topic-profiles-configuration#uo-reqprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-reqprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-reqprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-reqprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-reqprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-reqprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-reqprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-reqprofile)

<a name="uo-reqprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? arg0);
```

Друкує відомий profile-текст персонажа.

<a name="uo-reqprofile-параметри"></a>
### Параметри

- `mobile` - Необов'язковий serial/аліас. Без аргументу - "lasttarget". Це не локальний профіль налаштувань ClassicUO.

<a name="uo-reqprofile-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-reqprofile-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.
- Для значення string використовуйте UO.GetProfile. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.

<a name="uo-reqprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-reqprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="uo-reqprofile-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Друкує відомий profile-текст персонажа.

```csharp
UO.ReqProfile();
```

<a name="uo-reqprofile-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="uo-reqprofile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Для значення string використовуйте UO.GetProfile. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.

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
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resetprofile"></a>
## UO.ResetProfile

[Українська](UO-Topic-profiles-configuration#uo-resetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uo-resetprofile) · [English](EN-UO-Topic-profiles-configuration#uo-resetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-resetprofile) · [Français](FR-UO-Topic-profiles-configuration#uo-resetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uo-resetprofile) · [Español](ES-UO-Topic-profiles-configuration#uo-resetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-resetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uo-resetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uo-resetprofile)

<a name="uo-resetprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ResetProfile();
```

Скидає активний профіль до значень за промовчанням.

<a name="uo-resetprofile-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-resetprofile-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-resetprofile-поведінка"></a>
### Поведінка

- ResetProfile викликає ProfileManager.ResetCurrentProfileToDefault; якщо активного профілю немає, виводиться помилка. Змінює локальні налаштування, тому збережені значення користувача можуть бути втрачені.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

<a name="uo-resetprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-resetprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="uo-resetprofile-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Скидає активний профіль до значень за промовчанням.

```csharp
UO.ResetProfile();
```

<a name="uo-resetprofile-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ResetProfile викликає ProfileManager.ResetCurrentProfileToDefault; якщо активного профілю немає, виводиться помилка. Змінює локальні налаштування, тому збережені значення користувача можуть бути втрачені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="uo-resetprofile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

---

<a name="uo-saveconfig"></a>
## UO.SaveConfig

[Українська](UO-Topic-profiles-configuration#uo-saveconfig) · [Русский](RU-UO-Topic-profiles-configuration#uo-saveconfig) · [English](EN-UO-Topic-profiles-configuration#uo-saveconfig) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-saveconfig) · [Français](FR-UO-Topic-profiles-configuration#uo-saveconfig) · [Italiano](IT-UO-Topic-profiles-configuration#uo-saveconfig) · [Español](ES-UO-Topic-profiles-configuration#uo-saveconfig) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-saveconfig) · [日本語](JA-UO-Topic-profiles-configuration#uo-saveconfig) · [한국어](KO-UO-Topic-profiles-configuration#uo-saveconfig)

<a name="uo-saveconfig-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SaveConfig();
```

Зберігає поточний профіль ClassicUO.

<a name="uo-saveconfig-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-saveconfig-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-saveconfig-поведінка"></a>
### Поведінка

- SaveConfig викликає ProfileManager.SaveCurrentProfile через Invoke. Команда записує налаштування локального профілю; шлях береться у ProfileManager.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

<a name="uo-saveconfig-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-saveconfig-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="uo-saveconfig-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає поточний профіль ClassicUO.

```csharp
UO.SaveConfig();
```

<a name="uo-saveconfig-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- SaveConfig викликає ProfileManager.SaveCurrentProfile через Invoke. Команда записує налаштування локального профілю; шлях береться у ProfileManager.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="uo-saveconfig-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

---

<a name="uo-savehotkeys"></a>
## UO.SaveHotkeys

[Українська](UO-Topic-profiles-configuration#uo-savehotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uo-savehotkeys) · [English](EN-UO-Topic-profiles-configuration#uo-savehotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-savehotkeys) · [Français](FR-UO-Topic-profiles-configuration#uo-savehotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uo-savehotkeys) · [Español](ES-UO-Topic-profiles-configuration#uo-savehotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-savehotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uo-savehotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uo-savehotkeys)

<a name="uo-savehotkeys-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SaveHotkeys();
```

Зберігає макроси та гарячі клавіші.

<a name="uo-savehotkeys-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-savehotkeys-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-savehotkeys-поведінка"></a>
### Поведінка

- SaveHotkeys викликає _world.Macros.Save через Invoke. Зберігається локальна таблиця макросів поточного профілю.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

<a name="uo-savehotkeys-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-savehotkeys-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає макроси та гарячі клавіші.

```csharp
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- SaveHotkeys викликає _world.Macros.Save через Invoke. Зберігається локальна таблиця макросів поточного профілю.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="uo-savehotkeys-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

---

<a name="uo-set"></a>
## UO.Set

[Українська](UO-Topic-profiles-configuration#uo-set) · [Русский](RU-UO-Topic-profiles-configuration#uo-set) · [English](EN-UO-Topic-profiles-configuration#uo-set) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-set) · [Français](FR-UO-Topic-profiles-configuration#uo-set) · [Italiano](IT-UO-Topic-profiles-configuration#uo-set) · [Español](ES-UO-Topic-profiles-configuration#uo-set) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-set) · [日本語](JA-UO-Topic-profiles-configuration#uo-set) · [한국어](KO-UO-Topic-profiles-configuration#uo-set)

<a name="uo-set-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Set(object? arg0, object? arg1);
```

Змінює одну з трьох legacy-налаштувань.

<a name="uo-set-параметри"></a>
### Параметри

- `name` - Рядок без урахування регістру: "finddistance", "grabdelay" або "equipfordress". Невідоме ім'я мовчки ігнорується.
- `value` - int або double/0x-текст. Для рядкової форми TryStr2Int; неправильний текст перетворюється на 0, не помилку.
- `valueStr` - int або double/0x-текст. Для рядкової форми TryStr2Int; неправильний текст перетворюється на 0, не помилку.

<a name="uo-set-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-set-поведінка"></a>
### Поведінка

- finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress присвоює state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.
- Рядкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не переодягає.

<a name="uo-set-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-set-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="uo-set-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює одну з трьох legacy-налаштувань.

```csharp
UO.Set("finddistance", 10);
```

<a name="uo-set-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress присвоює state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="uo-set-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Рядкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не переодягає.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

---

<a name="uo-setdefault"></a>
## UO.SetDefault

[Українська](UO-Topic-profiles-configuration#uo-setdefault) · [Русский](RU-UO-Topic-profiles-configuration#uo-setdefault) · [English](EN-UO-Topic-profiles-configuration#uo-setdefault) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setdefault) · [Français](FR-UO-Topic-profiles-configuration#uo-setdefault) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setdefault) · [Español](ES-UO-Topic-profiles-configuration#uo-setdefault) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setdefault) · [日本語](JA-UO-Topic-profiles-configuration#uo-setdefault) · [한국어](KO-UO-Topic-profiles-configuration#uo-setdefault)

<a name="uo-setdefault-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetDefault(object? arg0, object? arg1);
```

Зберігає іменований або serial в стані runtime.

<a name="uo-setdefault-параметри"></a>
### Параметри

- `name` — Ім'я або як текст, регістр обробляє Objects-словник.
- `object` — Serial/аліас через Arg/GetObject. Назва та serial ідуть у цьому порядку.

<a name="uo-setdefault-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-setdefault-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає state.Objects.Set(Text(0),Arg(1)). Інтерактивного вибору немає; існування serial не перевіряється.
- Це запис імені об’єкта, не скидання профілю й не відновлення всіх налаштувань до defaults. Під час наступних викликів alias знову перетворюється на посилання на об’єкт.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-setdefault-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setdefault-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає іменований або serial в стані runtime.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає state.Objects.Set(Text(0),Arg(1)). Інтерактивного вибору немає; існування serial не перевіряється.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="uo-setdefault-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це запис імені об’єкта, не скидання профілю й не відновлення всіх налаштувань до defaults. Під час наступних викликів alias знову перетворюється на посилання на об’єкт.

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
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-seteasyuo"></a>
## UO.SetEasyUO

[Українська](UO-Topic-profiles-configuration#uo-seteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uo-seteasyuo) · [English](EN-UO-Topic-profiles-configuration#uo-seteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-seteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uo-seteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uo-seteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uo-seteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-seteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uo-seteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uo-seteasyuo)

<a name="uo-seteasyuo-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

Записує рядкове значення у Windows registry EasyUO.

<a name="uo-seteasyuo-параметри"></a>
### Параметри

- `number` - int номер значення, форматується double без *-префіксу.
- `value` — Текст через ToString; зберігається як переданий.

<a name="uo-seteasyuo-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-seteasyuo-поведінка"></a>
### Поведінка

- На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.string). На інших ОС виводить повідомлення та не записує.
- Це зовнішній постійний запис в registry поточного користувача, не scoped global runtime і не ігровий serial. Помилки доступу до registra не приховуються цією функцією.

<a name="uo-seteasyuo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-seteasyuo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Записує рядкове значення у Windows registry EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.String). На інших ОС виводить повідомлення та не записує.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="uo-seteasyuo-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це зовнішній постійний запис в registry поточного користувача, не scoped global runtime і не ігровий serial. Помилки доступу до registra не приховуються цією функцією.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

---

<a name="uo-setglobal"></a>
## UO.SetGlobal

[Українська](UO-Topic-profiles-configuration#uo-setglobal) · [Русский](RU-UO-Topic-profiles-configuration#uo-setglobal) · [English](EN-UO-Topic-profiles-configuration#uo-setglobal) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setglobal) · [Français](FR-UO-Topic-profiles-configuration#uo-setglobal) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setglobal) · [Español](ES-UO-Topic-profiles-configuration#uo-setglobal) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setglobal) · [日本語](JA-UO-Topic-profiles-configuration#uo-setglobal) · [한국어](KO-UO-Topic-profiles-configuration#uo-setglobal)

<a name="uo-setglobal-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetGlobal(object? arg0, object? arg1);
void UO.SetGlobal(object? arg0, object? arg1, object? arg2);
```

Записує іменоване налаштування скрипта для подальшого читання через UO.GetGlobal. Повторний запис замінює значення того самого ключа.

<a name="uo-setglobal-параметри"></a>
### Параметри

- `name` - Ім'я в короткій формі. Регістр важливий: "Loot" та "loot" - різні ключі. Це не шлях до файлу.
- `GlobalRegion` - GlobalRegion - користувальницька мітка області, VarName - ім'я всередині неї; обидва перетворюються на рядки. У цій формі регістр обох частин не є важливим. Мітки 0 та 1 допустимі, але НЕ включають обмін між профілями та НЕ вибирають серверне сховище. Не використовуйте роздільник U+001F у цих іменах.
- `VarName` - GlobalRegion - користувальницька мітка області, VarName - ім'я всередині неї; обидва перетворюються на рядки. У цій формі регістр обох частин не є важливим. Мітки 0 та 1 допустимі, але НЕ включають обмін між профілями та НЕ вибирають серверне сховище. Не використовуйте роздільник U+001F у цих іменах.

<a name="uo-setglobal-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком, без надання результату та порівняння з true.

<a name="uo-setglobal-поведінка"></a>
### Поведінка

- Коротка форма та форма з регіоном — два незалежні сховища у поточному стані runtime. SetGlobal("x", value) не записує в GetGlobal(0, "x"). Знімок стану включає обидва сховища, однак сам виклик не зберігає файл: запис на диск виконує механізм збереження профілю. Інший профіль не одержує ці значення автоматично. Глобальні var/оголошення змінної та GList - окремі механізми.
- Збережені "N/A" (коротка форма) та "" (форма з регіоном) не відрізняються від відсутності по одному GetGlobal. Для налаштувань виберіть допустимі значення, відмінні від маркера відсутності, або заведіть окремий ключ наявності. Спочатку перевіряйте рядок, а потім перетворіть число.
- [UO.GetGlobal](UO-Topic-profiles-configuration#uo-getglobal) · [UO.SetGlobal](UO-Topic-profiles-configuration#uo-setglobal) · [UO.GListGet](UO-Topic-profiles-configuration#uo-glistget)
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-setglobal-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setglobal-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetGlobal");
UO.SetGlobal("manual.delay", 350);
```

<a name="uo-setglobal-1-setglobal---1---прямий-скрипт"></a>
#### 1. SetGlobal - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Затримка: manual.delay - ім'я; 350/600 - мілісекунди. GetGlobal читає рядок, IsNumeric перевіряє його перед Val. UO.Wait призупиняє лише цей скрипт. Приклад не змінює швидкість мережі.

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

<a name="uo-setglobal-2-setglobal--2--функція-сценарію"></a>
#### 2. SetGlobal — 2 — функція сценарію

**Параметри та порядок виконання:**

- Режим: manual та gather - різні мітки області; mode – ключ. Читання MANUAL/MODE знаходить manual/mode. Тільки режим hide викликає навичку Hiding; сам SetGlobal нічого у грі не виконує.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setglobal-3-setglobal---3---клас-сценарію"></a>
#### 3. SetGlobal - 3 - клас сценарію

**Параметри та порядок виконання:**

- ReadDelay(name, fallback) показана цілком: повертає запасні 350 мс за відсутнього, нечислового або вихідного за діапазон 50–5000 налаштування. Цикл обмежений трьома спробами очікування, нескінченний.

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
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

---

<a name="uo-setmulpath"></a>
## UO.SetMulPath

[Українська](UO-Topic-profiles-configuration#uo-setmulpath) · [Русский](RU-UO-Topic-profiles-configuration#uo-setmulpath) · [English](EN-UO-Topic-profiles-configuration#uo-setmulpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uo-setmulpath) · [Français](FR-UO-Topic-profiles-configuration#uo-setmulpath) · [Italiano](IT-UO-Topic-profiles-configuration#uo-setmulpath) · [Español](ES-UO-Topic-profiles-configuration#uo-setmulpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uo-setmulpath) · [日本語](JA-UO-Topic-profiles-configuration#uo-setmulpath) · [한국어](KO-UO-Topic-profiles-configuration#uo-setmulpath)

<a name="uo-setmulpath-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetMulPath(object? arg0);
```

Зберігає рядок шляху mulPath у runtime.

<a name="uo-setmulpath-параметри"></a>
### Параметри

- `pathValue` — Текст через ToString; зберігається як переданий.

<a name="uo-setmulpath-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-setmulpath-поведінка"></a>
### Поведінка

- Надає mulPath = ToString або порожній рядок. Файл не відкривається, дані картки не перезавантажуються та доступність шляху не перевіряється цією функцією.
- Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

<a name="uo-setmulpath-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setmulpath-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає рядок шляху mulPath у runtime.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Надає mulPath = ToString або порожній рядок. Файл не відкривається, дані картки не перезавантажуються та доступність шляху не перевіряється цією функцією.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="uo-setmulpath-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```
