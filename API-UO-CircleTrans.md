[Українська](API-UO-CircleTrans) · [Русский](RU-API-UO-CircleTrans) · [English](EN-API-UO-CircleTrans) · [Deutsch](DE-API-UO-CircleTrans) · [Français](FR-API-UO-CircleTrans) · [Italiano](IT-API-UO-CircleTrans) · [Español](ES-API-UO-CircleTrans) · [繁體中文](ZH-TW-API-UO-CircleTrans) · [日本語](JA-API-UO-CircleTrans) · [한국어](KO-API-UO-CircleTrans)

# UO.CircleTrans

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? arg0);
```

Читає або змінює налаштування прозорості активного профілю.

## Параметри

- `enabled` — int: 0 вимикає, будь-яке ненульове значення включає. Без аргументу налаштування лише читається.

## Повернене значення

Без аргументу int 1/0; Форма з аргументом повертає null.

## Поведінка

- Читання за відсутності профілю дає 0. Запис за відсутності профілю друкує помилку; за наявності профілю змінює UseCircleOfTransparency та зберігає профіль. Це візуальне налаштування клієнта.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Читання не змінює профіль.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

### 2. Увімкнути прозорість – функція сценарію

**Параметри та порядок виконання:**

- Запис зберігає увімкнене коло прозорості.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CircleTrans(1);
    return null;
}
```

### 3. Відновити колишнє значення – клас сценарію

**Параметри та порядок виконання:**

- Збережений прапор відновлюється після тимчасової зміни налаштування.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```
