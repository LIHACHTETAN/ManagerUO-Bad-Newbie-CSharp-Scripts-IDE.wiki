[Українська](API-UO-Step) · [Русский](RU-API-UO-Step) · [English](EN-API-UO-Step) · [Deutsch](DE-API-UO-Step) · [Français](FR-API-UO-Step) · [Italiano](IT-API-UO-Step) · [Español](ES-API-UO-Step) · [繁體中文](ZH-TW-API-UO-Step) · [日本語](JA-API-UO-Step) · [한국어](KO-API-UO-Step)

# UO.Step

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.Step(object? arg0, object? arg1);
```

Запитує одиночний крок/поворот і, якщо був відправлений крок, чекає на підтвердження сервера.

## Параметри

- `Direction` - Напрямок 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Реалізація застосовує побітове &7; використовуйте 0..7 для ясності.
- `Running` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.

## Повернене значення

int: 7 - підтверджений крок або виконаний тільки поворот; 5 - сервер відхилив крок; 4 — закінчилося очікування підтвердження (до 10000 мс); 3 - крок заблокований клієнтом; 2 - черга переповнена; 0 — загальна відмова, вимкнення або недостатня витривалість. Це не true/false: наприклад, ненульовий код 5 означає відмову.

## Поведінка

- Одна команда спочатку може повернути персонажа; це не обов'язково переміщення наступної клітини.
- Враховуються moveCheckStamina, moveExitOnDisconnect та moveOpenDoor. Серверна заборона та локальна перешкода різняться.
- Не повторюйте команду в циклі без аналізу результату та UO.Wait: черга руху та швидкість сервера обмежені.
- QueueStep на ігровому потоці перевіряє гравця, з'єднання, напрямок, чергу, темп та локальну прохідність. Перед Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence та Walker; потім повертає Result разом із цим знімком. Step і чекаючий StepControlled перевіряють тільки цю збережену пару, а не загальні поля наступного запиту; заміна гравця/Walker припиняє очікування загальною відмовою. Підтвердження іншої чергової команди не підтверджує цього кроку. Поворот без переміщення залишається окремим випадком.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Крок на схід – прямий скрипт

**Параметри та порядок виконання:**

- Direction=2 — E, Running=false — крок.
- Перевіряється точний код 7; Для підтвердження переміщення порівняйте X/Y до та після.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Відрізнити поворот від переміщення – функція сценарію

**Параметри та порядок виконання:**

- Direction = 0 - N. Координати зчитуються до і після виклику.
- Постійна позиція можлива при повороті або відмові, тому результат потрібен окремо.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Обробити серверну відмову під час бігу - клас сценарію

**Параметри та порядок виконання:**

- Direction=4 — S, Running=true.
- Код 5 – відмова сервера. UO.Wait=250 мс задає паузу скрипта і не гарантує, що наступна спроба буде успішною.

## Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
