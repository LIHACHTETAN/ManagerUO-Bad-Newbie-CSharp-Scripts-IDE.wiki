[Українська](API-UO-UOAMessage) · [Русский](RU-API-UO-UOAMessage) · [English](EN-API-UO-UOAMessage) · [Deutsch](DE-API-UO-UOAMessage) · [Français](FR-API-UO-UOAMessage) · [Italiano](IT-API-UO-UOAMessage) · [Español](ES-API-UO-UOAMessage) · [繁體中文](ZH-TW-API-UO-UOAMessage) · [日本語](JA-API-UO-UOAMessage) · [한국어](KO-API-UO-UOAMessage)

# UO.UOAMessage

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.UOAMessage(object? arg0);
```

Друкує локальне повідомлення ClassicUO з ​​hue, встановленим UO.FontColor. Підходить для повідомлень скрипту про запаси, стан маршруту або завершення етапу.

## Параметри

## Повернене значення

void: не повертає текст, індекс журналу або true/false. Виклик здійснює локальний висновок; підтвердження відображення, що повертається, немає.

## Поведінка

- Використовує state.FontColor поточного runtime, спочатку 0x03B2. Запис проходить через нижню область повідомлень та журнал клієнта, а також виведення IDE.
- Не надсилає промову на сервер, не викликає спливаюче вікно, не надсилає повідомлення іншому гравцю. Звичайний UO.Print має власний колір.
- Для кольору одного повідомлення без зміни state.FontColor можна використовувати UO.Print(text,color).

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Виділити попередження про запаси – прямий скрипт

**Параметри та порядок виконання:**

- 0x0021 - індекс hue; підсумковий відтінок залежить від файлів hues клієнта. Повідомлення видно локально; його не вимовляє персонаж.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Загальна процедура кольорового повідомлення – функція сценарію

**Параметри та порядок виконання:**

- Повна Notice приймає текст та hue. Останній встановлений hue залишається для наступного UOAMessage цього runtime. Вбудованого FontColor() для читання тут немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3. Повернутися до відомого базового кольору – клас сценарію

**Параметри та порядок виконання:**

- 0x03B2 - початкове значення FontColor нового runtime. Finally повертає саме обрану базу при звичайному завершенні/оброблюваної помилки; воно не відновлює невідоме колишнє значення.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
