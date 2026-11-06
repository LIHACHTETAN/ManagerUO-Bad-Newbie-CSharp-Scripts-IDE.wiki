[Українська](API-UO-TicksAnim) · [Русский](RU-API-UO-TicksAnim) · [English](EN-API-UO-TicksAnim) · [Deutsch](DE-API-UO-TicksAnim) · [Français](FR-API-UO-TicksAnim) · [Italiano](IT-API-UO-TicksAnim) · [Español](ES-API-UO-TicksAnim) · [繁體中文](ZH-TW-API-UO-TicksAnim) · [日本語](JA-API-UO-TicksAnim) · [한국어](KO-API-UO-TicksAnim)

# UO.TicksAnim

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.TicksAnim();
```

Читає збережену позначку TicksAnim.

## Параметри

Параметрів немає.

## Повернене значення

int - позначка UO.Timer в десятих частках секунди від старту runtime. 0 - позначка ще не встановлена ​​або подія була в першу десяту секунди; це не мілісекунди та не календарний час.

## Поведінка

- Повертає поле ticksAnim. Його оновлює Morph або ненульовий результат Move; це не автоматичне відстеження всіх ручних/серверних дій. Сама команда позначку не змінює.
- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає збережену позначку TicksAnim.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Повертає поле ticksAnim. Його оновлює Morph або ненульовий результат Move; це не автоматичне відстеження всіх ручних/серверних дій. Сама команда позначку не змінює.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- UO.Timer() - позначка обчислює вік десятих секунди. Між різними runtime позначки не порівнюються.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

### `UO.TicksAnim()` — `UO.TicksAnim()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksAnim`](Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoticksanim).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
