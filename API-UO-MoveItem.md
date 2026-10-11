[Українська](API-UO-MoveItem) · [Русский](RU-API-UO-MoveItem) · [English](EN-API-UO-MoveItem) · [Deutsch](DE-API-UO-MoveItem) · [Français](FR-API-UO-MoveItem) · [Italiano](IT-API-UO-MoveItem) · [Español](ES-API-UO-MoveItem) · [繁體中文](ZH-TW-API-UO-MoveItem) · [日本語](JA-API-UO-MoveItem) · [한국어](KO-API-UO-MoveItem)

# UO.MoveItem

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.MoveItem(object? arg0);
int UO.MoveItem(object? arg0, object? arg1);
int UO.MoveItem(object? arg0, object? arg1, object? arg2);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveItem(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Переносить один конкретний предмет/стек по serial: захоплення і скидання у контейнер чи землю.

## Параметри

- `id` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `item` — Serial конкретного предмета/персонажу: число, hex/десятковий рядок, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus або збережене ім'я AddObject. Це не type. Об'єкт має бути завантажений; перед дією перевіряйте Exists.
- `amount` — Кількість одиниць усередині одного стека. 0 або негативне значення означає весь стек; позитивне обмежується доступною кількістю. Це НЕ число стопок, яке обмежує MassMove. За замовчуванням 0.
- `targetContainer` — Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground або 0 явно вибирає землю; -1 - колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `container` — Serial контейнера або встановлене ім'я AddObject; backpack/self/my вибирають рюкзак, receiving/catchbag - SetCatchBag, а без нього рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимі, коли дозволяються в потрібний контейнер. ground або 0 явно вибирає землю; -1 - колишній селектор рюкзака. Невідоме чи невстановлене ім'я викликає помилку до захоплення предмета. Без аргументу призначення використовується рюкзак.
- `x` — При контейнері — X у гампі, за замовчуванням 65535 (автоматично). При землі світова X, за умовчанням X персонажа.
- `y` - Y в гампі або світова Y; за промовчанням 65535 для контейнера або Y персонажа для землі.
- `z` — Висота, за умовчанням 0 у контейнері чи Z персонажа землі.
- `timeout` - Сьомий аргумент: максимум очікування в мс, за умовчанням 1000; негативне значення прирівнюється до 0. Використовується лише з восьмим waitConfirmation=true.
- `waitConfirmation` — Восьмий аргумент: true/1 включає очікування зміни світу, що спостерігається; false/0 (за промовчанням) повертає результат відправки запиту.

## Повернене значення

int 1 - клієнт прийняв запит захоплення та скидання; 0 — Виконати запит не вдалося. При waitConfirmation=true одиниця додатково вимагає зміни контейнера/координат або зменшення вихідного стека. Це не serial нового стека і не число перенесених елементів. Сервер може відмовити у дії.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Підтримуються всі довжини від 1 до 8 аргументів. При заданому x можна опустити y/z: для них застосовуються описані стандартні значення.
- Відоме ім'я призначення дозволяється до захоплення. Для землі використовуйте явно ground/0; друкарська помилка в імені не повинна скидати предмет на підлогу.
- Предмет може бути в скрині, сумці або рюкзаку: ground задає призначення на землі незалежно від вихідного контейнера. У першому аргументі вказується serial самого предмета, а не скрині і не type. Команда сама виконує захоплення; Попередньо брати предмет мишею не потрібно.
- При включеному DropCheckCoord скидання на землю далі двох клітин відхиляється. Сервер додатково перевіряє доступність місця. X/Y - клітини карти, а не пікселі гампа; Z — висота вибраної поверхні, зокрема негативна. Для контейнера X/Y, як і раніше, означають місце всередині його гампа.
- Очікування підтвердження використовує стан світу клієнта: для часткового стека — зменшення кількості, цілого — контейнер, землі ще X/Y/Z. Всередині контейнера точне місце гампа цим очікуванням не підтверджується; зникнення/злиття стека може ускладнити перевірку.
- Це не є підтвердженням окремого transaction ID. Якщо предмет вже був у тому самому контейнері, збіг контейнера не доводить нове переміщення всередині гампа.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Весь предмет у рюкзак – прямий скрипт

**Параметри та порядок виконання:**

- loot - ім'я AddObject; amount відсутня і дорівнює 0, призначення рюкзак.
- Передається один предмет/стос, а не всі предмети певного типу.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### 2. Частина стека в конкретне місце скрині - функція сценарію

**Параметри та порядок виконання:**

- amount=10 одиниць одного стоси, chest - ім'я контейнера, x/y=60/70 усередині гампа, z=0.
- Кількість не має значення «десять стопок», прийнятого у MassMove.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

### 3. Земля під персонажем – клас сценарію

**Параметри та порядок виконання:**

- ground явно вибирає землю; відсутні X/Y/Z беруться у персонажа.
- Для іншої точки передайте її світові координати з огляду на дальність і DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

### 4. Від скрині до землі поруч з персонажем - прямий сценарій

**Параметри та порядок виконання:**

- ground_item - збережений serial вибраного предмета у відкритій скрині. Вихідна скриня окремим параметром не передається. amount=0 бере весь стек; наприклад, 10 візьме до десяти одиниць цього стека.
- ground явно вибирає землю. x/y - абсолютні координати клітини на одну клітину по X від персонажа; z береться у персонажа і підходить, якщо сусідня поверхня на тій самій висоті. На сходах, столі або іншому поверсі задайте фактичну Z потрібної поверхні.
- sent=1 означає надсилання запиту клієнтом; без восьмого параметра підтвердження сервера не очікується. Значення 0 означає, що виконати запит не вдалося. Це числовий прапор int 1/0: перевіряйте sent != 0 або sent == 0; порівняння з bool неприпустимо.
- Для скидання безпосередньо під ноги достатньо UO.MoveItem('ground_item', 0, 'ground'): всі три координати будуть взяті у персонажа. Для приміщення всередину скрині замість ground вкажіть serial/ім'я скрині та координати її гампа.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Запросити підтвердження, що спостерігається — функція сценарію

**Параметри та порядок виконання:**

- timeout=1500 мс використовується, тому що waitConfirmation=true. x/y=-1 - автоматичне місце.
- 0 може означати тайм-аут вже надісланого запиту. Не повторюйте перенесення наосліп; Перевірте поточний стан предмета.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
