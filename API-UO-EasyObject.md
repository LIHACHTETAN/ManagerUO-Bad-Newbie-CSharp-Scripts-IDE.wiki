[Українська](API-UO-EasyObject) · [Русский](RU-API-UO-EasyObject) · [English](EN-API-UO-EasyObject) · [Deutsch](DE-API-UO-EasyObject) · [Français](FR-API-UO-EasyObject) · [Italiano](IT-API-UO-EasyObject) · [Español](ES-API-UO-EasyObject) · [繁體中文](ZH-TW-API-UO-EasyObject) · [日本語](JA-API-UO-EasyObject) · [한국어](KO-API-UO-EasyObject)

# UO.EasyObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.EasyObject(object? arg0);
void UO.EasyObject(object? arg0, object? arg1);
```

Зберігає ім'я об'єкта без інтерактивного запиту target.

## Параметри

- `name` — Ім'я запису runtime Objects, що перетворюється на string.
- `object` — Необов'язковий serial/посилання. Без нього зберігається GetLastObject.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- State.Objects.Set замінює запис імені. Одноаргументна форма використовує останній використаний об'єкт, а не LastTarget. Наявність об'єкта у світі окремо не перевіряється цією гілкою.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Зберегти останній об'єкт — прямий сценарій

**Параметри та порядок виконання:**

- Ім'я отримує поточний LastObject.

```csharp
UO.EasyObject("last-used");
```

### 2. Зберегти себе – функція сценарію

**Параметри та порядок виконання:**

- Двоххаргументна форма зберігає переданий serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

### 3. Видалити тимчасовий запис - клас сценарію

**Параметри та порядок виконання:**

- Forget видаляє лише збережений зв'язок імені.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```
