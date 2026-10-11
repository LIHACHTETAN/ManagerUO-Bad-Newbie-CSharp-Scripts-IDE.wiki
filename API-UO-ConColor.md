[Українська](API-UO-ConColor) · [Русский](RU-API-UO-ConColor) · [English](EN-API-UO-ConColor) · [Deutsch](DE-API-UO-ConColor) · [Français](FR-API-UO-ConColor) · [Italiano](IT-API-UO-ConColor) · [Español](ES-API-UO-ConColor) · [繁體中文](ZH-TW-API-UO-ConColor) · [日本語](JA-API-UO-ConColor) · [한국어](KO-API-UO-ConColor)

# UO.ConColor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ConColor(object? arg0);
```

Задає UO hue для наступних системних повідомлень даного скриптового runtime.

## Параметри

- `color` — UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Чи не плутайте з graphic/type. 0x0044 у прикладі - вибраний hue.

## Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

## Поведінка

- Впливає на наступні UO.ClientPrint, UO.AddToJournal та UO.AddToSystemJournal. Не перефарбовує колишні рядки, не змінює SpeechHue профілю та не змінює колір UO.Print без аргументу кольору. Getter колишнього кольору тут відсутня: зберігайте вибраний звичайний hue у своїй змінній.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. UO.ConColor - 1 - прямий скрипт

**Параметри та порядок виконання:**

- 0x0044 стає кольором наступного системного рядка. Сам ConColor нічого не друкує.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

### 2. UO.ConColor — 2 — функція сценарію

**Параметри та порядок виконання:**

- Звичайний Print зберігає свій колір 0x03B2, а AddToJournal використовує заданий 0x0044. Обидва локальні повідомлення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

### 3. UO.ConColor - 3 - клас сценарію

**Параметри та порядок виконання:**

- usualHue=0x0440 — явно вибраний звичайний колір, а не прочитане старе значення. У try використовується тимчасовий 0x0035; `finally` повертає usualHue, потім наступний рядок знову друкується звичайним кольором.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```
