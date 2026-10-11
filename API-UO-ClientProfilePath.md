[Українська](API-UO-ClientProfilePath) · [Русский](RU-API-UO-ClientProfilePath) · [English](EN-API-UO-ClientProfilePath) · [Deutsch](DE-API-UO-ClientProfilePath) · [Français](FR-API-UO-ClientProfilePath) · [Italiano](IT-API-UO-ClientProfilePath) · [Español](ES-API-UO-ClientProfilePath) · [繁體中文](ZH-TW-API-UO-ClientProfilePath) · [日本語](JA-API-UO-ClientProfilePath) · [한국어](KO-API-UO-ClientProfilePath)

# UO.ClientProfilePath

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.ClientProfilePath();
```

Повертає поточний каталог профілю клієнта.

## Параметри

Параметрів немає.

## Повернене значення

string – шлях до каталогу. Це не bool, не масив і не ID. Порожній шлях означає, що значення недоступне; не використовуйте його як поточну робочу папку за промовчанням.

## Поведінка

- Читається ProfileManager.ProfilePath; якщо профіль ще не вибрано, повертається порожній рядок. Сам виклик не створює профіль та не переносить налаштування.
- Команда лише читає шлях, нічого не відкриває, не створює та не зберігає. Кінцевий роздільник не слід припускати; приклад helper додає його за необхідності.
- Ім'я є ігровим/клієнтським API і пишеться з UO. ClientPath повертає каталог клієнта, ClientProfilePath — каталог активного профілю.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати шлях - прямий скрипт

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

### 2. Порівняти папку клієнта з папкою профілю – функція сценарію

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

### 3. Повна функція побудови шляху до свого файлу – клас сценарію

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
