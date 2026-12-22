# Команди UO 25

<a name="entry-api-uo-predictedx"></a>

<a name="entry-api-uo-predictedx-uopredictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement-Part-2#uo-predictedx) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedx) · [English](EN-UO-Topic-movement-Part-2#uo-predictedx) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedx) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedx) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedx) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedx) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedx) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedx)

<a name="entry-api-uo-predictedx-uo-predictedx-c-сигнатури"></a>
<a name="entry-api-uo-predictedx-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedX();
```

Читає прогнозовану координату X після вже поставлених у чергу кроків персонажа.

<a name="entry-api-uo-predictedx-uo-predictedx-параметри"></a>
<a name="entry-api-uo-predictedx-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-predictedx-uo-predictedx-повернене-значення"></a>
<a name="entry-api-uo-predictedx-повернене-значення"></a>
### Повернене значення

int X у клітинках картки. 0 - допустима координата або відсутність персонажа.

<a name="entry-api-uo-predictedx-uo-predictedx-поведінка"></a>
<a name="entry-api-uo-predictedx-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="entry-api-uo-predictedx-uo-predictedx-самостійні-c-скрипти"></a>
<a name="entry-api-uo-predictedx-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-predictedx-uo-predictedx-простий-приклад"></a>
<a name="entry-api-uo-predictedx-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedx-uo-predictedx-1-прочитати-один-компонент---прямий-скрипт"></a>
<a name="entry-api-uo-predictedx-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedx-uo-predictedx-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
<a name="entry-api-uo-predictedx-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedx-uo-predictedx-3-повна-функція-порівняння---клас-сценарію"></a>
<a name="entry-api-uo-predictedx-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedx-uo-predictedx-реалізація-команди"></a>
<a name="entry-api-uo-predictedx-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-predictedx-uo-predictedx-uopredictedx--uopredictedx"></a>
<a name="entry-api-uo-predictedx-uopredictedx--uopredictedx"></a>
#### `UO.PredictedX()` — `UO.PredictedX()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-cdc90c06e994f906).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedx-uo-predictedy"></a>


<a name="entry-api-uo-predictedy"></a>

<a name="entry-api-uo-predictedy-uopredictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement-Part-2#uo-predictedy) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedy) · [English](EN-UO-Topic-movement-Part-2#uo-predictedy) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedy) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedy) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedy) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedy) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedy) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedy)

<a name="entry-api-uo-predictedy-uo-predictedy-c-сигнатури"></a>
<a name="entry-api-uo-predictedy-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedY();
```

Читає прогнозовану координату Y після вже поставлених у чергу кроків персонажа.

<a name="entry-api-uo-predictedy-uo-predictedy-параметри"></a>
<a name="entry-api-uo-predictedy-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-predictedy-uo-predictedy-повернене-значення"></a>
<a name="entry-api-uo-predictedy-повернене-значення"></a>
### Повернене значення

int Y у клітинках картки. 0 - допустима координата або відсутність персонажа.

<a name="entry-api-uo-predictedy-uo-predictedy-поведінка"></a>
<a name="entry-api-uo-predictedy-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="entry-api-uo-predictedy-uo-predictedy-самостійні-c-скрипти"></a>
<a name="entry-api-uo-predictedy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-predictedy-uo-predictedy-простий-приклад"></a>
<a name="entry-api-uo-predictedy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedy-uo-predictedy-1-прочитати-один-компонент---прямий-скрипт"></a>
<a name="entry-api-uo-predictedy-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedy-uo-predictedy-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
<a name="entry-api-uo-predictedy-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedy-uo-predictedy-3-повна-функція-порівняння---клас-сценарію"></a>
<a name="entry-api-uo-predictedy-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedy-uo-predictedy-реалізація-команди"></a>
<a name="entry-api-uo-predictedy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-predictedy-uo-predictedy-uopredictedy--uopredictedy"></a>
<a name="entry-api-uo-predictedy-uopredictedy--uopredictedy"></a>
#### `UO.PredictedY()` — `UO.PredictedY()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-66a58ac13d344457).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedy-uo-predictedz"></a>


<a name="entry-api-uo-predictedz"></a>

<a name="entry-api-uo-predictedz-uopredictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement-Part-2#uo-predictedz) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedz) · [English](EN-UO-Topic-movement-Part-2#uo-predictedz) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedz) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedz) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedz) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedz) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedz) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedz)

<a name="entry-api-uo-predictedz-uo-predictedz-c-сигнатури"></a>
<a name="entry-api-uo-predictedz-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedZ();
```

Читає прогнозовану висоту Z після поставлених у чергу кроків персонажа.

<a name="entry-api-uo-predictedz-uo-predictedz-параметри"></a>
<a name="entry-api-uo-predictedz-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-predictedz-uo-predictedz-повернене-значення"></a>
<a name="entry-api-uo-predictedz-повернене-значення"></a>
### Повернене значення

int Z, знакова висота - 128..127; негативне значення зберігається. 0 - допустима висота або відсутність персонажа.

<a name="entry-api-uo-predictedz-uo-predictedz-поведінка"></a>
<a name="entry-api-uo-predictedz-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="entry-api-uo-predictedz-uo-predictedz-самостійні-c-скрипти"></a>
<a name="entry-api-uo-predictedz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-predictedz-uo-predictedz-простий-приклад"></a>
<a name="entry-api-uo-predictedz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="entry-api-uo-predictedz-uo-predictedz-1-прочитати-один-компонент---прямий-скрипт"></a>
<a name="entry-api-uo-predictedz-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predictedz-uo-predictedz-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
<a name="entry-api-uo-predictedz-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-predictedz-uo-predictedz-3-повна-функція-порівняння---клас-сценарію"></a>
<a name="entry-api-uo-predictedz-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-predictedz-uo-predictedz-реалізація-команди"></a>
<a name="entry-api-uo-predictedz-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-predictedz-uo-predictedz-uopredictedz--uopredictedz"></a>
<a name="entry-api-uo-predictedz-uopredictedz--uopredictedz"></a>
#### `UO.PredictedZ()` — `UO.PredictedZ()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-02edaf3c1614fe51).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-predictedz-uo-setrunmounttimer"></a>


<a name="entry-api-uo-press"></a>

[Українська](UO-Commands-25#entry-api-uo-press) · [Русский](RU-UO-Commands-25#entry-api-uo-press) · [English](EN-UO-Commands-19#entry-api-uo-press) · [Deutsch](DE-UO-Commands-20#entry-api-uo-press) · [Français](FR-UO-Commands-21#entry-api-uo-press) · [Italiano](IT-UO-Commands-20#entry-api-uo-press) · [Español](ES-UO-Commands-20#entry-api-uo-press) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-press) · [日本語](JA-UO-Commands-22#entry-api-uo-press) · [한국어](KO-UO-Commands-21#entry-api-uo-press)

<a name="entry-api-uo-press-uopress"></a>
## UO.Press

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-press-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Press(object? key);
void UO.Press(object? key, object? count);
void UO.Press(object? key, object? count, object? delay);
```

Синтезує одне чи кілька натискань virtual-key.

<a name="entry-api-uo-press-параметри"></a>
### Параметри

- `key` - int virtual-key Windows, наводиться до byte. Це не рядок символу та не ID target.
- `count` — Необов'язкова кількість повторів за промовчанням 1. 0/негативне — жодного натискання та очікування.
- `delay` — Необов'язкова пауза мілісекунд після кожного натискання, включаючи останнє; за замовчуванням 105. Надсилається bridge.Wait без додаткового обмеження цією функцією.

<a name="entry-api-uo-press-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-press-поведінка"></a>
### Поведінка

- Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.
- Потрібен відкритий графічний ClassicUO з ​​фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

<a name="entry-api-uo-press-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-press-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="entry-api-uo-press-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує одне чи кілька натискань virtual-key.

```csharp
UO.Press(0x70);
```

<a name="entry-api-uo-press-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Press(0x70, 2, 250);
    return null;
}
```

<a name="entry-api-uo-press-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібен відкритий графічний ClassicUO з ​​фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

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
        UO.Press(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-press-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-press-uopresskey--uopressinteger"></a>
#### `UO.Press(key)` — `UO.Press(Integer)`

**Параметри:** `key` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](Runtime-Helpers-8#helper-86c1ba7c248bd5b3).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-B#helper-bf13ca12b8aed727): `KeyPress(key)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Press(int key) => KeyPress(key);
```

<a name="entry-api-uo-press-uopresskey-count--uopressintegerinteger"></a>
#### `UO.Press(key, count)` — `UO.Press(Integer,Integer)`

**Параметри:** `key` (Integer), `count` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](Runtime-Helpers-4#helper-49017d38d65f4f75).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, count)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```

<a name="entry-api-uo-press-uopresskey-count-delay--uopressintegerintegerinteger"></a>
#### `UO.Press(key, count, delay)` — `UO.Press(Integer,Integer,Integer)`

**Параметри:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](Runtime-Helpers-A#helper-a21a08da92d099ca).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, delay)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count, int delay) => KeyPress(key, count, delay);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-print"></a>

[Українська](UO-Commands-25#entry-api-uo-print) · [Русский](RU-UO-Commands-25#entry-api-uo-print) · [English](EN-UO-Commands-19#entry-api-uo-print) · [Deutsch](DE-UO-Commands-21#entry-api-uo-print) · [Français](FR-UO-Commands-21#entry-api-uo-print) · [Italiano](IT-UO-Commands-20#entry-api-uo-print) · [Español](ES-UO-Commands-20#entry-api-uo-print) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-print) · [日本語](JA-UO-Commands-22#entry-api-uo-print) · [한국어](KO-UO-Commands-21#entry-api-uo-print)

<a name="entry-api-uo-print-uoprint"></a>
## UO.Print

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-print-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="entry-api-uo-print-параметри"></a>
### Параметри

- `color` — UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Чи не плутайте з graphic/type. 0x0044 у прикладі - вибраний hue. Без кольору використовується hue 0x03B2. UO.Print(text, color) приймає текст першим; UO.ColorPrint(color, text) - колір першим.

<a name="entry-api-uo-print-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-print-поведінка"></a>
### Поведінка

- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- `UO.Print` додає новий запис до журналу ігрових повідомлень: спочатку прочитайте або збережіть потрібний рядок/результат пошуку, а потім запишіть діагностичне повідомлення. У швидкому циклі записуйте повідомлення за змін, а не на кожній ітерації.
- Без кольору використовується hue 0x03B2. UO.Print(text, color) приймає текст першим; UO.ColorPrint(color, text) - колір першим.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-print-приклад-csx"></a>
### Приклад .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="entry-api-uo-print-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-print-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком і не повертає значення (`void`). Текст повідомлення наведено безпосередньо у виклику.

```csharp
UO.Print("Hello from C#");
```

<a name="entry-api-uo-print-1-короткий-звіт---прямий-скрипт"></a>
#### 1. Короткий звіт - прямий скрипт

**Параметри та порядок виконання:**

- processed = 12 - демонстраційне число вже оброблених предметів. Convert.ToString перетворює його на рядок. Цей приклад лише повідомляє число, що сам предмети не переносить.

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="entry-api-uo-print-2-попередження-про-перевантаження--функція-сценарію"></a>
#### 2. Попередження про перевантаження – функція сценарію

**Параметри та порядок виконання:**

- Читаються вага та максимум персонажа. Нульовий/невідомий максимум не вважається перевантаженням. При weight >= maximum друкується один рядок та Main завершується; предмети не викидаються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-print-3-повідомляти-лише-про-зміну-ваги--клас-сценарію"></a>
#### 3. Повідомляти лише про зміну ваги – клас сценарію

**Параметри та порядок виконання:**

- Main запам'ятовує вагу, чекає 1000 мілісекунд і викликає повністю оголошений ReportWeight. Помічник друкує лише якщо вага змінилася і повертає нову вагу для наступної перевірки. Він не створює нескінченний цикл.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-print-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**Параметри:** `msg` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](Runtime-Helpers-4#helper-4c2c34ebac4ab5a7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="entry-api-uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**Параметри:** `msg` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](Runtime-Helpers-5#helper-53434bcf4a88ec2d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-privategettile"></a>

[Українська](UO-Commands-25#entry-api-uo-privategettile) · [Русский](RU-UO-Commands-25#entry-api-uo-privategettile) · [English](EN-UO-Commands-19#entry-api-uo-privategettile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-privategettile) · [Français](FR-UO-Commands-21#entry-api-uo-privategettile) · [Italiano](IT-UO-Commands-20#entry-api-uo-privategettile) · [Español](ES-UO-Commands-20#entry-api-uo-privategettile) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-privategettile) · [日本語](JA-UO-Commands-22#entry-api-uo-privategettile) · [한국어](KO-UO-Commands-21#entry-api-uo-privategettile)

<a name="entry-api-uo-privategettile-uoprivategettile"></a>
## UO.PrivateGetTile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-privategettile-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.PrivateGetTile(object? x, object? y, object? unknown, object? minTile, object? maxTile);
```

Шукає перший graphic у заданому діапазоні у локальній клітині.

<a name="entry-api-uo-privategettile-параметри"></a>
### Параметри

- `x` - int світові координати поточної карти.
- `y` - int світові координати поточної карти.
- `unknown` — Legacy-параметр int зберігається в синтаксисі, але bridge його не використовує.
- `minTile` - int включні межі graphic. Порядок не змінюється автоматично; minTile>maxTile не дає збігу.
- `maxTile` - int включні межі graphic. Порядок не змінюється автоматично; minTile>maxTile не дає збігу.

<a name="entry-api-uo-privategettile-повернене-значення"></a>
### Повернене значення

string "0xXXXX" першого відповідного graphic; "0x0000" - немає збігу або карта не завантажена. Справжній graphic=0 також має цю виставу.

<a name="entry-api-uo-privategettile-поведінка"></a>
### Поведінка

- PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти та порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує лише Static і не враховує hue/висоти.
- Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.

<a name="entry-api-uo-privategettile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-privategettile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-privategettile-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Шукає перший graphic у заданому діапазоні у локальній клітині.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="entry-api-uo-privategettile-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PrivateGetTile обходить TNext-ланцюжок всіх об'єктів клітини в порядку карти та порівнює graphic>=minTile && graphic<=maxTile. Не фільтрує лише Static і не враховує hue/висоти.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="entry-api-uo-privategettile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Немає Pathfinder/серверний запит. Для точної структурованої геометрії використовуйте GetWorldCell/ReadStaticsXY. Guard відсутньої карти повертає колишній no-match sentinel.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-privategettile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-privategettile-uoprivategettilex-y-unknown-mintile-maxtile--uoprivategettileintegerintegerintegerintegerinteger"></a>
#### `UO.PrivateGetTile(x, y, unknown, minTile, maxTile)` — `UO.PrivateGetTile(Integer,Integer,Integer,Integer,Integer)`

**Параметри:** `x` (Integer), `y` (Integer), `unknown` (Integer), `minTile` (Integer), `maxTile` (Integer)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.PrivateGetTile`](Runtime-Helpers-5#helper-570ab35c8ec26b8b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`](Runtime-Helpers-F#helper-f125a59b04870f35): `bridge.PrivateGetTile(x, y, unknown, minTile, maxTile)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)

            => bridge.PrivateGetTile(x, y, unknown, minTile, maxTile);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-proxyip"></a>

[Українська](UO-Commands-25#entry-api-uo-proxyip) · [Русский](RU-UO-Commands-25#entry-api-uo-proxyip) · [English](EN-UO-Commands-19#entry-api-uo-proxyip) · [Deutsch](DE-UO-Commands-21#entry-api-uo-proxyip) · [Français](FR-UO-Commands-21#entry-api-uo-proxyip) · [Italiano](IT-UO-Commands-20#entry-api-uo-proxyip) · [Español](ES-UO-Commands-20#entry-api-uo-proxyip) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-proxyip) · [日本語](JA-UO-Commands-22#entry-api-uo-proxyip) · [한국어](KO-UO-Commands-21#entry-api-uo-proxyip)

<a name="entry-api-uo-proxyip-uoproxyip"></a>
## UO.ProxyIP

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-proxyip-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ProxyIP();
```

Читає адресу проксі поточного профілю, щоб перевірити вибраний маршрут перед підключенням.

<a name="entry-api-uo-proxyip-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-proxyip-повернене-значення"></a>
### Повернене значення

string: вказаний IP або DNS-ім'я проксі. Порожній рядок під час прямого з'єднання. DNS-ім'я тут не перетворюється на IP; це не адреса ігрового сервера.

<a name="entry-api-uo-proxyip-поведінка"></a>
### Поведінка

- Параметрів немає. Читає налаштування власника цього сеансу, зокрема без з'єднання. Не включає та не відключає проксі, не звертається до нього, не перепідключає та не розкриває пароль. Звичайний Full без керованого проксі повертає значення прямого з'єднання. Щоб змінити підключення, змініть профіль та перезапустіть його сеанс. Профіль використовується як для входу, так і для ігрового з'єднання.

<a name="entry-api-uo-proxyip-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-proxyip-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-proxyip-1-uoproxyip---1---прямий-скрипт"></a>
#### 1. UO.ProxyIP - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Main повертає поточне налаштування. Для proxy.example.invalid:1080 адреса дорівнює "proxy.example.invalid", порт 1080, UseProxy == 1. Для прямого з'єднання відповідно "", 0, 0. Домен прикладу - заглушка, а не працюючий проксі.

```csharp
return UO.ProxyIP();
```

<a name="entry-api-uo-proxyip-2-uoproxyip--2--функція-сценарію"></a>
#### 2. UO.ProxyIP — 2 — функція сценарію

**Параметри та порядок виконання:**

- У масиві дві дозволені адреси з точним збігом. Цикл порівнює налаштоване ім'я тільки при UseProxy == 1 і повертає 1 при збігу, інакше 0. Замініть імена своїми. Це перевірка налаштування, а не автентичності віддаленого проксі.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-proxyip-3-uoproxyip---3---клас-сценарію"></a>
#### 3. UO.ProxyIP - 3 - клас сценарію

**Параметри та порядок виконання:**

- RequireRoute отримує address="proxy.example.invalid", port=1080. Перевіряє всі три параметри до UO.Connect. Розбіжність дає 0 без підключення. Збіг запитує підключення та дає 1; це запит, а чи не підтвердження входу в гру. Замініть обидві заглушки; UO.Connected перевіряйте окремо.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-proxyip-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-proxyip-uoproxyip--uoproxyip"></a>
#### `UO.ProxyIP()` — `UO.ProxyIP()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-553e956dc1c03feb).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-proxyport"></a>

[Українська](UO-Commands-25#entry-api-uo-proxyport) · [Русский](RU-UO-Commands-25#entry-api-uo-proxyport) · [English](EN-UO-Commands-19#entry-api-uo-proxyport) · [Deutsch](DE-UO-Commands-21#entry-api-uo-proxyport) · [Français](FR-UO-Commands-21#entry-api-uo-proxyport) · [Italiano](IT-UO-Commands-20#entry-api-uo-proxyport) · [Español](ES-UO-Commands-20#entry-api-uo-proxyport) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-proxyport) · [日本語](JA-UO-Commands-23#entry-api-uo-proxyport) · [한국어](KO-UO-Commands-21#entry-api-uo-proxyport)

<a name="entry-api-uo-proxyport-uoproxyport"></a>
## UO.ProxyPort

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-proxyport-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ProxyPort();
```

Читає порт проксі поточного профілю, щоб перевірити пару адрес/порт.

<a name="entry-api-uo-proxyport-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-proxyport-повернене-значення"></a>
### Повернене значення

int: налаштований порт проксі в 1..65535; 0 при прямому з'єднанні. Це не порт ігрового сервера.

<a name="entry-api-uo-proxyport-поведінка"></a>
### Поведінка

- Параметрів немає. Читає налаштування власника цього сеансу, зокрема без з'єднання. Не включає та не відключає проксі, не звертається до нього, не перепідключає та не розкриває пароль. Звичайний Full без керованого проксі повертає значення прямого з'єднання. Щоб змінити підключення, змініть профіль та перезапустіть його сеанс. Профіль використовується як для входу, так і для ігрового з'єднання.

<a name="entry-api-uo-proxyport-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-proxyport-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ProxyPort();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-proxyport-1-uoproxyport---1---прямий-скрипт"></a>
#### 1. UO.ProxyPort - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Main повертає поточне налаштування. Для proxy.example.invalid:1080 адреса дорівнює "proxy.example.invalid", порт 1080, UseProxy == 1. Для прямого з'єднання відповідно "", 0, 0. Домен прикладу - заглушка, а не працюючий проксі.

```csharp
return UO.ProxyPort();
```

<a name="entry-api-uo-proxyport-2-uoproxyport--2--функція-сценарію"></a>
#### 2. UO.ProxyPort — 2 — функція сценарію

**Параметри та порядок виконання:**

- RouteLabel будує підпис налаштованого маршруту: адресу: порт або "direct" для прямого з'єднання. Логін та пароль не читаються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-proxyport-3-uoproxyport---3---клас-сценарію"></a>
#### 3. UO.ProxyPort - 3 - клас сценарію

**Параметри та порядок виконання:**

- RequireRoute отримує address="proxy.example.invalid", port=1080. Перевіряє всі три параметри до UO.Connect. Розбіжність дає 0 без підключення. Збіг запитує підключення та дає 1; це запит, а чи не підтвердження входу в гру. Замініть обидві заглушки; UO.Connected перевіряйте окремо.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-proxyport-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-proxyport-uoproxyport--uoproxyport"></a>
#### `UO.ProxyPort()` — `UO.ProxyPort()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-9bb9af5afb96e1a3).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-questrequest"></a>

[Українська](UO-Commands-25#entry-api-uo-questrequest) · [Русский](RU-UO-Commands-25#entry-api-uo-questrequest) · [English](EN-UO-Commands-19#entry-api-uo-questrequest) · [Deutsch](DE-UO-Commands-21#entry-api-uo-questrequest) · [Français](FR-UO-Commands-21#entry-api-uo-questrequest) · [Italiano](IT-UO-Commands-20#entry-api-uo-questrequest) · [Español](ES-UO-Commands-20#entry-api-uo-questrequest) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-questrequest) · [日本語](JA-UO-Commands-23#entry-api-uo-questrequest) · [한국어](KO-UO-Commands-21#entry-api-uo-questrequest)

<a name="entry-api-uo-questrequest-uoquestrequest"></a>
## UO.QuestRequest

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-questrequest-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.QuestRequest();
```

Запитує серверне меню завдань.

<a name="entry-api-uo-questrequest-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-questrequest-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-questrequest-поведінка"></a>
### Поведінка

- QuestRequest передає GameActions.RequestQuestMenu(_world) на ігровий потік. Команда не читає та не створює завдання.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-questrequest-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-questrequest-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.QuestRequest");
UO.QuestRequest();
```

<a name="entry-api-uo-questrequest-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує серверне меню завдань.

```csharp
UO.QuestRequest();
```

<a name="entry-api-uo-questrequest-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- QuestRequest передає GameActions.RequestQuestMenu(_world) на ігровий потік. Команда не читає та не створює завдання.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.QuestRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-questrequest-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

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
        UO.QuestRequest();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-questrequest-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-questrequest-uoquestrequest--uoquestrequest"></a>
#### `UO.QuestRequest()` — `UO.QuestRequest()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-ff20f15b59b31eb1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`](Runtime-Helpers-D#helper-da6b3ab7c1fdb4cf): `bridge.QuestRequest()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "questrequest": bridge.QuestRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-rclick"></a>

[Українська](UO-Commands-25#entry-api-uo-rclick) · [Русский](RU-UO-Commands-25#entry-api-uo-rclick) · [English](EN-UO-Commands-19#entry-api-uo-rclick) · [Deutsch](DE-UO-Commands-21#entry-api-uo-rclick) · [Français](FR-UO-Commands-21#entry-api-uo-rclick) · [Italiano](IT-UO-Commands-20#entry-api-uo-rclick) · [Español](ES-UO-Commands-21#entry-api-uo-rclick) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-rclick) · [日本語](JA-UO-Commands-23#entry-api-uo-rclick) · [한국어](KO-UO-Commands-21#entry-api-uo-rclick)

<a name="entry-api-uo-rclick-uorclick"></a>
## UO.RClick

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-rclick-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RClick(object? x, object? y);
```

Синтезує одиночний натиск миші: права кнопка.

<a name="entry-api-uo-rclick-параметри"></a>
### Параметри

- `x` — int X у пікселях вікна ClassicUO, не світова координата.
- `y` — int Y у пікселях вікна ClassicUO, не світова координата.

<a name="entry-api-uo-rclick-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-rclick-поведінка"></a>
### Поведінка

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.
- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

<a name="entry-api-uo-rclick-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-rclick-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RClick");
UO.RClick(100, 100);
```

<a name="entry-api-uo-rclick-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує одиночний натиск миші: права кнопка.

```csharp
UO.RClick(100, 100);
```

<a name="entry-api-uo-rclick-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RClick(x, y);
    return null;
}
```

<a name="entry-api-uo-rclick-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-rclick-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-rclick-uorclickx-y--uorclickintegerinteger"></a>
#### `UO.RClick(x, y)` — `UO.RClick(Integer,Integer)`

**Параметри:** `x` (Integer), `y` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RClick`](Runtime-Helpers-E#helper-edca463230848e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`](Runtime-Helpers-3#helper-37aafedad230a938): `bridge.RClick(x, y)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-rdblclick"></a>

[Українська](UO-Commands-25#entry-api-uo-rdblclick) · [Русский](RU-UO-Commands-25#entry-api-uo-rdblclick) · [English](EN-UO-Commands-19#entry-api-uo-rdblclick) · [Deutsch](DE-UO-Commands-21#entry-api-uo-rdblclick) · [Français](FR-UO-Commands-21#entry-api-uo-rdblclick) · [Italiano](IT-UO-Commands-20#entry-api-uo-rdblclick) · [Español](ES-UO-Commands-21#entry-api-uo-rdblclick) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-rdblclick) · [日本語](JA-UO-Commands-23#entry-api-uo-rdblclick) · [한국어](KO-UO-Commands-21#entry-api-uo-rdblclick)

<a name="entry-api-uo-rdblclick-uordblclick"></a>
## UO.RDblClick

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-rdblclick-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RDblClick(object? x, object? y);
```

Синтезує подвійне натискання миші: права кнопка.

<a name="entry-api-uo-rdblclick-параметри"></a>
### Параметри

- `x` — int X у пікселях вікна ClassicUO, не світова координата.
- `y` — int Y у пікселях вікна ClassicUO, не світова координата.

<a name="entry-api-uo-rdblclick-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-rdblclick-поведінка"></a>
### Поведінка

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.
- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

<a name="entry-api-uo-rdblclick-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-rdblclick-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RDblClick");
UO.RDblClick(100, 100);
```

<a name="entry-api-uo-rdblclick-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує подвійне натискання миші: права кнопка.

```csharp
UO.RDblClick(100, 100);
```

<a name="entry-api-uo-rdblclick-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

<a name="entry-api-uo-rdblclick-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-rdblclick-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-rdblclick-uordblclickx-y--uordblclickintegerinteger"></a>
#### `UO.RDblClick(x, y)` — `UO.RDblClick(Integer,Integer)`

**Параметри:** `x` (Integer), `y` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RDblClick`](Runtime-Helpers-6#helper-6a68a1150730bca4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`](Runtime-Helpers-E#helper-e9d0cde1421da7f8): `bridge.RDblClick(x, y)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => bridge.RDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-race"></a>

[Українська](UO-Commands-25#entry-api-uo-race) · [Русский](RU-UO-Commands-25#entry-api-uo-race) · [English](EN-UO-Commands-19#entry-api-uo-race) · [Deutsch](DE-UO-Commands-21#entry-api-uo-race) · [Français](FR-UO-Commands-21#entry-api-uo-race) · [Italiano](IT-UO-Commands-20#entry-api-uo-race) · [Español](ES-UO-Commands-21#entry-api-uo-race) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-race) · [日本語](JA-UO-Commands-23#entry-api-uo-race) · [한국어](KO-UO-Commands-21#entry-api-uo-race)

<a name="entry-api-uo-race-uorace"></a>
## UO.Race

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-race-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.Race();
```

Читає расу персонажа із моделі клієнта.

<a name="entry-api-uo-race-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-race-повернене-значення"></a>
### Повернене значення

int — 1=human, 2=elf, 3=gargoyle за моделлю клієнта. 0 означає відсутність завантаженого персонажа. Це не body/graphic та не serial.

<a name="entry-api-uo-race-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-race-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-race-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.Race();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-race-1-вивести-поточне-значення-свого-персонажа---прямий-скрипт"></a>
#### 1. Вивести поточне значення свого персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Виклик без аргументів відноситься до self. Раса персонажа зберігається у значенні.
- Convert.ToString перетворює число для виведення і не змінює значення результату.

```csharp
var value = UO.Race();
UO.Print("Race: " + Convert.ToString(value));
```

<a name="entry-api-uo-race-2-використовувати-значення-у-прикладній-перевірці--функція-сценарію"></a>
#### 2. Використовувати значення у прикладній перевірці – функція сценарію

**Параметри та порядок виконання:**

- Значення читається одного разу без аргументів. Расу персонажа використовують у показаному розрахунку чи умови.
- Числові пороги — приклад умов скрипту, а чи не нові межі клієнта. Поле зберігає серверні одиниці та обмеження, описані вище.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Race();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-race-3-спостерігати-зміну-за-одну-секунду--клас-сценарію"></a>
#### 3. Спостерігати зміну за одну секунду – клас сценарію

**Параметри та порядок виконання:**

- Обидва дзвінки без аргументу читають своє поточне значення. UO.Wait(1000) дає паузу в мілісекундах між знімками.
- Порівнюється зміна: расу персонажа. Приклад нічого не змінює у світі і не чекає нескінченно. Події всередині цієї секунди можуть бути пропущені.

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
        var before = UO.Race();
        await Delay(1000);
        var after = UO.Race();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-race-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-race-uorace--uorace"></a>
#### `UO.Race()` — `UO.Race()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-4716b8fce85d4337).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "race": return new InjectionValue(bridge.Race);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-random"></a>

[Українська](UO-Commands-25#entry-api-uo-random) · [Русский](RU-UO-Commands-25#entry-api-uo-random) · [English](EN-UO-Commands-19#entry-api-uo-random) · [Deutsch](DE-UO-Commands-21#entry-api-uo-random) · [Français](FR-UO-Commands-21#entry-api-uo-random) · [Italiano](IT-UO-Commands-21#entry-api-uo-random) · [Español](ES-UO-Commands-21#entry-api-uo-random) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-random) · [日本語](JA-UO-Commands-23#entry-api-uo-random) · [한국어](KO-UO-Commands-21#entry-api-uo-random)

<a name="entry-api-uo-random-uorandom"></a>
## UO.Random

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-random-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Random(object? max);
int UO.Random(object? min, object? max);
```

Повертає випадкове ціле число. Нова форма UO.Random(min, max) вибирає число ВІД min ДО max включно. Колишня форма UO.Random(max) збережена: вона вибирає від 0 до max−1. Результат можна зберегти в змінну та використовувати як затримку, координату, індекс чи умову.

<a name="entry-api-uo-random-параметри"></a>
### Параметри

- `min` - Перший аргумент ТІЛЬКИ двоаргументної форми - включена нижня межа, ціле від −2147483648 до 2147483647. Може бути негативною, нулем чи позитивною. Має бути не більше max. В одноаргументній формі min відсутня, а передане число означає max.
- `max` — У двоаргументній формі — другий аргумент, включена верхня межа int від −2147483648 до 2147483647. У колишній одноаргументній формі — єдиний аргумент, ВИКЛЮЧЕНИЙ верхній кордон, ціле від 0 до 2147483647; Random(0) повертає 0. Негативне max в одноаргументній формі неприпустимо.

<a name="entry-api-uo-random-повернене-значення"></a>
### Повернене значення

int - одне псевдовипадкове ціле число. За двох аргументів min ≤ результат ≤ max; обидві межі можуть випасти. За одного позитивного аргументу 0 ≤ результат < max. Повторення числа, що раніше випало, припустимо: команда не вибирає числа без повторень.

<a name="entry-api-uo-random-поведінка"></a>
### Поведінка

- Підтримуються рівно дві форми: UO.Random(max) та UO.Random(min, max). Виклик без аргументів не зареєстровано. Для діапазону від і до використовуйте два аргументи.
- Random(5, 5) завжди повертає 5. Random(10, 1) повідомляє про помилку діапазону: кордони не переставляються мовчки. Random(-10, -1) коректний, тому що −10 менше −1.
- Обидві межі - цілі int; для десяткових часток можна вибрати цілі одиниці потрібного масштабу, а потім розділити. Наприклад, Random(0, 100) / 100.0 дає дискретні значення від ?0? до ?1? з кроком ?0,01?.
- Повний діапазон Random(-2147483648, 2147483647) допустимо. Реалізація не додає 1 до max у int і тому не переповнюється на верхній межі. Для широких діапазонів використовується відкидання зайвих значень, щоб залишок розподілу не зміщував вибір.
- Виклик обчислює число локально, не відправляє пакети і не робить паузу. Для випадкової паузи передайте результат UO.Wait. Мінімальну необхідну затримку серверу повинен зберігати ваш скрипт.
- Збережіть результат у var, якщо одне й те число потрібно кілька разів. Два окремі дзвінки Random можуть повернути різні значення. Команда не перевіряє, чи допустима обрана клітина для руху або перенесення: це перевіряє відповідна ігрова команда.

<a name="entry-api-uo-random-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-random-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Random(10);
UO.Print("Random: " + Convert.ToString(result));
```

<a name="entry-api-uo-random-1-випадкове-число-від-1-до-6--прямий-скрипт"></a>
#### 1. Випадкове число від 1 до 6 — прямий скрипт

**Параметри та порядок виконання:**

- min отримує lower = 1, max отримує upper = 6. Можливі рівно шість значень: ?1?, ?2?, ?3?, ?4?, ?5? і ?6?.
- roll зберігає одне отримане число. Print виводить саме його; Convert.ToString перетворює int на рядок. Повторний запуск може дати те число.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

<a name="entry-api-uo-random-2-випадкова-пауза-між-350-та-700-мілісекундами---функція-сценарію"></a>
#### 2. Випадкова пауза між 350 та 700 мілісекундами - функція сценарію

**Параметри та порядок виконання:**

- min=350 та max=700 задають включені межі затримки. Результат, наприклад, 350, 512 або 700, записується в delay.
- UO.Wait отримує один аргумент delay у мілісекундах. Пауза відбувається у UO.Wait; Random тільки обчислює число.
- Підберіть нижню межу під дії та вимоги вашого сервера. Випадкова затримка не замінює очікування відповіді сервера, якщо наступній дії потрібна ця відповідь.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

<a name="entry-api-uo-random-3-вибрати-одну-з-трьох-дій-умовою--клас-сценарію"></a>
#### 3. Вибрати одну з трьох дій умовою – клас сценарію

**Параметри та порядок виконання:**

- min=1, max=3: choice дорівнює 1, 2 або 3. Кожній гілці відповідає одне з допустимих чисел.
- Дзвінок Random здійснюється один раз до if. Якщо викликати його наново в кожній умові, це будуть різні вибори.
- Замініть Print потрібними діями вашого скрипта, зберігши перевірки умов, дальності та відповіді сервера для цих дій.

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-random-4-вибрати-місце-для-massmove-всередині-рюкзака---прямий-скрипт"></a>
#### 4. Вибрати місце для MassMove всередині рюкзака - прямий скрипт

**Параметри та порядок виконання:**

- Перший Random: min=50, max=90, результат x. Другий: min=60, max=100, результат y. Це дві незалежні координати всередині контейнера, не екранні координати й не координати карти.
- В MassMove delay = 350 мс, quantity = 10 цілих items, type = 0 визначається першим ручним переносом, destination = backpack, x / y беруться зі змінних, z = 0.
- Після команди перетягніть зразок мишею з вихідного контейнера. Все це включення MassMove використовує одну вибрану позицію. Для випадкової позиції кожного окремого предмета потрібен цикл з окремими MoveItem, а не один виклик MassMove.
- Виберіть діапазон X/Y усередині доступної області вашого рюкзака. Сервер може змінити розміщення предметів.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

<a name="entry-api-uo-random-5-негативне-зміщення-щодо-вихідної-координати--функція-сценарію"></a>
#### 5. Негативне зміщення щодо вихідної координати – функція сценарію

**Параметри та порядок виконання:**

- В обох викликах min=−2 та max=2: можливі −2, −1, 0, 1, 2. GetX/GetY без аргументів читають координати персонажа.
- x/y — лише розрахована клітинка у квадраті навколо персонажа. Цей приклад не починає рух і не викидає предмети.
- Випадкова клітина може виявитися непрохідною або за кордоном картки. Перед ігровою дією використовуйте відповідні перевірки координат та маршруту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

<a name="entry-api-uo-random-6-збережена-сумісність-із-randommax--клас-сценарію"></a>
#### 6. Збережена сумісність із Random(max) — клас сценарію

**Параметри та порядок виконання:**

- У Random(count) є лише max=10: верхня межа виключена, можливі 0..9. Число 10 не випадає.
- У Random(0, count−1) min=0 та max=9 включно: допустимий діапазон той самий, але виклик робить новий незалежний вибір.
- count має бути позитивним для вибору індексу. Особливий сумісний випадок Random(0)=0 не означає, що порожня колекція має елемент з індексом 0.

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

<a name="entry-api-uo-random-7-рівні-межі-та-повний-діапазон-int--прямий-скрипт"></a>
#### 7. Рівні межі та повний діапазон int – прямий скрипт

**Параметри та порядок виконання:**

- min=7 та max=7 дають єдиний результат 7.
- min=−100 та max=−50 дають лише негативні числа, включаючи обидві межі.
- Останній виклик охоплює весь знаковий 32-бітний int. Його результат може бути позитивним, негативним чи нулем.
- Межі передаються від меншої до більшої. Помилковий виклик Random(10, 1) зупиняється з повідомленням min must not exceed max; його не слід використовувати для перевернутого діапазону.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-random-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-random-uorandommax--uorandominteger"></a>
#### `UO.Random(max)` — `UO.Random(Integer)`

**Параметри:** `max` (Integer)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Random`](Runtime-Helpers-A#helper-a767e5ec40eb6013).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Random(int max)

        {

            lock (randomSync) return random.Next(max);

        }
```

<a name="entry-api-uo-random-uorandommin-max--uorandomintegerinteger"></a>
#### `UO.Random(min, max)` — `UO.Random(Integer,Integer)`

**Параметри:** `min` (Integer), `max` (Integer)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Random`](Runtime-Helpers-7#helper-728aeedd59e7f6e1).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Random(int min, int max)

        {

            if (min > max)

                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");

            if (min == max) return min;

            long count = (long)max - min + 1;

            lock (randomSync)

            {

                if (count <= int.MaxValue)

                    return (int)(min + (long)random.Next((int)count));



                // Inclusive Int32.MaxValue and the full signed range must not

                // overflow. Rejection avoids modulo bias; reuse the four bytes.

                const ulong domain = 1UL << 32;

                ulong limit = domain - domain % (ulong)count;

                uint sample;

                do

                {

                    random.NextBytes(randomRangeBytes);

                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);

                } while (sample >= limit);

                return (int)(min + (long)(sample % (ulong)count));

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-readstaticsxy"></a>

[Українська](UO-Commands-25#entry-api-uo-readstaticsxy) · [Русский](RU-UO-Commands-25#entry-api-uo-readstaticsxy) · [English](EN-UO-Commands-19#entry-api-uo-readstaticsxy) · [Deutsch](DE-UO-Commands-21#entry-api-uo-readstaticsxy) · [Français](FR-UO-Commands-21#entry-api-uo-readstaticsxy) · [Italiano](IT-UO-Commands-21#entry-api-uo-readstaticsxy) · [Español](ES-UO-Commands-21#entry-api-uo-readstaticsxy) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-readstaticsxy) · [日本語](JA-UO-Commands-23#entry-api-uo-readstaticsxy) · [한국어](KO-UO-Commands-21#entry-api-uo-readstaticsxy)

<a name="entry-api-uo-readstaticsxy-uoreadstaticsxy"></a>
## UO.ReadStaticsXY

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-readstaticsxy-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ReadStaticsXY(object? x, object? y, object? worldNum);
```

Читає плоскі static запис поточної карти в клітці.

<a name="entry-api-uo-readstaticsxy-параметри"></a>
### Параметри

- `x` - int світові координати клітини.
- `y` - int світові координати клітини.
- `worldNum` - int номер поточної карти. Інша карта не підвантажується та дає порожній масив.

<a name="entry-api-uo-readstaticsxy-повернене-значення"></a>
### Повернене значення

Array int, трійки [graphic, Z, hue, graphic, Z, hue...]. Відсутність картки/незбігу WorldNum — порожній масив.

<a name="entry-api-uo-readstaticsxy-поведінка"></a>
### Поведінка

- Bridge.GetStaticTiles включає Static, Multi та Item з TNext-ланцюжка клітини; Land виключено. Це не Pascal-запис і не масив вкладених триелементних записів.
- Кількість записів = ArrayLength(result)/3. Читаються лише завантажені дані; немає запитів невідомої геометрії серверу.

<a name="entry-api-uo-readstaticsxy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-readstaticsxy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-readstaticsxy-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає плоскі static запис поточної карти в клітці.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

<a name="entry-api-uo-readstaticsxy-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.GetStaticTiles включає Static, Multi та Item з TNext-ланцюжка клітини; Land виключено. Це не Pascal-запис і не масив вкладених триелементних записів.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-readstaticsxy-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Кількість записів = ArrayLength(result)/3. Читаються лише завантажені дані; немає запитів невідомої геометрії серверу.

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
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-readstaticsxy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-readstaticsxy-uoreadstaticsxyx-y-worldnum--uoreadstaticsxyanyanyany"></a>
#### `UO.ReadStaticsXY(x, y, worldNum)` — `UO.ReadStaticsXY(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1da96ec3e607319a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "readstaticsxy":

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-receiveobjectname"></a>

[Українська](UO-Commands-25#entry-api-uo-receiveobjectname) · [Русский](RU-UO-Commands-25#entry-api-uo-receiveobjectname) · [English](EN-UO-Commands-19#entry-api-uo-receiveobjectname) · [Deutsch](DE-UO-Commands-21#entry-api-uo-receiveobjectname) · [Français](FR-UO-Commands-21#entry-api-uo-receiveobjectname) · [Italiano](IT-UO-Commands-21#entry-api-uo-receiveobjectname) · [Español](ES-UO-Commands-21#entry-api-uo-receiveobjectname) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-receiveobjectname) · [日本語](JA-UO-Commands-23#entry-api-uo-receiveobjectname) · [한국어](KO-UO-Commands-21#entry-api-uo-receiveobjectname)

<a name="entry-api-uo-receiveobjectname-uoreceiveobjectname"></a>
## UO.ReceiveObjectName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-receiveobjectname-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ReceiveObjectName(object? id);
void UO.ReceiveObjectName(object? id, object? timeout);
```

Запитує ім'я single-click запитом.

<a name="entry-api-uo-receiveobjectname-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `timeout` - Необов'язковий int, мілісекунди; за замовчуванням 0. Негативне значення не додає очікування.

<a name="entry-api-uo-receiveobjectname-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-receiveobjectname-поведінка"></a>
### Поведінка

- Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.
- Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо; Закінчення очікування може означати timeout.

<a name="entry-api-uo-receiveobjectname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-receiveobjectname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ReceiveObjectName");
UO.ReceiveObjectName("lasttarget");
```

<a name="entry-api-uo-receiveobjectname-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує ім'я single-click запитом.

```csharp
UO.ReceiveObjectName("lasttarget");
```

<a name="entry-api-uo-receiveobjectname-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.ReceiveObjectName викликає Click(id), потім чекає до max(0,timeout), поки GetName(id) порожньо; паузи не більше 25 ms. Вже відоме ім'я завершує очікування одразу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.ReceiveObjectName("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-receiveobjectname-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Без timeout виконується лише Click. Ім'я, що повертається, немає: прочитайте GetName окремо; Закінчення очікування може означати timeout.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReceiveObjectName(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-receiveobjectname-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-receiveobjectname-uoreceiveobjectnameid--uoreceiveobjectnameany"></a>
#### `UO.ReceiveObjectName(id)` — `UO.ReceiveObjectName(Any)`

**Параметри:** `id` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](Runtime-Helpers-C#helper-cd2f61ecfb215ff7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id) => bridge.ReceiveObjectName(GetObject(id), 0);
```

<a name="entry-api-uo-receiveobjectname-uoreceiveobjectnameid-timeout--uoreceiveobjectnameanyany"></a>
#### `UO.ReceiveObjectName(id, timeout)` — `UO.ReceiveObjectName(Any,Any)`

**Параметри:** `id` (Any), `timeout` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`](Runtime-Helpers-1#helper-13660913ea1708f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id, InjectionValue timeout) => bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removeearrings"></a>

[Українська](UO-Commands-25#entry-api-uo-removeearrings) · [Русский](RU-UO-Commands-25#entry-api-uo-removeearrings) · [English](EN-UO-Commands-20#entry-api-uo-removeearrings) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removeearrings) · [Français](FR-UO-Commands-21#entry-api-uo-removeearrings) · [Italiano](IT-UO-Commands-21#entry-api-uo-removeearrings) · [Español](ES-UO-Commands-21#entry-api-uo-removeearrings) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removeearrings) · [日本語](JA-UO-Commands-23#entry-api-uo-removeearrings) · [한국어](KO-UO-Commands-21#entry-api-uo-removeearrings)

<a name="entry-api-uo-removeearrings-uoremoveearrings"></a>
## UO.RemoveEarrings

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-removeearrings-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RemoveEarrings();
```

Вимагає зняття предмета із шару Ear.

<a name="entry-api-uo-removeearrings-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-removeearrings-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-removeearrings-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає Unequip("Ear"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

<a name="entry-api-uo-removeearrings-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-removeearrings-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RemoveEarrings");
UO.RemoveEarrings();
```

<a name="entry-api-uo-removeearrings-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Вимагає зняття предмета із шару Ear.

```csharp
UO.RemoveEarrings();
```

<a name="entry-api-uo-removeearrings-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає Unequip("Ear"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

<a name="entry-api-uo-removeearrings-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removeearrings-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-removeearrings-uoremoveearrings--uoremoveearrings"></a>
#### `UO.RemoveEarrings()` — `UO.RemoveEarrings()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-3#helper-3f06b7493510c8ef).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ear")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removeearrings": Unequip("Ear"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removefigure"></a>

[Українська](UO-Commands-25#entry-api-uo-removefigure) · [Русский](RU-UO-Commands-25#entry-api-uo-removefigure) · [English](EN-UO-Commands-20#entry-api-uo-removefigure) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removefigure) · [Français](FR-UO-Commands-21#entry-api-uo-removefigure) · [Italiano](IT-UO-Commands-21#entry-api-uo-removefigure) · [Español](ES-UO-Commands-21#entry-api-uo-removefigure) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removefigure) · [日本語](JA-UO-Commands-23#entry-api-uo-removefigure) · [한국어](KO-UO-Commands-21#entry-api-uo-removefigure)

<a name="entry-api-uo-removefigure-uoremovefigure"></a>
## UO.RemoveFigure

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-removefigure-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.RemoveFigure(object? figureID);
```

Видаляє локальну фігуру карти за її ID.

<a name="entry-api-uo-removefigure-параметри"></a>
### Параметри

- `figureID` — int ID, повернутий AddFigure. Це не serial предмета та не ID gump.

<a name="entry-api-uo-removefigure-повернене-значення"></a>
### Повернене значення

int — результат bridge.RemoveMapFigure: 1/0 за наявності віддаленої фігури. Runtime-запис видаляється незалежно від результату bridge.

<a name="entry-api-uo-removefigure-поведінка"></a>
### Поведінка

- Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.
- Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не змінюються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-removefigure-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-removefigure-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="entry-api-uo-removefigure-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Видаляє локальну фігуру карти за її ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="entry-api-uo-removefigure-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Спочатку викликає bridge.RemoveMapFigure, потім state.MapFigures.Remove(id), потім повертає bridge-результат. Невідомий ID не створює фігури і не викликає серверної дії.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removefigure-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Локальна фігура карти не є предметом світу. Інші фігури та серверна геометрія не змінюються.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removefigure-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-removefigure-uoremovefigurefigureid--uoremovefigureany"></a>
#### `UO.RemoveFigure(figureID)` — `UO.RemoveFigure(Any)`

**Параметри:** `figureID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-375a2e2749cb27c5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removefromparty"></a>

[Українська](UO-Commands-25#entry-api-uo-removefromparty) · [Русский](RU-UO-Commands-25#entry-api-uo-removefromparty) · [English](EN-UO-Commands-20#entry-api-uo-removefromparty) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removefromparty) · [Français](FR-UO-Commands-21#entry-api-uo-removefromparty) · [Italiano](IT-UO-Commands-21#entry-api-uo-removefromparty) · [Español](ES-UO-Commands-21#entry-api-uo-removefromparty) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removefromparty) · [日本語](JA-UO-Commands-23#entry-api-uo-removefromparty) · [한국어](KO-UO-Commands-21#entry-api-uo-removefromparty)

<a name="entry-api-uo-removefromparty-uoremovefromparty"></a>
## UO.RemoveFromParty

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-removefromparty-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RemoveFromParty(object? objID);
```

Запитує видалення учасника групи по serial.

<a name="entry-api-uo-removefromparty-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="entry-api-uo-removefromparty-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-removefromparty-поведінка"></a>
### Поведінка

- PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-removefromparty-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-removefromparty-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RemoveFromParty");
UO.RemoveFromParty(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-removefromparty-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує видалення учасника групи по serial.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RemoveFromParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removefromparty-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RemoveFromParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removefromparty-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RemoveFromParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removefromparty-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-removefromparty-uoremovefrompartyobjid--uoremovefrompartyany"></a>
#### `UO.RemoveFromParty(objID)` — `UO.RemoveFromParty(Any)`

**Параметри:** `objID` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-5135f5c72290f1f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`](Runtime-Helpers-5#helper-567c42d9e71b0547): `bridge.PartyRemove(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removefromparty": bridge.PartyRemove(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removehat"></a>

[Українська](UO-Commands-25#entry-api-uo-removehat) · [Русский](RU-UO-Commands-25#entry-api-uo-removehat) · [English](EN-UO-Commands-20#entry-api-uo-removehat) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removehat) · [Français](FR-UO-Commands-21#entry-api-uo-removehat) · [Italiano](IT-UO-Commands-21#entry-api-uo-removehat) · [Español](ES-UO-Commands-21#entry-api-uo-removehat) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removehat) · [日本語](JA-UO-Commands-23#entry-api-uo-removehat) · [한국어](KO-UO-Commands-22#entry-api-uo-removehat)

<a name="entry-api-uo-removehat-uoremovehat"></a>
## UO.RemoveHat

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-removehat-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RemoveHat();
```

Запитує зняття предмета із шару Hat.

<a name="entry-api-uo-removehat-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-removehat-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-removehat-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

<a name="entry-api-uo-removehat-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-removehat-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RemoveHat");
UO.RemoveHat();
```

<a name="entry-api-uo-removehat-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує зняття предмета із шару Hat.

```csharp
UO.RemoveHat();
```

<a name="entry-api-uo-removehat-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає Unequip("Hat"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Hat"));
    UO.RemoveHat();
    return null;
}
```

<a name="entry-api-uo-removehat-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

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
        UO.RemoveHat();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Hat"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removehat-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-removehat-uoremovehat--uoremovehat"></a>
#### `UO.RemoveHat()` — `UO.RemoveHat()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0bcf51482e4989b8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Hat")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removehat": Unequip("Hat"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removeneckless"></a>

[Українська](UO-Commands-25#entry-api-uo-removeneckless) · [Русский](RU-UO-Commands-25#entry-api-uo-removeneckless) · [English](EN-UO-Commands-20#entry-api-uo-removeneckless) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removeneckless) · [Français](FR-UO-Commands-21#entry-api-uo-removeneckless) · [Italiano](IT-UO-Commands-21#entry-api-uo-removeneckless) · [Español](ES-UO-Commands-21#entry-api-uo-removeneckless) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removeneckless) · [日本語](JA-UO-Commands-23#entry-api-uo-removeneckless) · [한국어](KO-UO-Commands-22#entry-api-uo-removeneckless)

<a name="entry-api-uo-removeneckless-uoremoveneckless"></a>
## UO.RemoveNeckless

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-removeneckless-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RemoveNeckless();
```

Вимагає зняття предмета з шару Neck.

<a name="entry-api-uo-removeneckless-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-removeneckless-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-removeneckless-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає Unequip("Neck"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

<a name="entry-api-uo-removeneckless-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-removeneckless-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RemoveNeckless");
UO.RemoveNeckless();
```

<a name="entry-api-uo-removeneckless-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Вимагає зняття предмета з шару Neck.

```csharp
UO.RemoveNeckless();
```

<a name="entry-api-uo-removeneckless-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає Unequip("Neck"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

<a name="entry-api-uo-removeneckless-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removeneckless-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-removeneckless-uoremoveneckless--uoremoveneckless"></a>
#### `UO.RemoveNeckless()` — `UO.RemoveNeckless()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-8#helper-84049abe4c67622d).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Neck")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removeneckless": Unequip("Neck"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removering"></a>

[Українська](UO-Commands-25#entry-api-uo-removering) · [Русский](RU-UO-Commands-25#entry-api-uo-removering) · [English](EN-UO-Commands-20#entry-api-uo-removering) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removering) · [Français](FR-UO-Commands-21#entry-api-uo-removering) · [Italiano](IT-UO-Commands-21#entry-api-uo-removering) · [Español](ES-UO-Commands-21#entry-api-uo-removering) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removering) · [日本語](JA-UO-Commands-23#entry-api-uo-removering) · [한국어](KO-UO-Commands-22#entry-api-uo-removering)

<a name="entry-api-uo-removering-uoremovering"></a>
## UO.RemoveRing

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-removering-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RemoveRing();
```

Запитує зняття предмета із шару Ring.

<a name="entry-api-uo-removering-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-removering-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-removering-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає Unequip("Ring"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.
- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

<a name="entry-api-uo-removering-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-removering-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RemoveRing");
UO.RemoveRing();
```

<a name="entry-api-uo-removering-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує зняття предмета із шару Ring.

```csharp
UO.RemoveRing();
```

<a name="entry-api-uo-removering-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає Unequip("Ring"). ConvertLayer вибирає числовий шар, bridge.Unequip запитує перенесення в рюкзак.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
    return null;
}
```

<a name="entry-api-uo-removering-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Результат внутрішнього Unequip (1/0) у legacy-команди відкидається; викликайте окремим рядком. За відсутності речі/рюкзака запит може виконуватися. Перевірка ObjAtLayer після дзвінка читає лише локальний стан.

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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removering-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-removering-uoremovering--uoremovering"></a>
#### `UO.RemoveRing()` — `UO.RemoveRing()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-7#helper-785a24104a2d26a8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removering": Unequip("Ring"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-removeuserstatic"></a>

[Українська](UO-Commands-25#entry-api-uo-removeuserstatic) · [Русский](RU-UO-Commands-25#entry-api-uo-removeuserstatic) · [English](EN-UO-Commands-20#entry-api-uo-removeuserstatic) · [Deutsch](DE-UO-Commands-21#entry-api-uo-removeuserstatic) · [Français](FR-UO-Commands-22#entry-api-uo-removeuserstatic) · [Italiano](IT-UO-Commands-21#entry-api-uo-removeuserstatic) · [Español](ES-UO-Commands-21#entry-api-uo-removeuserstatic) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-removeuserstatic) · [日本語](JA-UO-Commands-23#entry-api-uo-removeuserstatic) · [한국어](KO-UO-Commands-22#entry-api-uo-removeuserstatic)

<a name="entry-api-uo-removeuserstatic-uoremoveuserstatic"></a>
## UO.RemoveUserStatic

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-removeuserstatic-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.RemoveUserStatic(object? id);
```

Видаляє користувача static-запис по ID.

<a name="entry-api-uo-removeuserstatic-параметри"></a>
### Параметри

- `id` — int ID, повернутий AddUserStatic; немає graphic/type.

<a name="entry-api-uo-removeuserstatic-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" - запис був і видалений, "0" - "ID" був відсутній.

<a name="entry-api-uo-removeuserstatic-поведінка"></a>
### Поведінка

- Спочатку state.UserStatics.Remove; тільки при успішному видаленні викликається bridge. RemoveUserStatic (id). Видалення не відноситься до стандартних статиків файлів картки.
- Локальна користувальницька геометрія видаляється з поточного стану. Серверні предмети та інші ID не змінюються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-removeuserstatic-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-removeuserstatic-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.RemoveUserStatic(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-removeuserstatic-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Видаляє користувача static-запис по ID.

```csharp
UO.Print(UO.RemoveUserStatic(1));
```

<a name="entry-api-uo-removeuserstatic-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Спочатку state.UserStatics.Remove; тільки при успішному видаленні викликається bridge. RemoveUserStatic (id). Видалення не відноситься до стандартних статиків файлів картки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.RemoveUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-removeuserstatic-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Локальна користувальницька геометрія видаляється з поточного стану. Серверні предмети та інші ID не змінюються.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            var id = records[0][0];
            UO.Print(UO.RemoveUserStatic(id));
            UO.Print(UO.UserStaticExists(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-removeuserstatic-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-removeuserstatic-uoremoveuserstaticid--uoremoveuserstaticany"></a>
#### `UO.RemoveUserStatic(id)` — `UO.RemoveUserStatic(Any)`

**Параметри:** `id` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-4fdf839bc9bfac86).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removeuserstatic":

                {

                    int id = Arg(0);

                    bool removed = state.UserStatics.Remove(id);

                    if (removed) bridge.RemoveUserStatic(id);

                    return new InjectionValue(removed ? 1 : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-rename"></a>

[Українська](UO-Commands-25#entry-api-uo-rename) · [Русский](RU-UO-Commands-25#entry-api-uo-rename) · [English](EN-UO-Commands-20#entry-api-uo-rename) · [Deutsch](DE-UO-Commands-21#entry-api-uo-rename) · [Français](FR-UO-Commands-22#entry-api-uo-rename) · [Italiano](IT-UO-Commands-21#entry-api-uo-rename) · [Español](ES-UO-Commands-21#entry-api-uo-rename) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-rename) · [日本語](JA-UO-Commands-23#entry-api-uo-rename) · [한국어](KO-UO-Commands-22#entry-api-uo-rename)

<a name="entry-api-uo-rename-uorename"></a>
## UO.Rename

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-rename-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Rename(object? mobile, object? newName);
```

Запитує зміну імені персонажа/вихованця.

<a name="entry-api-uo-rename-параметри"></a>
### Параметри

- `mobile` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `newName` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-rename-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-rename-поведінка"></a>
### Поведінка

- Порядок – serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.
- Сервер перевіряє право на перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed; запит не гарантує ухвалення імені.

<a name="entry-api-uo-rename-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-rename-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Rename");
UO.Rename(UO.GetSerial("lasttarget"), "Companion");
```

<a name="entry-api-uo-rename-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує зміну імені персонажа/вихованця.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.Rename(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-rename-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Порядок – serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.Rename(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-rename-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Сервер перевіряє право на перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed; запит не гарантує ухвалення імені.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.Rename(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-rename-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-rename-uorenamemobile-newname--uorenameanyany"></a>
#### `UO.Rename(mobile, newName)` — `UO.Rename(Any,Any)`

**Параметри:** `mobile` (Any), `newName` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-1#helper-1387a61308ce822c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-renamemobile"></a>

[Українська](UO-Commands-25#entry-api-uo-renamemobile) · [Русский](RU-UO-Commands-26#entry-api-uo-renamemobile) · [English](EN-UO-Commands-20#entry-api-uo-renamemobile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-renamemobile) · [Français](FR-UO-Commands-22#entry-api-uo-renamemobile) · [Italiano](IT-UO-Commands-21#entry-api-uo-renamemobile) · [Español](ES-UO-Commands-21#entry-api-uo-renamemobile) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-renamemobile) · [日本語](JA-UO-Commands-23#entry-api-uo-renamemobile) · [한국어](KO-UO-Commands-22#entry-api-uo-renamemobile)

<a name="entry-api-uo-renamemobile-uorenamemobile"></a>
## UO.RenameMobile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-renamemobile-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RenameMobile(object? mobID, object? newName);
```

Запитує зміну імені персонажа/вихованця.

<a name="entry-api-uo-renamemobile-параметри"></a>
### Параметри

- `mobID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `newName` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-renamemobile-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-renamemobile-поведінка"></a>
### Поведінка

- Порядок – serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.
- Сервер перевіряє право на перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed; запит не гарантує ухвалення імені.

<a name="entry-api-uo-renamemobile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-renamemobile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RenameMobile");
UO.RenameMobile(UO.GetSerial("lasttarget"), "Companion");
```

<a name="entry-api-uo-renamemobile-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує зміну імені персонажа/вихованця.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.RenameMobile(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-renamemobile-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Порядок – serial, потім нове ім'я. Bridge.RenameMobile викликає GameActions.Rename(serial, name). API не перевіряє CanChangeName і не змінює локальне Name сам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.RenameMobile(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-renamemobile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Сервер перевіряє право на перейменування. Для вихованця спочатку перевірте MobileCanBeRenamed; запит не гарантує ухвалення імені.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.RenameMobile(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-renamemobile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-renamemobile-uorenamemobilemobid-newname--uorenamemobileanyany"></a>
#### `UO.RenameMobile(mobID, newName)` — `UO.RenameMobile(Any,Any)`

**Параметри:** `mobID` (Any), `newName` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-06692ce79f3865ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-reqprofile"></a>

[Українська](UO-Commands-25#entry-api-uo-reqprofile) · [Русский](RU-UO-Commands-26#entry-api-uo-reqprofile) · [English](EN-UO-Commands-20#entry-api-uo-reqprofile) · [Deutsch](DE-UO-Commands-21#entry-api-uo-reqprofile) · [Français](FR-UO-Commands-22#entry-api-uo-reqprofile) · [Italiano](IT-UO-Commands-21#entry-api-uo-reqprofile) · [Español](ES-UO-Commands-21#entry-api-uo-reqprofile) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-reqprofile) · [日本語](JA-UO-Commands-23#entry-api-uo-reqprofile) · [한국어](KO-UO-Commands-22#entry-api-uo-reqprofile)

<a name="entry-api-uo-reqprofile-uoreqprofile"></a>
## UO.ReqProfile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-reqprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

Друкує відомий profile-текст персонажа.

<a name="entry-api-uo-reqprofile-параметри"></a>
### Параметри

- `mobile` - Необов'язковий serial/аліас. Без аргументу - "lasttarget". Це не локальний профіль налаштувань ClassicUO.

<a name="entry-api-uo-reqprofile-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-reqprofile-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.
- Для значення string використовуйте UO.GetProfile. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.

<a name="entry-api-uo-reqprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-reqprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="entry-api-uo-reqprofile-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Друкує відомий profile-текст персонажа.

```csharp
UO.ReqProfile();
```

<a name="entry-api-uo-reqprofile-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає GetProfile, потім SystemMessage. Bridge.GetProfile відправляє RequestProfile, потім до 3 секунд перевіряє CharacterPanels.Profile.CurrentText з паузами 25 ms. Вже наявний текст може повернутися відразу; при timeout виводить повідомлення та дає порожній рядок. Ця команда друкує текст, але не повертає його.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="entry-api-uo-reqprofile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Для значення string використовуйте UO.GetProfile. Наявність тексту не є доказом успішного перейменування чи статусу персонажа.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-reqprofile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="entry-api-uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**Параметри:** `mobile` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0e597eef8a2f6657).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-reqvirtuesgump"></a>

[Українська](UO-Commands-25#entry-api-uo-reqvirtuesgump) · [Русский](RU-UO-Commands-26#entry-api-uo-reqvirtuesgump) · [English](EN-UO-Commands-20#entry-api-uo-reqvirtuesgump) · [Deutsch](DE-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [Français](FR-UO-Commands-22#entry-api-uo-reqvirtuesgump) · [Italiano](IT-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [Español](ES-UO-Commands-21#entry-api-uo-reqvirtuesgump) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-reqvirtuesgump) · [日本語](JA-UO-Commands-23#entry-api-uo-reqvirtuesgump) · [한국어](KO-UO-Commands-22#entry-api-uo-reqvirtuesgump)

<a name="entry-api-uo-reqvirtuesgump-uoreqvirtuesgump"></a>
## UO.ReqVirtuesGump

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-reqvirtuesgump-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ReqVirtuesGump();
```

Запрошує вікно чеснот персонажа.

<a name="entry-api-uo-reqvirtuesgump-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-reqvirtuesgump-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-reqvirtuesgump-поведінка"></a>
### Поведінка

- RequestVirtuesGump за наявності Player викликає ReplyGump з gumpID=0x1CD, button=1 та serial персонажа. Без Player запиту немає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-reqvirtuesgump-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-reqvirtuesgump-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ReqVirtuesGump");
UO.ReqVirtuesGump();
```

<a name="entry-api-uo-reqvirtuesgump-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запрошує вікно чеснот персонажа.

```csharp
UO.ReqVirtuesGump();
```

<a name="entry-api-uo-reqvirtuesgump-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- RequestVirtuesGump за наявності Player викликає ReplyGump з gumpID=0x1CD, button=1 та serial персонажа. Без Player запиту немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-reqvirtuesgump-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-reqvirtuesgump-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-reqvirtuesgump-uoreqvirtuesgump--uoreqvirtuesgump"></a>
#### `UO.ReqVirtuesGump()` — `UO.ReqVirtuesGump()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a6d8fc3e1551d9d6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`](Runtime-Helpers-6#helper-6289b0b09ce205e6): `bridge.RequestVirtuesGump()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "reqvirtuesgump": bridge.RequestVirtuesGump(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-requestcontextmenu"></a>

[Українська](UO-Commands-25#entry-api-uo-requestcontextmenu) · [Русский](RU-UO-Commands-26#entry-api-uo-requestcontextmenu) · [English](EN-UO-Commands-20#entry-api-uo-requestcontextmenu) · [Deutsch](DE-UO-Commands-21#entry-api-uo-requestcontextmenu) · [Français](FR-UO-Commands-22#entry-api-uo-requestcontextmenu) · [Italiano](IT-UO-Commands-21#entry-api-uo-requestcontextmenu) · [Español](ES-UO-Commands-21#entry-api-uo-requestcontextmenu) · [繁體中文](ZH-TW-UO-Commands-19#entry-api-uo-requestcontextmenu) · [日本語](JA-UO-Commands-23#entry-api-uo-requestcontextmenu) · [한국어](KO-UO-Commands-22#entry-api-uo-requestcontextmenu)

<a name="entry-api-uo-requestcontextmenu-uorequestcontextmenu"></a>
## UO.RequestContextMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-requestcontextmenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RequestContextMenu(object? objID);
```

Вимагає контекстне меню об'єкта.

<a name="entry-api-uo-requestcontextmenu-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="entry-api-uo-requestcontextmenu-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-requestcontextmenu-поведінка"></a>
### Поведінка

- Явний запит зі скрипта не потребує Shift і не залежить від GUI HoldShiftForContext. Відповідь читається окремо через GetContextMenu; рядок меню не вибирається. Звичайний клік у GUI зберігає свою перевірку Shift.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-requestcontextmenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-requestcontextmenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RequestContextMenu");
UO.RequestContextMenu(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-requestcontextmenu-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Вимагає контекстне меню об'єкта.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestContextMenu(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requestcontextmenu-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Явний запит зі скрипта не потребує Shift і не залежить від GUI HoldShiftForContext. Відповідь читається окремо через GetContextMenu; рядок меню не вибирається. Звичайний клік у GUI зберігає свою перевірку Shift.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestContextMenu(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-requestcontextmenu-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestContextMenu(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-requestcontextmenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-requestcontextmenu-uorequestcontextmenuobjid--uorequestcontextmenuany"></a>
#### `UO.RequestContextMenu(objID)` — `UO.RequestContextMenu(Any)`

**Параметри:** `objID` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-64030c7faa9d8334).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](Runtime-Helpers-D#helper-d8aa8bddee0bd98d): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


