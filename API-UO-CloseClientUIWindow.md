[Українська](API-UO-CloseClientUIWindow) · [Русский](RU-API-UO-CloseClientUIWindow) · [English](EN-API-UO-CloseClientUIWindow) · [Deutsch](DE-API-UO-CloseClientUIWindow) · [Français](FR-API-UO-CloseClientUIWindow) · [Italiano](IT-API-UO-CloseClientUIWindow) · [Español](ES-API-UO-CloseClientUIWindow) · [繁體中文](ZH-TW-API-UO-CloseClientUIWindow) · [日本語](JA-API-UO-CloseClientUIWindow) · [한국어](KO-API-UO-CloseClientUIWindow)

# UO.CloseClientUIWindow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

Закриває локальне вікно клієнта цього виду для конкретного об'єкта. Наприклад, можна прибрати паперову ляльку персонажа, його статус чи вікно рюкзака. Команда не закриває ігровий клієнт та не відповідає на кнопки серверного gump.

## Параметри

- `UIWindowType` - Обов'язковий числовий код вікна: 0 - paperdoll (екіпірування), 1 - статус персонажа, 2 - профіль, 3 - контейнер. Це окремий список із чотирьох кодів, не graphic/type тіла і не ID серверного gump. Інші цифри не знаходять вікно.
- `ID` — Serial об'єкта, якому належить вікно: self/serial персонажа для типів 0..2, backpack/serial контейнера для типу 3. Приймаються число, hex-рядок або об'єктний аліас, що дозволяється. Це не номер вікна у списку InfoGumps. Невідомий об'єктний аліас перетворюється на 0.

## Повернене значення

void - значення немає. Виклик пишеться окремим рядком, без var result = і без if UO.CloseClientUIWindow(...). Якщо потрібного відкритого вікна немає, нічого не відбувається; команда не повертає true/false.

## Поведінка

- Обидва параметри є обов'язковими. Порівнюються і клас вікна, і LocalSerial. Виклик із (3, self) не означає рюкзак: для рюкзака потрібен backpack.
- Обхід охоплює відкриті, ще не знищені вікна цього типу/serial; усі відповідні вікна закриваються в ігровому потоці. Решта вікон залишаються відкритими.
- Закривається інтерфейс, предмети із контейнера не видаляються, персонаж не зникає зі світу. Повторювати безпечно: якщо вікно вже зачинене, збігу немає.
- Для серверних діалогів вивчіть [UO.CloseSimpleGump](API-UO-CloseSimpleGump) та [UO.NumGumpButton](API-UO-NumGumpButton); коди 0..3 цієї команди там не застосовуються.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прибрати свою паперову ляльку – прямий скрипт

**Параметри та порядок виконання:**

- Закривається лише вікно екіпірування свого персонажа; його статус, профіль та рюкзак залишаються окремими вікнами.

```csharp
UO.CloseClientUIWindow(0, "self");
```

### 2. Закрити вікно рюкзака після роботи з речами – функція сценарію

**Параметри та порядок виконання:**

- Якщо рюкзак не було відкрито, дія нічого не змінить. Ця команда не переміщає предмети та не повертає результат.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Прибрати статус та профіль обраного персонажа – клас сценарію

**Параметри та порядок виконання:**

- 1 - статус, 2 - профіль. id - serial вибраного mobile. ASC(text,0) тут розбирає рядковий serial у число із запасним 0. Процедура користувача нічого не обіцяє про наявність вікна; обидва виклики мають Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
