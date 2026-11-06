[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Профили и конфигурация

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Подробные страницы команд: [UO.ProfileName](RU-API-UO-ProfileName) · [UO.ProfileShardName](RU-API-UO-ProfileShardName)

Профили, сохранение настроек, глобальные значения и горячие клавиши. Глобальное значение runtime и локальная переменная процедуры имеют разное время жизни.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| GetProfile | [UO.GetProfile](RU-UO-Topic-profiles-configuration#uogetprofile) |
| ProfileName | [UO.ProfileName](RU-UO-Topic-profiles-configuration#uoprofilename) |
| ProfileShardName | [UO.ProfileShardName](RU-UO-Topic-profiles-configuration#uoprofileshardname) |
| ChangeProfile | [UO.ChangeProfile](RU-UO-Topic-profiles-configuration#uochangeprofile) |
| ExtChangeProfile | [UO.ExtChangeProfile](RU-UO-Topic-profiles-configuration#uoextchangeprofile) |
| ResetProfile | [UO.ResetProfile](RU-UO-Topic-profiles-configuration#uoresetprofile) |
| SaveConfig | [UO.SaveConfig](RU-UO-Topic-profiles-configuration#uosaveconfig) |
| Global Variables | [UO.GetGlobal](RU-UO-Topic-profiles-configuration#uogetglobal-1) · [UO.SetGlobal](RU-UO-Topic-profiles-configuration#uosetglobal-1) · [UO.GListGet](RU-UO-Topic-profiles-configuration#uoglistget) · [UO.GListSet](RU-UO-Topic-profiles-configuration#uoglistset) · [UO.GListSize](RU-UO-Topic-profiles-configuration#uoglistsize) |
| EasyUO Variables | [UO.GetEasyUO](RU-UO-Topic-profiles-configuration#uogeteasyuo) · [UO.SetEasyUO](RU-UO-Topic-profiles-configuration#uoseteasyuo) |
| MUL Path | [UO.SetMulPath](RU-UO-Topic-profiles-configuration#uosetmulpath) |

<a id="все-команды-темы"></a>
## Все команды темы

### Профили

[UO.GetProfile](RU-UO-Topic-profiles-configuration#uogetprofile) · [UO.ProfileName](RU-UO-Topic-profiles-configuration#uoprofilename) · [UO.ProfileShardName](RU-UO-Topic-profiles-configuration#uoprofileshardname) · [UO.ChangeProfile](RU-UO-Topic-profiles-configuration#uochangeprofile) · [UO.ExtChangeProfile](RU-UO-Topic-profiles-configuration#uoextchangeprofile) · [UO.ResetProfile](RU-UO-Topic-profiles-configuration#uoresetprofile) · [UO.SaveConfig](RU-UO-Topic-profiles-configuration#uosaveconfig) · [UO.ReqProfile](RU-UO-Topic-profiles-configuration#uoreqprofile) · [UO.ClientProfilePath](RU-UO-Topic-profiles-configuration#uoclientprofilepath) · [UO.ClientPath](RU-UO-Topic-profiles-configuration#uoclientpath) · [UO.SetMulPath](RU-UO-Topic-profiles-configuration#uosetmulpath)

### Глобальные переменные

[UO.GetGlobal](RU-UO-Topic-profiles-configuration#uogetglobal-1) · [UO.SetGlobal](RU-UO-Topic-profiles-configuration#uosetglobal-1) · [UO.GetEasyUO](RU-UO-Topic-profiles-configuration#uogeteasyuo) · [UO.SetEasyUO](RU-UO-Topic-profiles-configuration#uoseteasyuo) · [UO.GListClear](RU-UO-Topic-profiles-configuration#uoglistclear) · [UO.GListGet](RU-UO-Topic-profiles-configuration#uoglistget) · [UO.GListPosName](RU-UO-Topic-profiles-configuration#uoglistposname) · [UO.GListPosValue](RU-UO-Topic-profiles-configuration#uoglistposvalue) · [UO.GListSet](RU-UO-Topic-profiles-configuration#uoglistset) · [UO.GListSize](RU-UO-Topic-profiles-configuration#uoglistsize)

### Горячие клавиши/Настройки

[UO.LoadHotkeys](RU-UO-Topic-profiles-configuration#uoloadhotkeys) · [UO.SaveHotkeys](RU-UO-Topic-profiles-configuration#uosavehotkeys) · [UO.Set](RU-UO-Topic-profiles-configuration#uoset) · [UO.SetDefault](RU-UO-Topic-profiles-configuration#uosetdefault)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetGlobal

[Параметры, результат и все сценарии](RU-UO-Topic-profiles-configuration#uogetglobal-1)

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

[Параметры, результат и все сценарии](RU-UO-Topic-profiles-configuration#uosetglobal-1)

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

## Полное описание команд

---

<a name="uo-changeprofile"></a>
## UO.ChangeProfile

[Українська](UO-Topic-profiles-configuration#uochangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uochangeprofile) · [English](EN-UO-Topic-profiles-configuration#uochangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uochangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uochangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uochangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uochangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uochangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uochangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uochangeprofile)

<a name="uo-changeprofile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ChangeProfile(object? name);
```

Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена.

<a name="uo-changeprofile-параметры"></a>
### Параметры

- `name` — Имя сохранённого профиля/персонажа, разрешаемое TryResolveProfileCharacter для выбранного shard. Пустое/неизвестное имя даёт -4.

<a name="uo-changeprofile-возвращает"></a>
### Возвращает

int: 0 — выбор подготовлен; -2 — менеджерская сессия либо подключение/игровой мир активны; -3 — выполняется более одного скрипта; -4 — имя профиля/shard не разрешается.

<a name="uo-changeprofile-поведение"></a>
### Поведение

- ChangeProfile передаёт пустые shard/character; ExtChangeProfile допускает явный shard и character. В менеджерской сессии нужно выбрать другую сессию в ClassicUO Manager — работающая сессия сохраняет свой профиль.
- При успехе сохраняет и выгружает текущий профиль, меняет LastServerName, сохраняет настройки и назначает следующий character. Само подключение не начинается; для него отдельно вызывается Connect.

<a name="uo-changeprofile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-changeprofile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-changeprofile-1-проверить-код-отказа--прямой-скрипт"></a>
#### 1. Проверить код отказа — прямой скрипт

**Параметры и ход выполнения:**

- Используйте фактическое сохранённое имя профиля; отрицательный код описывает отказ.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-changeprofile-2-пустое-имя--функция-сценария"></a>
#### 2. Пустое имя — функция сценария

**Параметры и ход выполнения:**

- Отключённый standalone клиент без другого нарушения возвращает -4 для пустого имени.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-changeprofile-3-подключение-после-успешного-выбора--класс-сценария"></a>
#### 3. Подключение после успешного выбора — класс сценария

**Параметры и ход выполнения:**

- Connect вызывается только после кода 0; ответ сервера ещё не подтверждён.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-changeprofile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**Параметры:** `name` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientpath"></a>
## UO.ClientPath

[Українська](UO-Topic-profiles-configuration#uoclientpath) · [Русский](RU-UO-Topic-profiles-configuration#uoclientpath) · [English](EN-UO-Topic-profiles-configuration#uoclientpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uoclientpath) · [Français](FR-UO-Topic-profiles-configuration#uoclientpath) · [Italiano](IT-UO-Topic-profiles-configuration#uoclientpath) · [Español](ES-UO-Topic-profiles-configuration#uoclientpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoclientpath) · [日本語](JA-UO-Topic-profiles-configuration#uoclientpath) · [한국어](KO-UO-Topic-profiles-configuration#uoclientpath)

<a name="uo-clientpath-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.ClientPath();
```

Возвращает каталог установки/исполняемых файлов клиента.

<a name="uo-clientpath-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-clientpath-возвращает"></a>
### Возвращает

string — путь к каталогу. Это не bool, не массив и не ID. Пустой путь означает, что значение недоступно; не используйте его как текущую рабочую папку по умолчанию.

<a name="uo-clientpath-поведение"></a>
### Поведение

- Читается CUOEnviroment.ExecutablePath. Это не маршрут движения, не список точек, не папка скрипта и не путь к данным игры.
- Команда только читает путь, ничего не открывает, не создаёт и не сохраняет. Конечный разделитель не следует предполагать; пример helper добавляет его при необходимости.
- Имя является игровым/клиентским API и пишется с UO. ClientPath возвращает каталог клиента, ClientProfilePath — каталог активного профиля.

<a name="uo-clientpath-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clientpath-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="uo-clientpath-1-прочитать-путь--прямой-скрипт"></a>
#### 1. Прочитать путь — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. folder — строка; пустое значение обрабатывается отдельно.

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

<a name="uo-clientpath-2-сравнить-папку-клиента-с-папкой-профиля--функция-сценария"></a>
#### 2. Сравнить папку клиента с папкой профиля — функция сценария

**Параметры и ход выполнения:**

- Эти папки имеют разное назначение. Скрипт выводит обе строки, не меняя конфигурацию или профиль.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-clientpath-3-полная-функция-построения-пути-к-своему-файлу--класс-сценария"></a>
#### 3. Полная функция построения пути к своему файлу — класс сценария

**Параметры и ход выполнения:**

- ChildPath показана целиком: folder — полученный каталог, leaf — имя файла. Это соединение строк для заданного имени, не универсальный нормализатор путей.
- Файл не создаётся и не читается; сначала можно проверить полученную строку.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientpath-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientpath): `bridge.ClientPath`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprofilepath"></a>
## UO.ClientProfilePath

[Українська](UO-Topic-profiles-configuration#uoclientprofilepath) · [Русский](RU-UO-Topic-profiles-configuration#uoclientprofilepath) · [English](EN-UO-Topic-profiles-configuration#uoclientprofilepath) · [Deutsch](DE-UO-Topic-profiles-configuration#uoclientprofilepath) · [Français](FR-UO-Topic-profiles-configuration#uoclientprofilepath) · [Italiano](IT-UO-Topic-profiles-configuration#uoclientprofilepath) · [Español](ES-UO-Topic-profiles-configuration#uoclientprofilepath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoclientprofilepath) · [日本語](JA-UO-Topic-profiles-configuration#uoclientprofilepath) · [한국어](KO-UO-Topic-profiles-configuration#uoclientprofilepath)

<a name="uo-clientprofilepath-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.ClientProfilePath();
```

Возвращает текущий каталог профиля клиента.

<a name="uo-clientprofilepath-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-clientprofilepath-возвращает"></a>
### Возвращает

string — путь к каталогу. Это не bool, не массив и не ID. Пустой путь означает, что значение недоступно; не используйте его как текущую рабочую папку по умолчанию.

<a name="uo-clientprofilepath-поведение"></a>
### Поведение

- Читается ProfileManager.ProfilePath; если профиль ещё не выбран, возвращается пустая строка. Сам вызов не создаёт профиль и не переносит настройки.
- Команда только читает путь, ничего не открывает, не создаёт и не сохраняет. Конечный разделитель не следует предполагать; пример helper добавляет его при необходимости.
- Имя является игровым/клиентским API и пишется с UO. ClientPath возвращает каталог клиента, ClientProfilePath — каталог активного профиля.

<a name="uo-clientprofilepath-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clientprofilepath-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="uo-clientprofilepath-1-прочитать-путь--прямой-скрипт"></a>
#### 1. Прочитать путь — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. folder — строка; пустое значение обрабатывается отдельно.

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

<a name="uo-clientprofilepath-2-сравнить-папку-клиента-с-папкой-профиля--функция-сценария"></a>
#### 2. Сравнить папку клиента с папкой профиля — функция сценария

**Параметры и ход выполнения:**

- Эти папки имеют разное назначение. Скрипт выводит обе строки, не меняя конфигурацию или профиль.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-clientprofilepath-3-полная-функция-построения-пути-к-своему-файлу--класс-сценария"></a>
#### 3. Полная функция построения пути к своему файлу — класс сценария

**Параметры и ход выполнения:**

- ChildPath показана целиком: folder — полученный каталог, leaf — имя файла. Это соединение строк для заданного имени, не универсальный нормализатор путей.
- Файл не создаётся и не читается; сначала можно проверить полученную строку.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprofilepath-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgecurrentprofilepath): `bridge.CurrentProfilePath`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-extchangeprofile"></a>
## UO.ExtChangeProfile

[Українська](UO-Topic-profiles-configuration#uoextchangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoextchangeprofile) · [English](EN-UO-Topic-profiles-configuration#uoextchangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoextchangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uoextchangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoextchangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uoextchangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoextchangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoextchangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoextchangeprofile)

<a name="uo-extchangeprofile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

Меняет выбранный профиль следующего подключения самостоятельного клиента, когда сессия отключена.

<a name="uo-extchangeprofile-параметры"></a>
### Параметры

- `profileName` — Имя сохранённого профиля/персонажа, разрешаемое TryResolveProfileCharacter для выбранного shard. Пустое/неизвестное имя даёт -4.
- `shardName` — Необязательное имя shard. Пустое значение использует CurrentProfile.ServerName, World.ServerName или LastServerName.
- `charName` — Необязательное имя персонажа. Пустое значение использует сохранённое имя профиля.

<a name="uo-extchangeprofile-возвращает"></a>
### Возвращает

int: 0 — выбор подготовлен; -2 — менеджерская сессия либо подключение/игровой мир активны; -3 — выполняется более одного скрипта; -4 — имя профиля/shard не разрешается.

<a name="uo-extchangeprofile-поведение"></a>
### Поведение

- ChangeProfile передаёт пустые shard/character; ExtChangeProfile допускает явный shard и character. В менеджерской сессии нужно выбрать другую сессию в ClassicUO Manager — работающая сессия сохраняет свой профиль.
- При успехе сохраняет и выгружает текущий профиль, меняет LastServerName, сохраняет настройки и назначает следующий character. Само подключение не начинается; для него отдельно вызывается Connect.

<a name="uo-extchangeprofile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-extchangeprofile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extchangeprofile-1-проверить-код-отказа--прямой-скрипт"></a>
#### 1. Проверить код отказа — прямой скрипт

**Параметры и ход выполнения:**

- Используйте фактическое сохранённое имя профиля; отрицательный код описывает отказ.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-extchangeprofile-2-пустое-имя--функция-сценария"></a>
#### 2. Пустое имя — функция сценария

**Параметры и ход выполнения:**

- Отключённый standalone клиент без другого нарушения возвращает -4 для пустого имени.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-extchangeprofile-3-подключение-после-успешного-выбора--класс-сценария"></a>
#### 3. Подключение после успешного выбора — класс сценария

**Параметры и ход выполнения:**

- Connect вызывается только после кода 0; ответ сервера ещё не подтверждён.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extchangeprofile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**Параметры:** `profileName` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**Параметры:** `profileName` (Any), `shardName` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**Параметры:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistclear"></a>
## UO.GListClear

[Українська](UO-Topic-profiles-configuration#uoglistclear) · [Русский](RU-UO-Topic-profiles-configuration#uoglistclear) · [English](EN-UO-Topic-profiles-configuration#uoglistclear) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistclear) · [Français](FR-UO-Topic-profiles-configuration#uoglistclear) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistclear) · [Español](ES-UO-Topic-profiles-configuration#uoglistclear) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistclear) · [日本語](JA-UO-Topic-profiles-configuration#uoglistclear) · [한국어](KO-UO-Topic-profiles-configuration#uoglistclear)

<a name="uo-glistclear-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.GListClear();
```

Очищает весь временный список перед новой серией действий.

<a name="uo-glistclear-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-glistclear-возвращает"></a>
### Возвращает

void — результата нет. После очистки GListSize() возвращает 0.

<a name="uo-glistclear-поведение"></a>
### Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не var/объявление переменной и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

<a name="uo-glistclear-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-glistclear-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="uo-glistclear-1-glistclear--1--прямой-скрипт"></a>
#### 1. GListClear — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Clear удаляет оба правила, Size подтверждает пустоту. Предметы персонажа остаются на месте.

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

<a name="uo-glistclear-2-glistclear--2--функция-сценария"></a>
#### 2. GListClear — 2 — функция сценария

**Параметры и ход выполнения:**

- Старые правила удаляются перед добавлением ore; перебор показывает только новое правило с graphic 0x19B9.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-glistclear-3-glistclear--3--класс-сценария"></a>
#### 3. GListClear — 3 — класс сценария

**Параметры и ход выполнения:**

- Число, ранее прочитанное в retained, остаётся доступным после очистки списка. Список уже содержит 0 записей.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistclear-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoglistclear).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistget"></a>
## UO.GListGet

[Українська](UO-Topic-profiles-configuration#uoglistget) · [Русский](RU-UO-Topic-profiles-configuration#uoglistget) · [English](EN-UO-Topic-profiles-configuration#uoglistget) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistget) · [Français](FR-UO-Topic-profiles-configuration#uoglistget) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistget) · [Español](ES-UO-Topic-profiles-configuration#uoglistget) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistget) · [日本語](JA-UO-Topic-profiles-configuration#uoglistget) · [한국어](KO-UO-Topic-profiles-configuration#uoglistget)

<a name="uo-glistget-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GListGet(object? nameValue);
```

Читает значение из временного списка по имени правила или счётчика.

<a name="uo-glistget-параметры"></a>
### Параметры

- `nameValue` — object? преобразуется в строку. Имена сравниваются без учёта регистра: "bandage" и "BANDAGE" — один ключ. Рекомендуется непустое строковое имя; пустое имя тоже допустимо.

<a name="uo-glistget-возвращает"></a>
### Возвращает

object? — сохранённое значение с прежним типом. Если ключа нет, int 0. Сохранённый 0 неотличим от отсутствия по одному GListGet; проверяйте имена.

<a name="uo-glistget-поведение"></a>
### Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не var/объявление переменной и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

<a name="uo-glistget-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-glistget-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistget-1-glistget--1--прямой-скрипт"></a>
#### 1. GListGet — 1 — прямой скрипт

**Параметры и ход выполнения:**

- BANDAGE находит ключ bandage. 0x0E21 — graphic бинта, не его уникальный serial.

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

<a name="uo-glistget-2-glistget--2--функция-сценария"></a>
#### 2. GListGet — 2 — функция сценария

**Параметры и ход выполнения:**

- Полная функция HasEntry перебирает имена; так 0 в processed отличается от отсутствующего missing. Для собственных ключей здесь использованы ASCII-имена.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-glistget-3-glistget--3--класс-сценария"></a>
#### 3. GListGet — 3 — класс сценария

**Параметры и ход выполнения:**

- delay — число миллисекунд; UO.Wait вызывается только для значения в диапазоне 50–5000. Пример ждёт 350 мс.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistget-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**Параметры:** `nameValue` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoglistget).
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `nameValue.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposname"></a>
## UO.GListPosName

[Українська](UO-Topic-profiles-configuration#uoglistposname) · [Русский](RU-UO-Topic-profiles-configuration#uoglistposname) · [English](EN-UO-Topic-profiles-configuration#uoglistposname) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistposname) · [Français](FR-UO-Topic-profiles-configuration#uoglistposname) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistposname) · [Español](ES-UO-Topic-profiles-configuration#uoglistposname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistposname) · [日本語](JA-UO-Topic-profiles-configuration#uoglistposname) · [한국어](KO-UO-Topic-profiles-configuration#uoglistposname)

<a name="uo-glistposname-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GListPosName(object? index);
```

Читает имя записи по её позиции для перебора правил.

<a name="uo-glistposname-параметры"></a>
### Параметры

- `index` — int: индекс от 0 до GListSize()-1 включительно. Это не serial, graphic или количество единиц в стопке.

<a name="uo-glistposname-возвращает"></a>
### Возвращает

string — имя в последней записанной форме регистра. Недопустимый индекс возвращает ""; пустой ключ тоже возвращает "".

<a name="uo-glistposname-поведение"></a>
### Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не var/объявление переменной и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

<a name="uo-glistposname-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-glistposname-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="uo-glistposname-1-glistposname--1--прямой-скрипт"></a>
#### 1. GListPosName — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Индекс 0 означает первое правило. Перед чтением проверяется, что список не пуст.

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

<a name="uo-glistposname-2-glistposname--2--функция-сценария"></a>
#### 2. GListPosName — 2 — функция сценария

**Параметры и ход выполнения:**

- HasEntry возвращает true для записанного нулевого счётчика и false для отсутствующего имени.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-glistposname-3-glistposname--3--класс-сценария"></a>
#### 3. GListPosName — 3 — класс сценария

**Параметры и ход выполнения:**

- Повторная запись BANDAGE меняет написание имени на первой позиции; gold остаётся второй.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposname-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**Параметры:** `index` (Integer)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoglistposname).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposvalue"></a>
## UO.GListPosValue

[Українська](UO-Topic-profiles-configuration#uoglistposvalue) · [Русский](RU-UO-Topic-profiles-configuration#uoglistposvalue) · [English](EN-UO-Topic-profiles-configuration#uoglistposvalue) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistposvalue) · [Français](FR-UO-Topic-profiles-configuration#uoglistposvalue) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistposvalue) · [Español](ES-UO-Topic-profiles-configuration#uoglistposvalue) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistposvalue) · [日本語](JA-UO-Topic-profiles-configuration#uoglistposvalue) · [한국어](KO-UO-Topic-profiles-configuration#uoglistposvalue)

<a name="uo-glistposvalue-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GListPosValue(object? index);
```

Читает значение записи по позиции, например graphic из заранее заполненного списка.

<a name="uo-glistposvalue-параметры"></a>
### Параметры

- `index` — int: индекс от 0 до GListSize()-1 включительно. Это не serial, graphic или количество единиц в стопке.

<a name="uo-glistposvalue-возвращает"></a>
### Возвращает

object? — значение с сохранённым типом; недопустимый индекс возвращает int 0. Проверяйте границы, так как настоящий 0 допустим.

<a name="uo-glistposvalue-поведение"></a>
### Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не var/объявление переменной и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

<a name="uo-glistposvalue-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-glistposvalue-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistposvalue-1-glistposvalue--1--прямой-скрипт"></a>
#### 1. GListPosValue — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Индекс 1 выбирает второе правило gold. Проверка границ предшествует чтению значения.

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

<a name="uo-glistposvalue-2-glistposvalue--2--функция-сценария"></a>
#### 2. GListPosValue — 2 — функция сценария

**Параметры и ход выполнения:**

- Перебор ищет graphic бинта в правилах, а не предмет в мире; никаких игровых запросов не отправляется.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-glistposvalue-3-glistposvalue--3--класс-сценария"></a>
#### 3. GListPosValue — 3 — класс сценария

**Параметры и ход выполнения:**

- Индекс 0 существует, поэтому значение 0 является действительным счётчиком; проверка значения на ненулевое здесь была бы ошибкой.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposvalue-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**Параметры:** `index` (Integer)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoglistposvalue).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistset"></a>
## UO.GListSet

[Українська](UO-Topic-profiles-configuration#uoglistset) · [Русский](RU-UO-Topic-profiles-configuration#uoglistset) · [English](EN-UO-Topic-profiles-configuration#uoglistset) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistset) · [Français](FR-UO-Topic-profiles-configuration#uoglistset) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistset) · [Español](ES-UO-Topic-profiles-configuration#uoglistset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistset) · [日本語](JA-UO-Topic-profiles-configuration#uoglistset) · [한국어](KO-UO-Topic-profiles-configuration#uoglistset)

<a name="uo-glistset-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.GListSet(object? nameValue, object? value);
```

Записывает именованное значение во временный список: например, graphic правила лута или счётчик обработанных предметов.

<a name="uo-glistset-параметры"></a>
### Параметры

- `nameValue` — object? преобразуется в строку. Имена сравниваются без учёта регистра: "bandage" и "BANDAGE" — один ключ. Рекомендуется непустое строковое имя; пустое имя тоже допустимо.

<a name="uo-glistset-возвращает"></a>
### Возвращает

void — результата нет; отдельная команда, без присваивания.

<a name="uo-glistset-поведение"></a>
### Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не var/объявление переменной и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

<a name="uo-glistset-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-glistset-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="uo-glistset-1-glistset--1--прямой-скрипт"></a>
#### 1. GListSet — 1 — прямой скрипт

**Параметры и ход выполнения:**

- bandage и gold — имена правил, числа — graphic. BANDAGE заменяет первую запись, не создаёт третью; вывод показывает порядок.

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

<a name="uo-glistset-2-glistset--2--функция-сценария"></a>
#### 2. GListSet — 2 — функция сценария

**Параметры и ход выполнения:**

- processed начинается с 0. Три шага увеличивают сохранённый счётчик до 3; игровые предметы здесь не перемещаются.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-glistset-3-glistset--3--класс-сценария"></a>
#### 3. GListSet — 3 — класс сценария

**Параметры и ход выполнения:**

- mode — строка, limit — число 2. Режим выбирает ветку, число ограничивает обработку двумя шагами.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistset-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**Параметры:** `nameValue` (Any), `value` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoglistset).
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `nameValue.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistsize"></a>
## UO.GListSize

[Українська](UO-Topic-profiles-configuration#uoglistsize) · [Русский](RU-UO-Topic-profiles-configuration#uoglistsize) · [English](EN-UO-Topic-profiles-configuration#uoglistsize) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistsize) · [Français](FR-UO-Topic-profiles-configuration#uoglistsize) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistsize) · [Español](ES-UO-Topic-profiles-configuration#uoglistsize) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistsize) · [日本語](JA-UO-Topic-profiles-configuration#uoglistsize) · [한국어](KO-UO-Topic-profiles-configuration#uoglistsize)

<a name="uo-glistsize-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GListSize();
```

Считает именованные записи временного списка, чтобы проверить пустоту или ограничить перебор.

<a name="uo-glistsize-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-glistsize-возвращает"></a>
### Возвращает

int >= 0 — число уникальных имён, не количество предметов или единиц в стопках.

<a name="uo-glistsize-поведение"></a>
### Поведение

- Список принадлежит экземпляру runtime. Другие запуски скриптов имеют свои списки. GList не является общим межпрофильным хранилищем; эти команды не записывают файл и не входят в сохранённое состояние профиля. Новому runtime достаётся пустой список. Это также не var/объявление переменной и не UO.SetGlobal.
- Новое имя добавляется в конец. Повторное имя без учёта регистра заменяет значение и написание имени на прежнем месте. Чтение ничего не удаляет. Нельзя очищать или добавлять записи посреди перебора, если нужны стабильные индексы.
- Операции локальные: без пакетов, поиска объектов и задержки. Set/Get ищут имя последовательно; для больших наборов используйте Dictionary. Отдельной команды удаления одного ключа в этом семействе нет; Clear очищает все записи.

<a name="uo-glistsize-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-glistsize-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="uo-glistsize-1-glistsize--1--прямой-скрипт"></a>
#### 1. GListSize — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Пустой набор прекращает процедуру до обработки правил.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-2-glistsize--2--функция-сценария"></a>
#### 2. GListSize — 2 — функция сценария

**Параметры и ход выполнения:**

- Два правила перебираются по индексам 0 и 1; условие i < Size не допускает обращения к индексу 2.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-glistsize-3-glistsize--3--класс-сценария"></a>
#### 3. GListSize — 3 — класс сценария

**Параметры и ход выполнения:**

- Замена BANDAGE не увеличивает число имён; до и после Size равно 2.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistsize-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoglistsize).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-geteasyuo"></a>
## UO.GetEasyUO

[Українська](UO-Topic-profiles-configuration#uogeteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uogeteasyuo) · [English](EN-UO-Topic-profiles-configuration#uogeteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uogeteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uogeteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uogeteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uogeteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uogeteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uogeteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uogeteasyuo)

<a name="uo-geteasyuo-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetEasyUO(object? number);
```

Читает строку из пользовательского Windows registry EasyUO.

<a name="uo-geteasyuo-параметры"></a>
### Параметры

- `number` — int/значение, преобразуемое NumberConversions.ToInt. Формирует десятичное имя registry value.

<a name="uo-geteasyuo-возвращает"></a>
### Возвращает

string — значение HKCU\Software\EasyUO\<number>; если его нет, проверяется имя *<number>. При отсутствии ключа/значения или вне Windows возвращается пустая строка.

<a name="uo-geteasyuo-поведение"></a>
### Поведение

- Чтение не создаёт ключ и не обращается к игровому миру. Устаревший registry интерфейс отличается от GetGlobal. Системная ошибка доступа registry может распространиться; отдельного catch в bridge нет.

<a name="uo-geteasyuo-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-geteasyuo-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="uo-geteasyuo-1-прочитать-запись-1--прямой-скрипт"></a>
#### 1. Прочитать запись 1 — прямой скрипт

**Параметры и ход выполнения:**

- Сначала читается имя 1, затем *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="uo-geteasyuo-2-проверить-пустой-результат--функция-сценария"></a>
#### 2. Проверить пустой результат — функция сценария

**Параметры и ход выполнения:**

- Пустая строка может быть отсутствием значения или сохранённым пустым текстом.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-geteasyuo-3-сохранённый-номер--класс-сценария"></a>
#### 3. Сохранённый номер — класс сценария

**Параметры и ход выполнения:**

- Номер определяет registry value, а не serial объекта.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-geteasyuo-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-geteasyuo-uogeteasyuonumber--uogeteasyuoany"></a>
#### `UO.GetEasyUO(number)` — `UO.GetEasyUO(Any)`

**Параметры:** `number` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetEasyUO`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogeteasyuo).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegeteasyuo): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(number)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getglobal"></a>
## UO.GetGlobal

## Сигнатуры C#

```csharp
string UO.GetGlobal(object? name);
dynamic UO.GetGlobal(object? globalRegion, object? varName);
```

### Поведение и результат

SetGlobal и GetGlobal используют одно пространство для всех скриптов и профилей, включая разные процессы Full Client и Client. Значения хранятся как строки; отсутствующий ключ возвращает "N/A". Регистр ключа учитывается. Формы с region используют пару region/name. Файл Manager/Game Manager/CSharp/globals.json читается заново под межпроцессной блокировкой; перезапуск сохраняет значения. Shared-формы — явные синонимы этого же хранилища.

### Параметры

- `globalRegion` — Пространство имён; объединяется с именем ключа.
- `name` — Имя общего ключа с учётом регистра.
- `varName` — Имя общего ключа с учётом регистра.

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

### Команды чата

```text
#getglobal team.target
#get global team.message
```

### Самостоятельные примеры C#

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

### 1

```csharp
string value = UO.GetGlobal("team.target");
UO.Print(value);
```

### 2

```csharp
string value = UO.GetGlobal("team.delay");
if (int.TryParse(value, out int milliseconds))
    UO.Print(milliseconds.ToString());
```

### 3

```csharp
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string value = api.GetGlobal("team.target");
        api.Print(value);
    }
}
```

### Внутренние вызовы

```text
CSharpGameApi.GetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.GetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```

<a name="uo-getglobal-c-сигнатуры"></a>
<a name="uo-getglobal-параметры"></a>
<a name="uo-getglobal-возвращает"></a>
<a name="uo-getglobal-поведение"></a>
<a name="uo-getglobal-самостоятельные-c-скрипты"></a>
<a name="uo-getglobal-простой-пример"></a>
<a name="uo-getglobal-1-getglobal--1--прямой-скрипт"></a>
<a name="uo-getglobal-2-getglobal--2--функция-сценария"></a>
<a name="uo-getglobal-3-getglobal--3--класс-сценария"></a>
<a name="uo-getglobal-реализация-команды"></a>
<a name="uo-getglobal-uogetglobalname--uogetglobalstring"></a>
<a name="uo-getglobal-uogetglobalglobalregion-varname--uogetglobalanyany"></a>

---

<a name="uo-getprofile"></a>
## UO.GetProfile

[Українська](UO-Topic-profiles-configuration#uogetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uogetprofile) · [English](EN-UO-Topic-profiles-configuration#uogetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uogetprofile) · [Français](FR-UO-Topic-profiles-configuration#uogetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uogetprofile) · [Español](ES-UO-Topic-profiles-configuration#uogetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uogetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uogetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uogetprofile)

<a name="uo-getprofile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetProfile(object? serial);
```

Читает публичное описание персонажа, которое сервер присылает для окна Profile. Полезно для чтения заметок или поиска текста в описании выбранного персонажа. Это не настройки профиля менеджера.

<a name="uo-getprofile-параметры"></a>
### Параметры

- `serial` — Serial персонажа: число, строка с ID 0x… либо объектный селектор, например "self" или "lasttarget". Это не тип тела, не имя файла и не профиль менеджера.

<a name="uo-getprofile-возвращает"></a>
### Возвращает

string — текст основного описания, без заголовка и подписи. Пустое описание законно; пустой результат также возможен при отсутствии ответа за 3 секунды. Это не true/false. Запрос посылается при каждом вызове; если описание уже сохранено в сеансе, оно возвращается сразу, включая черновик открытого окна. Это не гарантия свежего ответа сервера.

<a name="uo-getprofile-поведение"></a>
### Поведение

- Описание и его черновик принадлежат сеансу. Закрытие игрового окна сохраняет их без публикации, открытие восстанавливает окно Profile. Явное закрытие собственного Profile отправляет изменённый текст один раз; чужой текст не отправляется. Новый ответ сервера заменяет старые данные, разрыв соединения их очищает. GetProfile сам ничего не редактирует.

<a name="uo-getprofile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getprofile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="uo-getprofile-1-прямое-применение--прямой-скрипт"></a>
#### 1. Прямое применение — прямой скрипт

**Параметры и ход выполнения:**

- "self" — описание своего персонажа; не конфигурация аккаунта. Выводится текст, полученный от сервера или уже сохранённый в сеансе.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprofile-2-игровое-условие--функция-сценария"></a>
#### 2. Игровое условие — функция сценария

**Параметры и ход выполнения:**

- Нужен существующий lasttarget. FindText ищет регистрозависимое слово "Healer" в произвольном тексте. При совпадении AddObject сохраняет выбранный serial под именем healerNote. Это заметка пользователя, не доказательство профессии NPC.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-getprofile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Вся функция HasPublicNote приведена ниже. Проверяет существование объекта и подстроку, возвращает true/false. "Guild" — демонстрационный текст; пустой ответ не подтверждает отсутствие такой записи на сервере.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprofile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**Параметры:** `serial` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetprofile): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(serial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-loadhotkeys"></a>
## UO.LoadHotkeys

[Українська](UO-Topic-profiles-configuration#uoloadhotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uoloadhotkeys) · [English](EN-UO-Topic-profiles-configuration#uoloadhotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uoloadhotkeys) · [Français](FR-UO-Topic-profiles-configuration#uoloadhotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uoloadhotkeys) · [Español](ES-UO-Topic-profiles-configuration#uoloadhotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoloadhotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uoloadhotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uoloadhotkeys)

<a name="uo-loadhotkeys-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.LoadHotkeys();
```

Загружает сохранённые макросы и горячие клавиши.

<a name="uo-loadhotkeys-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-loadhotkeys-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-loadhotkeys-поведение"></a>
### Поведение

- LoadHotkeys вызывает _world.Macros.Load через Invoke. Текущая таблица макросов заменяется данными локального профиля.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="uo-loadhotkeys-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-loadhotkeys-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Загружает сохранённые макросы и горячие клавиши.

```csharp
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- LoadHotkeys вызывает _world.Macros.Load через Invoke. Текущая таблица макросов заменяется данными локального профиля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="uo-loadhotkeys-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-loadhotkeys-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeloadhotkeys): `bridge.LoadHotkeys()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profilename"></a>
## UO.ProfileName

[Українська](UO-Topic-profiles-configuration#uoprofilename) · [Русский](RU-UO-Topic-profiles-configuration#uoprofilename) · [English](EN-UO-Topic-profiles-configuration#uoprofilename) · [Deutsch](DE-UO-Topic-profiles-configuration#uoprofilename) · [Français](FR-UO-Topic-profiles-configuration#uoprofilename) · [Italiano](IT-UO-Topic-profiles-configuration#uoprofilename) · [Español](ES-UO-Topic-profiles-configuration#uoprofilename) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoprofilename) · [日本語](JA-UO-Topic-profiles-configuration#uoprofilename) · [한국어](KO-UO-Topic-profiles-configuration#uoprofilename)

<a name="uo-profilename-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ProfileName();
```

Читает имя текущего профиля.

<a name="uo-profilename-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-profilename-возвращает"></a>
### Возвращает

string — текст поля bridge.ProfileName; без доступных данных возможна пустая строка. Это не признак подключения и не числовой ID.

<a name="uo-profilename-поведение"></a>
### Поведение

- ExecuteClientApiCompatibility возвращает bridge.ProfileName без изменения выбора профиля или сервера.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="uo-profilename-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-profilename-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profilename-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает имя текущего профиля.

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

<a name="uo-profilename-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteClientApiCompatibility возвращает bridge.ProfileName без изменения выбора профиля или сервера.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-profilename-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profilename-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-profilename-uoprofilename--uoprofilename"></a>
#### `UO.ProfileName()` — `UO.ProfileName()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](RU-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeprofilename): `bridge.ProfileName`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profileshardname"></a>
## UO.ProfileShardName

[Українська](UO-Topic-profiles-configuration#uoprofileshardname) · [Русский](RU-UO-Topic-profiles-configuration#uoprofileshardname) · [English](EN-UO-Topic-profiles-configuration#uoprofileshardname) · [Deutsch](DE-UO-Topic-profiles-configuration#uoprofileshardname) · [Français](FR-UO-Topic-profiles-configuration#uoprofileshardname) · [Italiano](IT-UO-Topic-profiles-configuration#uoprofileshardname) · [Español](ES-UO-Topic-profiles-configuration#uoprofileshardname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoprofileshardname) · [日本語](JA-UO-Topic-profiles-configuration#uoprofileshardname) · [한국어](KO-UO-Topic-profiles-configuration#uoprofileshardname)

<a name="uo-profileshardname-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ProfileShardName();
```

Читает имя шарда.

<a name="uo-profileshardname-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-profileshardname-возвращает"></a>
### Возвращает

string — текст поля bridge.ShardName; без доступных данных возможна пустая строка. Это не признак подключения и не числовой ID.

<a name="uo-profileshardname-поведение"></a>
### Поведение

- ExecuteClientApiCompatibility возвращает bridge.ShardName без изменения выбора профиля или сервера.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="uo-profileshardname-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-profileshardname-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ProfileShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profileshardname-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает имя шарда.

```csharp
var value = UO.ProfileShardName();
UO.Print(value);
```

<a name="uo-profileshardname-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteClientApiCompatibility возвращает bridge.ShardName без изменения выбора профиля или сервера.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-profileshardname-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.ProfileShardName();
        UO.Wait(500);
        var after = UO.ProfileShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profileshardname-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-profileshardname-uoprofileshardname--uoprofileshardname"></a>
#### `UO.ProfileShardName()` — `UO.ProfileShardName()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeshardname): `bridge.ShardName`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqprofile"></a>
## UO.ReqProfile

[Українська](UO-Topic-profiles-configuration#uoreqprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoreqprofile) · [English](EN-UO-Topic-profiles-configuration#uoreqprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoreqprofile) · [Français](FR-UO-Topic-profiles-configuration#uoreqprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoreqprofile) · [Español](ES-UO-Topic-profiles-configuration#uoreqprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoreqprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoreqprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoreqprofile)

<a name="uo-reqprofile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

Печатает известный profile-текст персонажа.

<a name="uo-reqprofile-параметры"></a>
### Параметры

- `mobile` — Необязательный serial/алиас. Без аргумента — "lasttarget". Это не локальный профиль настроек ClassicUO.

<a name="uo-reqprofile-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-reqprofile-поведение"></a>
### Поведение

- ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.
- Для значения string используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

<a name="uo-reqprofile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-reqprofile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="uo-reqprofile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Печатает известный profile-текст персонажа.

```csharp
UO.ReqProfile();
```

<a name="uo-reqprofile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="uo-reqprofile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Для значения string используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqprofile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**Параметры:** `mobile` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resetprofile"></a>
## UO.ResetProfile

[Українська](UO-Topic-profiles-configuration#uoresetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoresetprofile) · [English](EN-UO-Topic-profiles-configuration#uoresetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoresetprofile) · [Français](FR-UO-Topic-profiles-configuration#uoresetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoresetprofile) · [Español](ES-UO-Topic-profiles-configuration#uoresetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoresetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoresetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoresetprofile)

<a name="uo-resetprofile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ResetProfile();
```

Сбрасывает активный профиль к значениям по умолчанию.

<a name="uo-resetprofile-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-resetprofile-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-resetprofile-поведение"></a>
### Поведение

- ResetProfile вызывает ProfileManager.ResetCurrentProfileToDefault; если активного профиля нет, выводится ошибка. Меняет локальные настройки, поэтому сохранённые пользовательские значения могут быть потеряны.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="uo-resetprofile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-resetprofile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="uo-resetprofile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сбрасывает активный профиль к значениям по умолчанию.

```csharp
UO.ResetProfile();
```

<a name="uo-resetprofile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ResetProfile вызывает ProfileManager.ResetCurrentProfileToDefault; если активного профиля нет, выводится ошибка. Меняет локальные настройки, поэтому сохранённые пользовательские значения могут быть потеряны.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="uo-resetprofile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resetprofile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeresetprofile): `bridge.ResetProfile()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-saveconfig"></a>
## UO.SaveConfig

[Українська](UO-Topic-profiles-configuration#uosaveconfig) · [Русский](RU-UO-Topic-profiles-configuration#uosaveconfig) · [English](EN-UO-Topic-profiles-configuration#uosaveconfig) · [Deutsch](DE-UO-Topic-profiles-configuration#uosaveconfig) · [Français](FR-UO-Topic-profiles-configuration#uosaveconfig) · [Italiano](IT-UO-Topic-profiles-configuration#uosaveconfig) · [Español](ES-UO-Topic-profiles-configuration#uosaveconfig) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosaveconfig) · [日本語](JA-UO-Topic-profiles-configuration#uosaveconfig) · [한국어](KO-UO-Topic-profiles-configuration#uosaveconfig)

<a name="uo-saveconfig-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SaveConfig();
```

Сохраняет текущий профиль ClassicUO.

<a name="uo-saveconfig-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-saveconfig-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-saveconfig-поведение"></a>
### Поведение

- SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает настройки локального профиля; путь берётся у ProfileManager.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="uo-saveconfig-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-saveconfig-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="uo-saveconfig-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сохраняет текущий профиль ClassicUO.

```csharp
UO.SaveConfig();
```

<a name="uo-saveconfig-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- SaveConfig вызывает ProfileManager.SaveCurrentProfile через Invoke. Команда записывает настройки локального профиля; путь берётся у ProfileManager.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="uo-saveconfig-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-saveconfig-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosaveconfig).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesaveconfig): `bridge.SaveConfig()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-savehotkeys"></a>
## UO.SaveHotkeys

[Українська](UO-Topic-profiles-configuration#uosavehotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uosavehotkeys) · [English](EN-UO-Topic-profiles-configuration#uosavehotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uosavehotkeys) · [Français](FR-UO-Topic-profiles-configuration#uosavehotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uosavehotkeys) · [Español](ES-UO-Topic-profiles-configuration#uosavehotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosavehotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uosavehotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uosavehotkeys)

<a name="uo-savehotkeys-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SaveHotkeys();
```

Сохраняет макросы и горячие клавиши.

<a name="uo-savehotkeys-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-savehotkeys-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-savehotkeys-поведение"></a>
### Поведение

- SaveHotkeys вызывает _world.Macros.Save через Invoke. Сохраняется локальная таблица макросов текущего профиля.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="uo-savehotkeys-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-savehotkeys-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сохраняет макросы и горячие клавиши.

```csharp
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- SaveHotkeys вызывает _world.Macros.Save через Invoke. Сохраняется локальная таблица макросов текущего профиля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="uo-savehotkeys-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-savehotkeys-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](RU-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgesavehotkeys): `bridge.SaveHotkeys()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-set"></a>
## UO.Set

[Українська](UO-Topic-profiles-configuration#uoset) · [Русский](RU-UO-Topic-profiles-configuration#uoset) · [English](EN-UO-Topic-profiles-configuration#uoset) · [Deutsch](DE-UO-Topic-profiles-configuration#uoset) · [Français](FR-UO-Topic-profiles-configuration#uoset) · [Italiano](IT-UO-Topic-profiles-configuration#uoset) · [Español](ES-UO-Topic-profiles-configuration#uoset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoset) · [日本語](JA-UO-Topic-profiles-configuration#uoset) · [한국어](KO-UO-Topic-profiles-configuration#uoset)

<a name="uo-set-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Set(object? name, object? value);
```

Меняет одну из трёх legacy-настроек.

<a name="uo-set-параметры"></a>
### Параметры

- `name` — Строка без учёта регистра: "finddistance", "grabdelay" либо "equipfordress". Неизвестное имя молча игнорируется.
- `value` — int либо double/0x-текст. Для строковой формы TryStr2Int; неверный текст превращается в 0, не ошибку.

<a name="uo-set-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-set-поведение"></a>
### Поведение

- finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter произвольных свойств нет.
- Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.

<a name="uo-set-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-set-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="uo-set-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Меняет одну из трёх legacy-настроек.

```csharp
UO.Set("finddistance", 10);
```

<a name="uo-set-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- finddistance вызывает bridge.SetFindDistance, grabdelay — bridge.SetGrabDelay, equipfordress присваивает state.UseEquipForDress. Это три отдельных настройки; универсального setter произвольных свойств нет.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="uo-set-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Строковое значение сначала преобразуется TryStr2Int с fallback=0. Поэтому опечатка может записать 0 в распознанную настройку. Сам Set не ищет предметы и не переодевает.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-set-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**Параметры:** `name` (String), `value` (Integer/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoset).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](RU-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgesetfinddistance): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](RU-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgesetgrabdelay): `bridge.SetGrabDelay(value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**Параметры:** `name` (String), `value` (Integer/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoset).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoset): `Set(name, valueInt)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setdefault"></a>
## UO.SetDefault

[Українська](UO-Topic-profiles-configuration#uosetdefault) · [Русский](RU-UO-Topic-profiles-configuration#uosetdefault) · [English](EN-UO-Topic-profiles-configuration#uosetdefault) · [Deutsch](DE-UO-Topic-profiles-configuration#uosetdefault) · [Français](FR-UO-Topic-profiles-configuration#uosetdefault) · [Italiano](IT-UO-Topic-profiles-configuration#uosetdefault) · [Español](ES-UO-Topic-profiles-configuration#uosetdefault) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosetdefault) · [日本語](JA-UO-Topic-profiles-configuration#uosetdefault) · [한국어](KO-UO-Topic-profiles-configuration#uosetdefault)

<a name="uo-setdefault-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetDefault(object? name, object? @object);
```

Сохраняет именованный alias serial в состоянии runtime.

<a name="uo-setdefault-параметры"></a>
### Параметры

- `name` — Имя alias как текст, регистр обрабатывает Objects-словарь.
- `object` — Serial/алиас через Arg/GetObject. Имя и serial идут в этом порядке.

<a name="uo-setdefault-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-setdefault-поведение"></a>
### Поведение

- ExecuteLegacyManualAlias вызывает state.Objects.Set(Text(0),Arg(1)). Интерактивного выбора нет; существование serial не проверяется.
- Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При последующих вызовах alias разрешается заново.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-setdefault-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setdefault-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сохраняет именованный alias serial в состоянии runtime.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает state.Objects.Set(Text(0),Arg(1)). Интерактивного выбора нет; существование serial не проверяется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="uo-setdefault-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это запись имени объекта, не сброс профиля и не изменение всех настроек на defaults. При последующих вызовах alias разрешается заново.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setdefault-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**Параметры:** `name` (Any), `object` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-seteasyuo"></a>
## UO.SetEasyUO

[Українська](UO-Topic-profiles-configuration#uoseteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uoseteasyuo) · [English](EN-UO-Topic-profiles-configuration#uoseteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uoseteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uoseteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uoseteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uoseteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoseteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uoseteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uoseteasyuo)

<a name="uo-seteasyuo-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetEasyUO(object? number, object? value);
```

Записывает строковое значение в Windows registry EasyUO.

<a name="uo-seteasyuo-параметры"></a>
### Параметры

- `number` — int номер значения, форматируется double без *-префикса.
- `value` — Текст через ToString; сохраняется как передан.

<a name="uo-seteasyuo-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-seteasyuo-поведение"></a>
### Поведение

- На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи, SetValue(decimalNumber,value,RegistryValueKind.string). На других ОС выводит сообщение и не записывает.
- Это внешняя постоянная запись в registry текущего пользователя, не scoped global runtime и не игровой serial. Ошибки доступа к registry не скрываются этой функцией.

<a name="uo-seteasyuo-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-seteasyuo-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Записывает строковое значение в Windows registry EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- На Windows открывает/создаёт HKCU\Software\EasyUO с правом записи, SetValue(decimalNumber,value,RegistryValueKind.String). На других ОС выводит сообщение и не записывает.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="uo-seteasyuo-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это внешняя постоянная запись в registry текущего пользователя, не scoped global runtime и не игровой serial. Ошибки доступа к registry не скрываются этой функцией.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-seteasyuo-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**Параметры:** `number` (Any), `value` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoseteasyuo).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeseteasyuo): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setglobal"></a>
## UO.SetGlobal

## Сигнатуры C#

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

### Поведение и результат

SetGlobal и GetGlobal используют одно пространство для всех скриптов и профилей, включая разные процессы Full Client и Client. Значения хранятся как строки; отсутствующий ключ возвращает "N/A". Регистр ключа учитывается. Формы с region используют пару region/name. Файл Manager/Game Manager/CSharp/globals.json читается заново под межпроцессной блокировкой; перезапуск сохраняет значения. Shared-формы — явные синонимы этого же хранилища.

### Параметры

- `globalRegion` — Пространство имён; объединяется с именем ключа.
- `name` — Имя общего ключа с учётом регистра.
- `value` — Значение, сохраняемое как текст.
- `varName` — Имя общего ключа с учётом регистра.
- `varValue` — Значение, сохраняемое как текст.

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

### Команды чата

```text
#setglobal team.target 0x40001234
#set global team.message Привіт усім
```

### Самостоятельные примеры C#

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

### 1

```csharp
UO.SetGlobal("team.target", 0x40001234);
UO.Print(UO.GetGlobal("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
UO.Print(UO.GetGlobal("team.message"));
```

### 3

```csharp
UO.SetGlobal("team", "delay", "350");
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.SetGlobal("team.target", 0x40001234);
        api.Print(api.GetGlobal("team.target"));
    }
}
```

### Внутренние вызовы

```text
CSharpGameApi.SetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.SetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```

<a name="uo-setglobal-c-сигнатуры"></a>
<a name="uo-setglobal-параметры"></a>
<a name="uo-setglobal-возвращает"></a>
<a name="uo-setglobal-поведение"></a>
<a name="uo-setglobal-самостоятельные-c-скрипты"></a>
<a name="uo-setglobal-простой-пример"></a>
<a name="uo-setglobal-1-setglobal--1--прямой-скрипт"></a>
<a name="uo-setglobal-2-setglobal--2--функция-сценария"></a>
<a name="uo-setglobal-3-setglobal--3--класс-сценария"></a>
<a name="uo-setglobal-реализация-команды"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringdecimal"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringinteger"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringstring"></a>
<a name="uo-setglobal-uosetglobalglobalregion-varname-varvalue--uosetglobalanyanyany"></a>

---

<a name="uo-setmulpath"></a>
## UO.SetMulPath

[Українська](UO-Topic-profiles-configuration#uosetmulpath) · [Русский](RU-UO-Topic-profiles-configuration#uosetmulpath) · [English](EN-UO-Topic-profiles-configuration#uosetmulpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uosetmulpath) · [Français](FR-UO-Topic-profiles-configuration#uosetmulpath) · [Italiano](IT-UO-Topic-profiles-configuration#uosetmulpath) · [Español](ES-UO-Topic-profiles-configuration#uosetmulpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosetmulpath) · [日本語](JA-UO-Topic-profiles-configuration#uosetmulpath) · [한국어](KO-UO-Topic-profiles-configuration#uosetmulpath)

<a name="uo-setmulpath-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetMulPath(object? pathValue);
```

Сохраняет строку пути mulPath в runtime.

<a name="uo-setmulpath-параметры"></a>
### Параметры

- `pathValue` — Текст через ToString; сохраняется как передан.

<a name="uo-setmulpath-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-setmulpath-поведение"></a>
### Поведение

- Присваивает mulPath = ToString или пустая строка. Файл не открывается, данные карты не перезагружаются и доступность пути не проверяется этой функцией.
- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

<a name="uo-setmulpath-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setmulpath-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сохраняет строку пути mulPath в runtime.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Присваивает mulPath = ToString или пустая строка. Файл не открывается, данные карты не перезагружаются и доступность пути не проверяется этой функцией.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="uo-setmulpath-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setmulpath-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**Параметры:** `pathValue` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuosetmulpath).
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `pathValue.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
