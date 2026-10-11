[Українська](API-UO-Cast) · [Русский](RU-API-UO-Cast) · [English](EN-API-UO-Cast) · [Deutsch](DE-API-UO-Cast) · [Français](FR-API-UO-Cast) · [Italiano](IT-API-UO-Cast) · [Español](ES-API-UO-Cast) · [繁體中文](ZH-TW-API-UO-Cast) · [日本語](JA-API-UO-Cast) · [한국어](KO-API-UO-Cast)

# UO.Cast

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Cast(object? arg0);
```

Запитує застосування заклинання за назвою. Рівно один параметр: spellName, наприклад UO.Cast("Heal"). Мета вибирається окремо: мишкою прицілом, що з'явився, або через WaitTargetObject перед Cast. Прийняття запиту не підтверджує успішного ефекту.

## Параметри

- `spellName` - Обов'язковий рядок - англійська назва заклинання в лапках: "Heal", "Cure", "Greater Heal". Імена не перекладаються разом із інтерфейсом. Словник також розпізнає вбудовані аліаси та слова заклинань. Числовий ID, включаючи рядок "29", target, відстань, notoriety, maxZ та очікування не є параметрами Cast. [Всі імена та школи](Spell-Catalog).

## Повернене значення

int: 1/true — клієнт прийняв запит; 0/false - назва не розпізнана або запит локально відхилений. Можна писати if UO.Cast("Heal") { ... } або порівнювати з 1/true. Це не ID заклинання та не підтвердження лікування/урону. Відсутній чи зайвий аргумент викликає помилку. Приціл та завершення заклинання команда не чекає.

## Поведінка

- Єдина форма: UO.Cast(spellName). Другого та наступних аргументів немає. Пошук мети, підготовка відповіді, очікування та очищення виконуються окремими командами.
- Для ручного вибору очистіть колишню чергу CancelWaitTarget, викличте Cast і клацніть потрібний об'єкт прицілом. Сам Cast черга не очищає: сценарій міг підготувати її наперед.
- Для автоматичної мети спочатку викличте WaitTargetObject(serial/аліас), потім Cast(name). Такий порядок дозволяє відповісти на швидкий сервер сервера. Для заклинань без прицілу відповіді не готуйте.
- Сервер визначає доступність заклинання, ресурси, допустиму мету, дальність та ефект. Позитивний результат підтверджує лише локальне прийняття запиту.
- Підготовлена ​​черга може залишитися у разі відмови сервера без прицілу. Видаліть її CancelWaitTarget після обмеженого очікування або локальної відмови. Не запускайте паралельно інші сценарії з target.
- Прийнятий запит оновлює TicksSpell. Cast не чекає на анімацію, лікування або зміну HP. Каталожний ID пояснює внутрішній протокол, але не замінює назву аргументу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Cure: вибрати мету мишкою — прямий скрипт

**Параметри та порядок виконання:**

- Cure – єдиний аргумент Cast. Після запуску оберіть персонажа ігровим прицілом. Серверну відмову та результат перевіряйте у грі.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Heal: окрема мета на себе – функція сценарію

**Параметри та порядок виконання:**

- self - аргумент WaitTargetObject; Heal – єдиний аргумент Cast. 3000 — три секунди для прицілу у цьому прикладі, не гарантія завершення лікування. Finally видаляє відповідь, що залишилася, і при відмові.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна функція для обраного союзника – клас сценарію

**Параметри та порядок виконання:**

- spellName, target, cleanupDelayMs — параметри вашої функції CastAtObject, не навантаження UO.Cast. Всередині Cast приймає лише spellName. ASC переводить рядковий ID до числа; 4000 - затримка очищення черги. true означає прийняття запиту, що не успіх лікування.

## Spells / Заклинання

[Spells / Заклинання](Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
