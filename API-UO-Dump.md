[Українська](API-UO-Dump) · [Русский](RU-API-UO-Dump) · [English](EN-API-UO-Dump) · [Deutsch](DE-API-UO-Dump) · [Français](FR-API-UO-Dump) · [Italiano](IT-API-UO-Dump) · [Español](ES-API-UO-Dump) · [繁體中文](ZH-TW-API-UO-Dump) · [日本語](JA-API-UO-Dump) · [한국어](KO-API-UO-Dump)

# UO.Dump

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Друкує діагностичний знімок відомого клієнта об'єкта.

## Параметри

- `object` — Необов'язковий serial/посилання. Без аргументу використовується bridge. LastTarget.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Повідомлення містить serial як 0xXXXXXXXX, ім'я, graphic/type, hue та X/Y/Z. Поля читаються із локальної моделі; відсутній об'єкт дає порожнє ім'я та нульові поля. Команда не просить свіжі server properties.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Знімок останньої мети – прямий скрипт

**Параметри та порядок виконання:**

- Відсутній аргумент означає LastTarget.

```csharp
UO.Dump();
```

### 2. Знімок себе – функція сценарію

**Параметри та порядок виконання:**

- Усі поля ставляться до свого персонажа.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

### 3. Знімок перевіреного об'єкта – клас сценарію

**Параметри та порядок виконання:**

- Перевірка Exists відокремлює відсутню модель від об'єкта з нульовими полями.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
