[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

Читає legacy-значення навички або його режим/приріст.

## Параметри

- `variant` - Необов'язковий int: 0 - ефективне значення (за замовчуванням), 1 - базове значення, 2 - приріст базового значення від першого читання цієї навички в runtime, 3 - режим блокування.
- `skillName` — Ім'я зі словника runtime skillNameToSkillId, наприклад Mining. Регістр не важливий, але прогалини не обрізаються і не замінюється. Числовий текст у цій legacy-функції не є індексом; невідоме ім'я виводить повідомлення та дає 0.
- `skill` — Ім'я зі словника runtime skillNameToSkillId, наприклад Mining. Регістр не важливий, але прогалини не обрізаються і не замінюється. Числовий текст у цій legacy-функції не є індексом; невідоме ім'я виводить повідомлення та дає 0.

## Повернене значення

int: варіанти 0/1/2 — десяті частини пункту навички (951 = 95.1); варіант 3 — режим 0/1/2 або -1, якщо немає Player/навички. Невідоме ім’я/варіант дає 0. Варіант 2 може бути від’ємним, якщо base нижче збереженого baseline runtime, зокрема за відсутності Player і base=0. Це не bool.

## Поведінка

- Перед вибором variant береться SkillBaseVal і, якщо навичка вперше читається, зберігається baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту variant=2.
- Некоректна variantа виводить повідомлення і дає 0, але baseline вже могла бути створена. Значення GetSkillValue/GetSkillCurrentValue вимірюються очками double та мають інший масштаб.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає legacy-значення навички або його режим/приріст.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Перед вибором variant береться SkillBaseVal і, якщо навичка вперше читається, зберігається baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту variant=2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Некоректна variantа виводить повідомлення і дає 0, але baseline вже могла бути створена. Значення GetSkillValue/GetSkillCurrentValue вимірюються очками double та мають інший масштаб.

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
