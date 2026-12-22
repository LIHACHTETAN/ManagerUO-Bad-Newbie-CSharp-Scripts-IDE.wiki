# Команди UO 24

<a name="entry-api-uo-numgumpradiobutton"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumpradiobutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpradiobutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpradiobutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumpradiobutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpradiobutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpradiobutton)

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-numgumpradiobutton-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.NumGumpRadiobutton(object? gumpIndex, object? radiobuttonID, object? value);
```

Встановлює стан радіокнопки у серверному гампі за індексом.

<a name="entry-api-uo-numgumpradiobutton-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.
- `radiobuttonID` - int - точний ID елемент з опису гампа. Це порядковий номер елемента; відсутній ID не замінюється індексом.
- `value` — int — 1 увімкнути/вибрати, 0 вимкнути. Також розпізнаються числові ненульові значення, true та checked. Рекомендуються 0 та 1.

<a name="entry-api-uo-numgumpradiobutton-повернене-значення"></a>
### Повернене значення

int (bool) - 1, якщо потрібний елемент знайдено і його підсумкове значення відповідає заданому; 0 при недійсному індексі, відсутності ID/типу елемента або якщо поле не набуло точного значення. Повторная установка уже заданного значения также успешна.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-numgumpradiobutton-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Змінює локальний стан. Поля та зазначені перемикачі відправляються з наступною відповіддю кнопки.
- Вибір радіокнопки знімає вибір сусідньої радіокнопки тієї ж групи; Звичайні прапорці незалежні.

<a name="entry-api-uo-numgumpradiobutton-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-numgumpradiobutton-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpradiobutton-1-встановити-значення-та-перевірити-результат--прямий-скрипт"></a>
#### 1. Встановити значення та перевірити результат – прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна; 33 - точний RadiobuttonID; 1 - нове значення. Замініть 33 ID зі свого гампа.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpradiobutton-2-очистити-значення--функція-сценарію"></a>
#### 2. Очистити значення – функція сценарію

**Параметри та порядок виконання:**

- 0 очищає поле або знімає позначку. Повертається успіх зміни, а чи не нове значення поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumpradiobutton-3-заповнити-перед-відповіддю--клас-сценарію"></a>
#### 3. Заповнити перед відповіддю – клас сценарію

**Параметри та порядок виконання:**

- 100 - приклад серверного ButtonID підтвердження; його потрібно замінити ID вашого вікна. 0 в SendGumpSelect(0,100) - індекс вікна.
- Відповідь може закрити гамп та змінити індекси. sent означає локальне надсилання, не підтверджений сервером результат операції.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpradiobutton-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-numgumpradiobutton-uonumgumpradiobuttongumpindex-radiobuttonid-value--uonumgumpradiobuttonanyanyany"></a>
#### `UO.NumGumpRadiobutton(gumpIndex, radiobuttonID, value)` — `UO.NumGumpRadiobutton(Any,Any,Any)`

**Параметри:** `gumpIndex` (Any), `radiobuttonID` (Any), `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f7b8d2ff632f4086).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumptextentry"></a>

[Українська](UO-Commands-24#entry-api-uo-numgumptextentry) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumptextentry) · [English](EN-UO-Commands-18#entry-api-uo-numgumptextentry) · [Deutsch](DE-UO-Commands-20#entry-api-uo-numgumptextentry) · [Français](FR-UO-Commands-20#entry-api-uo-numgumptextentry) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumptextentry) · [Español](ES-UO-Commands-19#entry-api-uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-numgumptextentry) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumptextentry) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumptextentry)

<a name="entry-api-uo-numgumptextentry-uonumgumptextentry"></a>
## UO.NumGumpTextEntry

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-numgumptextentry-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.NumGumpTextEntry(object? gumpIndex, object? textEntryID, object? value);
```

Встановлює текст поля введення в гампі сервера за індексом.

<a name="entry-api-uo-numgumptextentry-параметри"></a>
### Параметри

- `gumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.
- `textEntryID` - int - точний ID елемент з опису гампа. Це порядковий номер елемента; відсутній ID не замінюється індексом.
- `value` - string - новий текст. Порожній рядок очищає поле; обмеження довжини/символів поля зберігаються.

<a name="entry-api-uo-numgumptextentry-повернене-значення"></a>
### Повернене значення

int (bool) - 1, якщо потрібний елемент знайдено і його підсумкове значення відповідає заданому; 0 при недійсному індексі, відсутності ID/типу елемента або якщо поле не набуло точного значення. Повторная установка уже заданного значения также успешна.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-numgumptextentry-поведінка"></a>
### Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Змінює локальний стан. Поля та зазначені перемикачі відправляються з наступною відповіддю кнопки.
- Вибір радіокнопки знімає вибір сусідньої радіокнопки тієї ж групи; Звичайні прапорці незалежні.

<a name="entry-api-uo-numgumptextentry-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-numgumptextentry-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumptextentry-1-встановити-значення-та-перевірити-результат--прямий-скрипт"></a>
#### 1. Встановити значення та перевірити результат – прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна; 33 - точний TextEntryID; '500' - нове значення. Замініть 33 ID зі свого гампа.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumptextentry-2-очистити-значення--функція-сценарію"></a>
#### 2. Очистити значення – функція сценарію

**Параметри та порядок виконання:**

- '' очищає поле або знімає позначку. Повертається успіх зміни, а чи не нове значення поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="entry-api-uo-numgumptextentry-3-заповнити-перед-відповіддю--клас-сценарію"></a>
#### 3. Заповнити перед відповіддю – клас сценарію

**Параметри та порядок виконання:**

- 100 - приклад серверного ButtonID підтвердження; його потрібно замінити ID вашого вікна. 0 в SendGumpSelect(0,100) - індекс вікна.
- Відповідь може закрити гамп та змінити індекси. sent означає локальне надсилання, не підтверджений сервером результат операції.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumptextentry-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-numgumptextentry-uonumgumptextentrygumpindex-textentryid-value--uonumgumptextentryanyanyany"></a>
#### `UO.NumGumpTextEntry(gumpIndex, textEntryID, value)` — `UO.NumGumpTextEntry(Any,Any,Any)`

**Параметри:** `gumpIndex` (Any), `textEntryID` (Any), `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-52edb019b57501d2).
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "numgumptextentry": return SetIndexedGumpValue(Arg(0), "textentry", Arg(1), Text(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayer"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayer) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayer) · [English](EN-UO-Commands-18#entry-api-uo-objatlayer) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayer) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayer) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayer) · [Español](ES-UO-Commands-19#entry-api-uo-objatlayer) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayer) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayer) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayer)

<a name="entry-api-uo-objatlayer-uoobjatlayer"></a>
## UO.ObjAtLayer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-objatlayer-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ObjAtLayer(object? layer);
```

Знаходить предмет на вказаному прошарку екіпірування власного персонажа.

<a name="entry-api-uo-objatlayer-параметри"></a>
### Параметри

- `layer` — Один обов'язковий аргумент: число шару 1..29 або рядкове ім'я зі списку нижче. Число 0 та ім'я Invalid дають 0. Регістр і пробіли імені ігноруються. Невідоме рядкове ім'я викликає помилку скрипту; Чисельний рядок "1" не замінює число 1.

<a name="entry-api-uo-objatlayer-повернене-значення"></a>
### Повернене значення

Числова форма повертає int - serial предмета, або 0 для порожнього/неприпустимого шару. Строкова форма повертає string виду "0x40001001", якщо предмет знайдений, інакше int 0. Це ID предмет, а не номер шару, graphic/type або кількість. Метадані object? Рядковий форми відображають два можливі типи результату.

<a name="entry-api-uo-objatlayer-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Перевіряються дані екіпірування self. Команда не відкриває сумку, не надягає предмет та не надсилає запит огляду.
- Числа поза 1..29 дають 0 без перетворення за модулем 256; наприклад, 257 не може вибрати праву руку.
- Всі числові шари, що підтримуються, і рядкові імена:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="entry-api-uo-objatlayer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-objatlayer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial) UO.Print("Equipped serial: " + serial);
else UO.Print("The layer is empty");
```

<a name="entry-api-uo-objatlayer-1-предмет-у-правій-руці-на-імя-шару--прямий-скрипт"></a>
#### 1. Предмет у правій руці на ім'я шару — прямий скрипт

**Параметри та порядок виконання:**

- Rhand вибирає шар 1. При успіху hand - hex-рядок; за відсутності - число 0.
- Convert.ToString дозволяє вивести обидва можливі типи. Результат не можна приймати за graphic зброї.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-2-числовий-шар-та-властивості-предмета--функція-сценарію"></a>
#### 2. Числовий шар та властивості предмета – функція сценарію

**Параметри та порядок виконання:**

- Число 2 вибирає TwoHanded. Ця форма завжди повертає int.
- Exists перевіряє, що предмет доступний для читання його властивостей. GetGraphic повертає окремий type.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayer-3-отримати-рюкзак-та-перевірити-неприпустимий-шар--клас-сценарію"></a>
#### 3. Отримати рюкзак та перевірити неприпустимий шар – клас сценарію

**Параметри та порядок виконання:**

- 21 - шар Backpack; результат 0 можливий до завантаження екіпіровки.
- 257 за межами списку і завжди дає 0. Це не альтернативне позначення шару 1.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerany"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(Any)`

**Параметри:** `layer` (Any/String)

**Результат:** `dynamic` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-28339a76fe87e261).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](Runtime-Helpers-E#helper-e3833f35f4752c8a): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a name="entry-api-uo-objatlayer-uoobjatlayerlayer--uoobjatlayerstring"></a>
#### `UO.ObjAtLayer(layer)` — `UO.ObjAtLayer(String)`

**Параметри:** `layer` (Any/String)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](Runtime-Helpers-E#helper-e3833f35f4752c8a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue ObjAtLayer(string layer)

        {

            var id = bridge.ObjAtLayer(ConvertLayer(layer));

            if (id == 0)

                return InjectionValue.Zero;



            return new InjectionValue("0x" + id.ToString("X8"));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-objatlayerex"></a>

[Українська](UO-Commands-24#entry-api-uo-objatlayerex) · [Русский](RU-UO-Commands-24#entry-api-uo-objatlayerex) · [English](EN-UO-Commands-18#entry-api-uo-objatlayerex) · [Deutsch](DE-UO-Commands-20#entry-api-uo-objatlayerex) · [Français](FR-UO-Commands-20#entry-api-uo-objatlayerex) · [Italiano](IT-UO-Commands-19#entry-api-uo-objatlayerex) · [Español](ES-UO-Commands-20#entry-api-uo-objatlayerex) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-objatlayerex) · [日本語](JA-UO-Commands-21#entry-api-uo-objatlayerex) · [한국어](KO-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-objatlayerex-uoobjatlayerex"></a>
## UO.ObjAtLayerEx

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-objatlayerex-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ObjAtLayerEx(object? layerType, object? playerID);
```

Читає предмет/контейнер у заданому шарі зазначеного завантаженого персонажа.

<a name="entry-api-uo-objatlayerex-параметри"></a>
### Параметри

- `layerType` — Числовий номер шару 1..29. Приймається ціле чи числове рядок, наприклад 26 або "0x1A". Рядкові імена Rhand/ShopBuyRestock та bare-константи шарів тут не перетворюються на номери. Використовуйте число.
- `playerID` — Serial персонажа/mobile, числом, hex-рядком або об'єктним ім'ям, що дозволяється, наприклад "self"/"lasttarget". Graphic/type предмета або ID самого контейнера не підходять.

<a name="entry-api-uo-objatlayerex-повернене-значення"></a>
### Повернене значення

int: serial предмета/контейнера на шарі або 0 при порожньому/невідомому шарі, неприпустимому номері або відсутності завантаженого Mobile. Це не bool та не номер шару.

<a name="entry-api-uo-objatlayerex-поведінка"></a>
### Поведінка

- Читання локальне, без target, покупки, відкриття контейнера та запиту мережі.
- Перевіряється діапазон 1..29. Конвертація невідповідного рядкового параметра може спричинити помилку; довільне ім'я шару не слід передавати замість числа.
- Для власного персонажа з рядковим ім'ям шару доступна окрема UO.ObjAtLayer. Не плутайте layer із world Z, індексом статики чи координатою гампа.

<a name="entry-api-uo-objatlayerex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-objatlayerex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ObjAtLayerEx(26, UO.GetSerial("lasttarget"));
UO.Print("ObjAtLayerEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-objatlayerex-1-отримати-магазинний-контейнер-та-перерахувати-товари--прямий-скрипт"></a>
#### 1. Отримати магазинний контейнер та перерахувати товари — прямий скрипт

**Параметри та порядок виконання:**

- LayerType=26; PlayerID=vendor; shop - serial контейнера. Для GetContent передається shop, а не номер шару.
- Масив індексується з 0 до довжини мінус 1. Кожен елемент – serial. Порожній масив означає відсутність завантажених безпосередніх елементів; покупка не виконується.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-2-відібрати-товари-потрібного-graphic-та-порахувати-одиниці--функція-сценарію"></a>
#### 2. Відібрати товари потрібного graphic та порахувати одиниці – функція сценарію

**Параметри та порядок виконання:**

- wantedType - graphic, а item - ID окремого предмета. stacks рахує записи/стопки; units складає кількість у них.
- Це читання вже одержаної кількості, а не залишок, гарантований майбутньою покупкою. Ціна тут не призначається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-objatlayerex-3-порівняти-три-магазинні-шари-через-повну-процедуру---клас-сценарію"></a>
#### 3. Порівняти три магазинні шари через повну процедуру - клас сценарію

**Параметри та порядок виконання:**

- ShowVendorLayer оголошена повністю. vendor - ID, NPC, layerNumber - 26, 27, 28, caption - тільки підпис.
- Контейнери може бути невідомі клієнту. 0 перевіряється до GetContent: явний GetContent(0) означав би запит предметів на землі, що тут не потрібно.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-objatlayerex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-objatlayerex-uoobjatlayerexlayertype-playerid--uoobjatlayerexanyany"></a>
#### `UO.ObjAtLayerEx(layerType, playerID)` — `UO.ObjAtLayerEx(Any,Any)`

**Параметри:** `layerType` (Any), `playerID` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7a35ccd56cf11be0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-obstaclelookahead"></a>

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead"></a>
<a name="entry-api-uo-obstaclelookahead-uoobstaclelookahead"></a>
## UO.ObstacleLookAhead

[Код точки входу](Runtime-Entry-Points#entry-uo-obstaclelookahead)

[Українська](UO-Topic-gameplay-settings#uo-obstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclelookahead)

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-signatures"></a>
<a name="entry-api-uo-obstaclelookahead-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-purpose"></a>
<a name="entry-api-uo-obstaclelookahead-призначення"></a>
### Призначення

Без параметрів читає; один параметр змінює — перевірка маршруту наперед.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-parameters"></a>
<a name="entry-api-uo-obstaclelookahead-параметри"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `int` | перевірка маршруту наперед. клітини світу. Значення обмежується діапазоном 0…5. |

Немає параметрів. → getter.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-returns"></a>
<a name="entry-api-uo-obstaclelookahead-повернене-значення"></a>
### Повернене значення

`int` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `3`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-ownership"></a>
<a name="entry-api-uo-obstaclelookahead-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-behavior"></a>
<a name="entry-api-uo-obstaclelookahead-реальна-поведінка"></a>
### Реальна поведінка

Команди Step використовують локальні параметри обмеженого планувальника обходу. Пошук виконується малими порціями; бюджет 0 не шукає обхід. Навіть при look-ahead=0 наступна клітина перевіряється. Готові маршрути MoveTo мають власні явні параметри.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-examples"></a>
<a name="entry-api-uo-obstaclelookahead-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-chat"></a>
<a name="entry-api-uo-obstaclelookahead-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="entry-api-uo-obstaclelookahead-uo-obstaclelookahead-related"></a>
<a name="entry-api-uo-obstaclelookahead-повязані-команди"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleScanDistance](UO-Topic-gameplay-settings#uo-obstaclescandistance)


<a name="entry-api-uo-obstaclescandistance"></a>

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance"></a>
<a name="entry-api-uo-obstaclescandistance-uoobstaclescandistance"></a>
## UO.ObstacleScanDistance

[Код точки входу](Runtime-Entry-Points#entry-uo-obstaclescandistance)

[Українська](UO-Topic-gameplay-settings#uo-obstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uo-obstaclescandistance)

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-signatures"></a>
<a name="entry-api-uo-obstaclescandistance-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-purpose"></a>
<a name="entry-api-uo-obstaclescandistance-призначення"></a>
### Призначення

Без параметрів читає; один параметр змінює — бічний бюджет обходу.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-parameters"></a>
<a name="entry-api-uo-obstaclescandistance-параметри"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `int` | бічний бюджет обходу. клітини світу. Значення обмежується діапазоном 0…5. |

Немає параметрів. → getter.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-returns"></a>
<a name="entry-api-uo-obstaclescandistance-повернене-значення"></a>
### Повернене значення

`int` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `2`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-ownership"></a>
<a name="entry-api-uo-obstaclescandistance-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-behavior"></a>
<a name="entry-api-uo-obstaclescandistance-реальна-поведінка"></a>
### Реальна поведінка

Команди Step використовують локальні параметри обмеженого планувальника обходу. Пошук виконується малими порціями; бюджет 0 не шукає обхід. Навіть при look-ahead=0 наступна клітина перевіряється. Готові маршрути MoveTo мають власні явні параметри.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-examples"></a>
<a name="entry-api-uo-obstaclescandistance-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-chat"></a>
<a name="entry-api-uo-obstaclescandistance-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="entry-api-uo-obstaclescandistance-uo-obstaclescandistance-related"></a>
<a name="entry-api-uo-obstaclescandistance-повязані-команди"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [UO.ObstacleLookAhead](UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-online"></a>

[Українська](UO-Commands-24#entry-api-uo-online) · [Русский](RU-UO-Commands-24#entry-api-uo-online) · [English](EN-UO-Commands-18#entry-api-uo-online) · [Deutsch](DE-UO-Commands-20#entry-api-uo-online) · [Français](FR-UO-Commands-20#entry-api-uo-online) · [Italiano](IT-UO-Commands-20#entry-api-uo-online) · [Español](ES-UO-Commands-20#entry-api-uo-online) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-online) · [日本語](JA-UO-Commands-22#entry-api-uo-online) · [한국어](KO-UO-Commands-20#entry-api-uo-online)

<a name="entry-api-uo-online-uoonline"></a>
## UO.Online

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-online-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Online();
```

Перевіряє, чи поточний сеанс знаходиться в ігровому світі і чи відкрито його ігрове з'єднання. Використовуйте перед дією персонажа або під час очікування входу.

<a name="entry-api-uo-online-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-online-повернене-значення"></a>
### Повернене значення

int. 1 - одночасно є гравець, завантажена карта та активний ігровий сокет; інакше 0. Відкрите вікно клієнта, список персонажів або TCP-з'єднання на етапі входу ще не означають 1. Числовий прапор int: 1 (умова виконана), 0 (умова не виконано). Це числовий прапор: в C# перевіряйте result != 0 або result == 0. Пряме порівняння int з true/false та if (result) неприпустимо.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-online-поведінка"></a>
### Поведінка

- Параметрів немає: serial, type, ім'я персонажа та IP передавати не можна. UO.Online(), UO.Connected() і UO.IsOnline() перевіряють те саме. Це стан даного власника сеансу, а чи не іншого профілю менеджера.
- Команда лише читає локальний стан. Вона не надсилає ping, не підключається, не знімає паузу і не перевіряє доступність інтернету. Після читання зв'язок може змінитися; 1 не гарантує успіху наступної дії.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

<a name="entry-api-uo-online-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-online-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="entry-api-uo-online-1-не-виконувати-ігрову-навичку-офлайн--прямий-скрипт"></a>
#### 1. Не виконувати ігрову навичку офлайн — прямий скрипт

**Параметри та порядок виконання:**

- false рівнозначно 0. return завершує Main до UseSkill. Hiding - єдиний параметр UseSkill, назва навички. При 1 скрипт лише просить застосування навички; результат залежить від стану персонажа та сервера.
- Команда лише читає локальний стан. Вона не надсилає ping, не підключається, не знімає паузу і не перевіряє доступність інтернету. Після читання зв'язок може змінитися; 1 не гарантує успіху наступної дії.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-online-2-запросити-підключення-за-відсутності-звязку--функція-сценарію"></a>
#### 2. Запросити підключення за відсутності зв'язку — функція сценарію

**Параметри та порядок виконання:**

- Порівняння з 0 перевіряє поточне підключення, а не налаштування автореконнекта. Connect без аргументів використовує збережені налаштування та не чекає завершення входу. Повторна команда під час розпочатого входу не повинна створювати другий сеанс.
- Команда лише читає локальний стан. Вона не надсилає ping, не підключається, не знімає паузу і не перевіряє доступність інтернету. Після читання зв'язок може змінитися; 1 не гарантує успіху наступної дії.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-online-3-зачекати-на-готовність-миру-з-обмеженням-часу--клас-сценарію"></a>
#### 3. Зачекати на готовність миру з обмеженням часу — клас сценарію

**Параметри та порядок виконання:**

- WaitForWorld(timeoutMs) — повністю показана функція користувача, не вбудована команда. 5000 - бюджет у мс, UO.Wait(50) - інтервал перевірок. Негативне значення дає false; 0 дозволяє лише готовий світ. Timer вимірює секунди, тому різниця множиться на 1000. Автопауза має бути заздалегідь вимкнена, інакше Main виходить. Функція не викликає Connect і не скасовує розпочатий вхід при закінченні часу.
- Команда лише читає локальний стан. Вона не надсилає ping, не підключається, не знімає паузу і не перевіряє доступність інтернету. Після читання зв'язок може змінитися; 1 не гарантує успіху наступної дії.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-online-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](Runtime-Helpers-C#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-opendoor"></a>

<a name="entry-api-uo-opendoor-uoopendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uo-opendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-opendoor) · [English](EN-UO-Topic-movement-Part-2#uo-opendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-opendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-opendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-opendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-opendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-opendoor)

<a name="entry-api-uo-opendoor-uo-opendoor-c-сигнатури"></a>
<a name="entry-api-uo-opendoor-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.OpenDoor();
```

Запитує відчинення дверей перед персонажем.

<a name="entry-api-uo-opendoor-uo-opendoor-параметри"></a>
<a name="entry-api-uo-opendoor-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-opendoor-uo-opendoor-повернене-значення"></a>
<a name="entry-api-uo-opendoor-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-opendoor-uo-opendoor-поведінка"></a>
<a name="entry-api-uo-opendoor-поведінка"></a>
### Поведінка

- OpenDoor викликає GameActions.OpenDoor через Invoke. Serial двері не приймається; пошук та правила відкриття належать GameActions/серверу.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-opendoor-uo-opendoor-самостійні-c-скрипти"></a>
<a name="entry-api-uo-opendoor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-opendoor-uo-opendoor-простий-приклад"></a>
<a name="entry-api-uo-opendoor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-1-прямий-виклик--прямий-скрипт"></a>
<a name="entry-api-uo-opendoor-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує відчинення дверей перед персонажем.

```csharp
UO.OpenDoor();
```

<a name="entry-api-uo-opendoor-uo-opendoor-2-явний-варіант--функція-сценарію"></a>
<a name="entry-api-uo-opendoor-2-явний-варіант--функція-сценарію"></a>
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

<a name="entry-api-uo-opendoor-uo-opendoor-3-повна-допоміжна-функція--клас-сценарію"></a>
<a name="entry-api-uo-opendoor-3-повна-допоміжна-функція--клас-сценарію"></a>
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
<a name="entry-api-uo-opendoor-uo-opendoor-реалізація-команди"></a>
<a name="entry-api-uo-opendoor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-opendoor-uo-opendoor-uoopendoor--uoopendoor"></a>
<a name="entry-api-uo-opendoor-uoopendoor--uoopendoor"></a>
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


<a name="entry-api-uo-paralyzed"></a>

[Українська](UO-Commands-24#entry-api-uo-paralyzed) · [Русский](RU-UO-Commands-24#entry-api-uo-paralyzed) · [English](EN-UO-Commands-19#entry-api-uo-paralyzed) · [Deutsch](DE-UO-Commands-20#entry-api-uo-paralyzed) · [Français](FR-UO-Commands-20#entry-api-uo-paralyzed) · [Italiano](IT-UO-Commands-20#entry-api-uo-paralyzed) · [Español](ES-UO-Commands-20#entry-api-uo-paralyzed) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-paralyzed) · [日本語](JA-UO-Commands-22#entry-api-uo-paralyzed) · [한국어](KO-UO-Commands-20#entry-api-uo-paralyzed)

<a name="entry-api-uo-paralyzed-uoparalyzed"></a>
## UO.Paralyzed

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-paralyzed-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? value);
```

Перевіряє відомий клієнт прапор паралічу персонажа.

<a name="entry-api-uo-paralyzed-параметри"></a>
### Параметри

- `value` — Необов'язковий serial/ID mobile: число, hex-рядок, self, lasttarget або інше стандартне ім'я об'єкта або ім'я AddObject. Це не graphic/type. Без аргументу використається self. Невідоме ім'я дозволяється у 0; target не відкривається.

<a name="entry-api-uo-paralyzed-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" (умова виконано) - завантажений "mobile" має прапор "IsParalyzed"; 0 (умова не виконано) - прапора немає, mobile невідомий, вилучений або об'єкт є предметом. Це не час паралічу і не гарантія можливості руху в результаті 0.

<a name="entry-api-uo-paralyzed-поведінка"></a>
### Поведінка

- Використовуйте Paralyzed для перевірки прапора паралічу. Варіанти Is/Get, GetParalisa, Frozen і GetLocked читають той же прапор.
- Команда лише читає локальні дані. Вона не накладає і не знімає параліч, не чекає його закінчення і не надсилає запит на оновлення серверу.
- Результат цієї команди має тип int: використовуйте if (value != 0) або if (value == 0). Пряме порівняння з true/false та if (value) у C# неприпустимі. Значення зберігає сенс прапора, а чи не кількості чи ID.

<a name="entry-api-uo-paralyzed-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-paralyzed-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Paralyzed();
UO.Print("Paralyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-paralyzed-1-перевірити-себе-через-true---прямий-скрипт"></a>
#### 1. Перевірити себе через true - прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки вибирають self. state зберігає один знімок прапора; true - числова константа 1.
- Результат false не виключає стіни, відсутність витривалості або іншу причину зупинки.

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-paralyzed-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- target зберігає hex-рядок serial останньої мети. IsNpc перевіряє, що це завантажений mobile, включаючи гравців.
- Команда з аргументом читає саме target. Вона не вибирає нового персонажа і не змінює lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Paralyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-paralyzed-3-обмежене-очікування-для-усунення-паралічу--клас-сценарію"></a>
#### 3. Обмежене очікування для усунення паралічу – клас сценарію

**Параметри та порядок виконання:**

- Не більше 10 пауз по 100 мс. Кожен виклик без аргументу наново читає self.
- Після циклу окремо перевіряється наявність self. Це спостереження приблизно на секунду плюс виконання команд, а не гарантоване зняття паралічу.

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
        var attempts = 0;
        while (Truth(Truth(UO.Paralyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Paralyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-paralyzed-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-paralyzed-uoparalyzed--uoparalyzed"></a>
#### `UO.Paralyzed()` — `UO.Paralyzed()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-54eaf71af84ac0d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "paralyzed": return new InjectionValue(bridge.GetLocked(bridge.Self));
```

<a name="entry-api-uo-paralyzed-uoparalyzedvalue--uoparalyzedany"></a>
#### `UO.Paralyzed(value)` — `UO.Paralyzed(Any)`

**Параметри:** `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Paralyzed]`](Runtime-Helpers-A#helper-ae0a936722d56b88).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-3#helper-3af2b32770c25baa).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyacceptinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partyacceptinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partyacceptinvite) · [English](EN-UO-Commands-19#entry-api-uo-partyacceptinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyacceptinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partyacceptinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyacceptinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partyacceptinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partyacceptinvite)

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite"></a>
## UO.PartyAcceptInvite

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-partyacceptinvite-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyAcceptInvite();
```

Приймає збережене запрошення до групи.

<a name="entry-api-uo-partyacceptinvite-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-partyacceptinvite-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-partyacceptinvite-поведінка"></a>
### Поведінка

- PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter та очищає Inviter. Без запрошення немає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-partyacceptinvite-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-partyacceptinvite-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyAcceptInvite");
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Приймає збережене запрошення до групи.

```csharp
UO.PartyAcceptInvite();
```

<a name="entry-api-uo-partyacceptinvite-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter та очищає Inviter. Без запрошення немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partyacceptinvite-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyacceptinvite-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-partyacceptinvite-uopartyacceptinvite--uopartyacceptinvite"></a>
#### `UO.PartyAcceptInvite()` — `UO.PartyAcceptInvite()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7e84cbf9516be394).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partycanlootme"></a>

[Українська](UO-Commands-24#entry-api-uo-partycanlootme) · [Русский](RU-UO-Commands-24#entry-api-uo-partycanlootme) · [English](EN-UO-Commands-19#entry-api-uo-partycanlootme) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partycanlootme) · [Français](FR-UO-Commands-20#entry-api-uo-partycanlootme) · [Italiano](IT-UO-Commands-20#entry-api-uo-partycanlootme) · [Español](ES-UO-Commands-20#entry-api-uo-partycanlootme) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partycanlootme) · [日本語](JA-UO-Commands-22#entry-api-uo-partycanlootme) · [한국어](KO-UO-Commands-20#entry-api-uo-partycanlootme)

<a name="entry-api-uo-partycanlootme-uopartycanlootme"></a>
## UO.PartyCanLootMe

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-partycanlootme-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyCanLootMe(object? value);
```

Змінює дозвіл учасникам групи знімати речі з трупа.

<a name="entry-api-uo-partycanlootme-параметри"></a>
### Параметри

- `value` — 0 вимикає; будь-яке ненульове ціле включає.

<a name="entry-api-uo-partycanlootme-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-partycanlootme-поведінка"></a>
### Поведінка

- PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-partycanlootme-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-partycanlootme-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyCanLootMe");
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює дозвіл учасникам групи знімати речі з трупа.

```csharp
UO.PartyCanLootMe(1);
```

<a name="entry-api-uo-partycanlootme-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

<a name="entry-api-uo-partycanlootme-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partycanlootme-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-partycanlootme-uopartycanlootmevalue--uopartycanlootmeany"></a>
#### `UO.PartyCanLootMe(value)` — `UO.PartyCanLootMe(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8e3b20d44576e177).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partydeclineinvite"></a>

[Українська](UO-Commands-24#entry-api-uo-partydeclineinvite) · [Русский](RU-UO-Commands-24#entry-api-uo-partydeclineinvite) · [English](EN-UO-Commands-19#entry-api-uo-partydeclineinvite) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Français](FR-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Italiano](IT-UO-Commands-20#entry-api-uo-partydeclineinvite) · [Español](ES-UO-Commands-20#entry-api-uo-partydeclineinvite) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partydeclineinvite) · [日本語](JA-UO-Commands-22#entry-api-uo-partydeclineinvite) · [한국어](KO-UO-Commands-20#entry-api-uo-partydeclineinvite)

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite"></a>
## UO.PartyDeclineInvite

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-partydeclineinvite-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyDeclineInvite();
```

Відхиляє збережене запрошення до групи.

<a name="entry-api-uo-partydeclineinvite-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-partydeclineinvite-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-partydeclineinvite-поведінка"></a>
### Поведінка

- PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення немає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-partydeclineinvite-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-partydeclineinvite-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyDeclineInvite");
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відхиляє збережене запрошення до групи.

```csharp
UO.PartyDeclineInvite();
```

<a name="entry-api-uo-partydeclineinvite-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="entry-api-uo-partydeclineinvite-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partydeclineinvite-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-partydeclineinvite-uopartydeclineinvite--uopartydeclineinvite"></a>
#### `UO.PartyDeclineInvite()` — `UO.PartyDeclineInvite()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7ce7397bff30c9c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyleave"></a>

[Українська](UO-Commands-24#entry-api-uo-partyleave) · [Русский](RU-UO-Commands-24#entry-api-uo-partyleave) · [English](EN-UO-Commands-19#entry-api-uo-partyleave) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyleave) · [Français](FR-UO-Commands-20#entry-api-uo-partyleave) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyleave) · [Español](ES-UO-Commands-20#entry-api-uo-partyleave) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyleave) · [日本語](JA-UO-Commands-22#entry-api-uo-partyleave) · [한국어](KO-UO-Commands-20#entry-api-uo-partyleave)

<a name="entry-api-uo-partyleave-uopartyleave"></a>
## UO.PartyLeave

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-partyleave-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyLeave();
```

Запитує вихід поточного персонажа із групи.

<a name="entry-api-uo-partyleave-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-partyleave-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-partyleave-поведінка"></a>
### Поведінка

- PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не посилає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-partyleave-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-partyleave-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyLeave");
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує вихід поточного персонажа із групи.

```csharp
UO.PartyLeave();
```

<a name="entry-api-uo-partyleave-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не посилає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyleave-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyleave-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-partyleave-uopartyleave--uopartyleave"></a>
#### `UO.PartyLeave()` — `UO.PartyLeave()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7753cf59007b65e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partymemberslist"></a>

[Українська](UO-Commands-24#entry-api-uo-partymemberslist) · [Русский](RU-UO-Commands-24#entry-api-uo-partymemberslist) · [English](EN-UO-Commands-19#entry-api-uo-partymemberslist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partymemberslist) · [Français](FR-UO-Commands-20#entry-api-uo-partymemberslist) · [Italiano](IT-UO-Commands-20#entry-api-uo-partymemberslist) · [Español](ES-UO-Commands-20#entry-api-uo-partymemberslist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partymemberslist) · [日本語](JA-UO-Commands-22#entry-api-uo-partymemberslist) · [한국어](KO-UO-Commands-20#entry-api-uo-partymemberslist)

<a name="entry-api-uo-partymemberslist-uopartymemberslist"></a>
## UO.PartyMembersList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-partymemberslist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.PartyMembersList();
```

Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

<a name="entry-api-uo-partymemberslist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-partymemberslist-повернене-значення"></a>
### Повернене значення

Array int serial учасників із локального Party.Members. Порожні записи/Serial=0 виключаються. Масив може бути порожнім.

<a name="entry-api-uo-partymemberslist-поведінка"></a>
### Поведінка

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="entry-api-uo-partymemberslist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-partymemberslist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.PartyMembersList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-partymemberslist-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

<a name="entry-api-uo-partymemberslist-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partymemberslist-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partymemberslist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-partymemberslist-uopartymemberslist--uopartymemberslist"></a>
#### `UO.PartyMembersList()` — `UO.PartyMembersList()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f57d4a0c8a2f4e9d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partyprivatemessageto"></a>

[Українська](UO-Commands-24#entry-api-uo-partyprivatemessageto) · [Русский](RU-UO-Commands-24#entry-api-uo-partyprivatemessageto) · [English](EN-UO-Commands-19#entry-api-uo-partyprivatemessageto) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Français](FR-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Italiano](IT-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [Español](ES-UO-Commands-20#entry-api-uo-partyprivatemessageto) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partyprivatemessageto) · [日本語](JA-UO-Commands-22#entry-api-uo-partyprivatemessageto) · [한국어](KO-UO-Commands-21#entry-api-uo-partyprivatemessageto)

<a name="entry-api-uo-partyprivatemessageto-uopartyprivatemessageto"></a>
## UO.PartyPrivateMessageTo

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-partyprivatemessageto-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyPrivateMessageTo(object? objID, object? msg);
```

Надсилає приватне повідомлення учаснику групи.

<a name="entry-api-uo-partyprivatemessageto-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `msg` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-partyprivatemessageto-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-partyprivatemessageto-поведінка"></a>
### Поведінка

- PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-partyprivatemessageto-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-partyprivatemessageto-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyPrivateMessageTo");
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="entry-api-uo-partyprivatemessageto-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Надсилає приватне повідомлення учаснику групи.

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="entry-api-uo-partyprivatemessageto-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partyprivatemessageto-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partyprivatemessageto-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-partyprivatemessageto-uopartyprivatemessagetoobjid-msg--uopartyprivatemessagetoanyany"></a>
#### `UO.PartyPrivateMessageTo(objID, msg)` — `UO.PartyPrivateMessageTo(Any,Any)`

**Параметри:** `objID` (Any), `msg` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8773db800170fd7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(1), Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto": bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-partysay"></a>

[Українська](UO-Commands-24#entry-api-uo-partysay) · [Русский](RU-UO-Commands-24#entry-api-uo-partysay) · [English](EN-UO-Commands-19#entry-api-uo-partysay) · [Deutsch](DE-UO-Commands-20#entry-api-uo-partysay) · [Français](FR-UO-Commands-20#entry-api-uo-partysay) · [Italiano](IT-UO-Commands-20#entry-api-uo-partysay) · [Español](ES-UO-Commands-20#entry-api-uo-partysay) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-partysay) · [日本語](JA-UO-Commands-22#entry-api-uo-partysay) · [한국어](KO-UO-Commands-21#entry-api-uo-partysay)

<a name="entry-api-uo-partysay-uopartysay"></a>
## UO.PartySay

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-partysay-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartySay(object? msg);
```

Надсилає повідомлення всій групі.

<a name="entry-api-uo-partysay-параметри"></a>
### Параметри

- `msg` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-partysay-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-partysay-поведінка"></a>
### Поведінка

- Викликає GameActions.SayParty(text, 0). Нульовий serial означає групове повідомлення; склад групи та доставка визначаються сервером.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-partysay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-partysay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartySay");
UO.PartySay("Ready");
```

<a name="entry-api-uo-partysay-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Надсилає повідомлення всій групі.

```csharp
UO.PartySay("Ready");
```

<a name="entry-api-uo-partysay-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Викликає GameActions.SayParty(text, 0). Нульовий serial означає групове повідомлення; склад групи та доставка визначаються сервером.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Ready";
    if (Truth(UO.IsOnline()))
    {
        UO.PartySay(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-partysay-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        SendText("Ready");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.PartySay(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-partysay-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-partysay-uopartysaymsg--uopartysayany"></a>
#### `UO.PartySay(msg)` — `UO.PartySay(Any)`

**Параметри:** `msg` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1e4971317e7327c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-petscurrent"></a>

[Українська](UO-Commands-24#entry-api-uo-petscurrent) · [Русский](RU-UO-Commands-24#entry-api-uo-petscurrent) · [English](EN-UO-Commands-19#entry-api-uo-petscurrent) · [Deutsch](DE-UO-Commands-20#entry-api-uo-petscurrent) · [Français](FR-UO-Commands-21#entry-api-uo-petscurrent) · [Italiano](IT-UO-Commands-20#entry-api-uo-petscurrent) · [Español](ES-UO-Commands-20#entry-api-uo-petscurrent) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-petscurrent) · [日本語](JA-UO-Commands-22#entry-api-uo-petscurrent) · [한국어](KO-UO-Commands-21#entry-api-uo-petscurrent)

<a name="entry-api-uo-petscurrent-uopetscurrent"></a>
## UO.PetsCurrent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-petscurrent-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PetsCurrent();
```

Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти. Followers показує зайняті слоти управління, FollowersMax — їхня спільна межа. Це не число тварин поряд і не команда руху Follow.
Читає лічильник статусу свого персонажа: зайняті слоти управління вихованцями.

<a name="entry-api-uo-petscurrent-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-petscurrent-повернене-значення"></a>
### Повернене значення

int — зайняті слоти управління вихованцями, 0..255 у моделі клієнта. 0 може бути реальним значенням, відсутністю даних або відсутнім/знищеним Player. Ця кількість не bool, ID або type: 1 означає одну одиницю, а не успіх. Команда не перебирає об'єкти та не повертає масив.

<a name="entry-api-uo-petscurrent-поведінка"></a>
### Поведінка

- Наприклад, зайнято «3» з «5» — вільно «2» слота. Значення 4 може означати чотири істоти по одному слоту, одне на чотири або іншу комбінацію. Для істоти на 2 слота перевірки «зайнято < максимум» недостатньо: потрібно maximum - current> = 2. Вартість конкретної істоти та ліміт визначає сервер; не підставляйте постійне 5 замість FollowersMax.
- 0 не доводить, що вихованець втрачений, помер або відпущений: це може бути порожнім або ще не оновленим статусом. Збільшення лічильника – лише додаткова ознака зміни контролю; воно не визначає, яка істота приручена. Перевіряйте також повідомлення сервера та самого вихованця. Ці слоти не рівні місцям у стайні.
- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. Followers, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- PetsCurrent/Followers повідомляє зайняті слоти управління зі свого статусу type >= 3. Один вихованець може займати кілька слотів; правила для покликаних та приручених істот задає сервер. Це не число видимих ​​mobile, не список ID вихованців і не число тварин поряд.
- CharacterStatus перевіряє обов'язкове тіло до оновлення. Weight є у своєму розширеному статусі, слоти - з type 3, Luck - з type 4, серверний WeightMax - з type 5. Компактний/старий пакет без необов'язкового лічильника залишає його попередній кеш. Новий Player починає з нулів; дзвінок не доводить отримання свіжого статусу.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-petscurrent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-petscurrent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PetsCurrent();
UO.Print("PetsCurrent: " + Convert.ToString(result));
```

<a name="entry-api-uo-petscurrent-1-порахувати-доступні-слоти-перед-виходом--прямий-скрипт"></a>
#### 1. Порахувати доступні слоти перед виходом – прямий скрипт

**Параметри та порядок виконання:**

- current - зайнято, maximum - межа, freeSlots - різниця. При невідомій/нульовій межі або суперечливих даних приклад припиняється, не стверджуючи, що місце є вільним. Команда лише читає останній статус, не вимагає нове оновлення.

```csharp
var current = UO.PetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petscurrent-2-перевірити-місткість-перед-animal-taming--функція-сценарію"></a>
#### 2. Перевірити місткість перед Animal Taming – функція сценарію

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну тварину, щоб її ID був у lasttarget. requiredSlots=2 — налаштування прикладу, замініть її реальною вартістю цієї істоти на вашому сервері. При нестачі місця не ставиться target і не викликається навички. Інакше черга мети готується до єдиного аргументу UseSkill("Animal Taming"). Початок спроби не гарантує успіху: важливі навички, дальність, приручення та відповідь сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.PetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petscurrent-3-перевикористовувати-перевірку-для-різної-вартості--клас-сценарію"></a>
#### 3. Перевикористовувати перевірку для різної вартості — клас сценарію

**Параметри та порядок виконання:**

- CanAddFollower — повністю оголошений помічник користувача, не нова UO-команда. Він повертає 1/true за достатнього кешованого ліміту, інакше 0/false. Параметр extraSlots — вартість істоти, що додається, не її type/ID. 2 - приклад; функція не приручає та не закликає. Перевірку слід повторити безпосередньо перед дії.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-petscurrent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-petscurrent-uopetscurrent--uopetscurrent"></a>
#### `UO.PetsCurrent()` — `UO.PetsCurrent()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-eca220c08b7a2a78).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-petsmax"></a>

[Українська](UO-Commands-24#entry-api-uo-petsmax) · [Русский](RU-UO-Commands-24#entry-api-uo-petsmax) · [English](EN-UO-Commands-19#entry-api-uo-petsmax) · [Deutsch](DE-UO-Commands-20#entry-api-uo-petsmax) · [Français](FR-UO-Commands-21#entry-api-uo-petsmax) · [Italiano](IT-UO-Commands-20#entry-api-uo-petsmax) · [Español](ES-UO-Commands-20#entry-api-uo-petsmax) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-petsmax) · [日本語](JA-UO-Commands-22#entry-api-uo-petsmax) · [한국어](KO-UO-Commands-21#entry-api-uo-petsmax)

<a name="entry-api-uo-petsmax-uopetsmax"></a>
## UO.PetsMax

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-petsmax-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PetsMax();
```

Допомагає заздалегідь вирішити, чи вистачить персонажу місця для наступної прирученої чи покликаної істоти. Followers показує зайняті слоти управління, FollowersMax — їхня спільна межа. Це не число тварин поряд і не команда руху Follow.
Читає лічильник статусу свого персонажа: максимум слотів управління вихованцями.

<a name="entry-api-uo-petsmax-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-petsmax-повернене-значення"></a>
### Повернене значення

int — максимум слотів управління вихованцями, 0..255 у моделі клієнта. 0 може бути реальним значенням, відсутністю даних або відсутнім/знищеним Player. Ця кількість не bool, ID або type: 1 означає одну одиницю, а не успіх. Команда не перебирає об'єкти та не повертає масив.

<a name="entry-api-uo-petsmax-поведінка"></a>
### Поведінка

- Наприклад, зайнято «3» з «5» — вільно «2» слота. Значення 4 може означати чотири істоти по одному слоту, одне на чотири або іншу комбінацію. Для істоти на 2 слота перевірки «зайнято < максимум» недостатньо: потрібно maximum - current> = 2. Вартість конкретної істоти та ліміт визначає сервер; не підставляйте постійне 5 замість FollowersMax.
- 0 не доводить, що вихованець втрачений, помер або відпущений: це може бути порожнім або ще не оновленим статусом. Збільшення лічильника – лише додаткова ознака зміни контролю; воно не визначає, яка істота приручена. Перевіряйте також повідомлення сервера та самого вихованця. Ці слоти не рівні місцям у стайні.
- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. FollowersMax, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- PetsMax/FollowersMax повідомляє загальну дозволену сервером межу слотів зі статусу type >= 3, а не вільні слоти. Зайнятих слотів може бути більше межі. Вільну ємність рахуйте як maximum - current, замінюючи негативний результат на 0. Команда нічого не відпускає, не приручає та не закликає.
- CharacterStatus перевіряє обов'язкове тіло до оновлення. Weight є у своєму розширеному статусі, слоти - з type 3, Luck - з type 4, серверний WeightMax - з type 5. Компактний/старий пакет без необов'язкового лічильника залишає його попередній кеш. Новий Player починає з нулів; дзвінок не доводить отримання свіжого статусу.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.

<a name="entry-api-uo-petsmax-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-petsmax-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PetsMax();
UO.Print("PetsMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-petsmax-1-порахувати-доступні-слоти-перед-виходом--прямий-скрипт"></a>
#### 1. Порахувати доступні слоти перед виходом – прямий скрипт

**Параметри та порядок виконання:**

- current - зайнято, maximum - межа, freeSlots - різниця. При невідомій/нульовій межі або суперечливих даних приклад припиняється, не стверджуючи, що місце є вільним. Команда лише читає останній статус, не вимагає нове оновлення.

```csharp
var current = UO.Followers();
var maximum = UO.PetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petsmax-2-перевірити-місткість-перед-animal-taming--функція-сценарію"></a>
#### 2. Перевірити місткість перед Animal Taming – функція сценарію

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну тварину, щоб її ID був у lasttarget. requiredSlots=2 — налаштування прикладу, замініть її реальною вартістю цієї істоти на вашому сервері. При нестачі місця не ставиться target і не викликається навички. Інакше черга мети готується до єдиного аргументу UseSkill("Animal Taming"). Початок спроби не гарантує успіху: важливі навички, дальність, приручення та відповідь сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.PetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-petsmax-3-перевикористовувати-перевірку-для-різної-вартості--клас-сценарію"></a>
#### 3. Перевикористовувати перевірку для різної вартості — клас сценарію

**Параметри та порядок виконання:**

- CanAddFollower — повністю оголошений помічник користувача, не нова UO-команда. Він повертає 1/true за достатнього кешованого ліміту, інакше 0/false. Параметр extraSlots — вартість істоти, що додається, не її type/ID. 2 - приклад; функція не приручає та не закликає. Перевірку слід повторити безпосередньо перед дії.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-petsmax-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-petsmax-uopetsmax--uopetsmax"></a>
#### `UO.PetsMax()` — `UO.PetsMax()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f40b6fb3331204e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-physicalresist"></a>

[Українська](UO-Commands-24#entry-api-uo-physicalresist) · [Русский](RU-UO-Commands-24#entry-api-uo-physicalresist) · [English](EN-UO-Commands-19#entry-api-uo-physicalresist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-physicalresist) · [Français](FR-UO-Commands-21#entry-api-uo-physicalresist) · [Italiano](IT-UO-Commands-20#entry-api-uo-physicalresist) · [Español](ES-UO-Commands-20#entry-api-uo-physicalresist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-physicalresist) · [日本語](JA-UO-Commands-22#entry-api-uo-physicalresist) · [한국어](KO-UO-Commands-21#entry-api-uo-physicalresist)

<a name="entry-api-uo-physicalresist-uophysicalresist"></a>
## UO.PhysicalResist

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-physicalresist-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PhysicalResist();
```

Читає поле опору поточного персонажа: фізична броня/опір.

<a name="entry-api-uo-physicalresist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-physicalresist-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-physicalresist-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. PhysicalResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- PhysicalResistance - серверне поле броні/статусу: класичний сервер може передавати рейтинг броні, а правила з опорами - фізичний опір. API не переводить одне в інше і не обчислює відсоток зниження шкоди. Armor та фізичні псевдоніми читають одне поле.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-physicalresist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-physicalresist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PhysicalResist();
UO.Print("PhysicalResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-physicalresist-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.PhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-physicalresist-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PhysicalResist();
    await Delay(500);
    var after = UO.PhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-physicalresist-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
#### 3. Повна функція перевірки мінімального опору – клас сценарію

**Параметри та порядок виконання:**

- minimum = 50 - приклад вимоги, не межа клієнта. ResistanceAtLeast відкидає відсутній Player, читає одне значення і повертає bool: true або false за умовою value >= minimum. Сам опір не bool. Функцію повністю оголошено нижче.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.PhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-physicalresist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-physicalresist-uophysicalresist--uophysicalresist"></a>
#### `UO.PhysicalResist()` — `UO.PhysicalResist()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [PhysicalResist]`](Runtime-Helpers-9#helper-9e236093848d6ce5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-picking"></a>

[Українська](UO-Commands-24#entry-api-uo-picking) · [Русский](RU-UO-Commands-24#entry-api-uo-picking) · [English](EN-UO-Commands-19#entry-api-uo-picking) · [Deutsch](DE-UO-Commands-20#entry-api-uo-picking) · [Français](FR-UO-Commands-21#entry-api-uo-picking) · [Italiano](IT-UO-Commands-20#entry-api-uo-picking) · [Español](ES-UO-Commands-20#entry-api-uo-picking) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-picking) · [日本語](JA-UO-Commands-22#entry-api-uo-picking) · [한국어](KO-UO-Commands-21#entry-api-uo-picking)

<a name="entry-api-uo-picking-uopicking"></a>
## UO.Picking

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-picking-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Picking();
```

Перевіряє, чи курсор клієнта зайнятий піднятим предметом.

<a name="entry-api-uo-picking-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-picking-повернене-значення"></a>
### Повернене значення

int 1 - ItemHold.Enabled встановлений; 0 — не встановлено. Це стан клієнта, що не ID і не підтвердження серверної доставки. Враховується предмет, піднятий мишею чи іншим скриптом.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-picking-поведінка"></a>
### Поведінка

- Читання не піднімає та не скидає предмет.
- Для власного перенесення перевіряйте також результат Drag/DragItem; чужий зайнятий курсор не означає, що потрібний предмет успішно взято.

<a name="entry-api-uo-picking-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-picking-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Picking();
UO.Print("Picking: " + Convert.ToString(result));
```

<a name="entry-api-uo-picking-1-показати-стан---прямий-скрипт"></a>
#### 1. Показати стан - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Виводиться 1 або 0.

```csharp
UO.Print(Convert.ToString(UO.Picking()));
```

<a name="entry-api-uo-picking-2-перевірити-зайняті-руки-до-захоплення--функція-сценарію"></a>
#### 2. Перевірити зайняті руки до захоплення – функція сценарію

**Параметри та порядок виконання:**

- Один аргумент Drag означає весь стек і timeout = 0.
- Picking перевіряє загальний курсор клієнта. Не запускайте два незалежні перенесення одночасно.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Picking() == 0))
    {
        if (Truth(UO.Drag("loot")))
        {
            var dropped = UO.DropItem("backpack", -1, -1, 0);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-picking-3-дочекайтеся-вільного-курсору-з-обмеженням---клас-сценарію"></a>
#### 3. Дочекайтеся вільного курсору з обмеженням - клас сценарію

**Параметри та порядок виконання:**

- Перевірка повторюється до двадцяти разів з паузами по 50 мс.
- Команда не звільняє курсор і не скасовує чуже перенесення.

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
        var tries = 0;
        while (Truth(UO.Picking()) && Truth(tries < 20))
        {
            await Delay(50);
            tries = tries + 1;
        }

        if (Truth(UO.Picking()))
        {
            UO.Print("Cursor is still occupied");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-picking-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-picking-uopicking--uopicking"></a>
#### `UO.Picking()` — `UO.Picking()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Picking`](Runtime-Helpers-7#helper-7252ce62bf60c66b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-playwav"></a>

[Українська](UO-Commands-24#entry-api-uo-playwav) · [Русский](RU-UO-Commands-24#entry-api-uo-playwav) · [English](EN-UO-Commands-19#entry-api-uo-playwav) · [Deutsch](DE-UO-Commands-20#entry-api-uo-playwav) · [Français](FR-UO-Commands-21#entry-api-uo-playwav) · [Italiano](IT-UO-Commands-20#entry-api-uo-playwav) · [Español](ES-UO-Commands-20#entry-api-uo-playwav) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-playwav) · [日本語](JA-UO-Commands-22#entry-api-uo-playwav) · [한국어](KO-UO-Commands-21#entry-api-uo-playwav)

<a name="entry-api-uo-playwav-uoplaywav"></a>
## UO.PlayWav

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-playwav-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PlayWav(object? file);
```

Відтворює локальний звуковий файл.

<a name="entry-api-uo-playwav-параметри"></a>
### Параметри

- `file` - Шлях до аудіофайлу. Абсолютний шлях зберігається, відносний дозволяється від CUOEnviroment. ExecutablePath. Розширення саме не перевіряється: файл читає SoundEffect.FromStream.

<a name="entry-api-uo-playwav-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 — sound.Play() прийнятий, 0 — немає файлу, відмова відтворення або спіймана помилка. Це не завершення відтворення.

<a name="entry-api-uo-playwav-поведінка"></a>
### Поведінка

- Bridge відкриває файл для читання, декодує SoundEffect.FromStream, зберігає прийняті звуки в обмеженому списку _sounds і видаляє/Dispose старі при досягненні ліміту.
- У разі неіснуючого файлу/помилки виводиться повідомлення, результат 0. Команда не чекає на закінчення звучання і не передає файл серверу.

<a name="entry-api-uo-playwav-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-playwav-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="entry-api-uo-playwav-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відтворює локальний звуковий файл.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="entry-api-uo-playwav-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge відкриває файл для читання, декодує SoundEffect.FromStream, зберігає прийняті звуки в обмеженому списку _sounds і видаляє/Dispose старі при досягненні ліміту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="entry-api-uo-playwav-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У разі неіснуючого файлу/помилки виводиться повідомлення, результат 0. Команда не чекає на закінчення звучання і не передає файл серверу.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-playwav-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-playwav-uoplaywavfile--uoplaywavany"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(Any)`

**Параметри:** `file` (Any/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8747d5e23e05a90a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "playwav": return new InjectionValue(bridge.PlayWav(Text(0)));
```

<a name="entry-api-uo-playwav-uoplaywavfile--uoplaywavstring"></a>
#### `UO.PlayWav(file)` — `UO.PlayWav(String)`

**Параметри:** `file` (Any/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.PlayWav`](Runtime-Helpers-0#helper-0c56c2e0e2c64b21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`](Runtime-Helpers-C#helper-c05195e3122cc807): `bridge.PlayWav(file)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file) => bridge.PlayWav(file);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poison"></a>

[Українська](UO-Commands-24#entry-api-uo-poison) · [Русский](RU-UO-Commands-24#entry-api-uo-poison) · [English](EN-UO-Commands-19#entry-api-uo-poison) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poison) · [Français](FR-UO-Commands-21#entry-api-uo-poison) · [Italiano](IT-UO-Commands-20#entry-api-uo-poison) · [Español](ES-UO-Commands-20#entry-api-uo-poison) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poison) · [日本語](JA-UO-Commands-22#entry-api-uo-poison) · [한국어](KO-UO-Commands-21#entry-api-uo-poison)

<a name="entry-api-uo-poison-uopoison"></a>
## UO.Poison

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-poison-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Poison();
void UO.Poison(object? target);
```

Використовує досвід Poisoning, при необхідності на заданій меті.

<a name="entry-api-uo-poison-параметри"></a>
### Параметри

- `target` — Необов'язковий serial/аліас цілі. Без аргументів - тільки UseSkill("Poisoning"). З аргументом - UseSkillAtTarget("Poisoning", target).

<a name="entry-api-uo-poison-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-poison-поведінка"></a>
### Поведінка

- Зареєстрована legacy-команда не є getter опору отрути або стану отруєння. Гілка викликає навичку та відкидає її 1/0.
- У формі з метою UseSkillAtTarget перевіряє позитивний serial, готує ціль до запиту навички; при неприйнятому навичці скасовує target. Отруєння цілі сервером не гарантується.

<a name="entry-api-uo-poison-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-poison-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Poison");
UO.Poison();
```

<a name="entry-api-uo-poison-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Використовує досвід Poisoning, при необхідності на заданій меті.

```csharp
UO.Poison();
```

<a name="entry-api-uo-poison-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Зареєстрована legacy-команда не є getter опору отрути або стану отруєння. Гілка викликає навичку та відкидає її 1/0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-poison-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У формі з метою UseSkillAtTarget перевіряє позитивний serial, готує ціль до запиту навички; при неприйнятому навичці скасовує target. Отруєння цілі сервером не гарантується.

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
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-poison-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-poison-uopoison--uopoison"></a>
#### `UO.Poison()` — `UO.Poison()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-F#helper-f777f9c0ed1a103c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<a name="entry-api-uo-poison-uopoisontarget--uopoisonany"></a>
#### `UO.Poison(target)` — `UO.Poison(Any)`

**Параметри:** `target` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-F#helper-f777f9c0ed1a103c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poisonresist"></a>

[Українська](UO-Commands-24#entry-api-uo-poisonresist) · [Русский](RU-UO-Commands-25#entry-api-uo-poisonresist) · [English](EN-UO-Commands-19#entry-api-uo-poisonresist) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poisonresist) · [Français](FR-UO-Commands-21#entry-api-uo-poisonresist) · [Italiano](IT-UO-Commands-20#entry-api-uo-poisonresist) · [Español](ES-UO-Commands-20#entry-api-uo-poisonresist) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poisonresist) · [日本語](JA-UO-Commands-22#entry-api-uo-poisonresist) · [한국어](KO-UO-Commands-21#entry-api-uo-poisonresist)

<a name="entry-api-uo-poisonresist-uopoisonresist"></a>
## UO.PoisonResist

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-poisonresist-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PoisonResist();
```

Читає поле опору поточного персонажа: отрута.

<a name="entry-api-uo-poisonresist-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-poisonresist-повернене-значення"></a>
### Повернене значення

int - знакове значення статусу, -32768..32767 у моделі клієнта. Негативне значення зберігається. 0 буває реальним опором, відсутністю даних чи відсутнім/знищеним Player; GetResist також дає 0 для невідомого селектора Це не bool, ID, навички або межі опору. 1 означає один пункт, а чи не успішне виконання.

<a name="entry-api-uo-poisonresist-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читання в ігровому потоці бере Player. PoisonResistance, якщо поточний Player існує і не знищений; інакше 0. Екіпірування не перебирається, бонуси не перераховуються, статус не запитується, очікування поновлення немає. Присутня примара не дорівнює знищеному Player.
- Стихійні поля приходять у розширеному CharacterStatus (0x11), type >= 4. Сама команда не перевіряє епоху сервера. Компактний/старий статус без цих полів залишає попередній кеш; у нового Player вихідно 0. Опір отрути не є прапор Poisoned; це також не навик Resisting Spells.
- CharacterStatus перевіряє обов'язкове тіло до зміни імені, здоров'я та власних характеристик, потім переводить кожне слово опору у знаковий Int16. Обрізане обов'язкове тіло не змінює попередні дані. Необов'язковий хвіст type 6 зберігає колишні правила; команди опорів не читають із нього максимальні межі.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди. C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-poisonresist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-poisonresist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PoisonResist();
UO.Print("PoisonResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-poisonresist-1-вивести-збережене-значення---прямий-скрипт"></a>
#### 1. Вивести збережене значення - прямий скрипт

**Параметри та порядок виконання:**

- value зберігає результат одного дзвінка. Convert.ToString форматує число для журналу. Аргументів нема: читається свій персонаж.

```csharp
var value = UO.PoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-poisonresist-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- Між before та after стоїть UO.Wait(500) мілісекунд; Відмінність може бути негативною. Проміжні оновлення можуть бути пропущені. Пауза відноситься, наприклад, не до затримки API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PoisonResist();
    await Delay(500);
    var after = UO.PoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-poisonresist-3-повна-функція-перевірки-мінімального-опору--клас-сценарію"></a>
#### 3. Повна функція перевірки мінімального опору – клас сценарію

**Параметри та порядок виконання:**

- minimum = 50 - приклад вимоги, не межа клієнта. ResistanceAtLeast відкидає відсутній Player, читає одне значення і повертає bool: true або false за умовою value >= minimum. Сам опір не bool. Функцію повністю оголошено нижче.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.PoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-poisonresist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-poisonresist-uopoisonresist--uopoisonresist"></a>
#### `UO.PoisonResist()` — `UO.PoisonResist()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a6a1e8c278b5c4b6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "poisonresist": return new InjectionValue(bridge.PoisonResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-poisoned"></a>

[Українська](UO-Commands-24#entry-api-uo-poisoned) · [Русский](RU-UO-Commands-25#entry-api-uo-poisoned) · [English](EN-UO-Commands-19#entry-api-uo-poisoned) · [Deutsch](DE-UO-Commands-20#entry-api-uo-poisoned) · [Français](FR-UO-Commands-21#entry-api-uo-poisoned) · [Italiano](IT-UO-Commands-20#entry-api-uo-poisoned) · [Español](ES-UO-Commands-20#entry-api-uo-poisoned) · [繁體中文](ZH-TW-UO-Commands-18#entry-api-uo-poisoned) · [日本語](JA-UO-Commands-22#entry-api-uo-poisoned) · [한국어](KO-UO-Commands-21#entry-api-uo-poisoned)

<a name="entry-api-uo-poisoned-uopoisoned"></a>
## UO.Poisoned

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-poisoned-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Poisoned();
int UO.Poisoned(object? id);
```

Перевіряє отруєння персонажа.

<a name="entry-api-uo-poisoned-параметри"></a>
### Параметри

- `id` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-poisoned-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана), 0 (умова не виконано). Це числовий прапор: в C# перевіряйте result != 0 або result == 0. Пряме порівняння int з true/false та if (result) неприпустимо. "1" - "mobile" має "IsPoisoned", "0" - прапора немає або "mobile" немає. Ступінь отрути і час, що залишився, не повертаються.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-poisoned-поведінка"></a>
### Поведінка

- Читає локальну модель: не відкриває target, не вимагає status, не змінює прапор і не відправляє пакет. Знищений об'єкт вважається відсутнім ще до видалення запису зі словника.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.
- Для Poisoned/Flying враховується версія протоколу: до 7.0.0.0 біт 0x04 означає отруту; починаючи з 7.0.0.0 він означає політ, а отрута зберігається окремо. Політ не обчислюється із Z.

<a name="entry-api-uo-poisoned-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-poisoned-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Poisoned();
UO.Print("Poisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-poisoned-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active зберігає результат один раз; true і false задають дві гілки. Print лише виводить приклад повідомлення.

```csharp
var active = UO.Poisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-poisoned-2-вибраний-обєкт-та-повна-функція-readstate--функція-сценарію"></a>
#### 2. Вибраний об'єкт та повна функція ReadState — функція сценарію

**Параметри та порядок виконання:**

- lasttarget — вибраний раніше об'єкт. Exists перевіряє його наявність. obj - єдиний параметр ReadState; функція повертає результат команди без зміни. Її визначення входить у код, що копіюється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Poisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-poisoned-3-помітити-зміну-за-півсекунди---клас-сценарію"></a>
#### 3. Помітити зміну за півсекунди - клас сценарію

**Параметри та порядок виконання:**

- Два виклики без аргументів читають self, UO.Wait(500) задає 500 мілісекунд. Порівнюються два знімки; проміжні переходи можуть бути пропущені. Нескінченного очікування немає.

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
        var before = UO.Poisoned();
        await Delay(500);
        var after = UO.Poisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-poisoned-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-poisoned-uopoisoned--uopoisoned"></a>
#### `UO.Poisoned()` — `UO.Poisoned()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Poisoned`](Runtime-Helpers-A#helper-aebaaef72362cdc2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Poisoned() => bridge.Poisoned(bridge.Self);
```

<a name="entry-api-uo-poisoned-uopoisonedid--uopoisonedany"></a>
#### `UO.Poisoned(id)` — `UO.Poisoned(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Poisoned`](Runtime-Helpers-0#helper-0feaad28418eed56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Poisoned(InjectionValue id) => bridge.Poisoned(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-predicteddirection"></a>

<a name="entry-api-uo-predicteddirection-uopredicteddirection"></a>
## UO.PredictedDirection

[Українська](UO-Topic-movement-Part-2#uo-predicteddirection) · [Русский](RU-UO-Topic-movement-Part-2#uo-predicteddirection) · [English](EN-UO-Topic-movement-Part-2#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predicteddirection) · [Français](FR-UO-Topic-movement-Part-2#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predicteddirection) · [Español](ES-UO-Topic-movement-Part-2#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predicteddirection) · [日本語](JA-UO-Topic-movement-Part-2#uo-predicteddirection) · [한국어](KO-UO-Topic-movement-Part-2#uo-predicteddirection)

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-c-сигнатури"></a>
<a name="entry-api-uo-predicteddirection-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedDirection();
```

Читає прогнозовану сторону напряму після вже поставлених у чергу кроків персонажа.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-параметри"></a>
<a name="entry-api-uo-predicteddirection-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-повернене-значення"></a>
<a name="entry-api-uo-predicteddirection-повернене-значення"></a>
### Повернене значення

int напрямки 0..7, без біта бігу. 0 - північ чи відсутність персонажа.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-поведінка"></a>
<a name="entry-api-uo-predicteddirection-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- Напрямки світу: 0 північ, 1 північний схід, 2 схід, 3 південний схід, 4 південь, 5 південний захід, 6 захід, 7 північний захід. Ізометричний екран. Direction.Mask прибирає прапор бігу; швидкість не повертається.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-самостійні-c-скрипти"></a>
<a name="entry-api-uo-predicteddirection-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-простий-приклад"></a>
<a name="entry-api-uo-predicteddirection-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-1-прочитати-один-компонент---прямий-скрипт"></a>
<a name="entry-api-uo-predicteddirection-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
<a name="entry-api-uo-predicteddirection-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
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

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-3-повна-функція-порівняння---клас-сценарію"></a>
<a name="entry-api-uo-predicteddirection-3-повна-функція-порівняння---клас-сценарію"></a>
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
<a name="entry-api-uo-predicteddirection-uo-predicteddirection-реалізація-команди"></a>
<a name="entry-api-uo-predicteddirection-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-predicteddirection-uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
<a name="entry-api-uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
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

<a name="entry-api-uo-predicteddirection-uo-predictedx"></a>


