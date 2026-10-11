[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.

## Параметри

- `Color` — UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Чи не плутайте з graphic/type. 0x0044 у прикладі - вибраний hue. Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для більш старої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.

## Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

## Поведінка

- Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для старішої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Звернутися до банкіра - прямий скрипт

**Параметри та порядок виконання:**

- Connected перевіряється до відправлення. bank - один рядок промови, а не ім'я API. Для відкриття банку зазвичай потрібен підходящий NPC поблизу; Якщо сервер використовує іншу фразу, замініть її.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Команда обраному на ім'я вихованця - функція сценарію

**Параметри та порядок виконання:**

- petName - ім'я вашого вихованця, тут Shadow. З нього складається один рядок Shadow follow me. Це наказ вихованцю слідувати за вами, а не UO.Follow, яка рухає вашого персонажа.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Попросити банк лише за перевантаження — клас сценарію

**Параметри та порядок виконання:**

- RequestBankIfHeavy перевіряє підключення та достовірний позитивний максимум ваги. Тільки при перевантаженні відправляє bank та повертає 1 як ознаку відправленого запиту. 0 — запит не надіслано. Цей результат належить помічнику, а чи не команді промови.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
