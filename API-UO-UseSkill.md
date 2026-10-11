[Українська](API-UO-UseSkill) · [Русский](RU-API-UO-UseSkill) · [English](EN-API-UO-UseSkill) · [Deutsch](DE-API-UO-UseSkill) · [Français](FR-API-UO-UseSkill) · [Italiano](IT-API-UO-UseSkill) · [Español](ES-API-UO-UseSkill) · [繁體中文](ZH-TW-API-UO-UseSkill) · [日本語](JA-API-UO-UseSkill) · [한국어](KO-API-UO-UseSkill)

# UO.UseSkill

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.UseSkill(object? arg0);
```

Просить сервер застосувати навичку за назвою. Рівно один параметр: skillName. UO.UseSkill("Hiding") намагається приховати власного персонажа. Якщо потрібна мета, виберіть її ігровим прицілом або заздалегідь окремою командою WaitTargetObject.

## Параметри

- `skillName` - Обов'язковий рядок - точне англійське ім'я навички, наприклад "Hiding", "Anatomy" або "Meditation". Реєстр не важливий; пробіли та підкреслення автоматично не виправляються. Номер навички, serial, self, відстань, notoriety, maxZ та очікування сюди не передаються. [Всі імена](Skill-Catalog).

## Повернене значення

int: 1/true — клієнт прийняв запит; 0/false - невідоме ім'я або локальна відмова. Це не успішний результат навички, зростання навички чи ознака скритності. Для скритності читайте Hidden(). Можна писати if UO.UseSkill("Hiding") { ... } або порівнювати з 1/true. Відсутній чи зайвий аргумент – помилка виклику.

## Поведінка

- Єдина форма: UO.UseSkill(skillName). Другого та наступних параметрів немає. Пошук, ціль та очікування виконуються іншими командами.
- Hiding та Meditation не вимагають вибору іншого об'єкта. Не готуйте для них WaitTargetObject: черга, що залишилася, може відповісти наступному сторонньому прицілу.
- Анатомія використовує приціл. Викличте UseSkill("Anatomy") та виберіть персонажа мишкою. Для автоматичної відповіді спочатку виконайте WaitTargetObject, потім UseSkill: так не пропустіть швидку відповідь сервера.
- UseSkill не створює і не очищає чергу target. Якщо ви підготували відповідь, очистіть її CancelWaitTarget при відмові/тайм-ауті. Інші сценарії з прицілом не запускайте одночасно.
- Poisoning, Provocation та інші багатокрокові навички потребують окремої обробки додаткових цілей/інструментів. Один заздалегідь вибраний об'єкт не завершує будь-яку навичку.
- Назва у словнику не гарантує застосування без інструменту. Для видобутку потрібний інструмент; заклинання викликаються Cast. Правила та успішність визначає сервер.
- Прийнятий запит оновлює TicksSkill. Команда не чекає скритності, ефекту, підвищення навички або витрачання черги.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Сховатись через Hiding — прямий скрипт

**Параметри та порядок виконання:**

- Hiding – єдиний аргумент. UO.Wait(1000) дає час для відповіді; Hidden читає отриманий прапор. Повернення 1 у UseSkill ще не означає, що ви зникли.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Anatomy з окремо підготовленою метою – функція сценарію

**Параметри та порядок виконання:**

- Anatomy - єдиний параметр UseSkill; mobile відноситься до WaitTargetObject. ASC переводить hex-рядок GetSerial у число для перевірки діапазону. 1500 — мілісекунди очікування на прикладі. Finally прибирає чергу, що залишилася; результат Anatomy дивіться у грі.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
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
```

### 3. Meditation та спостереження за маною - клас сценарію

**Параметри та порядок виконання:**

- Meditation викликається без мети. before зберігає колишню ману, 2000 - період спостереження. Зростання мани може мати інші причини; це не доказ медитації та не обіцянка фіксованої швидкості відновлення.

## Skills / Навички

[Skills/Навички](Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
