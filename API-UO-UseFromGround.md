[Українська](API-UO-UseFromGround) · [Русский](RU-API-UO-UseFromGround) · [English](EN-API-UO-UseFromGround) · [Deutsch](DE-API-UO-UseFromGround) · [Français](FR-API-UO-UseFromGround) · [Italiano](IT-API-UO-UseFromGround) · [Español](ES-API-UO-UseFromGround) · [繁體中文](ZH-TW-API-UO-UseFromGround) · [日本語](JA-API-UO-UseFromGround) · [한국어](KO-API-UO-UseFromGround)

# UO.UseFromGround

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

Шукає об'єкт заданого graphic на землі/у світі та відразу викликає його застосування. Зазвичай використовується для предметів, що лежать поруч, наприклад для відкриття рюкзака. Важлива особливість цього runtime: пошук заснований на FindType та може знайти також mobile з таким body; це не суворо item-only вибірка. Для предметів із явним радіусом та вибором найближчого використовуйте UseType(..., ground, ...).

## Параметри

- `type` — Обов'язковий graphic. Наприклад 0x0E75 - рюкзак. Число або числове hex-рядок; від'ємне число/0xFFFF — будь-який graphic. Значення тіла, наприклад 0x0190 (чоловік) та 0x0191 (жінка), можуть вибрати mobile; не підставляйте їх замість type предмета. Одночасно два типи цією формою не передаються.
- `color` — Необов'язковий hue, за замовчуванням -1 (будь-який). Негативне число / 0xFFFF - будь-який, 0 - тільки hue 0. Інших параметрів немає: container, distance, nearest та maxZ у цю команду не додають.

## Повернене значення

int — serial першого знайденого об'єкта, переданого UseObject, або 0. Це не кількість об'єктів, не graphic і не true/false. Об'єкт можна знайти, але сервер може заборонити застосування. Перевіряйте id != 0 та окремо очікуваний ігровий ефект.

## Поведінка

- Використовує поточні FindDistance та FindVertical, враховує Ignore. Контейнер пошуку фіксований як ground, вкладений вміст не обходиться. Mobiles виключають self; по життю/видимості/notoriety окремого обмеження немає.
- Оновлює FindItem/FindCount/GetFoundItems всіма збігами пошуку, але застосовує лише перший результат. Найближчий не гарантований; світові предмети перевіряються раніше mobiles.
- Не підбирає предмет у рюкзак, не переміщає персонажа, не чекає на відповідь сервера або закінчення target. За відсутності збігу друкує повідомлення. Для пошуку без дії використовуйте [UO.FindType](API-UO-FindType).

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Відкрити лежачий рюкзак стандартного типу - прямий скрипт

**Параметри та порядок виконання:**

- Тільки type; будь-який hue. Використовуються поточні FindDistance/FindVertical. bag - ID першого результату, а не обов'язково найближчого. Вміст відкриється, лише якщо сервер дозволить.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Застосувати рюкзак потрібного фарбування поряд на тій самій висоті – функція сценарію

**Параметри та порядок виконання:**

- Пошук обмежений двома клітинами та однаковою Z. Колір 0x0044 дано для прикладу: замініть на hue своєї речі. Параметри відновлюються навіть при помилці.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна функція з явним радіусом пошуку – клас сценарію

**Параметри та порядок виконання:**

- radius задає FindDistance, а не третій аргумент UseFromGround. 3000 мс - час перегляду прикладу, не підтвердження відкриття; тип вікна 3 - контейнер. У Find* залишаються результати цього пошуку.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
