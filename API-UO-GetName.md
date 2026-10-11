[Українська](API-UO-GetName) · [Русский](RU-API-UO-GetName) · [English](EN-API-UO-GetName) · [Deutsch](DE-API-UO-GetName) · [Français](FR-API-UO-GetName) · [Italiano](IT-API-UO-GetName) · [Español](ES-API-UO-GetName) · [繁體中文](ZH-TW-API-UO-GetName) · [日本語](JA-API-UO-GetName) · [한국어](KO-API-UO-GetName)

# UO.GetName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetName();
string UO.GetName(object? arg0);
```

Читає відоме клієнту ім'я предмета чи персонажа.

## Параметри

- `id` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self.
- `ObjID` — Serial/ID об'єкта, а не graphic/type. Число, hex-рядок, стандартне ім'я self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse або ім'я AddObject. Аліас має бути встановлений; існування перевіряється Exists. У зареєстрованій формі без аргументів використається self.

## Повернене значення

string - ім'я об'єкта. Невідомий об'єкт або ще не одержане ім'я дають порожній рядок "". Це не serial, не type і не повний список властивостей інструмента.

## Поведінка

- Читаються останні дані, які вже відомі клієнту; запит на оновлення серверу не надсилається.
- Невідомий об'єкт та ще не отримана властивість можуть мати нульове/порожнє значення. Перевіряйте Exists та умови конкретної дії.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Вивести ім'я персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Без аргументу використається self.
- Результат – текст імені, його можна виводити безпосередньо.

```csharp
var name = UO.GetName();
UO.Print(name);
```

### 2. Обробити невідоме ім'я мети – функція сценарію

**Параметри та порядок виконання:**

- lasttarget - аліас об'єкта. GetName не відкриває новий target.
- Порожнє ім'я не доводить відсутність об'єкта: спочатку могла прийти інформація про serial без імені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Порівняти ім'я без урахування регістру - клас сценарію

**Параметри та порядок виконання:**

- ToLowerInvariant переводить рядок у нижній регістр для порівняння.
- Ім'я задає сервер і може бути локалізовано. Для відбору за графічним типом використовуйте FindType/GetGraphic.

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
