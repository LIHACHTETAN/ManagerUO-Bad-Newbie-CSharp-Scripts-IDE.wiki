[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.AddRecall(object? arg0);
```

## Параметри

- `bookSerial` — значення-ідентифікатор, яке сумісний скрипт зберігає як запис legacy-списку. Runtime серіалізує передане значення у рядок.

## Повернене значення

`void`. Виклик не повертає результату та не підтверджує наявність книги.

## Поведінка

- Значення додається до списку `AddRecall` поточного стану runtime. У ClassicUO цей compatibility-list сам не відправляє ігрові команди і не має документованого публічного getter для читання.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зберегти значення як compatibility-дані, не запускати Recall. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти значення як compatibility-дані, не запускати Recall.

```csharp
UO.AddRecall("0x40012345");
```

### 2. Надіслати ідентифікатор через рядкову змінну. - Функція сценарію

**Параметри та порядок виконання:**

- Надіслати ідентифікатор через рядкову змінну.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3. Кожен виклик додає окремий запис до AddRecall поточного runtime. - Клас сценарію

**Параметри та порядок виконання:**

- Кожен виклик додає окремий запис до AddRecall поточного runtime.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
