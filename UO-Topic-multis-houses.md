[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Будинки та складені об’єкти

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Будинки та інші складені об’єкти світу (multi): їхні частини, розташування й перевірка об’єкта в заданій точці.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Список складених об’єктів | [UO.GetMultis](UO-Topic-multis-houses#uogetmultis-1) |
| Частини складеного об’єкта | [UO.GetMultiAllParts](UO-Topic-multis-houses#uogetmultiallparts-1) |
| Частини об’єкта в точці | [UO.GetMultiPartsAtPosition](UO-Topic-multis-houses#uogetmultipartsatposition) |
| Перевірка будинку | [UO.IsHouse](UO-Topic-multis-houses#uoishouse) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Складені об’єкти та будинки

[UO.GetMultis](UO-Topic-multis-houses#uogetmultis-1) · [UO.GetMultiAllParts](UO-Topic-multis-houses#uogetmultiallparts-1) · [UO.GetMultiPartsAtPosition](UO-Topic-multis-houses#uogetmultipartsatposition) · [UO.IsHouse](UO-Topic-multis-houses#uoishouse)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.GetMultis

[Параметри, результат та всі сценарії](UO-Topic-multis-houses#uogetmultis-1)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Параметри, результат та всі сценарії](UO-Topic-multis-houses#uogetmultiallparts-1)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Повний опис команд

---

<a name="uo-getmultiallparts"></a>
## UO.GetMultiAllParts

[Українська](UO-Topic-multis-houses#uogetmultiallparts-1) · [Русский](RU-UO-Topic-multis-houses#uogetmultiallparts-1) · [English](EN-UO-Topic-multis-houses#uogetmultiallparts-1) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultiallparts-1) · [Français](FR-UO-Topic-multis-houses#uogetmultiallparts-1) · [Italiano](IT-UO-Topic-multis-houses#uogetmultiallparts-1) · [Español](ES-UO-Topic-multis-houses#uogetmultiallparts-1) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultiallparts-1) · [日本語](JA-UO-Topic-multis-houses#uogetmultiallparts-1) · [한국어](KO-UO-Topic-multis-houses#uogetmultiallparts-1)

<a name="uo-getmultiallparts-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMultiAllParts(object? multiID);
```

Читає запис компонент одного будинку.

<a name="uo-getmultiallparts-параметри"></a>
### Параметри

- `multiID` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type. Має бути ID завантаженого будинку в HouseManager.

<a name="uo-getmultiallparts-повернене-значення"></a>
### Повернене значення

Array<Array<int>>. Кожен рядок містить 9 полів: [0] graphic/type компоненти, [1] hue, [2] світовий X, [3] світовий Y, [4] світовий Z, [5] multiOffsetX - Зміщення X від multi, [6] multiOffsetY - Зміщення Y, [7] multiOffsetZ - Зміщення Z, [8] multiSerial — serial вдома. Немає компонентів - порожній Array. Graphic не є ID; в окремих статичних компонентів тут немає власного serial.

<a name="uo-getmultiallparts-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Повертаються відомі, не видалені компоненти HouseManager. Окрема статика карти та land до цього списку не входять. Рядки є знімком; фіксований порядок або сортування за Z не обіцяються.

<a name="uo-getmultiallparts-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getmultiallparts-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
var multis = (object?[])UO.GetMultis();
if (multis.Length > 0) {
    var parts = (object?[])UO.GetMultiAllParts(multis[0]);
    UO.Print("Parts: " + parts.Length);
}
```

<a name="uo-getmultiallparts-1-порахувати-компоненти--прямий-скрипт"></a>
#### 1. Порахувати компоненти – прямий скрипт

**Параметри та порядок виконання:**

- Спочатку вибирається завантажений будинок.
- Довжина - число компонентів, не їх висота і не число будинків.

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultiallparts-2-прочитати-graphic-та-положення-першої-компоненти--функція-сценарію"></a>
#### 2. Прочитати graphic та положення першої компоненти – функція сценарію

**Параметри та порядок виконання:**

- parts[0] - перший рядок масиву. Її [0] - type, [2]/[3]/[4] - світові X/Y/Z.
- Індекси [5]/[6]/[7] натомість містять відносні зміщення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultiallparts-3-обійти-компоненти-та-вивести-власників--клас-сценарію"></a>
#### 3. Обійти компоненти та вивести власників – клас сценарію

**Параметри та порядок виконання:**

- [8] - serial будинку, [7] - усунення Z компоненти.
- Не передавайте part[0] у команду, що очікує serial вдома: це graphic окремої компоненти.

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultiallparts-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getmultiallparts-uogetmultiallpartsmultiid--uogetmultiallpartsany"></a>
#### `UO.GetMultiAllParts(multiID)` — `UO.GetMultiAllParts(Any)`

**Параметри:** `multiID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a77295c6341adaf1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`](Runtime-Helpers-B#helper-b43c0e81f545fcfc): `bridge.GetMultiAllParts(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmultiallparts":

                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmultipartsatposition"></a>
## UO.GetMultiPartsAtPosition

[Українська](UO-Topic-multis-houses#uogetmultipartsatposition) · [Русский](RU-UO-Topic-multis-houses#uogetmultipartsatposition) · [English](EN-UO-Topic-multis-houses#uogetmultipartsatposition) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultipartsatposition) · [Français](FR-UO-Topic-multis-houses#uogetmultipartsatposition) · [Italiano](IT-UO-Topic-multis-houses#uogetmultipartsatposition) · [Español](ES-UO-Topic-multis-houses#uogetmultipartsatposition) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultipartsatposition) · [日本語](JA-UO-Topic-multis-houses#uogetmultipartsatposition) · [한국어](KO-UO-Topic-multis-houses#uogetmultipartsatposition)

<a name="uo-getmultipartsatposition-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMultiPartsAtPosition(object? x, object? y);
```

Читає компоненти будинків у зазначеній світовій клітині.

<a name="uo-getmultipartsatposition-параметри"></a>
### Параметри

- `x` — Світова координата X клітинки поточної карти, не зміщення всередині будинку.
- `y` - Світова координата Y клітини. Повертаються компоненти всіх завантажених будинків у цій клітині, всіх висотах Z.

<a name="uo-getmultipartsatposition-повернене-значення"></a>
### Повернене значення

Array<Array<int>>. Кожен рядок містить 9 полів: [0] graphic/type компоненти, [1] hue, [2] світовий X, [3] світовий Y, [4] світовий Z, [5] multiOffsetX - Зміщення X від multi, [6] multiOffsetY - Зміщення Y, [7] multiOffsetZ - Зміщення Z, [8] multiSerial — serial вдома. Немає компонентів - порожній Array. Graphic не є ID; в окремих статичних компонентів тут немає власного serial.

<a name="uo-getmultipartsatposition-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Повертаються відомі, не видалені компоненти HouseManager. Окрема статика карти та land до цього списку не входять. Рядки є знімком; фіксований порядок або сортування за Z не обіцяються.

<a name="uo-getmultipartsatposition-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getmultipartsatposition-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmultipartsatposition-1-порахувати-компоненти--прямий-скрипт"></a>
#### 1. Порахувати компоненти – прямий скрипт

**Параметри та порядок виконання:**

- X/Y - поточна позиція персонажа.
- Довжина - число компонентів, не їх висота і не число будинків.

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmultipartsatposition-2-прочитати-graphic-та-положення-першої-компоненти--функція-сценарію"></a>
#### 2. Прочитати graphic та положення першої компоненти – функція сценарію

**Параметри та порядок виконання:**

- parts[0] - перший рядок масиву. Її [0] - type, [2]/[3]/[4] - світові X/Y/Z.
- Індекси [5]/[6]/[7] натомість містять відносні зміщення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultipartsatposition-3-обійти-компоненти-та-вивести-власників--клас-сценарію"></a>
#### 3. Обійти компоненти та вивести власників – клас сценарію

**Параметри та порядок виконання:**

- [8] - serial будинку, [7] - усунення Z компоненти.
- Не передавайте part[0] у команду, що очікує serial вдома: це graphic окремої компоненти.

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultipartsatposition-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getmultipartsatposition-uogetmultipartsatpositionx-y--uogetmultipartsatpositionanyany"></a>
#### `UO.GetMultiPartsAtPosition(x, y)` — `UO.GetMultiPartsAtPosition(Any,Any)`

**Параметри:** `x` (Any), `y` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a5a455f20bc891e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`](Runtime-Helpers-D#helper-db7518b811eda830): `bridge.GetMultiPartsAtPosition(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmultipartsatposition":

                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmultis"></a>
## UO.GetMultis

[Українська](UO-Topic-multis-houses#uogetmultis-1) · [Русский](RU-UO-Topic-multis-houses#uogetmultis-1) · [English](EN-UO-Topic-multis-houses#uogetmultis-1) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultis-1) · [Français](FR-UO-Topic-multis-houses#uogetmultis-1) · [Italiano](IT-UO-Topic-multis-houses#uogetmultis-1) · [Español](ES-UO-Topic-multis-houses#uogetmultis-1) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultis-1) · [日本語](JA-UO-Topic-multis-houses#uogetmultis-1) · [한국어](KO-UO-Topic-multis-houses#uogetmultis-1)

<a name="uo-getmultis-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetMultis();
```

Список завантажених об'єктів, розпізнаних клієнтом як дома/multi.

<a name="uo-getmultis-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getmultis-повернене-значення"></a>
### Повернене значення

Array<int> — serial предметів світу, для яких IsHouse повертає 1. Порожній Array, якщо таких об'єктів немає. Це ID будинків, не список компонентів графіки, не координати і не список всіх будинків сервера.

<a name="uo-getmultis-поведінка"></a>
### Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Дані читаються із завантажених предметів світу. Для компонентів одного будинку використовуйте GetMultiAllParts(serial).

<a name="uo-getmultis-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getmultis-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetMultis();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmultis-1-отримати-розмір-списку--прямий-скрипт"></a>
#### 1. Отримати розмір списку – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає; вибираються завантажені предмети будинків/multi.
- Довжина – число записів/ID. Це не сума Amount у стопках. Порожній список дає 0.

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmultis-2-обійти-всі-знайдені-id--функція-сценарію"></a>
#### 2. Обійти всі знайдені ID — функція сценарію

**Параметри та порядок виконання:**

- Параметрів немає; вибираються завантажені предмети будинків/multi.
- items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за останнім індексом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMultis();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultis-3-перевірити-перший-запис-перед-читанням--клас-сценарію"></a>
#### 3. Перевірити перший запис перед читанням – клас сценарію

**Параметри та порядок виконання:**

- Параметрів немає; вибираються завантажені предмети будинків/multi.
- Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного сортування означає близькість.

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
        var items = UO.GetMultis();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultis-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getmultis-uogetmultis--uogetmultis"></a>
#### `UO.GetMultis()` — `UO.GetMultis()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b365aecac816c8c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmultis":

                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ishouse"></a>
## UO.IsHouse

[Українська](UO-Topic-multis-houses#uoishouse) · [Русский](RU-UO-Topic-multis-houses#uoishouse) · [English](EN-UO-Topic-multis-houses#uoishouse) · [Deutsch](DE-UO-Topic-multis-houses#uoishouse) · [Français](FR-UO-Topic-multis-houses#uoishouse) · [Italiano](IT-UO-Topic-multis-houses#uoishouse) · [Español](ES-UO-Topic-multis-houses#uoishouse) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uoishouse) · [日本語](JA-UO-Topic-multis-houses#uoishouse) · [한국어](KO-UO-Topic-multis-houses#uoishouse)

<a name="uo-ishouse-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.IsHouse(object? objID);
```

Перевіряє ознаку multi у завантаженого об'єкта: будинку, корабля або іншої багатотайлової конструкції.

<a name="uo-ishouse-параметри"></a>
### Параметри

- `objID` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває.

<a name="uo-ishouse-повернене-значення"></a>
### Повернене значення

int 1 - предмет з ознакою IsMulti. int 0 — звичайний предмет, mobile, невідомий чи віддалений об'єкт. Назва не обмежує результат будинками: корабель також може дати 1. Команда не повертає власника будинку, регіону чи площі.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-ishouse-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.

<a name="uo-ishouse-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ishouse-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="uo-ishouse-1-перевірити-вибрану-конструкцію--прямий-скрипт"></a>
#### 1. Перевірити вибрану конструкцію – прямий скрипт

**Параметри та порядок виконання:**

- target повинен містити serial об'єкта multi, а не graphic окремої стіни.
- 1 означає клас multi; це не доказ, що конструкція є саме житловим будинком.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishouse-2-відокремити-multi-від-звичайного-предмета--функція-сценарію"></a>
#### 2. Відокремити multi від звичайного предмета – функція сценарію

**Параметри та порядок виконання:**

- Спочатку перевіряється наявність, потім виключаються mobile.
- Нуль без Exists міг би означати відсутність об'єкта, а чи не звичайний предмет.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishouse-3-не-плутати-становище-персонажа-з-обєктом-будинку--клас-сценарію"></a>
#### 3. Не плутати становище персонажа з об'єктом будинку – клас сценарію

**Параметри та порядок виконання:**

- self - mobile, тому перший результат дорівнює 0 навіть усередині будинку.
- Щоб перевірити конструкцію, передайте її власний serial; команда не шукає будинок навколо персонажа.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ishouse-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-ishouse-uoishouseobjid--uoishouseany"></a>
#### `UO.IsHouse(objID)` — `UO.IsHouse(Any)`

**Параметри:** `objID` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-31ceefd5d2745d00).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
