[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Навички

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Застосування навичок, читання їхніх значень і меж та вибір режиму підвищення, зниження або фіксації. Точні назви навичок і доступність дій залежать від даних клієнта й правил сервера.

## Навички: точні імена та номери

[Відкрити повний каталог та приклади](Skill-Catalog)

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Застосування навички | [UO.UseSkill](UO-Topic-skills#uo-useskill) |
| Базове значення навички | [UO.GetSkillValue](UO-Topic-skills#uo-getskillvalue) · [UO.SkillVal](UO-Topic-skills#uo-skillval) |
| Поточне значення навички | [UO.GetSkillCurrentValue](UO-Topic-skills#uo-getskillcurrentvalue) |
| Межа навички | [UO.GetSkillCap](UO-Topic-skills#uo-getskillcap) |
| Режим зміни навички | [UO.GetSkillLockState](UO-Topic-skills#uo-getskilllockstate) · [UO.SetSkillLockState](UO-Topic-skills#uo-setskilllockstate) |
| Вистежування | [UO.Track](UO-Topic-skills#uo-track) |
| Заглядання в чужу сумку | [UO.Snoop](UO-Topic-skills#uo-snoop) |
| Прихований рух | [UO.StealthCnt](UO-Topic-skills#uo-stealthcnt) · [UO.UseSkill](UO-Topic-skills#uo-useskill) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Навички

[UO.UseSkill](UO-Topic-skills#uo-useskill) · [UO.GetSkillCap](UO-Topic-skills#uo-getskillcap) · [UO.GetSkillCurrentValue](UO-Topic-skills#uo-getskillcurrentvalue) · [UO.GetSkillValue](UO-Topic-skills#uo-getskillvalue) · [UO.GetSkillLockState](UO-Topic-skills#uo-getskilllockstate) · [UO.SetSkillLockState](UO-Topic-skills#uo-setskilllockstate) · [UO.SkillLockState](UO-Topic-skills#uo-skilllockstate) · [UO.SkillVal](UO-Topic-skills#uo-skillval) · [UO.Track](UO-Topic-skills#uo-track) · [UO.Snoop](UO-Topic-skills#uo-snoop) · [UO.StealthCnt](UO-Topic-skills#uo-stealthcnt) · [UO.TicksSkill](UO-Topic-skills#uo-ticksskill)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.UseSkill

[Параметри, результат та всі сценарії](UO-Topic-skills#uo-useskill)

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

### UO.GetSkillValue

[Параметри, результат та всі сценарії](UO-Topic-skills#uo-getskillvalue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

## Повний опис команд

---

<a name="uo-getskillcap"></a>
## UO.GetSkillCap

[Українська](UO-Topic-skills#uo-getskillcap) · [Русский](RU-UO-Topic-skills#uo-getskillcap) · [English](EN-UO-Topic-skills#uo-getskillcap) · [Deutsch](DE-UO-Topic-skills#uo-getskillcap) · [Français](FR-UO-Topic-skills#uo-getskillcap) · [Italiano](IT-UO-Topic-skills#uo-getskillcap) · [Español](ES-UO-Topic-skills#uo-getskillcap) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillcap) · [日本語](JA-UO-Topic-skills#uo-getskillcap) · [한국어](KO-UO-Topic-skills#uo-getskillcap)

<a name="uo-getskillcap-c-сигнатури"></a>
### C#-сигнатури

```csharp
double UO.GetSkillCap(object? arg0);
```

Читає межу навички, отриману від сервера.

<a name="uo-getskillcap-параметри"></a>
### Параметри

- `SkillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

<a name="uo-getskillcap-повернене-значення"></a>
### Повернене значення

double (Double) — пункти навички з кроком 0,1, наприклад 95,1, а не 951. Поле CapFixed ділиться на 10 безпосередньо в Double. 0 означає нульовий рівень навички або відсутність персонажа/навички. Результат не bool. Спадкові SkillVal/BaseVal мають інший масштаб — не змішуйте ці групи функцій.

<a name="uo-getskillcap-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="uo-getskillcap-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getskillcap-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSkillCap("Mining");
UO.Print("GetSkillCap: " + Convert.ToString(result));
```

<a name="uo-getskillcap-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillCap(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillcap-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCap("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillcap-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="uo-getskillcap-skills--навички"></a>
### Skills / Навички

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
        return UO.GetSkillCap(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getskillcurrentvalue"></a>
## UO.GetSkillCurrentValue

[Українська](UO-Topic-skills#uo-getskillcurrentvalue) · [Русский](RU-UO-Topic-skills#uo-getskillcurrentvalue) · [English](EN-UO-Topic-skills#uo-getskillcurrentvalue) · [Deutsch](DE-UO-Topic-skills#uo-getskillcurrentvalue) · [Français](FR-UO-Topic-skills#uo-getskillcurrentvalue) · [Italiano](IT-UO-Topic-skills#uo-getskillcurrentvalue) · [Español](ES-UO-Topic-skills#uo-getskillcurrentvalue) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillcurrentvalue) · [日本語](JA-UO-Topic-skills#uo-getskillcurrentvalue) · [한국어](KO-UO-Topic-skills#uo-getskillcurrentvalue)

<a name="uo-getskillcurrentvalue-c-сигнатури"></a>
### C#-сигнатури

```csharp
double UO.GetSkillCurrentValue(object? arg0);
```

Читає ефективне значення навички з модифікаторами.

<a name="uo-getskillcurrentvalue-параметри"></a>
### Параметри

- `SkillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

<a name="uo-getskillcurrentvalue-повернене-значення"></a>
### Повернене значення

double (Double) — пункти навички з кроком 0,1, наприклад 95,1, а не 951. Поле ValueFixed ділиться на 10 безпосередньо в Double. 0 означає нульовий рівень навички або відсутність персонажа/навички. Результат не bool. Спадкові SkillVal/BaseVal мають інший масштаб — не змішуйте ці групи функцій.

<a name="uo-getskillcurrentvalue-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="uo-getskillcurrentvalue-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getskillcurrentvalue-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSkillCurrentValue("Mining");
UO.Print("GetSkillCurrentValue: " + Convert.ToString(result));
```

<a name="uo-getskillcurrentvalue-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillcurrentvalue-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillcurrentvalue-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="uo-getskillcurrentvalue-skills--навички"></a>
### Skills / Навички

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
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getskilllockstate"></a>
## UO.GetSkillLockState

[Українська](UO-Topic-skills#uo-getskilllockstate) · [Русский](RU-UO-Topic-skills#uo-getskilllockstate) · [English](EN-UO-Topic-skills#uo-getskilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-getskilllockstate) · [Français](FR-UO-Topic-skills#uo-getskilllockstate) · [Italiano](IT-UO-Topic-skills#uo-getskilllockstate) · [Español](ES-UO-Topic-skills#uo-getskilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskilllockstate) · [日本語](JA-UO-Topic-skills#uo-getskilllockstate) · [한국어](KO-UO-Topic-skills#uo-getskilllockstate)

<a name="uo-getskilllockstate-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.GetSkillLockState(object? arg0);
```

Читає локальний режим зміни навички.

<a name="uo-getskilllockstate-параметри"></a>
### Параметри

- `SkillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

<a name="uo-getskilllockstate-повернене-значення"></a>
### Повернене значення

int: "0" - підвищення, "1" - зниження, "2" - блокування. Це код режиму, що не true/false. Для невідомої навички чи відсутнього персонажа повертається −1.

<a name="uo-getskilllockstate-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="uo-getskilllockstate-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getskilllockstate-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSkillLockState("Mining");
UO.Print("GetSkillLockState: " + Convert.ToString(result));
```

<a name="uo-getskilllockstate-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="uo-getskilllockstate-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mode = UO.GetSkillLockState("Mining");
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskilllockstate-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="uo-getskilllockstate-skills--навички"></a>
### Skills / Навички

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-getskillvalue"></a>
## UO.GetSkillValue

[Українська](UO-Topic-skills#uo-getskillvalue) · [Русский](RU-UO-Topic-skills#uo-getskillvalue) · [English](EN-UO-Topic-skills#uo-getskillvalue) · [Deutsch](DE-UO-Topic-skills#uo-getskillvalue) · [Français](FR-UO-Topic-skills#uo-getskillvalue) · [Italiano](IT-UO-Topic-skills#uo-getskillvalue) · [Español](ES-UO-Topic-skills#uo-getskillvalue) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillvalue) · [日本語](JA-UO-Topic-skills#uo-getskillvalue) · [한국어](KO-UO-Topic-skills#uo-getskillvalue)

<a name="uo-getskillvalue-c-сигнатури"></a>
### C#-сигнатури

```csharp
double UO.GetSkillValue(object? arg0);
```

Читає базове значення навички без модифікаторів.

<a name="uo-getskillvalue-параметри"></a>
### Параметри

- `SkillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.

<a name="uo-getskillvalue-повернене-значення"></a>
### Повернене значення

double (Double) — пункти навички з кроком 0,1, наприклад 95,1, а не 951. Поле BaseFixed ділиться на 10 безпосередньо в Double. 0 означає нульовий рівень навички або відсутність персонажа/навички. Результат не bool. Спадкові SkillVal/BaseVal мають інший масштаб — не змішуйте ці групи функцій.

<a name="uo-getskillvalue-поведінка"></a>
### Поведінка

- Читання виконується через Invoke на ігровому потоці за отриманими даними; мережні пакети не надсилаються. Навичка не використовується і не тренується. Два запити – два окремі знімки.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="uo-getskillvalue-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getskillvalue-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.GetSkillValue("Mining");
UO.Print("GetSkillValue: " + Convert.ToString(result));
```

<a name="uo-getskillvalue-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillvalue-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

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

<a name="uo-getskillvalue-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="uo-getskillvalue-skills--навички"></a>
### Skills / Навички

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

---

<a name="uo-setskilllockstate"></a>
## UO.SetSkillLockState

[Українська](UO-Topic-skills#uo-setskilllockstate) · [Русский](RU-UO-Topic-skills#uo-setskilllockstate) · [English](EN-UO-Topic-skills#uo-setskilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-setskilllockstate) · [Français](FR-UO-Topic-skills#uo-setskilllockstate) · [Italiano](IT-UO-Topic-skills#uo-setskilllockstate) · [Español](ES-UO-Topic-skills#uo-setskilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-setskilllockstate) · [日本語](JA-UO-Topic-skills#uo-setskilllockstate) · [한국어](KO-UO-Topic-skills#uo-setskilllockstate)

<a name="uo-setskilllockstate-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetSkillLockState(object? arg0, object? arg1);
```

Запитує зміну режиму навички.

<a name="uo-setskilllockstate-параметри"></a>
### Параметри

- `SkillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- `skillState` — Обов'язковий режим: ?0? — підвищення, ?1? — зниження, ?2? — блокування. Це три коди, не bool; true/false не замінюють назви всіх режимів.

<a name="uo-setskilllockstate-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Не можна використовувати результат як успіх/помилка або порівнювати з true. Подальше читання показує локальну модель, а чи не підтвердження сервера.

<a name="uo-setskilllockstate-поведінка"></a>
### Поведінка

- Допустимий запит надсилає один пакет через GameActions і відразу змінює локальний режим. Сервер може застосувати свої обмеження; підвищення навички чи характеристики не гарантується. Невідома навичка, неприпустимий індекс/режим та відсутність персонажа ігноруються без пакета.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="uo-setskilllockstate-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setskilllockstate-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetSkillLockState");
UO.SetSkillLockState("Mining", 2);
```

<a name="uo-setskilllockstate-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var mode = 2;
UO.SetSkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="uo-setskilllockstate-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetSkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setskilllockstate-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

<a name="uo-setskilllockstate-skills--навички"></a>
### Skills / Навички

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SetSkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-skilllockstate"></a>
## UO.SkillLockState

[Українська](UO-Topic-skills#uo-skilllockstate) · [Русский](RU-UO-Topic-skills#uo-skilllockstate) · [English](EN-UO-Topic-skills#uo-skilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-skilllockstate) · [Français](FR-UO-Topic-skills#uo-skilllockstate) · [Italiano](IT-UO-Topic-skills#uo-skilllockstate) · [Español](ES-UO-Topic-skills#uo-skilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-skilllockstate) · [日本語](JA-UO-Topic-skills#uo-skilllockstate) · [한국어](KO-UO-Topic-skills#uo-skilllockstate)

<a name="uo-skilllockstate-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SkillLockState(object? arg0, object? arg1);
```

Запитує зміну режиму навички.

<a name="uo-skilllockstate-параметри"></a>
### Параметри

- `SkillName` — Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- `skillState` — Обов'язковий режим: ?0? — підвищення, ?1? — зниження, ?2? — блокування. Це три коди, не bool; true/false не замінюють назви всіх режимів.

<a name="uo-skilllockstate-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Не можна використовувати результат як успіх/помилка або порівнювати з true. Подальше читання показує локальну модель, а чи не підтвердження сервера.

<a name="uo-skilllockstate-поведінка"></a>
### Поведінка

- Допустимий запит надсилає один пакет через GameActions і відразу змінює локальний режим. Сервер може застосувати свої обмеження; підвищення навички чи характеристики не гарантується. Невідома навичка, неприпустимий індекс/режим та відсутність персонажа ігноруються без пакета.
- Обов'язкова навичка: ім'я з даних клієнта, наприклад "Mining" або "Animal Lore", або десятковий індекс від 0 до Skills.Length−1, числом або рядком. Регістр імені не важливий, крайні прогалини видаляються, _ замінюється пропуском. Індекс не є ID предмета або індексом від 1. Числовий рядок завжди означає індекс.
- ExecuteClientApiCompatibility вибирає гілку команди. Text читає селектор навички, Arg - числові номери та режими. Неперетворюваний аргумент може завершити виклик помилкою перетворення.

<a name="uo-skilllockstate-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-skilllockstate-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SkillLockState");
UO.SkillLockState("Mining", 2);
```

<a name="uo-skilllockstate-1-прочитати-та-вивести--прямий-скрипт"></a>
#### 1. Прочитати та вивести — прямий скрипт

**Параметри та порядок виконання:**

- У прикладі явно задані selector і при записі mode. Перший рядок вибирає навичку на ім'я або характеристику за номером. Print лише виводить результат.

```csharp
var selector = "Mining";
var mode = 2;
UO.SkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="uo-skilllockstate-2-застосувати-за-умов-або-порівняння--функція-сценарію"></a>
#### 2. Застосувати за умов або порівняння — функція сценарію

**Параметри та порядок виконання:**

- Поріг 95.1 та режими 0/1/2 задані для прикладу. −1 перевіряється до зміни режиму. Після запису читається лише локальна копія; це не очікування відповіді сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-skilllockstate-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Весь код помічника наведено нижче Main. selector вибирає навичку/характеристику, mode визначає режим запису. ReadValue/ReadMode повертають вихідне число; ApplyMode перевіряє аргументи, виконує дію та не повертає значення. UO.Wait(1000) у прикладі читання розділяє два знімки.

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-skillval"></a>
## UO.SkillVal

[Українська](UO-Topic-skills#uo-skillval) · [Русский](RU-UO-Topic-skills#uo-skillval) · [English](EN-UO-Topic-skills#uo-skillval) · [Deutsch](DE-UO-Topic-skills#uo-skillval) · [Français](FR-UO-Topic-skills#uo-skillval) · [Italiano](IT-UO-Topic-skills#uo-skillval) · [Español](ES-UO-Topic-skills#uo-skillval) · [繁體中文](ZH-TW-UO-Topic-skills#uo-skillval) · [日本語](JA-UO-Topic-skills#uo-skillval) · [한국어](KO-UO-Topic-skills#uo-skillval)

<a name="uo-skillval-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

Читає legacy-значення навички або його режим/приріст.

<a name="uo-skillval-параметри"></a>
### Параметри

- `variant` - Необов'язковий int: 0 - ефективне значення (за замовчуванням), 1 - базове значення, 2 - приріст базового значення від першого читання цієї навички в runtime, 3 - режим блокування.
- `skillName` — Ім'я зі словника runtime skillNameToSkillId, наприклад Mining. Регістр не важливий, але прогалини не обрізаються і не замінюється. Числовий текст у цій legacy-функції не є індексом; невідоме ім'я виводить повідомлення та дає 0.
- `skill` — Ім'я зі словника runtime skillNameToSkillId, наприклад Mining. Регістр не важливий, але прогалини не обрізаються і не замінюється. Числовий текст у цій legacy-функції не є індексом; невідоме ім'я виводить повідомлення та дає 0.

<a name="uo-skillval-повернене-значення"></a>
### Повернене значення

int: варіанти 0/1/2 — десяті частини пункту навички (951 = 95.1); варіант 3 — режим 0/1/2 або -1, якщо немає Player/навички. Невідоме ім’я/варіант дає 0. Варіант 2 може бути від’ємним, якщо base нижче збереженого baseline runtime, зокрема за відсутності Player і base=0. Це не bool.

<a name="uo-skillval-поведінка"></a>
### Поведінка

- Перед вибором variant береться SkillBaseVal і, якщо навичка вперше читається, зберігається baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту variant=2.
- Некоректна variantа виводить повідомлення і дає 0, але baseline вже могла бути створена. Значення GetSkillValue/GetSkillCurrentValue вимірюються очками double та мають інший масштаб.

<a name="uo-skillval-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-skillval-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.SkillVal("Mining");
UO.Print("SkillVal: " + Convert.ToString(result));
```

<a name="uo-skillval-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає legacy-значення навички або його режим/приріст.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

<a name="uo-skillval-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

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

<a name="uo-skillval-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Некоректна variantа виводить повідомлення і дає 0, але baseline вже могла бути створена. Значення GetSkillValue/GetSkillCurrentValue вимірюються очками double та мають інший масштаб.

<a name="uo-skillval-skills--навички"></a>
### Skills / Навички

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

---

<a name="uo-snoop"></a>
## UO.Snoop

[Українська](UO-Topic-skills#uo-snoop) · [Русский](RU-UO-Topic-skills#uo-snoop) · [English](EN-UO-Topic-skills#uo-snoop) · [Deutsch](DE-UO-Topic-skills#uo-snoop) · [Français](FR-UO-Topic-skills#uo-snoop) · [Italiano](IT-UO-Topic-skills#uo-snoop) · [Español](ES-UO-Topic-skills#uo-snoop) · [繁體中文](ZH-TW-UO-Topic-skills#uo-snoop) · [日本語](JA-UO-Topic-skills#uo-snoop) · [한국어](KO-UO-Topic-skills#uo-snoop)

<a name="uo-snoop-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Snoop();
void UO.Snoop(object? arg0);
```

Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.

<a name="uo-snoop-параметри"></a>
### Параметри

- `container` - Необов'язковий serial/аліас. За замовчуванням bridge.LastTarget. Команда не перевіряє IsContainer чи належність.

<a name="uo-snoop-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-snoop-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає bridge.UseObject(Arg(0,bridge.LastTarget)). Це звичайний double-click запит, а не окремий алгоритм клієнта навички Snooping.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-snoop-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-snoop-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Snoop");
UO.Snoop();
```

<a name="uo-snoop-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Використовує контейнер/об'єкт, зазвичай запитуючи його відкриття.

```csharp
UO.Snoop();
```

<a name="uo-snoop-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає bridge.UseObject(Arg(0,bridge.LastTarget)). Це звичайний double-click запит, а не окремий алгоритм клієнта навички Snooping.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-snoop-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-stealthcnt"></a>
## UO.StealthCnt

[Українська](UO-Topic-skills#uo-stealthcnt) · [Русский](RU-UO-Topic-skills#uo-stealthcnt) · [English](EN-UO-Topic-skills#uo-stealthcnt) · [Deutsch](DE-UO-Topic-skills#uo-stealthcnt) · [Français](FR-UO-Topic-skills#uo-stealthcnt) · [Italiano](IT-UO-Topic-skills#uo-stealthcnt) · [Español](ES-UO-Topic-skills#uo-stealthcnt) · [繁體中文](ZH-TW-UO-Topic-skills#uo-stealthcnt) · [日本語](JA-UO-Topic-skills#uo-stealthcnt) · [한국어](KO-UO-Topic-skills#uo-stealthcnt)

<a name="uo-stealthcnt-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.StealthCnt();
```

Читає локальний лічильник зміщення персонажа у скритності.

<a name="uo-stealthcnt-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-stealthcnt-повернене-значення"></a>
### Повернене значення

int — накопичена сума max(abs(deltaX),abs(deltaY)) між викликами при ?IsHidden?. Це не гарантована кількість серверних stealth-кроків і ліміт, що не залишився.

<a name="uo-stealthcnt-поведінка"></a>
### Поведінка

- Без Player або коли Player не прихований, скидає count = 0 і зберігає поточні X/Y (або - 1). При скритності порівнює з попередніми збереженими X/Y, додає зміщення та оновлює координати.
- Лічильник змінюється під час читання. Переміщення туди та назад між викликами може бути пропущено; Зміна Z без X/Y не збільшує лічильник.

<a name="uo-stealthcnt-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-stealthcnt-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.StealthCnt();
UO.Print("StealthCnt: " + Convert.ToString(result));
```

<a name="uo-stealthcnt-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає локальний лічильник зміщення персонажа у скритності.

```csharp
UO.Print(UO.StealthCnt());
```

<a name="uo-stealthcnt-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Без Player або коли Player не прихований, скидає count = 0 і зберігає поточні X/Y (або - 1). При скритності порівнює з попередніми збереженими X/Y, додає зміщення та оновлює координати.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

<a name="uo-stealthcnt-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Лічильник змінюється під час читання. Переміщення туди та назад між викликами може бути пропущено; Зміна Z без X/Y не збільшує лічильник.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ticksskill"></a>
## UO.TicksSkill

[Українська](UO-Topic-skills#uo-ticksskill) · [Русский](RU-UO-Topic-skills#uo-ticksskill) · [English](EN-UO-Topic-skills#uo-ticksskill) · [Deutsch](DE-UO-Topic-skills#uo-ticksskill) · [Français](FR-UO-Topic-skills#uo-ticksskill) · [Italiano](IT-UO-Topic-skills#uo-ticksskill) · [Español](ES-UO-Topic-skills#uo-ticksskill) · [繁體中文](ZH-TW-UO-Topic-skills#uo-ticksskill) · [日本語](JA-UO-Topic-skills#uo-ticksskill) · [한국어](KO-UO-Topic-skills#uo-ticksskill)

<a name="uo-ticksskill-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TicksSkill();
```

Читає збережену позначку TicksSkill.

<a name="uo-ticksskill-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-ticksskill-повернене-значення"></a>
### Повернене значення

int - позначка UO.Timer в десятих частках секунди від старту runtime. 0 - позначка ще не встановлена ​​або подія була в першу десяту секунди; це не мілісекунди та не календарний час.

<a name="uo-ticksskill-поведінка"></a>
### Поведінка

- Повертає поле ticksSkill. Його оновлює успішно прийнятий UseSkill/UseSkillAtTarget; це не автоматичне відстеження всіх ручних/серверних дій. Сама команда позначку не змінює.
- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

<a name="uo-ticksskill-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ticksskill-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TicksSkill();
UO.Print("TicksSkill: " + Convert.ToString(result));
```

<a name="uo-ticksskill-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає збережену позначку TicksSkill.

```csharp
var stamp = UO.TicksSkill();
UO.Print(stamp);
```

<a name="uo-ticksskill-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Повертає поле ticksSkill. Його оновлює успішно прийнятий UseSkill/UseSkillAtTarget; це не автоматичне відстеження всіх ручних/серверних дій. Сама команда позначку не змінює.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksSkill();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksskill-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

<a name="uo-ticksskill-skills--навички"></a>
### Skills / Навички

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
        var before = UO.TicksSkill();
        UO.Wait(250);
        var after = UO.TicksSkill();
        UO.Print(before = after);
        return null;
    }
}
```

---

<a name="uo-track"></a>
## UO.Track

[Українська](UO-Topic-skills#uo-track) · [Русский](RU-UO-Topic-skills#uo-track) · [English](EN-UO-Topic-skills#uo-track) · [Deutsch](DE-UO-Topic-skills#uo-track) · [Français](FR-UO-Topic-skills#uo-track) · [Italiano](IT-UO-Topic-skills#uo-track) · [Español](ES-UO-Topic-skills#uo-track) · [繁體中文](ZH-TW-UO-Topic-skills#uo-track) · [日本語](JA-UO-Topic-skills#uo-track) · [한국어](KO-UO-Topic-skills#uo-track)

<a name="uo-track-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

Створює або видаляє локальну стрілку до координат. Допомагає відзначити місце повернення. Не запускає досвід Tracking, не шукає істот і не переміщає персонажа.

<a name="uo-track-параметри"></a>
### Параметри

- `flag` - 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.
- `flagRaw` - 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.
- `x` - Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.
- `y` - Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.

<a name="uo-track-повернене-значення"></a>
### Повернене значення

void - значення немає; команда не повертає успіху руху або bool. Змінюється лише локальний маркер.

<a name="uo-track-поведінка"></a>
### Поведінка

- Серверні та локальні стрілки зберігаються окремо. Track(0) не видаляє серверну стрілку. Без графіки маркер зберігається та з'являється під час відкриття вікна. Закриття вікна не видаляє маркери; розрив з'єднання очищає їх. Сервер може перемістити або усунути свою стрілку. Координати не доводять, що ціль досяжна.
- Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.
- 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.

<a name="uo-track-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-track-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Track");
UO.Track();
```

<a name="uo-track-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- UO.Track() запам'ятовує поточну точку: після відходу стрілка показує назад. Точка не оновлюється автоматично за персонажем.

```csharp
UO.Track();
```

<a name="uo-track-2-ігрова-умова--функція-сценарію"></a>
#### 2. Ігрова умова – функція сценарію

**Параметри та порядок виконання:**

- Показується локальна стрілка до 1450,1690 на поточній карті. Якщо ви вже в межах однієї клітини, Track(0) прибирає її. Підставте свої координати.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-track-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Функція MarkIfDistant використовує самі X/Y і distance: якщо мета далі двох клітин, ставить стрілку, інакше прибирає. Функція повністю наведена нижче; руху чи очікування досягнення тут немає.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-useskill"></a>
## UO.UseSkill

[Українська](UO-Topic-skills#uo-useskill) · [Русский](RU-UO-Topic-skills#uo-useskill) · [English](EN-UO-Topic-skills#uo-useskill) · [Deutsch](DE-UO-Topic-skills#uo-useskill) · [Français](FR-UO-Topic-skills#uo-useskill) · [Italiano](IT-UO-Topic-skills#uo-useskill) · [Español](ES-UO-Topic-skills#uo-useskill) · [繁體中文](ZH-TW-UO-Topic-skills#uo-useskill) · [日本語](JA-UO-Topic-skills#uo-useskill) · [한국어](KO-UO-Topic-skills#uo-useskill)

<a name="uo-useskill-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.UseSkill(object? arg0);
```

Просить сервер застосувати навичку за назвою. Рівно один параметр: skillName. UO.UseSkill("Hiding") намагається приховати власного персонажа. Якщо потрібна мета, виберіть її ігровим прицілом або заздалегідь окремою командою WaitTargetObject.

<a name="uo-useskill-параметри"></a>
### Параметри

- `skillName` - Обов'язковий рядок - точне англійське ім'я навички, наприклад "Hiding", "Anatomy" або "Meditation". Реєстр не важливий; пробіли та підкреслення автоматично не виправляються. Номер навички, serial, self, відстань, notoriety, maxZ та очікування сюди не передаються. [Всі імена](Skill-Catalog).

<a name="uo-useskill-повернене-значення"></a>
### Повернене значення

int: 1/true — клієнт прийняв запит; 0/false - невідоме ім'я або локальна відмова. Це не успішний результат навички, зростання навички чи ознака скритності. Для скритності читайте Hidden(). Можна писати if UO.UseSkill("Hiding") { ... } або порівнювати з 1/true. Відсутній чи зайвий аргумент – помилка виклику.

<a name="uo-useskill-поведінка"></a>
### Поведінка

- Єдина форма: UO.UseSkill(skillName). Другого та наступних параметрів немає. Пошук, ціль та очікування виконуються іншими командами.
- Hiding та Meditation не вимагають вибору іншого об'єкта. Не готуйте для них WaitTargetObject: черга, що залишилася, може відповісти наступному сторонньому прицілу.
- Анатомія використовує приціл. Викличте UseSkill("Anatomy") та виберіть персонажа мишкою. Для автоматичної відповіді спочатку виконайте WaitTargetObject, потім UseSkill: так не пропустіть швидку відповідь сервера.
- UseSkill не створює і не очищає чергу target. Якщо ви підготували відповідь, очистіть її CancelWaitTarget при відмові/тайм-ауті. Інші сценарії з прицілом не запускайте одночасно.
- Poisoning, Provocation та інші багатокрокові навички потребують окремої обробки додаткових цілей/інструментів. Один заздалегідь вибраний об'єкт не завершує будь-яку навичку.
- Назва у словнику не гарантує застосування без інструменту. Для видобутку потрібний інструмент; заклинання викликаються Cast. Правила та успішність визначає сервер.
- Прийнятий запит оновлює TicksSkill. Команда не чекає скритності, ефекту, підвищення навички або витрачання черги.

<a name="uo-useskill-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-useskill-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="uo-useskill-1-сховатись-через-hiding--прямий-скрипт"></a>
#### 1. Сховатись через Hiding — прямий скрипт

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

<a name="uo-useskill-2-anatomy-з-окремо-підготовленою-метою--функція-сценарію"></a>
#### 2. Anatomy з окремо підготовленою метою – функція сценарію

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

<a name="uo-useskill-3-meditation-та-спостереження-за-маною---клас-сценарію"></a>
#### 3. Meditation та спостереження за маною - клас сценарію

**Параметри та порядок виконання:**

- Meditation викликається без мети. before зберігає колишню ману, 2000 - період спостереження. Зростання мани може мати інші причини; це не доказ медитації та не обіцянка фіксованої швидкості відновлення.

<a name="uo-useskill-skills--навички"></a>
### Skills / Навички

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
