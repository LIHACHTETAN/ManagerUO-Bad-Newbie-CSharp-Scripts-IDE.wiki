[Українська](UO-Topic-movement-Part-2) · [Русский](RU-UO-Topic-movement-Part-2) · [English](EN-UO-Topic-movement-Part-2) · [Deutsch](DE-UO-Topic-movement-Part-2) · [Français](FR-UO-Topic-movement-Part-2) · [Italiano](IT-UO-Topic-movement-Part-2) · [Español](ES-UO-Topic-movement-Part-2) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2) · [日本語](JA-UO-Topic-movement-Part-2) · [한국어](KO-UO-Topic-movement-Part-2)

# Рух персонажа — 2

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

## Частини довідника

[1](UO-Topic-movement) · [2](UO-Topic-movement-Part-2)

## Повний опис команд

---

<a name="uo-opendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uo-opendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-opendoor) · [English](EN-UO-Topic-movement-Part-2#uo-opendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-opendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-opendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-opendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-opendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-opendoor)

<a name="uo-opendoor-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.OpenDoor();
```

Запитує відчинення дверей перед персонажем.

<a name="uo-opendoor-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-opendoor-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-opendoor-поведінка"></a>
### Поведінка

- OpenDoor викликає GameActions.OpenDoor через Invoke. Serial двері не приймається; пошук та правила відкриття належать GameActions/серверу.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-opendoor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-opendoor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує відчинення дверей перед персонажем.

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- OpenDoor викликає GameActions.OpenDoor через Invoke. Serial двері не приймається; пошук та правила відкриття належать GameActions/серверу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opendoor-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opendoor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-C#helper-c0d3da23d94e3998).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predicteddirection"></a>
## UO.PredictedDirection
[Українська](UO-Topic-movement-Part-2#uo-predicteddirection) · [Русский](RU-UO-Topic-movement-Part-2#uo-predicteddirection) · [English](EN-UO-Topic-movement-Part-2#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predicteddirection) · [Français](FR-UO-Topic-movement-Part-2#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predicteddirection) · [Español](ES-UO-Topic-movement-Part-2#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predicteddirection) · [日本語](JA-UO-Topic-movement-Part-2#uo-predicteddirection) · [한국어](KO-UO-Topic-movement-Part-2#uo-predicteddirection)

<a name="uo-predicteddirection-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedDirection();
```

Читає прогнозовану сторону напряму після вже поставлених у чергу кроків персонажа.

<a name="uo-predicteddirection-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predicteddirection-повернене-значення"></a>
### Повернене значення

int напрямки 0..7, без біта бігу. 0 - північ чи відсутність персонажа.

<a name="uo-predicteddirection-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- Напрямки світу: 0 північ, 1 північний схід, 2 схід, 3 південний схід, 4 південь, 5 південний захід, 6 захід, 7 північний захід. Ізометричний екран. Direction.Mask прибирає прапор бігу; швидкість не повертається.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predicteddirection-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predicteddirection-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predicteddirection-3-повна-функція-порівняння---клас-сценарію"></a>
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
        if (Truth(Truth(PredictionEquals(4)) == true))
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

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predicteddirection-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
#### `UO.PredictedDirection()` — `UO.PredictedDirection()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-770d91d53b0686e0).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement-Part-2#uo-predictedx) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedx) · [English](EN-UO-Topic-movement-Part-2#uo-predictedx) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedx) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedx) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedx) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedx) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedx) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedx)

<a name="uo-predictedx-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedX();
```

Читає прогнозовану координату X після вже поставлених у чергу кроків персонажа.

<a name="uo-predictedx-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedx-повернене-значення"></a>
### Повернене значення

int X у клітинках картки. 0 - допустима координата або відсутність персонажа.

<a name="uo-predictedx-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedx-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedx-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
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

<a name="uo-predictedx-3-повна-функція-порівняння---клас-сценарію"></a>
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
<a name="uo-predictedx-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-predictedx-uopredictedx--uopredictedx"></a>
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

<a name="uo-predictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement-Part-2#uo-predictedy) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedy) · [English](EN-UO-Topic-movement-Part-2#uo-predictedy) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedy) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedy) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedy) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedy) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedy) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedy)

<a name="uo-predictedy-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedY();
```

Читає прогнозовану координату Y після вже поставлених у чергу кроків персонажа.

<a name="uo-predictedy-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedy-повернене-значення"></a>
### Повернене значення

int Y у клітинках картки. 0 - допустима координата або відсутність персонажа.

<a name="uo-predictedy-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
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

<a name="uo-predictedy-3-повна-функція-порівняння---клас-сценарію"></a>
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
<a name="uo-predictedy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-predictedy-uopredictedy--uopredictedy"></a>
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

<a name="uo-predictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement-Part-2#uo-predictedz) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedz) · [English](EN-UO-Topic-movement-Part-2#uo-predictedz) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedz) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedz) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedz) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedz) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedz) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedz)

<a name="uo-predictedz-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedZ();
```

Читає прогнозовану висоту Z після поставлених у чергу кроків персонажа.

<a name="uo-predictedz-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedz-повернене-значення"></a>
### Повернене значення

int Z, знакова висота - 128..127; негативне значення зберігається. 0 - допустима висота або відсутність персонажа.

<a name="uo-predictedz-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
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

<a name="uo-predictedz-3-повна-функція-порівняння---клас-сценарію"></a>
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
<a name="uo-predictedz-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-predictedz-uopredictedz--uopredictedz"></a>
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

<a name="uo-setrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="uo-setrunmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetRunMountTimer(object? value);
```

Задає інтервал кроку бігу верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="uo-setrunmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 100..2000; менші значення, включаючи 0 і негативні, піднімаються до 100, великі зменшуються до 2000.

<a name="uo-setrunmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetRunMountTimer(). Не підтвердження кроку сервером.

<a name="uo-setrunmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу верхи. Стандартне та мінімально дозволене значення - 100 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-setrunmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setrunmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 100 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
#### 2. Тимчасово уповільнити один запит руху – функція сценарію

**Параметри та порядок виконання:**

- Value=200 додає 100 мс до стандартного інтервалу. Зміна діє тільки на бігу верхи. Наприклад, виберіть вільний напрямок.
- UO.Step отримує Direction=2 та Running=true. Код 7 може означати лише поворот; інші коди не є true/false. `finally` відновлює попереднє налаштування при звичайному завершенні або обробці помилки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrunmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
#### 3. Перевірити захист від малого значення - клас сценарію

**Параметри та порядок виконання:**

- Після Value=1 applied дорівнює 100. Приклад не рухає персонажа та відновлює вихідний інтервал.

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrunmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-9c3305da89b5f235).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="uo-setrununmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetRunUnmountTimer(object? value);
```

Задає інтервал кроку бігу пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="uo-setrununmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 200..2000; менші значення, включаючи 0 і негативні, піднімаються до 200, великі зменшуються до 2000.

<a name="uo-setrununmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetRunUnmountTimer(). Не підтвердження кроку сервером.

<a name="uo-setrununmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу пішки. Стандартне та мінімально дозволене значення - 200 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-setrununmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setrununmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 200 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
#### 2. Тимчасово уповільнити один запит руху – функція сценарію

**Параметри та порядок виконання:**

- Value=300 додає 100 мс до стандартного інтервалу. Зміна діє тільки на бігу пішки. Наприклад, виберіть вільний напрямок.
- UO.Step отримує Direction=2 та Running=true. Код 7 може означати лише поворот; інші коди не є true/false. `finally` відновлює попереднє налаштування при звичайному завершенні або обробці помилки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrununmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
#### 3. Перевірити захист від малого значення - клас сценарію

**Параметри та порядок виконання:**

- Після Value=1 applied дорівнює 200. Приклад не рухає персонажа та відновлює вихідний інтервал.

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrununmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f7bbd8d82fe16e41).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

<a name="uo-setwalkmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetWalkMountTimer(object? value);
```

Задає інтервал кроку ходьби верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="uo-setwalkmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 200..2000; менші значення, включаючи 0 і негативні, піднімаються до 200, великі зменшуються до 2000.

<a name="uo-setwalkmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetWalkMountTimer(). Не підтвердження кроку сервером.

<a name="uo-setwalkmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму ходьби верхи. Стандартне та мінімально дозволене значення - 200 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-setwalkmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setwalkmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 200 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
#### 2. Тимчасово уповільнити один запит руху – функція сценарію

**Параметри та порядок виконання:**

- Value=300 додає 100 мс до стандартного інтервалу. Зміна діє лише на ходьби верхи. Наприклад, виберіть вільний напрямок.
- UO.Step отримує Direction=2 та Running=false. Код 7 може означати лише поворот; інші коди не є true/false. `finally` відновлює попереднє налаштування при звичайному завершенні або обробці помилки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
#### 3. Перевірити захист від малого значення - клас сценарію

**Параметри та порядок виконання:**

- Після Value=1 applied дорівнює 200. Приклад не рухає персонажа та відновлює вихідний інтервал.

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
#### `UO.SetWalkMountTimer(value)` — `UO.SetWalkMountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a0626f26deffd451).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

<a name="uo-setwalkunmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetWalkUnmountTimer(object? value);
```

Задає інтервал кроку пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="uo-setwalkunmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 400..2000; менші значення, включаючи 0 і негативні, піднімаються до 400, великі зменшуються до 2000.

<a name="uo-setwalkunmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetWalkUnmountTimer(). Не підтвердження кроку сервером.

<a name="uo-setwalkunmounttimer-поведінка"></a>
### Поведінка

- Налаштування стосується режиму ходьби пішки. Стандартне та мінімально дозволене значення - 400 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-setwalkunmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setwalkunmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 400 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
#### 2. Тимчасово уповільнити один запит руху – функція сценарію

**Параметри та порядок виконання:**

- Value=500 додає 100 мс до стандартного інтервалу. Зміна діє лише на ходьби пішки. Наприклад, виберіть вільний напрямок.
- UO.Step отримує Direction=2 та Running=false. Код 7 може означати лише поворот; інші коди не є true/false. `finally` відновлює попереднє налаштування при звичайному завершенні або обробці помилки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkunmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
#### 3. Перевірити захист від малого значення - клас сценарію

**Параметри та порядок виконання:**

- Після Value=1 applied дорівнює 400. Приклад не рухає персонажа та відновлює вихідний інтервал.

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkunmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
#### `UO.SetWalkUnmountTimer(value)` — `UO.SetWalkUnmountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b560dc2de798ee58).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-step"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="uo-step-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.Step(object? direction, object? running);
```

Запитує одиночний крок/поворот і, якщо був відправлений крок, чекає на підтвердження сервера.

<a name="uo-step-параметри"></a>
### Параметри

- `direction` - Напрямок 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Реалізація застосовує побітове &7; використовуйте 0..7 для ясності.
- `running` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.

<a name="uo-step-повернене-значення"></a>
### Повернене значення

int: 7 - підтверджений крок або виконаний тільки поворот; 5 - сервер відхилив крок; 4 — закінчилося очікування підтвердження (до 10000 мс); 3 - крок заблокований клієнтом; 2 - черга переповнена; 0 — загальна відмова, вимкнення або недостатня витривалість. Це не true/false: наприклад, ненульовий код 5 означає відмову.

<a name="uo-step-поведінка"></a>
### Поведінка

- Одна команда спочатку може повернути персонажа; це не обов'язково переміщення наступної клітини.
- Враховуються moveCheckStamina, moveExitOnDisconnect та moveOpenDoor. Серверна заборона та локальна перешкода різняться.
- Не повторюйте команду в циклі без аналізу результату та UO.Wait: черга руху та швидкість сервера обмежені.
- QueueStep на ігровому потоці перевіряє гравця, з'єднання, напрямок, чергу, темп та локальну прохідність. Перед Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence та Walker; потім повертає Result разом із цим знімком. Step і чекаючий StepControlled перевіряють тільки цю збережену пару, а не загальні поля наступного запиту; заміна гравця/Walker припиняє очікування загальною відмовою. Підтвердження іншої чергової команди не підтверджує цього кроку. Поворот без переміщення залишається окремим випадком.

<a name="uo-step-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-step-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-step-1-крок-на-схід--прямий-скрипт"></a>
#### 1. Крок на схід – прямий скрипт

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

<a name="uo-step-2-відрізнити-поворот-від-переміщення--функція-сценарію"></a>
#### 2. Відрізнити поворот від переміщення – функція сценарію

**Параметри та порядок виконання:**

- Direction = 0 - N. Координати зчитуються до і після виклику.
- Постійна позиція можлива при повороті або відмові, тому результат потрібен окремо.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-step-3-обробити-серверну-відмову-під-час-бігу---клас-сценарію"></a>
#### 3. Обробити серверну відмову під час бігу - клас сценарію

**Параметри та порядок виконання:**

- Direction=4 — S, Running=true.
- Код 5 – відмова сервера. UO.Wait=250 мс задає паузу скрипта і не гарантує, що наступна спроба буде успішною.

<a name="uo-step-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-step-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-step-uostepdirection-running--uostepanyany"></a>
#### `UO.Step(direction, running)` — `UO.Step(Any,Any)`

**Параметри:** `direction` (Any), `running` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-89f6b9c79991faa6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="uo-stepq-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

Запитує один крок через чергу; додаткова форма може чекати на звільнення черги та підтвердження.

<a name="uo-stepq-параметри"></a>
### Параметри

- `direction` - Напрямок 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Реалізація застосовує побітове &7; використовуйте 0..7 для ясності.
- `run` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.
- `timeout` — Необов'язковий термін очікування черги в мс. 0/негативне не чекає звільнення; при waitForAck=true та timeout=0 підтвердження очікується до 10000 мс. При позитивному значенні очікування на підтвердження отримує окремий такий самий термін.
- `queue` — Необов'язковий прапор за промовчанням true. false передає forcePacket при запиті кроку; не скасовує серверні обмеження та не очищає накопичену чергу.
- `waitForAck` - false/відсутність - повернути результат постановки відразу. true — для відправленого кроку чекати на підтвердження/відмову.

<a name="uo-stepq-повернене-значення"></a>
### Повернене значення

int без waitForAck: 0..255 — sequence надісланого запиту, включаючи допустимий 0; 256 - тільки поворот; -2 - перешкода на клієнті; -1 — загальна відмова/повна черга/відключення/витривалість. З waitForAck=true: 7 - підтвердження, 5 - відмова сервера, 4 - тайм-аут; -1/-2/256 зберігають попередній зміст. Число 7 у формі без очікування - sequence, а не підтвердження. Перевіряйте конкретні числові коди; if (result) для int у C# неприпустимо.

<a name="uo-stepq-поведінка"></a>
### Поведінка

- Одна команда спочатку може повернути персонажа; це не обов'язково переміщення наступної клітини.
- Враховуються moveCheckStamina, moveExitOnDisconnect та moveOpenDoor. Серверна заборона та локальна перешкода різняться.
- Не повторюйте команду в циклі без аналізу результату та UO.Wait: черга руху та швидкість сервера обмежені.
- Без очікування команда не підтверджує зміни позиції. LastStepQUsedDoor показує спробу відкриття дверей, не результат кроку.
- QueueStep на ігровому потоці перевіряє гравця, з'єднання, напрямок, чергу, темп та локальну прохідність. Перед Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence та Walker; потім повертає Result разом із цим знімком. Step і чекаючий StepControlled перевіряють тільки цю збережену пару, а не загальні поля наступного запиту; заміна гравця/Walker припиняє очікування загальною відмовою. Підтвердження іншої чергової команди не підтверджує цього кроку. Поворот без переміщення залишається окремим випадком.

<a name="uo-stepq-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-stepq-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="uo-stepq-1-отримати-sequence-без-очікування---прямий-скрипт"></a>
#### 1. Отримати sequence без очікування - прямий скрипт

**Параметри та порядок виконання:**

- direction = 2 - E, run = false. Два аргументи означають звичайну постановку без очікування на підтвердження.
- sequence=0 є допустимим успіхом постановки; sequence=256 означає поворот.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-2-дочекатися-підтвердження--функція-сценарію"></a>
#### 2. Дочекатися підтвердження – функція сценарію

**Параметри та порядок виконання:**

- direction=4 — S, run=true, timeout=1500 мс. queue=true, waitForAck=true.
- Очікування місця та підтвердження може зайняти до двох інтервалів по 1500 мс. 256 вимагає окремого обліку повороту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-3-окремо-обробити-локальну-стіну--клас-сценарію"></a>
#### 3. Окремо обробити локальну стіну – клас сценарію.

**Параметри та порядок виконання:**

- direction=6 - W, run=false; timeout=0 не чекає на чергу; queue=false запитує forcePacket, waitForAck=false.
- ForcePacket не дає права пройти через стіну. При -2 розраховуйте інший маршрут замість повторного відправлення до тієї ж клітки.

<a name="uo-stepq-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stepq-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**Параметри:** `direction` (Any), `run` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5.md#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5.md#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5.md#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5.md#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

<a name="uo-movebetweentwocorners-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? value);
```

Роздільна здатність діагоналі при двох заблокованих бічних клітинах.

<a name="uo-movebetweentwocorners-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. 0 забороняє, ненульове стає 1. Сервер може відкинути такий прохід незалежно від налаштування клієнта.

<a name="uo-movebetweentwocorners-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-movebetweentwocorners-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-movebetweentwocorners-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movebetweentwocorners-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movebetweentwocorners-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="uo-movebetweentwocorners-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=0. 0 забороняє, ненульове стає 1. Сервер може відкинути такий прохід незалежно від налаштування клієнта.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movebetweentwocorners-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
#### `UO.moveBetweenTwoCorners()` — `UO.moveBetweenTwoCorners()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a name="uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
#### `UO.moveBetweenTwoCorners(value)` — `UO.moveBetweenTwoCorners(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movecheckstamina"></a>
## UO.moveCheckStamina

[Українська](UO-Topic-movement-Part-2#uo-movecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

### C#-сигнатури

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? value);
```

### Призначення

мінімальна витривалість для руху цього виконання.

### Параметри

`value` — мінімальна витривалість для руху цього виконання. `0…int.MaxValue`.

### Повернене значення

`dynamic` → CLR `int`: `UO.moveCheckStamina()` / `UO.moveCheckStamina(value)`.

Початкове значення: `0`.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

`InjectionRuntimeState.MoveCheckStamina → Pathfinder / PlayerMobile.Walk`.

У поточному виконанні true встановлює `moveCheckStamina=0`, false — 1. Перевірки персонажів задаються окремим `moveThroughNPC`; явний поріг цієї команди не замінюється IgnoreStamina GUI. Сервер може відхилити рух.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int threshold = Convert.ToInt32(UO.moveCheckStamina());
UO.Print("Local minimum stamina: " + threshold);
```

```csharp
UO.moveCheckStamina(25);
UO.Print("Explicit minimum: " + UO.moveCheckStamina());
UO.IgnoreStaminaCheck(true);
UO.Print("Ignore maps to zero: " + UO.moveCheckStamina());
```

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,moveCheckStamina 0
```

---

<a name="uo-moveexitondisconnect"></a>
## UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

<a name="uo-moveexitondisconnect-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? value);
```

Припинення/відмова при відключеному з'єднанні.

<a name="uo-moveexitondisconnect-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. 0 вимикає, ненульове стає 1. Вимкнення перевірки не дозволяє рухатись на сервері без з'єднання.

<a name="uo-moveexitondisconnect-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveexitondisconnect-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveexitondisconnect-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveexitondisconnect-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=1. 0 вимикає, ненульове стає 1. Вимкнення перевірки не дозволяє рухатись на сервері без з'єднання.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveexitondisconnect-uomoveexitondisconnect--uomoveexitondisconnect"></a>
#### `UO.moveExitOnDisconnect()` — `UO.moveExitOnDisconnect()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-019826e0e763b75a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a name="uo-moveexitondisconnect-uomoveexitondisconnectvalue--uomoveexitondisconnectany"></a>
#### `UO.moveExitOnDisconnect(value)` — `UO.moveExitOnDisconnect(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-019826e0e763b75a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveheuristicmult"></a>
## UO.moveHeuristicMult


<!-- PATHFINDING-INITIAL-SETTINGS -->
### Типові налаштування пошуку шляху

Для нового контексту скрипту `UO.moveHeuristicMult()` дорівнює `120`, а `UO.moveTurnCost()` — `14`. Явне значення, задане скриптом, зберігається для його наступних команд руху. Множник `100` означає звичайну оцінку відстані з діагоналями; більший множник зазвичай прискорює пошук, але не гарантує найкоротшого шляху. Менше значення може суттєво збільшити час розрахунку. Вартість повороту `0` вимикає додатковий штраф за зміну напрямку. Це налаштування пошуку шляху, а не швидкості персонажа чи ліміту `UO.LimitMove`.

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->


[Українська](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

<a name="uo-moveheuristicmult-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? value);
```

Чисельник евристики Pathfinder у відсотках.

<a name="uo-moveheuristicmult-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. Ціле >=0 зберігається; перед пошуком мінімум 1. Значення 100 відповідає звичайній оцінці; >100 може віддати перевагу більш швидкому пошуку без гарантії мінімальної вартості. При Optimized=false використовується 1.

<a name="uo-moveheuristicmult-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveheuristicmult-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveheuristicmult-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveheuristicmult-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveheuristicmult-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveheuristicmult-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=100. Ціле >=0 зберігається; перед пошуком мінімум 1. Значення 100 відповідає звичайній оцінці; >100 може віддати перевагу швидшому пошуку без гарантії мінімальної вартості. Optimized=false використовується 1.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveheuristicmult-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
#### `UO.moveHeuristicMult()` — `UO.moveHeuristicMult()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a name="uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
#### `UO.moveHeuristicMult(value)` — `UO.moveHeuristicMult(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uo-moveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [English](EN-UO-Topic-movement-Part-2#uo-moveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

<a name="uo-moveopendoor-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? value);
```

Спроби відкрити двері під час руху.

<a name="uo-moveopendoor-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. 0 вимикає, ненульове стає 1. Явний openDoors у MoveXYZ замінює цей прапорець на час дзвінка.

<a name="uo-moveopendoor-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveopendoor-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- За замовчуванням 0. При 1 клітини дверей вважаються прохідними під час A*; Спроба відкрити конкретні сусідні двері виконується перед кроком. За відсутності відомого об'єкта дверей використовується запит OpenDoor.
- Цей прапор сам не зачиняє двері. Автоматичне зачинення під час руху цього виконання вмикає `UO.AutoCloseDoors(true)`; затримку задає `UO.AutoCloseDoorDelayMs(...)`. Ці налаштування скрипта незалежні від GUI. Замкнені двері або серверна заборона можуть зірвати маршрут.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveopendoor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveopendoor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveopendoor-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveopendoor-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=1. 0 вимикає, ненульове стає 1. Явний openDoors в MoveXYZ замінює цей прапорець під час дзвінка.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveopendoor-autoclose-example"></a>
### Приклад: відчинення й автоматичне зачинення


<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveopendoor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
#### `UO.moveOpenDoor()` — `UO.moveOpenDoor()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a name="uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
#### `UO.moveOpenDoor(value)` — `UO.moveOpenDoor(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uo-movethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

<a name="uo-movethroughcorner-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? value);
```

Роздільна здатність діагоналі між клітинами при одній заблокованій бічній клітині.

<a name="uo-movethroughcorner-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. 0 забороняє, ненульове стає 1. Якщо обидві бічні клітини заблоковані, застосовується moveBetweenTwoCorners.

<a name="uo-movethroughcorner-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-movethroughcorner-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-movethroughcorner-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movethroughcorner-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughcorner-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughcorner-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=0. 0 забороняє, ненульове стає 1. Якщо обидві бічні клітини заблоковані, застосовується moveBetweenTwoCorners.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughcorner-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-movethroughcorner-uomovethroughcorner--uomovethroughcorner"></a>
#### `UO.moveThroughCorner()` — `UO.moveThroughCorner()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-178059224763d02d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a name="uo-movethroughcorner-uomovethroughcornervalue--uomovethroughcornerany"></a>
#### `UO.moveThroughCorner(value)` — `UO.moveThroughCorner(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-178059224763d02d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uo-movethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

<a name="uo-movethroughnpc-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? value);
```

Дозвіл спроби проходу крізь персонажів.

<a name="uo-movethroughnpc-параметри"></a>
### Параметри

- Числовий поріг витривалості: спроба проходу через персонажа дозволена лише коли поточна Stamina >= поріг. Початкове значення 1000; 0 дозволяє спробу незалежно від витривалості. Сервер може заборонити прохід.

<a name="uo-movethroughnpc-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-movethroughnpc-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Числовий поріг витривалості: спроба проходу через персонажа дозволена лише коли поточна Stamina >= поріг. Початкове значення 1000; 0 дозволяє спробу незалежно від витривалості. Сервер може заборонити прохід.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-movethroughnpc-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movethroughnpc-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughnpc-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughnpc-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=0. Ціле >=0, негативне стає 0; позитивне дозволяє спробу. Явний avoidMobiles визначає зворотне обмеження для окремого дзвінка.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughnpc-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-movethroughnpc-uomovethroughnpc--uomovethroughnpc"></a>
#### `UO.moveThroughNPC()` — `UO.moveThroughNPC()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f9b0c8595e148d08).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a name="uo-movethroughnpc-uomovethroughnpcvalue--uomovethroughnpcany"></a>
#### `UO.moveThroughNPC(value)` — `UO.moveThroughNPC(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f9b0c8595e148d08).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uo-moveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveturncost) · [English](EN-UO-Topic-movement-Part-2#uo-moveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveturncost) · [Français](FR-UO-Topic-movement-Part-2#uo-moveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveturncost) · [Español](ES-UO-Topic-movement-Part-2#uo-moveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveturncost)

<a name="uo-moveturncost-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? value);
```

Додаткова вартість зміни напрямку під час пошуку шляху.

<a name="uo-moveturncost-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. Ціле >=0, негативне стає 0. Це вага маршруту, не мілісекунди: прямий крок коштує 10, діагональний 14, а це добавка за поворот.

<a name="uo-moveturncost-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveturncost-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveturncost-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveturncost-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveturncost-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveturncost-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=14. Ціле >=0, негативне стає 0. Це вага маршруту, не мілісекунди: прямий крок стоїть 10, діагональний 14а це добавка за поворот.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveturncost-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveturncost-uomoveturncost--uomoveturncost"></a>
#### `UO.moveTurnCost()` — `UO.moveTurnCost()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-0e870fcf2f8238aa).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a name="uo-moveturncost-uomoveturncostvalue--uomoveturncostany"></a>
#### `UO.moveTurnCost(value)` — `UO.moveTurnCost(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-0e870fcf2f8238aa).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](API-UO-LimitMove) — Межа дальності руху. Для дальності використовується UO.LimitMove: 2000 за промовчанням, 0 — без межі. Прихованих меж 4096 кроків/вузлів та 10000 вузлів немає. Робота розбита на порції з можливістю Stop. GetPathArray враховує числовий поріг moveThroughNPC і налаштування moveOpenDoor.
