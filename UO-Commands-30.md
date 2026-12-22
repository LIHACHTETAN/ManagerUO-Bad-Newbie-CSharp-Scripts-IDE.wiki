# Команди UO 30

<a name="entry-api-uo-tradecheck"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecheck) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecheck) · [English](EN-UO-Commands-23#entry-api-uo-tradecheck) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tradecheck) · [Français](FR-UO-Commands-25#entry-api-uo-tradecheck) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecheck) · [Español](ES-UO-Commands-24#entry-api-uo-tradecheck) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecheck) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecheck) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecheck)

<a name="entry-api-uo-tradecheck-uotradecheck"></a>
## UO.TradeCheck

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-tradecheck-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TradeCheck(object? windowIndex);
dynamic UO.TradeCheck(object? tradeNum, object? num);
int UO.TradeCheck(object? windowIndex, object? checkbox, object? stateValue);
```

Читає прапорці згоди; Трипараметрова форма також змінює власний прапорець.

<a name="entry-api-uo-tradecheck-параметри"></a>
### Параметри

- `windowIndex` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.
- `tradeNum` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.
- `num` - Тільки двопараметрова форма: 1 - свій прапорець, 2 - прапорець партнера; інші значення дають 0. TradeNum тут починається з 0.
- `checkbox` — Лише трипараметрова форма: 0 — свій прапорець, 1 — партнера. Чужий прапор лише читається; інше значення дає 0.
- `stateValue` — Тільки при checkbox=0: 0/false знімає згоду, будь-яке ненульове число/true включає. При checkbox=1 значення ігнорується.

<a name="entry-api-uo-tradecheck-повернене-значення"></a>
### Повернене значення

int: 1 (умова виконана) — вибраний прапорець встановлений; 0 (умова не виконано) - знято, вікно відсутня або сторона неправильна. У формі запису повертається стан, а чи не ознака успішної угоди: зняття прапорця повертає 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-tradecheck-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="entry-api-uo-tradecheck-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-tradecheck-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeCheck(0);
UO.Print("TradeCheck: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecheck-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- UO.TradeCheck(0) та UO.TradeCheck(0,1) читають свою згоду першого вікна; UO.TradeCheck(0,2) - чуже. Тут немає запису та немає автоматичного підтвердження.

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

<a name="entry-api-uo-tradecheck-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- UO.TradeCheck(0,0,false) знімає свою згоду. UO.TradeCheck(0,1,false) тільки читає згоду партнера: false не може змінити чужу сторону. Результат 0 після зняття очікуємо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
```

<a name="entry-api-uo-tradecheck-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var accepted = BothAccepted(0);
        if (Truth(Truth(accepted) == true))
        {
            UO.Print("Both boxes are checked; server completion is not known");
        }

        return null;
    }

    dynamic BothAccepted(dynamic index)
    {
        if (Truth(index < 0) || Truth(index >= UO.TradeCount()))
        {
            return false;
        }

        var own = UO.TradeCheck(index, 1);
        var other = UO.TradeCheck(index, 2);
        return Truth(Truth(own) == true) && Truth(Truth(other) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecheck-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-tradecheck-uotradecheckwindowindex--uotradecheckany"></a>
#### `UO.TradeCheck(windowIndex)` — `UO.TradeCheck(Any)`

**Параметри:** `windowIndex` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](Runtime-Helpers-3#helper-3de91eb0fe7f52a4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```

<a name="entry-api-uo-tradecheck-uotradechecktradenum-num--uotradecheckanyany"></a>
#### `UO.TradeCheck(tradeNum, num)` — `UO.TradeCheck(Any,Any)`

**Параметри:** `tradeNum` (Any), `num` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1432cb2754bd1f7b).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "tradecheck":

                    // The compatibility reader uses participants 1/2; the legacy

                    // one/three-argument forms use checkbox indices 0/1.

                    int tradeSide = Arg(1);

                    return new InjectionValue(tradeSide is 1 or 2

                        ? bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false) : 0);
```

<a name="entry-api-uo-tradecheck-uotradecheckwindowindex-checkbox-statevalue--uotradecheckanyanyany"></a>
#### `UO.TradeCheck(windowIndex, checkbox, stateValue)` — `UO.TradeCheck(Any,Any,Any)`

**Параметри:** `windowIndex` (Any), `checkbox` (Any), `stateValue` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](Runtime-Helpers-6#helper-66b335b0beda9251).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecontainer"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecontainer) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecontainer) · [English](EN-UO-Commands-23#entry-api-uo-tradecontainer) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tradecontainer) · [Français](FR-UO-Commands-25#entry-api-uo-tradecontainer) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecontainer) · [Español](ES-UO-Commands-24#entry-api-uo-tradecontainer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecontainer) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecontainer) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecontainer)

<a name="entry-api-uo-tradecontainer-uotradecontainer"></a>
## UO.TradeContainer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-tradecontainer-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.TradeContainer(object? windowIndex);
```

Повертає serial свого контейнера обміну як hex-рядок.

<a name="entry-api-uo-tradecontainer-параметри"></a>
### Параметри

- `windowIndex` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.

<a name="entry-api-uo-tradecontainer-повернене-значення"></a>
### Повернене значення

string: hex виду "0x40000011"; "0x00000000" за відсутності вікна. Це ID свого контейнера, не bool і не пустий рядок.

<a name="entry-api-uo-tradecontainer-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="entry-api-uo-tradecontainer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-tradecontainer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeContainer(0);
UO.Print("TradeContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecontainer-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.TradeContainer(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecontainer-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeContainer(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradecontainer-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeContainer(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecontainer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-tradecontainer-uotradecontainerwindowindex--uotradecontainerany"></a>
#### `UO.TradeContainer(windowIndex)` — `UO.TradeContainer(Any)`

**Параметри:** `windowIndex` (Any)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeContainer`](Runtime-Helpers-3#helper-3e1aa8178a082c81).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`](Runtime-Helpers-2#helper-278d1f2efa1df76b): `bridge.TradeContainer(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecount"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecount) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecount) · [English](EN-UO-Commands-23#entry-api-uo-tradecount) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradecount) · [Français](FR-UO-Commands-25#entry-api-uo-tradecount) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecount) · [Español](ES-UO-Commands-24#entry-api-uo-tradecount) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecount) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecount) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecount)

<a name="entry-api-uo-tradecount-uotradecount"></a>
## UO.TradeCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-tradecount-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TradeCount();
```

Повертає кількість відкритих вікон обміну.

<a name="entry-api-uo-tradecount-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-tradecount-повернене-значення"></a>
### Повернене значення

int: кількість вікон від 0. Ця кількість, а не bool; використовуйте > 0 для перевірки наявності.

<a name="entry-api-uo-tradecount-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="entry-api-uo-tradecount-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-tradecount-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeCount();
UO.Print("TradeCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecount-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecount-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- before/after — два окремі знімки з інтервалом 500 мілісекунд. Пауза не чекає на конкретний обмін; між читаннями стан може змінитися кілька разів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.TradeCount();
    await Delay(500);
    var after = UO.TradeCount();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tradecount-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.TradeCount();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecount-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-tradecount-uotradecount--uotradecount"></a>
#### `UO.TradeCount()` — `UO.TradeCount()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCount`](Runtime-Helpers-4#helper-4e892098d58c7d3b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradename"></a>

[Українська](UO-Commands-30#entry-api-uo-tradename) · [Русский](RU-UO-Commands-30#entry-api-uo-tradename) · [English](EN-UO-Commands-23#entry-api-uo-tradename) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradename) · [Français](FR-UO-Commands-25#entry-api-uo-tradename) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradename) · [Español](ES-UO-Commands-24#entry-api-uo-tradename) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradename) · [日本語](JA-UO-Commands-27#entry-api-uo-tradename) · [한국어](KO-UO-Commands-25#entry-api-uo-tradename)

<a name="entry-api-uo-tradename-uotradename"></a>
## UO.TradeName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-tradename-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.TradeName(object? windowIndex);
```

Повертає ім'я партнера із вікна обміну за індексом від нуля.

<a name="entry-api-uo-tradename-параметри"></a>
### Параметри

- `windowIndex` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.

<a name="entry-api-uo-tradename-повернене-значення"></a>
### Повернене значення

string: збережене ім'я партнера; порожній рядок за відсутності вікна/імені. Назва предмета-контейнера не використовується.

<a name="entry-api-uo-tradename-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="entry-api-uo-tradename-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-tradename-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeName(0);
UO.Print("TradeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradename-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.TradeName(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradename-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradename-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "";
        }

        return UO.TradeName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradename-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-tradename-uotradenamewindowindex--uotradenameany"></a>
#### `UO.TradeName(windowIndex)` — `UO.TradeName(Any)`

**Параметри:** `windowIndex` (Any)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeName`](Runtime-Helpers-A#helper-a38dd701b305e764).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`](Runtime-Helpers-3#helper-30d163f0a3f82410): `bridge.TradeName(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradeopponent"></a>

[Українська](UO-Commands-30#entry-api-uo-tradeopponent) · [Русский](RU-UO-Commands-30#entry-api-uo-tradeopponent) · [English](EN-UO-Commands-23#entry-api-uo-tradeopponent) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradeopponent) · [Français](FR-UO-Commands-25#entry-api-uo-tradeopponent) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradeopponent) · [Español](ES-UO-Commands-24#entry-api-uo-tradeopponent) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradeopponent) · [日本語](JA-UO-Commands-27#entry-api-uo-tradeopponent) · [한국어](KO-UO-Commands-25#entry-api-uo-tradeopponent)

<a name="entry-api-uo-tradeopponent-uotradeopponent"></a>
## UO.TradeOpponent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-tradeopponent-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.TradeOpponent(object? windowIndex);
```

Повертає serial контейнер партнера як hex-рядок; це не ID персонажа.

<a name="entry-api-uo-tradeopponent-параметри"></a>
### Параметри

- `windowIndex` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.

<a name="entry-api-uo-tradeopponent-повернене-значення"></a>
### Повернене значення

string: hex serial чужого контейнера ID2; "0x00000000" за відсутності вікна. Для ID персонажа використовуйте GetTradeOpponent(index + 1).

<a name="entry-api-uo-tradeopponent-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="entry-api-uo-tradeopponent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-tradeopponent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeOpponent(0);
UO.Print("TradeOpponent: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradeopponent-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.TradeOpponent(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradeopponent-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradeopponent-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeOpponent(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradeopponent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-tradeopponent-uotradeopponentwindowindex--uotradeopponentany"></a>
#### `UO.TradeOpponent(windowIndex)` — `UO.TradeOpponent(Any)`

**Параметри:** `windowIndex` (Any)

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeOpponent`](Runtime-Helpers-E#helper-e3e25cb332a4d5d1).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uoamessage"></a>

[Українська](UO-Commands-30#entry-api-uo-uoamessage) · [Русский](RU-UO-Commands-30#entry-api-uo-uoamessage) · [English](EN-UO-Commands-23#entry-api-uo-uoamessage) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uoamessage) · [Français](FR-UO-Commands-25#entry-api-uo-uoamessage) · [Italiano](IT-UO-Commands-24#entry-api-uo-uoamessage) · [Español](ES-UO-Commands-24#entry-api-uo-uoamessage) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uoamessage) · [日本語](JA-UO-Commands-27#entry-api-uo-uoamessage) · [한국어](KO-UO-Commands-25#entry-api-uo-uoamessage)

<a name="entry-api-uo-uoamessage-uouoamessage"></a>
## UO.UOAMessage

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-uoamessage-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UOAMessage(object? text);
```

Друкує локальне повідомлення ClassicUO з ​​hue, встановленим UO.FontColor. Підходить для повідомлень скрипту про запаси, стан маршруту або завершення етапу.

<a name="entry-api-uo-uoamessage-параметри"></a>
### Параметри

<a name="entry-api-uo-uoamessage-повернене-значення"></a>
### Повернене значення

void: не повертає текст, індекс журналу або true/false. Виклик здійснює локальний висновок; підтвердження відображення, що повертається, немає.

<a name="entry-api-uo-uoamessage-поведінка"></a>
### Поведінка

- Використовує state.FontColor поточного runtime, спочатку 0x03B2. Запис проходить через нижню область повідомлень та журнал клієнта, а також виведення IDE.
- Не надсилає промову на сервер, не викликає спливаюче вікно, не надсилає повідомлення іншому гравцю. Звичайний UO.Print має власний колір.
- Для кольору одного повідомлення без зміни state.FontColor можна використовувати UO.Print(text,color).

<a name="entry-api-uo-uoamessage-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-uoamessage-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком і не повертає значення (`void`). Текст повідомлення наведено безпосередньо у виклику.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="entry-api-uo-uoamessage-1-виділити-попередження-про-запаси--прямий-скрипт"></a>
#### 1. Виділити попередження про запаси – прямий скрипт

**Параметри та порядок виконання:**

- 0x0021 - індекс hue; підсумковий відтінок залежить від файлів hues клієнта. Повідомлення видно локально; його не вимовляє персонаж.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uoamessage-2-загальна-процедура-кольорового-повідомлення--функція-сценарію"></a>
#### 2. Загальна процедура кольорового повідомлення – функція сценарію

**Параметри та порядок виконання:**

- Повна Notice приймає текст та hue. Останній встановлений hue залишається для наступного UOAMessage цього runtime. Вбудованого FontColor() для читання тут немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="entry-api-uo-uoamessage-3-повернутися-до-відомого-базового-кольору--клас-сценарію"></a>
#### 3. Повернутися до відомого базового кольору – клас сценарію

**Параметри та порядок виконання:**

- 0x03B2 - початкове значення FontColor нового runtime. Finally повертає саме обрану базу при звичайному завершенні/оброблюваної помилки; воно не відновлює невідоме колишнє значення.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uoamessage-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uosay"></a>

[Українська](UO-Commands-30#entry-api-uo-uosay) · [Русский](RU-UO-Commands-30#entry-api-uo-uosay) · [English](EN-UO-Commands-23#entry-api-uo-uosay) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uosay) · [Français](FR-UO-Commands-25#entry-api-uo-uosay) · [Italiano](IT-UO-Commands-24#entry-api-uo-uosay) · [Español](ES-UO-Commands-25#entry-api-uo-uosay) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uosay) · [日本語](JA-UO-Commands-27#entry-api-uo-uosay) · [한국어](KO-UO-Commands-25#entry-api-uo-uosay)

<a name="entry-api-uo-uosay-uouosay"></a>
## UO.UOSay

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-uosay-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UOSay(object? text);
```

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.

<a name="entry-api-uo-uosay-параметри"></a>
### Параметри

<a name="entry-api-uo-uosay-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-uosay-поведінка"></a>
### Поведінка

- Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для старішої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-uosay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-uosay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="entry-api-uo-uosay-1-звернутися-до-банкіра---прямий-скрипт"></a>
#### 1. Звернутися до банкіра - прямий скрипт

**Параметри та порядок виконання:**

- Connected перевіряється до відправлення. bank - один рядок промови, а не ім'я API. Для відкриття банку зазвичай потрібен підходящий NPC поблизу; Якщо сервер використовує іншу фразу, замініть її.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosay-2-команда-обраному-на-імя-вихованця---функція-сценарію"></a>
#### 2. Команда обраному на ім'я вихованця - функція сценарію

**Параметри та порядок виконання:**

- petName - ім'я вашого вихованця, тут Shadow. З нього складається один рядок Shadow follow me. Це наказ вихованцю слідувати за вами, а не UO.Follow, яка рухає вашого персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosay-3-попросити-банк-лише-за-перевантаження--клас-сценарію"></a>
#### 3. Попросити банк лише за перевантаження — клас сценарію

**Параметри та порядок виконання:**

- RequestBankIfHeavy перевіряє підключення та достовірний позитивний максимум ваги. Тільки при перевантаженні відправляє bank та повертає 1 як ознаку відправленого запиту. 0 — запит не надіслано. Цей результат належить помічнику, а чи не команді промови.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uosay-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-uosay-uouosaytext--uouosayany"></a>
#### `UO.UOSay(text)` — `UO.UOSay(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-582011eed19aca09).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uosaycolor"></a>

[Українська](UO-Commands-30#entry-api-uo-uosaycolor) · [Русский](RU-UO-Commands-30#entry-api-uo-uosaycolor) · [English](EN-UO-Commands-23#entry-api-uo-uosaycolor) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uosaycolor) · [Français](FR-UO-Commands-25#entry-api-uo-uosaycolor) · [Italiano](IT-UO-Commands-24#entry-api-uo-uosaycolor) · [Español](ES-UO-Commands-25#entry-api-uo-uosaycolor) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uosaycolor) · [日本語](JA-UO-Commands-27#entry-api-uo-uosaycolor) · [한국어](KO-UO-Commands-25#entry-api-uo-uosaycolor)

<a name="entry-api-uo-uosaycolor-uouosaycolor"></a>
## UO.UOSayColor

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-uosaycolor-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UOSayColor(object? text, object? color);
```

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.

<a name="entry-api-uo-uosaycolor-параметри"></a>
### Параметри

- `color` — UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Чи не плутайте з graphic/type. 0x0044 у прикладі - вибраний hue. Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для більш старої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.

<a name="entry-api-uo-uosaycolor-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-uosaycolor-поведінка"></a>
### Поведінка

- Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для старішої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-uosaycolor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-uosaycolor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="entry-api-uo-uosaycolor-1-звернутися-до-банкіра---прямий-скрипт"></a>
#### 1. Звернутися до банкіра - прямий скрипт

**Параметри та порядок виконання:**

- Connected перевіряється до відправлення. bank - один рядок промови, а не ім'я API. Для відкриття банку зазвичай потрібен підходящий NPC поблизу; Якщо сервер використовує іншу фразу, замініть її.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosaycolor-2-команда-обраному-на-імя-вихованця---функція-сценарію"></a>
#### 2. Команда обраному на ім'я вихованця - функція сценарію

**Параметри та порядок виконання:**

- petName - ім'я вашого вихованця, тут Shadow. З нього складається один рядок Shadow follow me. Це наказ вихованцю слідувати за вами, а не UO.Follow, яка рухає вашого персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosaycolor-3-попросити-банк-лише-за-перевантаження--клас-сценарію"></a>
#### 3. Попросити банк лише за перевантаження — клас сценарію

**Параметри та порядок виконання:**

- RequestBankIfHeavy перевіряє підключення та достовірний позитивний максимум ваги. Тільки при перевантаженні відправляє bank та повертає 1 як ознаку відправленого запиту. 0 — запит не надіслано. Цей результат належить помічнику, а чи не команді промови.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uosaycolor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-uosaycolor-uouosaycolortext-color--uouosaycoloranyany"></a>
#### `UO.UOSayColor(text, color)` — `UO.UOSayColor(Any,Any)`

**Параметри:** `text` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b6f1a0b6298c4afc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-undress"></a>

[Українська](UO-Commands-30#entry-api-uo-undress) · [Русский](RU-UO-Commands-30#entry-api-uo-undress) · [English](EN-UO-Commands-23#entry-api-uo-undress) · [Deutsch](DE-UO-Commands-25#entry-api-uo-undress) · [Français](FR-UO-Commands-25#entry-api-uo-undress) · [Italiano](IT-UO-Commands-24#entry-api-uo-undress) · [Español](ES-UO-Commands-25#entry-api-uo-undress) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-undress) · [日本語](JA-UO-Commands-27#entry-api-uo-undress) · [한국어](KO-UO-Commands-25#entry-api-uo-undress)

<a name="entry-api-uo-undress-uoundress"></a>
## UO.Undress

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-undress-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Undress();
```

Знімає одяг та обладунки з шарів 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Руки, волосся, бороду, рюкзак, верхова тварина та банк не торкається.

<a name="entry-api-uo-undress-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-undress-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана) - локальна операція прийнята, 0 (умова не виконано) - відмова. Це не підтвердження сервера, не ID і не кількість. Сервер може відмовити пізніше; перевіряйте фактичне екіпірування після відповіді.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-undress-поведінка"></a>
### Поведінка

- Потрібні завантажені предмети та вільна рука перетягування. При знятті потрібен справжній наплічник self: запасний GrabBag не використовується. Невідомі, знищені та невідповідні речі дають відмову. Чужі предмети не можна зняти через UnequipItems. Набір не є атомарною транзакцією.
- EquipItems/UnequipItems застосовують DressSpeed після прийнятої операції перед наступним елементом; Disarm/Undress – після кожного зайнятого шару. Зняття додатково дотримується DropDelay при прийнятому перенесенні. Однойменні налаштування інших runtime не змінюються; прискорення не скасовує обмеження сервера.
- Невірна форма виклику, невідоме ім'я шару або значення, що не переводиться в число, можуть викликати помилку скрипту замість 0. Знімок екіпірування містить лише завантажені дані. У помічнику ChangeAndConfirm layer=1 — права рука: для іншої речі передайте її реальний шар.
- Для масиву 1 означає, що прийнято всі перелічені операції; при будь-якій відмові повертається 0. Інші елементи все одно обробляються, відкату немає. Порожній масив дає 1 без дій. Disarm/Undress дають 1 також при вже порожніх потрібних шарах; часткова відмова дає 0.
- [UO.EquipItems](UO-Commands-07#entry-api-uo-equipitems) · [UO.UnequipItems](UO-Commands-30#entry-api-uo-unequipitems) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed) · [UO.DropDelay](UO-Commands-06#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](UO-Commands-24#entry-api-uo-objatlayerex)

<a name="entry-api-uo-undress-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-undress-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Undress();
UO.Print("Undress: " + Convert.ToString(result));
```

<a name="entry-api-uo-undress-1-undress--один-вибраний-предмет-або-шар--прямий-скрипт"></a>
#### 1. Undress — Один вибраний предмет або шар — прямий скрипт

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну річ у грі: lasttarget - її ID. У прикладі Equip/WearItem шар 1 вимагає зброю правої руки. Unequip(1) знімає праву руку; Disarm/Undress працюють зі своїми фіксованими шарами. Після відмови немає автоматичних повторів.

```csharp
return UO.Undress();
```

<a name="entry-api-uo-undress-2-undress--два-предмети-та-збережені-id--функція-сценарію"></a>
#### 2. Undress — Два предмети та збережені ID — функція сценарію

**Параметри та порядок виконання:**

- Для надягання 0x0F5E — приклад меча, 0x1B76 — приклад щита. FindType шукає їх серед завантажених речей рюкзака, ASC перетворює повернутий hex-ID. Для зняття читаються власні поточні верстви. Якщо потрібної речі нема, сценарій завершується. Масив зберігає два ID; кожен предмет переноситься цілком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(5, UO.Self());
    var second = UO.ObjAtLayerEx(4, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Undress();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-undress-3-undress--повна-функція-з-обмеженим-очікуванням--клас-сценарію"></a>
#### 3. Undress — Повна функція з обмеженим очікуванням — клас сценарію

**Параметри та порядок виконання:**

- ChangeAndConfirm виконує команду один раз. Потім до ?20? раз перевіряє фактичний стан з паузою ?100? мс. 1 — перевірка побачила очікуваний стан, 0 — відмова або очікування. Це результат нашого помічника, не нова вбудована команда. Сам виклик операції також може зайняти час.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Undress())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(16) + 1)];
        layers[0] = 3;
        layers[1] = 4;
        layers[2] = 5;
        layers[3] = 6;
        layers[4] = 7;
        layers[5] = 8;
        layers[6] = 10;
        layers[7] = 12;
        layers[8] = 13;
        layers[9] = 14;
        layers[10] = 17;
        layers[11] = 18;
        layers[12] = 19;
        layers[13] = 20;
        layers[14] = 22;
        layers[15] = 23;
        layers[16] = 24;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-undress-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-undress-uoundress--uoundress"></a>
#### `UO.Undress()` — `UO.Undress()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Undress`](Runtime-Helpers-F#helper-f0d77fe7952b4f1e).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(dressLayers, "Clothing removed.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Undress()

            => Unequip(dressLayers, "Clothing removed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unequip"></a>

[Українська](UO-Commands-30#entry-api-uo-unequip) · [Русский](RU-UO-Commands-30#entry-api-uo-unequip) · [English](EN-UO-Commands-23#entry-api-uo-unequip) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unequip) · [Français](FR-UO-Commands-25#entry-api-uo-unequip) · [Italiano](IT-UO-Commands-25#entry-api-uo-unequip) · [Español](ES-UO-Commands-25#entry-api-uo-unequip) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unequip) · [日本語](JA-UO-Commands-27#entry-api-uo-unequip) · [한국어](KO-UO-Commands-25#entry-api-uo-unequip)

<a name="entry-api-uo-unequip-uounequip"></a>
## UO.Unequip

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-unequip-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Unequip(object? layer);
```

Знімає свою річ із вказаного шару у власний рюкзак.

<a name="entry-api-uo-unequip-параметри"></a>
### Параметри

- `layer` — Номер шару, наприклад 1 — права рука, 2 — ліва. Equip та Unequip також приймають ім'я шару, наприклад "Rhand". WearItem використовує числовий шар. Шар повинен збігатися з wearable шаром предмета; це не graphic і не ID.

<a name="entry-api-uo-unequip-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана) - локальна операція прийнята, 0 (умова не виконано) - відмова. Це не підтвердження сервера, не ID і не кількість. Сервер може відмовити пізніше; перевіряйте фактичне екіпірування після відповіді.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-unequip-поведінка"></a>
### Поведінка

- Потрібні завантажені предмети та вільна рука перетягування. При знятті потрібен справжній наплічник self: запасний GrabBag не використовується. Невідомі, знищені та невідповідні речі дають відмову. Чужі предмети не можна зняти через UnequipItems. Набір не є атомарною транзакцією.
- EquipItems/UnequipItems застосовують DressSpeed після прийнятої операції перед наступним елементом; Disarm/Undress – після кожного зайнятого шару. Зняття додатково дотримується DropDelay при прийнятому перенесенні. Однойменні налаштування інших runtime не змінюються; прискорення не скасовує обмеження сервера.
- Невірна форма виклику, невідоме ім'я шару або значення, що не переводиться в число, можуть викликати помилку скрипту замість 0. Знімок екіпірування містить лише завантажені дані. У помічнику ChangeAndConfirm layer=1 — права рука: для іншої речі передайте її реальний шар.
- [UO.EquipItems](UO-Commands-07#entry-api-uo-equipitems) · [UO.UnequipItems](UO-Commands-30#entry-api-uo-unequipitems) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed) · [UO.DropDelay](UO-Commands-06#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](UO-Commands-24#entry-api-uo-objatlayerex)

<a name="entry-api-uo-unequip-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-unequip-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Unequip(1);
UO.Print("Unequip: " + Convert.ToString(result));
```

<a name="entry-api-uo-unequip-1-unequip--один-вибраний-предмет-або-шар--прямий-скрипт"></a>
#### 1. Unequip — Один вибраний предмет або шар — прямий скрипт

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну річ у грі: lasttarget - її ID. У прикладі Equip/WearItem шар 1 вимагає зброю правої руки. Unequip(1) знімає праву руку; Disarm/Undress працюють зі своїми фіксованими шарами. Після відмови немає автоматичних повторів.

```csharp
return UO.Unequip(1);
```

<a name="entry-api-uo-unequip-2-unequip--два-предмети-та-збережені-id--функція-сценарію"></a>
#### 2. Unequip — Два предмети та збережені ID — функція сценарію

**Параметри та порядок виконання:**

- Для надягання 0x0F5E — приклад меча, 0x1B76 — приклад щита. FindType шукає їх серед завантажених речей рюкзака, ASC перетворює повернутий hex-ID. Для зняття читаються власні поточні верстви. Якщо потрібної речі нема, сценарій завершується. Масив зберігає два ID; кожен предмет переноситься цілком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Unequip(1);
    var secondOk = UO.Unequip(2);
    return firstOk != 0 && secondOk != 0;
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequip-3-unequip--повна-функція-з-обмеженим-очікуванням--клас-сценарію"></a>
#### 3. Unequip — Повна функція з обмеженим очікуванням — клас сценарію

**Параметри та порядок виконання:**

- ChangeAndConfirm виконує команду один раз. Потім до ?20? раз перевіряє фактичний стан з паузою ?100? мс. 1 — перевірка побачила очікуваний стан, 0 — відмова або очікування. Це результат нашого помічника, не нова вбудована команда. Сам виклик операції також може зайняти час.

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
        var item = UO.ObjAtLayerEx(1, UO.Self());
        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.Unequip(layer))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unequip-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-unequip-uounequiplayer--uounequipany"></a>
#### `UO.Unequip(layer)` — `UO.Unequip(Any)`

**Параметри:** `layer` (Any/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-5d39f42d4dfb3cb8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "unequip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)));
```

<a name="entry-api-uo-unequip-uounequiplayer--uounequipstring"></a>
#### `UO.Unequip(layer)` — `UO.Unequip(String)`

**Параметри:** `layer` (Any/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-A#helper-a5cd17d603d3b216).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Unequip(string layer) => bridge.Unequip(ConvertLayer(layer));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unequipitems"></a>

[Українська](UO-Commands-30#entry-api-uo-unequipitems) · [Русский](RU-UO-Commands-30#entry-api-uo-unequipitems) · [English](EN-UO-Commands-23#entry-api-uo-unequipitems) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unequipitems) · [Français](FR-UO-Commands-25#entry-api-uo-unequipitems) · [Italiano](IT-UO-Commands-25#entry-api-uo-unequipitems) · [Español](ES-UO-Commands-25#entry-api-uo-unequipitems) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [日本語](JA-UO-Commands-27#entry-api-uo-unequipitems) · [한국어](KO-UO-Commands-26#entry-api-uo-unequipitems)

<a name="entry-api-uo-unequipitems-uounequipitems"></a>
## UO.UnequipItems

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-unequipitems-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.UnequipItems(object? items);
```

Знімає перелічені власні одягнені речі у рюкзак. ID чужої речі не знімає вашу річ з того ж шару.

<a name="entry-api-uo-unequipitems-параметри"></a>
### Параметри

- `items` — Обов'язковий ID або масив ID предметів. Елементи масиву - числа або числові hex-рядки. Поодинокий аргумент також приймає "lasttarget"/ім'я AddObject. Для масиву використовуйте оголошення змінної items[1] для двох елементів з індексами 0 та 1. Передаються речі, а не номери шарів і не type.

<a name="entry-api-uo-unequipitems-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана) - локальна операція прийнята, 0 (умова не виконано) - відмова. Це не підтвердження сервера, не ID і не кількість. Сервер може відмовити пізніше; перевіряйте фактичне екіпірування після відповіді.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-unequipitems-поведінка"></a>
### Поведінка

- Потрібні завантажені предмети та вільна рука перетягування. При знятті потрібен справжній наплічник self: запасний GrabBag не використовується. Невідомі, знищені та невідповідні речі дають відмову. Чужі предмети не можна зняти через UnequipItems. Набір не є атомарною транзакцією.
- EquipItems/UnequipItems застосовують DressSpeed після прийнятої операції перед наступним елементом; Disarm/Undress – після кожного зайнятого шару. Зняття додатково дотримується DropDelay при прийнятому перенесенні. Однойменні налаштування інших runtime не змінюються; прискорення не скасовує обмеження сервера.
- Невірна форма виклику, невідоме ім'я шару або значення, що не переводиться в число, можуть викликати помилку скрипту замість 0. Знімок екіпірування містить лише завантажені дані. У помічнику ChangeAndConfirm layer=1 — права рука: для іншої речі передайте її реальний шар.
- Для масиву 1 означає, що прийнято всі перелічені операції; при будь-якій відмові повертається 0. Інші елементи все одно обробляються, відкату немає. Порожній масив дає 1 без дій. Disarm/Undress дають 1 також при вже порожніх потрібних шарах; часткова відмова дає 0.
- [UO.EquipItems](UO-Commands-07#entry-api-uo-equipitems) · [UO.UnequipItems](UO-Commands-30#entry-api-uo-unequipitems) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed) · [UO.DropDelay](UO-Commands-06#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](UO-Commands-24#entry-api-uo-objatlayerex)

<a name="entry-api-uo-unequipitems-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-unequipitems-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.UnequipItems(UO.ObjAtLayerEx(1, "self"));
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-unequipitems-1-unequipitems--один-вибраний-предмет-або-шар--прямий-скрипт"></a>
#### 1. UnequipItems — Один вибраний предмет або шар — прямий скрипт

**Параметри та порядок виконання:**

- Спочатку виберіть потрібну річ у грі: lasttarget - її ID. У прикладі Equip/WearItem шар 1 вимагає зброю правої руки. Unequip(1) знімає праву руку; Disarm/Undress працюють зі своїми фіксованими шарами. Після відмови немає автоматичних повторів.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.UnequipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequipitems-2-unequipitems--два-предмети-та-збережені-id--функція-сценарію"></a>
#### 2. UnequipItems — Два предмети та збережені ID — функція сценарію

**Параметри та порядок виконання:**

- Для надягання 0x0F5E — приклад меча, 0x1B76 — приклад щита. FindType шукає їх серед завантажених речей рюкзака, ASC перетворює повернутий hex-ID. Для зняття читаються власні поточні верстви. Якщо потрібної речі нема, сценарій завершується. Масив зберігає два ID; кожен предмет переноситься цілком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.UnequipItems(items);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequipitems-3-unequipitems--повна-функція-з-обмеженим-очікуванням--клас-сценарію"></a>
#### 3. UnequipItems — Повна функція з обмеженим очікуванням — клас сценарію

**Параметри та порядок виконання:**

- ChangeAndConfirm виконує команду один раз. Потім до ?20? раз перевіряє фактичний стан з паузою ?100? мс. 1 — перевірка побачила очікуваний стан, 0 — відмова або очікування. Це результат нашого помічника, не нова вбудована команда. Сам виклик операції також може зайняти час.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.UnequipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unequipitems-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-unequipitems-uounequipitemsitems--uounequipitemsany"></a>
#### `UO.UnequipItems(items)` — `UO.UnequipItems(Any)`

**Параметри:** `items` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-3681766f89a6de1f).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetarm"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetarm) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetarm) · [English](EN-UO-Commands-23#entry-api-uo-unsetarm) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetarm) · [Français](FR-UO-Commands-25#entry-api-uo-unsetarm) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetarm) · [Español](ES-UO-Commands-25#entry-api-uo-unsetarm) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetarm) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetarm) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetarm)

<a name="entry-api-uo-unsetarm-uounsetarm"></a>
## UO.UnsetArm

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-unsetarm-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UnsetArm(object? name);
```

Видаляє запис іменованого набору зброї, не роззброюючи персонажа.

<a name="entry-api-uo-unsetarm-параметри"></a>
### Параметри

- `name` - Строкове ім'я набору, наприклад "travel" або "battle". Імена нечутливі до регістру. Набори одягу та зброї зберігаються окремо: однакове ім'я допустиме в обох. Це не ID речі та не ім'я файлу. Тільки SetDress допускає відсутність імені: тоді записується окремий набір для DressSavedSet/EquipDressSet.

<a name="entry-api-uo-unsetarm-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; не привласнюйте результат і не порівнюйте його з true. Збереження та видалення змінюють запис, а не екіпірування.

<a name="entry-api-uo-unsetarm-поведінка"></a>
### Поведінка

- Одяг: шари 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Зброя: тільки 1 та 2. Волосся, борода, рюкзак, тварина та банк у ці набори не входять.
- Записуються конкретні serial вже завантажених речей у своїх шарах. Повторне збереження того самого імені замінює запис. Порожні шари теж мають сенс: при відновленні відповідний шар буде звільнений у власний рюкзак. Тому збережений повністю порожній набір знімає речі своїх прошарків.
- Набір зберігається в стані runtime. Сам виклик не створює файл і не гарантує перенесення набору в інший профіль або новий timer. Спочатку збережіть потрібний набір у стані. Завантаження/збереження загального стану клієнта – окремий механізм.
- Видалення стосується лише запису вибраного імені. Речі залишаються на персонажі, інші імена та інший вид наборів не торкаються. Повторне видалення відсутнього запису допустиме. У UnsetDress та UnsetArm ім'я обов'язкове.
- [UO.SetDress](UO-Commands-27#entry-api-uo-setdress) · [UO.Dress](UO-Commands-06#entry-api-uo-dress) · [UO.DressSavedSet](UO-Commands-06#entry-api-uo-dresssavedset) · [UO.SetArm](UO-Commands-26#entry-api-uo-setarm) · [UO.Arm](UO-Commands-02#entry-api-uo-arm) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed)
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-unsetarm-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-unsetarm-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UnsetArm");
UO.UnsetArm("battle");
```

<a name="entry-api-uo-unsetarm-1-пряме-використання--прямий-скрипт"></a>
#### 1. Пряме використання – прямий скрипт

**Параметри та порядок виконання:**

- Видаляється лише вказаний запис. Одяг/зброя не знімається.

```csharp
UO.UnsetArm("battle");
```

<a name="entry-api-uo-unsetarm-2-імена-та-режим-запиту--функція-сценарію"></a>
#### 2. Імена та режим запиту – функція сценарію

**Параметри та порядок виконання:**

- Імена travel та battle видаляються окремо. Одинакове ім'я іншого типу набору зберігається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

<a name="entry-api-uo-unsetarm-3-повний-допоміжний-сценарій---клас-сценарію"></a>
#### 3. Повний допоміжний сценарій - клас сценарію

**Параметри та порядок виконання:**

- CleanupSets — повністю оголошена процедура прибирання двох власних імен. prefix формує імена записів, не файлові шляхи.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetarm-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-unsetarm-uounsetarmname--uounsetarmstring"></a>
#### `UO.UnsetArm(name)` — `UO.UnsetArm(String)`

**Параметри:** `name` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetArm`](Runtime-Helpers-E#helper-e9e9969b9c5d6118).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](Runtime-Helpers-C#helper-c398e54996674988): `armSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Arm set removed.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetArm(string name)

        {

            armSets.Remove(name);

            SystemMessage("Arm set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetcatchbag"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetcatchbag) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetcatchbag) · [English](EN-UO-Commands-23#entry-api-uo-unsetcatchbag) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Français](FR-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Español](ES-UO-Commands-25#entry-api-uo-unsetcatchbag) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetcatchbag) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetcatchbag) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetcatchbag)

<a name="entry-api-uo-unsetcatchbag-uounsetcatchbag"></a>
## UO.UnsetCatchBag

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-unsetcatchbag-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UnsetCatchBag();
```

Очищує контейнер для прийому Grab.

<a name="entry-api-uo-unsetcatchbag-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-unsetcatchbag-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-unsetcatchbag-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-unsetcatchbag-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-unsetcatchbag-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UnsetCatchBag");
UO.UnsetCatchBag();
```

<a name="entry-api-uo-unsetcatchbag-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Очищує контейнер для прийому Grab.

```csharp
UO.UnsetCatchBag();
```

<a name="entry-api-uo-unsetcatchbag-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає UnsetReceivingContainer; bridge надає ReceivingContainer=0. Наступний Grab використовує рюкзак. Це не видалення сумки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
    return null;
}
```

<a name="entry-api-uo-unsetcatchbag-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetcatchbag-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-unsetcatchbag-uounsetcatchbag--uounsetcatchbag"></a>
#### `UO.UnsetCatchBag()` — `UO.UnsetCatchBag()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-1#helper-19d7a64d56d60a30).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetdress"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetdress) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetdress) · [English](EN-UO-Commands-23#entry-api-uo-unsetdress) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetdress) · [Français](FR-UO-Commands-26#entry-api-uo-unsetdress) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetdress) · [Español](ES-UO-Commands-25#entry-api-uo-unsetdress) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetdress) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetdress) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetdress)

<a name="entry-api-uo-unsetdress-uounsetdress"></a>
## UO.UnsetDress

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-unsetdress-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UnsetDress(object? name);
```

Видаляє запис іменованого набору одягу, не знімаючи речі.

<a name="entry-api-uo-unsetdress-параметри"></a>
### Параметри

- `name` - Строкове ім'я набору, наприклад "travel" або "battle". Імена нечутливі до регістру. Набори одягу та зброї зберігаються окремо: однакове ім'я допустиме в обох. Це не ID речі та не ім'я файлу. Тільки SetDress допускає відсутність імені: тоді записується окремий набір для DressSavedSet/EquipDressSet.

<a name="entry-api-uo-unsetdress-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; не привласнюйте результат і не порівнюйте його з true. Збереження та видалення змінюють запис, а не екіпірування.

<a name="entry-api-uo-unsetdress-поведінка"></a>
### Поведінка

- Одяг: шари 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Зброя: тільки 1 та 2. Волосся, борода, рюкзак, тварина та банк у ці набори не входять.
- Записуються конкретні serial вже завантажених речей у своїх шарах. Повторне збереження того самого імені замінює запис. Порожні шари теж мають сенс: при відновленні відповідний шар буде звільнений у власний рюкзак. Тому збережений повністю порожній набір знімає речі своїх прошарків.
- Набір зберігається в стані runtime. Сам виклик не створює файл і не гарантує перенесення набору в інший профіль або новий timer. Спочатку збережіть потрібний набір у стані. Завантаження/збереження загального стану клієнта – окремий механізм.
- Видалення стосується лише запису вибраного імені. Речі залишаються на персонажі, інші імена та інший вид наборів не торкаються. Повторне видалення відсутнього запису допустиме. У UnsetDress та UnsetArm ім'я обов'язкове.
- [UO.SetDress](UO-Commands-27#entry-api-uo-setdress) · [UO.Dress](UO-Commands-06#entry-api-uo-dress) · [UO.DressSavedSet](UO-Commands-06#entry-api-uo-dresssavedset) · [UO.SetArm](UO-Commands-26#entry-api-uo-setarm) · [UO.Arm](UO-Commands-02#entry-api-uo-arm) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed)
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-unsetdress-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-unsetdress-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UnsetDress");
UO.UnsetDress("travel");
```

<a name="entry-api-uo-unsetdress-1-пряме-використання--прямий-скрипт"></a>
#### 1. Пряме використання – прямий скрипт

**Параметри та порядок виконання:**

- Видаляється лише вказаний запис. Одяг/зброя не знімається.

```csharp
UO.UnsetDress("travel");
```

<a name="entry-api-uo-unsetdress-2-імена-та-режим-запиту--функція-сценарію"></a>
#### 2. Імена та режим запиту – функція сценарію

**Параметри та порядок виконання:**

- Імена travel та battle видаляються окремо. Одинакове ім'я іншого типу набору зберігається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

<a name="entry-api-uo-unsetdress-3-повний-допоміжний-сценарій---клас-сценарію"></a>
#### 3. Повний допоміжний сценарій - клас сценарію

**Параметри та порядок виконання:**

- CleanupSets — повністю оголошена процедура прибирання двох власних імен. prefix формує імена записів, не файлові шляхи.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetdress-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-unsetdress-uounsetdressname--uounsetdressstring"></a>
#### `UO.UnsetDress(name)` — `UO.UnsetDress(String)`

**Параметри:** `name` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetDress`](Runtime-Helpers-4#helper-49cbd857b7f6fb4b).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](Runtime-Helpers-C#helper-c398e54996674988): `dressSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Dress set removed.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetreceivingcontainer"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetreceivingcontainer) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetreceivingcontainer) · [English](EN-UO-Commands-23#entry-api-uo-unsetreceivingcontainer) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [Français](FR-UO-Commands-26#entry-api-uo-unsetreceivingcontainer) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [Español](ES-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetreceivingcontainer) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetreceivingcontainer) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetreceivingcontainer)

<a name="entry-api-uo-unsetreceivingcontainer-uounsetreceivingcontainer"></a>
## UO.UnsetReceivingContainer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-unsetreceivingcontainer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UnsetReceivingContainer();
```

Очищає збережений контейнер прийому.

<a name="entry-api-uo-unsetreceivingcontainer-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-unsetreceivingcontainer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-unsetreceivingcontainer-поведінка"></a>
### Поведінка

- UnsetReceivingContainer присвоює ReceivingContainer=0. Наступний Grab без певного призначення використовує рюкзак. Предмети не переносяться.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-unsetreceivingcontainer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-unsetreceivingcontainer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UnsetReceivingContainer");
UO.UnsetReceivingContainer();
```

<a name="entry-api-uo-unsetreceivingcontainer-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Очищає збережений контейнер прийому.

```csharp
UO.UnsetReceivingContainer();
```

<a name="entry-api-uo-unsetreceivingcontainer-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- UnsetReceivingContainer присвоює ReceivingContainer=0. Наступний Grab без певного призначення використовує рюкзак. Предмети не переносяться.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
    return null;
}
```

<a name="entry-api-uo-unsetreceivingcontainer-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetreceivingcontainer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-unsetreceivingcontainer-uounsetreceivingcontainer--uounsetreceivingcontainer"></a>
#### `UO.UnsetReceivingContainer()` — `UO.UnsetReceivingContainer()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](Runtime-Helpers-6#helper-6e1579df57826268).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-updatefigure"></a>

[Українська](UO-Commands-30#entry-api-uo-updatefigure) · [Русский](RU-UO-Commands-30#entry-api-uo-updatefigure) · [English](EN-UO-Commands-23#entry-api-uo-updatefigure) · [Deutsch](DE-UO-Commands-25#entry-api-uo-updatefigure) · [Français](FR-UO-Commands-26#entry-api-uo-updatefigure) · [Italiano](IT-UO-Commands-25#entry-api-uo-updatefigure) · [Español](ES-UO-Commands-25#entry-api-uo-updatefigure) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-updatefigure) · [日本語](JA-UO-Commands-27#entry-api-uo-updatefigure) · [한국어](KO-UO-Commands-26#entry-api-uo-updatefigure)

<a name="entry-api-uo-updatefigure-uoupdatefigure"></a>
## UO.UpdateFigure

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-updatefigure-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

Замінює опис наявної локальної фігури картки.

<a name="entry-api-uo-updatefigure-параметри"></a>
### Параметри

- `figureID` — int ID у state.MapFigures, отриманий AddFigure. Невідомий ID дає 0.
- `figure` - Array або рядок з |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Мінімум перші 9 числових полів; worldNum за промовчанням поточна карта, text за промовчанням порожній.
- `figure[0] (kind)` - kind повинен бути 0..4, coord - 0..1, FigureID - позитивним. WorldMapGump.SetBadNewbieMapFigure повертає 0 при порушенні цих кордонів.
- `figure[1] (coord)` - kind повинен бути 0..4, coord - 0..1, FigureID - позитивним. WorldMapGump.SetBadNewbieMapFigure повертає 0 при порушенні цих кордонів.

<a name="entry-api-uo-updatefigure-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" - розбір успішний і bridge. "SetMapFigure" повернув ненульовий результат, після чого запис оновлено; 0 — ні ID, помилка структури/числового текстового поля або bridge відмовив.

<a name="entry-api-uo-updatefigure-поведінка"></a>
### Поведінка

- TryMapFigureArg приймає Array чи |string. Перші 9 полів перетворюються; числовий текст перевіряється TryStr2Int. Непідтримуваний вигляд/короткий запис - 0, помилки перетворення іншого виду можуть переривати скрипт.
- У разі відмови bridge існуючий runtime-запис не замінюється. При успіху зберігається SerializeMapFigure з 10 числовими полями та текстом. Фігура лише локальна, не серверний предмет.
- kind: 0 лінія, 1 еліпс (32 відрізка контуру), 2 контур прямокутника, 3 стрілка, 4 текст. coord = 0 - світові координати з перетворенням на карту, coord = 1 - пікселі щодо області малювання карти. x1/y1 та x2/y2 - кінці/кордону; у світової стрілки x2=y2=0 задає початок Player і ціль x1/y1. color — 0x00BBGGRR (молодший червоний byte), колір контуру. brushColor/brushStyle зберігаються, але рендер їх не читає: заливання немає. worldNum<0 показує на будь-якій карті, інакше тільки вказаній. Текст малюється в першій точці (+3 пікселя у нетекстових фігур) шрифтом карти, не кольором контуру.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-updatefigure-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-updatefigure-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="entry-api-uo-updatefigure-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Замінює опис наявної локальної фігури картки.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

<a name="entry-api-uo-updatefigure-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- TryMapFigureArg приймає Array чи |string. Перші 9 полів перетворюються; числовий текст перевіряється TryStr2Int. Непідтримуваний вигляд/короткий запис - 0, помилки перетворення іншого виду можуть переривати скрипт.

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
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updatefigure-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У разі відмови bridge існуючий runtime-запис не замінюється. При успіху зберігається SerializeMapFigure з 10 числовими полями та текстом. Фігура лише локальна, не серверний предмет.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-updatefigure-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**Параметри:** `figureID` (Any), `figure` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8bc5c88d4cb43eac).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-updateobject"></a>

[Українська](UO-Commands-30#entry-api-uo-updateobject) · [Русский](RU-UO-Commands-30#entry-api-uo-updateobject) · [English](EN-UO-Commands-23#entry-api-uo-updateobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-updateobject) · [Français](FR-UO-Commands-26#entry-api-uo-updateobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-updateobject) · [Español](ES-UO-Commands-25#entry-api-uo-updateobject) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-updateobject) · [日本語](JA-UO-Commands-27#entry-api-uo-updateobject) · [한국어](KO-UO-Commands-26#entry-api-uo-updateobject)

<a name="entry-api-uo-updateobject-uoupdateobject"></a>
## UO.UpdateObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-updateobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UpdateObject(object? id);
```

Вимагає оновлення вже завантаженого об'єкта.

<a name="entry-api-uo-updateobject-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="entry-api-uo-updateobject-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-updateobject-поведінка"></a>
### Поведінка

- Для Mobile викликається RequestMobileStatus(..., true), для Item - SingleClick. Якщо serial немає в обох локальних таблицях, дії немає. Це не завантаження невідомого об'єкта та не підтвердження оновлення.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-updateobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-updateobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-updateobject-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Вимагає оновлення вже завантаженого об'єкта.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updateobject-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Для Mobile викликається RequestMobileStatus(..., true), для Item - SingleClick. Якщо serial немає в обох локальних таблицях, дії немає. Це не завантаження невідомого об'єкта та не підтвердження оновлення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updateobject-3-повна-допоміжна-функція--клас-сценарію"></a>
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
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-updateobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-updateobject-uoupdateobjectid--uoupdateobjectany"></a>
#### `UO.UpdateObject(id)` — `UO.UpdateObject(Any)`

**Параметри:** `id` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateObject`](Runtime-Helpers-0#helper-0d345d055a27ec35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UpdateObject`](Runtime-Helpers-9#helper-92590b11e4e0afa5): `bridge.UpdateObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useability"></a>

[Українська](UO-Commands-30#entry-api-uo-useability) · [Русский](RU-UO-Commands-30#entry-api-uo-useability) · [English](EN-UO-Commands-23#entry-api-uo-useability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useability) · [Français](FR-UO-Commands-26#entry-api-uo-useability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useability) · [Español](ES-UO-Commands-25#entry-api-uo-useability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useability) · [日本語](JA-UO-Commands-28#entry-api-uo-useability) · [한국어](KO-UO-Commands-26#entry-api-uo-useability)

<a name="entry-api-uo-useability-uouseability"></a>
## UO.UseAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useability-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.UseAbility(object? abilityId);
```

Запитує здатність, доступну поточній зброї.

<a name="entry-api-uo-useability-параметри"></a>
### Параметри

- `abilityId` — Ім'я можливості чи int ID 1..AbilityData.Abilities.Length. Імена нормалізуються: зберігаються лише літери/цифри та порівнюються у верхньому регістрі. Числовий текст означає ID.

<a name="entry-api-uo-useability-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 — ID збігся з основною/додатковою здатністю поточного Player і відповідний GameActions викликаний; 0 - немає Player, невідомий ID/ім'я або здатність не належить поточній зброї.

<a name="entry-api-uo-useability-поведінка"></a>
### Поведінка

- Рядкова форма використовує ResolveAbility; числова відразу bridge. UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.
- Це прийняття локального запиту, не підтвердження влучення, витрати mana або активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.
- GameActions перемикає біт вибору здатності 0x80. Вже обрана здатність посилає ID 0 та знімає вибір; інакше очищаються обидва біти вибору, посилається обраний ID, потім локально ставиться його біт. Тому повторний дзвінок може вимкнути здатність. Локальна зміна не означає успішного удару або підтвердження сервера.

<a name="entry-api-uo-useability-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useability-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.UseAbility("Armor Ignore");
UO.Print("UseAbility: " + Convert.ToString(result));
```

<a name="entry-api-uo-useability-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує здатність, доступну поточній зброї.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

<a name="entry-api-uo-useability-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Рядкова форма використовує ResolveAbility; числова відразу bridge. UseAbility. Bridge маскує 0x80 у двох поточних здібностей і зіставляє ID, потім викликає UsePrimaryAbility або UseSecondaryAbility.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useability-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це прийняття локального запиту, не підтвердження влучення, витрати mana або активації сервером. Доступні ID читаються GetWeaponAbilities, активне ім'я - GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useability-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useability-uouseabilityabilityid--uouseabilityinteger"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(Integer)`

**Параметри:** `abilityId` (Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="entry-api-uo-useability-uouseabilityabilityid--uouseabilitystring"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(String)`

**Параметри:** `abilityId` (Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usefromground"></a>

[Українська](UO-Commands-30#entry-api-uo-usefromground) · [Русский](RU-UO-Commands-31#entry-api-uo-usefromground) · [English](EN-UO-Commands-24#entry-api-uo-usefromground) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usefromground) · [Français](FR-UO-Commands-26#entry-api-uo-usefromground) · [Italiano](IT-UO-Commands-25#entry-api-uo-usefromground) · [Español](ES-UO-Commands-25#entry-api-uo-usefromground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usefromground) · [日本語](JA-UO-Commands-28#entry-api-uo-usefromground) · [한국어](KO-UO-Commands-26#entry-api-uo-usefromground)

<a name="entry-api-uo-usefromground-uousefromground"></a>
## UO.UseFromGround

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-usefromground-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.UseFromGround(object? @type);
int UO.UseFromGround(object? @type, object? color);
```

Шукає об'єкт заданого graphic на землі/у світі та відразу викликає його застосування. Зазвичай використовується для предметів, що лежать поруч, наприклад для відкриття рюкзака. Важлива особливість цього runtime: пошук заснований на FindType та може знайти також mobile з таким body; це не суворо item-only вибірка. Для предметів із явним радіусом та вибором найближчого використовуйте UseType(..., ground, ...).

<a name="entry-api-uo-usefromground-параметри"></a>
### Параметри

- `type` — Обов'язковий graphic. Наприклад 0x0E75 - рюкзак. Число або числове hex-рядок; від'ємне число/0xFFFF — будь-який graphic. Значення тіла, наприклад 0x0190 (чоловік) та 0x0191 (жінка), можуть вибрати mobile; не підставляйте їх замість type предмета. Одночасно два типи цією формою не передаються.
- `color` — Необов'язковий hue, за замовчуванням -1 (будь-який). Негативне число / 0xFFFF - будь-який, 0 - тільки hue 0. Інших параметрів немає: container, distance, nearest та maxZ у цю команду не додають.

<a name="entry-api-uo-usefromground-повернене-значення"></a>
### Повернене значення

int — serial першого знайденого об'єкта, переданого UseObject, або 0. Це не кількість об'єктів, не graphic і не true/false. Об'єкт можна знайти, але сервер може заборонити застосування. Перевіряйте id != 0 та окремо очікуваний ігровий ефект.

<a name="entry-api-uo-usefromground-поведінка"></a>
### Поведінка

- Використовує поточні FindDistance та FindVertical, враховує Ignore. Контейнер пошуку фіксований як ground, вкладений вміст не обходиться. Mobiles виключають self; по життю/видимості/notoriety окремого обмеження немає.
- Оновлює FindItem/FindCount/GetFoundItems всіма збігами пошуку, але застосовує лише перший результат. Найближчий не гарантований; світові предмети перевіряються раніше mobiles.
- Не підбирає предмет у рюкзак, не переміщає персонажа, не чекає на відповідь сервера або закінчення target. За відсутності збігу друкує повідомлення. Для пошуку без дії використовуйте [UO.FindType](UO-Commands-09#entry-api-uo-findtype).

<a name="entry-api-uo-usefromground-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-usefromground-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-usefromground-1-відкрити-лежачий-рюкзак-стандартного-типу---прямий-скрипт"></a>
#### 1. Відкрити лежачий рюкзак стандартного типу - прямий скрипт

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

<a name="entry-api-uo-usefromground-2-застосувати-рюкзак-потрібного-фарбування-поряд-на-тій-самій-висоті--функція-сценарію"></a>
#### 2. Застосувати рюкзак потрібного фарбування поряд на тій самій висоті – функція сценарію

**Параметри та порядок виконання:**

- Пошук обмежений двома клітинами та однаковою Z. Колір 0x0044 дано для прикладу: замініть на hue своєї речі. Параметри відновлюються навіть при помилці.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-usefromground-3-повна-функція-з-явним-радіусом-пошуку--клас-сценарію"></a>
#### 3. Повна функція з явним радіусом пошуку – клас сценарію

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usefromground-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-usefromground-uousefromgroundtype--uousefromgroundany"></a>
#### `UO.UseFromGround(type)` — `UO.UseFromGround(Any)`

**Параметри:** `type` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](Runtime-Helpers-7#helper-7c3322fdf58085fd).
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-usefromground-uousefromgroundtype-color--uousefromgroundanyany"></a>
#### `UO.UseFromGround(type, color)` — `UO.UseFromGround(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](Runtime-Helpers-E#helper-e10d286d9d9c23d5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type, InjectionValue color)

        {

            int id = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (id != 0)

                UseObject(id);

            else

                SystemMessage("No matching item found on ground.");

            return id;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useitemonmobile"></a>

[Українська](UO-Commands-30#entry-api-uo-useitemonmobile) · [Русский](RU-UO-Commands-31#entry-api-uo-useitemonmobile) · [English](EN-UO-Commands-24#entry-api-uo-useitemonmobile) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useitemonmobile) · [Français](FR-UO-Commands-26#entry-api-uo-useitemonmobile) · [Italiano](IT-UO-Commands-25#entry-api-uo-useitemonmobile) · [Español](ES-UO-Commands-25#entry-api-uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useitemonmobile) · [日本語](JA-UO-Commands-28#entry-api-uo-useitemonmobile) · [한국어](KO-UO-Commands-26#entry-api-uo-useitemonmobile)

<a name="entry-api-uo-useitemonmobile-uouseitemonmobile"></a>
## UO.UseItemOnMobile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useitemonmobile-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UseItemOnMobile(object? itemSerial, object? targetSerial);
```

Готує мету персонажа та використовує предмет.

<a name="entry-api-uo-useitemonmobile-параметри"></a>
### Параметри

- `itemSerial` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `targetSerial` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="entry-api-uo-useitemonmobile-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-useitemonmobile-поведінка"></a>
### Поведінка

- ExecuteClientApiCompatibility спочатку викликає bridge.WaitTargetObject(TargetSerial), потім bridge.UseObject(ItemSerial). Аргументи не переставляються. Ці прямі bridge-дзвінки не оновлюють runtime TicksTarget/TicksUse.
- Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість дії.

<a name="entry-api-uo-useitemonmobile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useitemonmobile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UseItemOnMobile");
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Готує мету персонажа та використовує предмет.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteClientApiCompatibility спочатку викликає bridge.WaitTargetObject(TargetSerial), потім bridge.UseObject(ItemSerial). Аргументи не переставляються. Ці прямі bridge-дзвінки не оновлюють runtime TicksTarget/TicksUse.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useitemonmobile-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не перевіряє тип мети/предмета і не чекає на cursor. Підготовка мети раніше використання запобігає пропуску target, що швидко прийшов, але сервер все одно визначає допустимість дії.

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useitemonmobile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useitemonmobile-uouseitemonmobileitemserial-targetserial--uouseitemonmobileanyany"></a>
#### `UO.UseItemOnMobile(itemSerial, targetSerial)` — `UO.UseItemOnMobile(Any,Any)`

**Параметри:** `itemSerial` (Any), `targetSerial` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-cf55c9559afdaa21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useobject"></a>

[Українська](UO-Commands-30#entry-api-uo-useobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useobject) · [English](EN-UO-Commands-24#entry-api-uo-useobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useobject) · [Français](FR-UO-Commands-26#entry-api-uo-useobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useobject) · [Español](ES-UO-Commands-25#entry-api-uo-useobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useobject)

<a name="entry-api-uo-useobject-uouseobject"></a>
## UO.UseObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UseObject(object? objID);
```

Запитує використання об'єкта по serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.

<a name="entry-api-uo-useobject-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="entry-api-uo-useobject-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-useobject-поведінка"></a>
### Поведінка

- GetObject дозволяє аліас; невідоме ім'я дає -1. Після виклику runtime оновлює TicksUse значенням UO.Timer; це момент запиту, а чи не підтвердження сервера.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-useobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UseObject");
UO.UseObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useobject-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує використання об'єкта по serial. Bridge викликає GameActions.DoubleClick; предмет не шукається за type.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- GetObject дозволяє аліас; невідоме ім'я дає -1. Після виклику runtime оновлює TicksUse значенням UO.Timer; це момент запиту, а чи не підтвердження сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-3-повна-допоміжна-функція--клас-сценарію"></a>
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
            UO.UseObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectany"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Any)`

**Параметри:** `objID` (Any/Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6bae7e7fb796a47e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectinteger"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Integer)`

**Параметри:** `objID` (Any/Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-9#helper-90cb4c05306cf655).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectstring"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(String)`

**Параметри:** `objID` (Any/Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-6#helper-61f77dc98822ac2d).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useotherpaperdollscroll"></a>

[Українська](UO-Commands-30#entry-api-uo-useotherpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useotherpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useotherpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useotherpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useotherpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useotherpaperdollscroll)

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useotherpaperdollscroll-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UseOtherPaperdollScroll(object? objID);
```

Використовує вказаний serial через bridge.UseObject, зазвичай відкриваючи paperdoll персонажа.

<a name="entry-api-uo-useotherpaperdollscroll-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="entry-api-uo-useotherpaperdollscroll-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-useotherpaperdollscroll-поведінка"></a>
### Поведінка

- ObjID відноситься до персонажа, не до ID кнопки прокручування. Виклик не читає структуру paperdoll і не чекає її відкриття.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-useotherpaperdollscroll-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useotherpaperdollscroll-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UseOtherPaperdollScroll");
UO.UseOtherPaperdollScroll(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useotherpaperdollscroll-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Використовує вказаний serial через bridge.UseObject, зазвичай відкриваючи paperdoll персонажа.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ObjID відноситься до персонажа, не до ID кнопки прокручування. Виклик не читає структуру paperdoll і не чекає її відкриття.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-3-повна-допоміжна-функція--клас-сценарію"></a>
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
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useotherpaperdollscroll-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscrollobjid--uouseotherpaperdollscrollany"></a>
#### `UO.UseOtherPaperdollScroll(objID)` — `UO.UseOtherPaperdollScroll(Any)`

**Параметри:** `objID` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e26a29101106942c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useprimaryability"></a>

[Українська](UO-Commands-30#entry-api-uo-useprimaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-useprimaryability) · [English](EN-UO-Commands-24#entry-api-uo-useprimaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useprimaryability) · [Français](FR-UO-Commands-26#entry-api-uo-useprimaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useprimaryability) · [Español](ES-UO-Commands-25#entry-api-uo-useprimaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useprimaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-useprimaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-useprimaryability)

<a name="entry-api-uo-useprimaryability-uouseprimaryability"></a>
## UO.UsePrimaryAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useprimaryability-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UsePrimaryAbility();
```

Викликає основну здатність зброї.

<a name="entry-api-uo-useprimaryability-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-useprimaryability-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-useprimaryability-поведінка"></a>
### Поведінка

- UsePrimaryAbility передає GameActions.UsePrimaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
- GameActions перемикає біт вибору здатності 0x80. Вже обрана здатність посилає ID 0 та знімає вибір; інакше очищаються обидва біти вибору, посилається обраний ID, потім локально ставиться його біт. Тому повторний дзвінок може вимкнути здатність. Локальна зміна не означає успішного удару або підтвердження сервера.

<a name="entry-api-uo-useprimaryability-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useprimaryability-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UsePrimaryAbility");
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Викликає основну здатність зброї.

```csharp
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- UsePrimaryAbility передає GameActions.UsePrimaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

<a name="entry-api-uo-useprimaryability-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useprimaryability-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useprimaryability-uouseprimaryability--uouseprimaryability"></a>
#### `UO.UsePrimaryAbility()` — `UO.UsePrimaryAbility()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-47b70857e0a94d46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useproxy"></a>

[Українська](UO-Commands-30#entry-api-uo-useproxy) · [Русский](RU-UO-Commands-31#entry-api-uo-useproxy) · [English](EN-UO-Commands-24#entry-api-uo-useproxy) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useproxy) · [Français](FR-UO-Commands-26#entry-api-uo-useproxy) · [Italiano](IT-UO-Commands-25#entry-api-uo-useproxy) · [Español](ES-UO-Commands-25#entry-api-uo-useproxy) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useproxy) · [日本語](JA-UO-Commands-28#entry-api-uo-useproxy) · [한국어](KO-UO-Commands-26#entry-api-uo-useproxy)

<a name="entry-api-uo-useproxy-uouseproxy"></a>
## UO.UseProxy

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useproxy-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.UseProxy();
```

Перевіряє, чи підключено цей сеанс через проксі.

<a name="entry-api-uo-useproxy-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-useproxy-повернене-значення"></a>
### Повернене значення

int 1 (true), якщо проксі налаштований, інакше 0 (false). У C# перевіряйте if (result != 0) або if (result == 1); result має тип int, тому if (result) та порівняння з true неприпустимі. Одиниця не підтверджує доступність проксі або успішної авторизації.

<a name="entry-api-uo-useproxy-поведінка"></a>
### Поведінка

- Параметрів немає. Читає налаштування власника цього сеансу, зокрема без з'єднання. Не включає та не відключає проксі, не звертається до нього, не перепідключає та не розкриває пароль. Звичайний Full без керованого проксі повертає значення прямого з'єднання. Щоб змінити підключення, змініть профіль та перезапустіть його сеанс. Профіль використовується як для входу, так і для ігрового з'єднання.

<a name="entry-api-uo-useproxy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useproxy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-useproxy-1-uouseproxy---1---прямий-скрипт"></a>
#### 1. UO.UseProxy - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Main повертає поточне налаштування. Для proxy.example.invalid:1080 адреса дорівнює "proxy.example.invalid", порт 1080, UseProxy == 1. Для прямого з'єднання відповідно "", 0, 0. Домен прикладу - заглушка, а не працюючий проксі.

```csharp
return UO.UseProxy();
```

<a name="entry-api-uo-useproxy-2-uouseproxy--2--функція-сценарію"></a>
#### 2. UO.UseProxy — 2 — функція сценарію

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

<a name="entry-api-uo-useproxy-3-uouseproxy---3---клас-сценарію"></a>
#### 3. UO.UseProxy - 3 - клас сценарію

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
<a name="entry-api-uo-useproxy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-d6e629239f63f115).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


