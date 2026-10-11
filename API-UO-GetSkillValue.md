[Українська](API-UO-GetSkillValue) · [Русский](RU-API-UO-GetSkillValue) · [English](EN-API-UO-GetSkillValue) · [Deutsch](DE-API-UO-GetSkillValue) · [Français](FR-API-UO-GetSkillValue) · [Italiano](IT-API-UO-GetSkillValue) · [Español](ES-API-UO-GetSkillValue) · [繁體中文](ZH-TW-API-UO-GetSkillValue) · [日本語](JA-API-UO-GetSkillValue) · [한국어](KO-API-UO-GetSkillValue)

# UO.GetSkillValue

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
double UO.GetSkillValue(object? arg0);
```

Читає базове значення навички без модифікаторів.

## Параметри

- `SkillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

## Повернене значення

double (Double) — пункти навички з кроком 0,1, наприклад 95,1, а не 951. Поле BaseFixed ділиться на 10 безпосередньо в Double. 0 означає нульовий рівень навички або відсутність персонажа/навички. Результат не bool. Спадкові SkillVal/BaseVal мають інший масштаб — не змішуйте ці групи функцій.

## Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
