[Українська](API-UO-CalcDir) · [Русский](RU-API-UO-CalcDir) · [English](EN-API-UO-CalcDir) · [Deutsch](DE-API-UO-CalcDir) · [Français](FR-API-UO-CalcDir) · [Italiano](IT-API-UO-CalcDir) · [Español](ES-API-UO-CalcDir) · [繁體中文](ZH-TW-API-UO-CalcDir) · [日本語](JA-API-UO-CalcDir) · [한국어](KO-API-UO-CalcDir)

# UO.CalcDir

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Обчислює напрямок від однієї світової точки до іншої. Персонаж у своїй не пересувається.

## Параметри

- `Xfrom` - Координата X вихідної точки.
- `Yfrom` - Координата Y вихідної точки.
- `Xto` - Координата X призначення.
- `Yto` - Координата Y призначення.

## Повернене значення

int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.

## Поведінка

- Тільки обчислення координат: без пакетів, очікувань, завантаження карти, перевірки перешкод, Z та карти світу. Команда не шукає прохідного маршруту і не гарантує досягнення мети. Крапки повинні відноситися до однієї системи координат; обхід перешкод може збільшити шлях.
- Потрібні всі чотири параметри. Передавайте світові координати int у документованому діапазоні 0..65535. object? у сигнатурі позначає універсальний адаптер, а не ID предмета. Значень за умовчанням координат всередині скрині, п'ятого Z і перевантаження з одним об'єктом у цих команд немає.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме обчислення – прямий скрипт

**Параметри та порядок виконання:**

- Вихідна точка (100,100), призначення (101,100): X збільшується, Y не змінюється. Main повертає int 2 - схід. Команда пересування не викликається.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

### 2. Правильна перевірка результату – функція сценарію

**Параметри та порядок виконання:**

- Обидві точки дорівнюють (100,100). direction=100 означає збіг, тому Main повертає string "already there". При різних точках спрацює інша гілка. Перевіряється саме 100, а не true.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повний аналіз сценарію - клас сценарію

**Параметри та порядок виконання:**

- При переході від (20,20) до (19,21) X зменшується, Y збільшується: UO.CalcDir повертає 5. RebuildDirection показує всі гілки цього алгоритму і теж дає 5. Main повертає "5:5". Усі чотири параметри помічника мають той самий сенс координат.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
