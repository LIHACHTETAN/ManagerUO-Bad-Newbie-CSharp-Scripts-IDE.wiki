[Українська](API-UO-GetStatus) · [Русский](RU-API-UO-GetStatus) · [English](EN-API-UO-GetStatus) · [Deutsch](DE-API-UO-GetStatus) · [Français](FR-API-UO-GetStatus) · [Italiano](IT-API-UO-GetStatus) · [Español](ES-API-UO-GetStatus) · [繁體中文](ZH-TW-API-UO-GetStatus) · [日本語](JA-API-UO-GetStatus) · [한국어](KO-API-UO-GetStatus)

# UO.GetStatus

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.GetStatus(object? arg0);
```

Надсилає серверний запит статусу вказаного mobile.

## Параметри

- `id` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- string-форма дозволяє ім'я через GetObject; int-форма передає serial прямо. Bridge викликає GameActions.RequestMobileStatus(world,serial,true). Команда не повертає дані та не чекає відповіді. Читайте GetHP/GetMaxHP та інші getters окремо після оновлення світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Запит статусу себе – прямий скрипт

**Параметри та порядок виконання:**

- Надсилається запит статусу, без очікування відповіді.

```csharp
UO.GetStatus("self");
```

### 2. Запит по serial — функція сценарію

**Параметри та порядок виконання:**

- int-форма надсилає той самий запит.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

### 3. Читання після паузи – клас сценарію

**Параметри та порядок виконання:**

- Пауза не гарантує нової відповіді; getters повертають поточну локальну модель.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
