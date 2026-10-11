[Українська](API-UO-DropHere) · [Русский](RU-API-UO-DropHere) · [English](EN-API-UO-DropHere) · [Deutsch](DE-API-UO-DropHere) · [Français](FR-API-UO-DropHere) · [Italiano](IT-API-UO-DropHere) · [Español](ES-API-UO-DropHere) · [繁體中文](ZH-TW-API-UO-DropHere) · [日本語](JA-API-UO-DropHere) · [한국어](KO-API-UO-DropHere)

# UO.DropHere

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.DropHere(object? arg0);
```

Переносить весь вказаний предмет/стек на землю у поточну точку персонажа.

## Параметри

- `object` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.

## Повернене значення

int 1 - запит перенесення прийнятий клієнтом; 0 - не виконаний. Це не serial і не підтвердження сервера.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Зареєстровано форму рівно з одним аргументом. Для частини стека використовуйте Drop(item,count) або MoveItem.
- X/Y/Z беруться у персонажа під час дзвінка. Попередній DragItem не потрібний.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Кинути відомий предмет - прямий скрипт

**Параметри та порядок виконання:**

- object - serial, замініть реальним.
- Весь стек переноситься під персонажа.

```csharp
var ok = UO.DropHere(0x40001234);
```

### 2. Використовувати збережене ім'я – функція сценарію

**Параметри та порядок виконання:**

- loot заданий через AddObject.
- Exists перевіряє доступність, а не дозвіл сервера на перенесення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Обробити відмову клієнта – клас сценарію

**Параметри та порядок виконання:**

- ok — int 1/0.
- Для підтвердження серверного результату окремо перевіряйте положення та контейнер предмета.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
