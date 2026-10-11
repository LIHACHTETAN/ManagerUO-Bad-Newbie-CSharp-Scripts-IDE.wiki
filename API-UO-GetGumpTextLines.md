[Українська](API-UO-GetGumpTextLines) · [Русский](RU-API-UO-GetGumpTextLines) · [English](EN-API-UO-GetGumpTextLines) · [Deutsch](DE-API-UO-GetGumpTextLines) · [Français](FR-API-UO-GetGumpTextLines) · [Italiano](IT-API-UO-GetGumpTextLines) · [Español](ES-API-UO-GetGumpTextLines) · [繁體中文](ZH-TW-API-UO-GetGumpTextLines) · [日本語](JA-API-UO-GetGumpTextLines) · [한국어](KO-API-UO-GetGumpTextLines)

# UO.GetGumpTextLines

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetGumpTextLines(object? arg0);
```

Повертає непусті тексти міток, HTML, полів введення та підписів перемикачів серверного гампа.

## Параметри

- `GumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

## Повернене значення

Array<string> — непусті тексти міток, HTML, полів введення та підписів перемикачів. [] - Недійсний індекс або відсутність відповідних елементів. Індекс рядка починається з 0; він не є ID контролю.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Лише текст; ButtonID, розміри та структура не включаються. Нічого не друкує додатково.
- GetGumpTextLines не відкриває текстове вікно.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати перший рядок — прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна. ArrayLength перевіряє наявність рядка до звернення до lines[0].

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Обійти всі рядки без автоматичного вікна – функція сценарію

**Параметри та порядок виконання:**

- SetSilentMode(1) вимикає додаткове текстове вікно. Явний Print у прикладі все одно виводить рядки.
- i - індекс масиву; ID потрібної кнопки/перемикача беріть із відповідного опису.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Прочитати дані останнього відкритого серверного вікна – клас сценарію

**Параметри та порядок виконання:**

- Кількість перетворюється на індекс останнього вікна. Дані читаються із завантаженого серверного гампа; локальні вікна сюди не входять.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```
