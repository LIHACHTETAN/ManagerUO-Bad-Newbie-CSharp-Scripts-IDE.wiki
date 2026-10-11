[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# Обмін між гравцями

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Вікно обміну предметами між двома гравцями: інший учасник, контейнер обміну, стан підтвердження та скасування.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Перевірка відкритого обміну | [UO.IsTrade](UO-Topic-trade#uo-istrade) |
| Інший учасник обміну | [UO.GetTradeOpponent](UO-Topic-trade#uo-gettradeopponent) · [UO.GetTradeOpponentName](UO-Topic-trade#uo-gettradeopponentname) |
| Контейнер обміну | [UO.GetTradeContainer](UO-Topic-trade#uo-gettradecontainer) |
| Підтвердження обміну | [UO.ConfirmTrade](UO-Topic-trade#uo-confirmtrade) |
| Скасування обміну | [UO.CancelTrade](UO-Topic-trade#uo-canceltrade) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Обмін між гравцями

[UO.IsTrade](UO-Topic-trade#uo-istrade) · [UO.TradeCount](UO-Topic-trade#uo-tradecount) · [UO.TradeCheck](UO-Topic-trade#uo-tradecheck) · [UO.TradeContainer](UO-Topic-trade#uo-tradecontainer) · [UO.GetTradeContainer](UO-Topic-trade#uo-gettradecontainer) · [UO.TradeOpponent](UO-Topic-trade#uo-tradeopponent) · [UO.GetTradeOpponent](UO-Topic-trade#uo-gettradeopponent) · [UO.TradeName](UO-Topic-trade#uo-tradename) · [UO.GetTradeOpponentName](UO-Topic-trade#uo-gettradeopponentname) · [UO.ConfirmTrade](UO-Topic-trade#uo-confirmtrade) · [UO.CancelTrade](UO-Topic-trade#uo-canceltrade)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.GetTradeContainer

[Параметри, результат та всі сценарії](UO-Topic-trade#uo-gettradecontainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[Параметри, результат та всі сценарії](UO-Topic-trade#uo-confirmtrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Повний опис команд

---

<a name="uo-canceltrade"></a>
## UO.CancelTrade

[Українська](UO-Topic-trade#uo-canceltrade) · [Русский](RU-UO-Topic-trade#uo-canceltrade) · [English](EN-UO-Topic-trade#uo-canceltrade) · [Deutsch](DE-UO-Topic-trade#uo-canceltrade) · [Français](FR-UO-Topic-trade#uo-canceltrade) · [Italiano](IT-UO-Topic-trade#uo-canceltrade) · [Español](ES-UO-Topic-trade#uo-canceltrade) · [繁體中文](ZH-TW-UO-Topic-trade#uo-canceltrade) · [日本語](JA-UO-Topic-trade#uo-canceltrade) · [한국어](KO-UO-Topic-trade#uo-canceltrade)

<a name="uo-canceltrade-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.CancelTrade(object? arg0);
```

Скасує обраний обмін і закриває вікно.

<a name="uo-canceltrade-параметри"></a>
### Параметри

- `TradeNum` — ціле число: поточний номер вікна від 1 до TradeCount(). 0 та негативні значення неприпустимі. Це не serial.

<a name="uo-canceltrade-повернене-значення"></a>
### Повернене значення

int: 1 (умова виконана) — вікно знайдено, закрито та запит скасування надіслано через закриття; 0 (умова не виконана) - вікна немає. Це не очікування серверної відповіді. Повторне скасування закритого вікна не надсилає другий пакет.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-canceltrade-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-canceltrade-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-canceltrade-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.CancelTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-canceltrade-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var result = UO.CancelTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canceltrade-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.CancelTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canceltrade-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.CancelTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-confirmtrade"></a>
## UO.ConfirmTrade

[Українська](UO-Topic-trade#uo-confirmtrade) · [Русский](RU-UO-Topic-trade#uo-confirmtrade) · [English](EN-UO-Topic-trade#uo-confirmtrade) · [Deutsch](DE-UO-Topic-trade#uo-confirmtrade) · [Français](FR-UO-Topic-trade#uo-confirmtrade) · [Italiano](IT-UO-Topic-trade#uo-confirmtrade) · [Español](ES-UO-Topic-trade#uo-confirmtrade) · [繁體中文](ZH-TW-UO-Topic-trade#uo-confirmtrade) · [日本語](JA-UO-Topic-trade#uo-confirmtrade) · [한국어](KO-UO-Topic-trade#uo-confirmtrade)

<a name="uo-confirmtrade-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ConfirmTrade(object? arg0);
```

Встановлює власний прапорець згоди у вибраному обміні.

<a name="uo-confirmtrade-параметри"></a>
### Параметри

- `TradeNum` — ціле число: поточний номер вікна від 1 до TradeCount(). 0 та негативні значення неприпустимі. Це не serial.

<a name="uo-confirmtrade-повернене-значення"></a>
### Повернене значення

int: 1 (умова виконана) - вікно знайдено і власну згоду включено (або вже було включено); 0 (умова не виконана) - вікна немає. Не підтверджує передачу предметів на сервер. Повторний виклик не знімає згоди.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-confirmtrade-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-confirmtrade-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-confirmtrade-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ConfirmTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-confirmtrade-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-confirmtrade-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.ConfirmTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-confirmtrade-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.ConfirmTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettradecontainer"></a>
## UO.GetTradeContainer

[Українська](UO-Topic-trade#uo-gettradecontainer) · [Русский](RU-UO-Topic-trade#uo-gettradecontainer) · [English](EN-UO-Topic-trade#uo-gettradecontainer) · [Deutsch](DE-UO-Topic-trade#uo-gettradecontainer) · [Français](FR-UO-Topic-trade#uo-gettradecontainer) · [Italiano](IT-UO-Topic-trade#uo-gettradecontainer) · [Español](ES-UO-Topic-trade#uo-gettradecontainer) · [繁體中文](ZH-TW-UO-Topic-trade#uo-gettradecontainer) · [日本語](JA-UO-Topic-trade#uo-gettradecontainer) · [한국어](KO-UO-Topic-trade#uo-gettradecontainer)

<a name="uo-gettradecontainer-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetTradeContainer(object? arg0, object? arg1);
```

Повертає числовий serial одного з двох контейнерів обміну.

<a name="uo-gettradecontainer-параметри"></a>
### Параметри

- `TradeNum` — ціле число: поточний номер вікна від 1 до TradeCount(). 0 та негативні значення неприпустимі. Це не serial.
- `Num` - 1 - свій контейнер, 2 - контейнер партнера. Інші значення повертають 0.

<a name="uo-gettradecontainer-повернене-значення"></a>
### Повернене значення

int: 32 біта serial контейнера; 0 за відсутності вікна або неправильному Num. Це не type. Старший біт зберігається: перевіряйте != 0, а не > 0 або == true.

<a name="uo-gettradecontainer-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-gettradecontainer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-gettradecontainer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetTradeContainer(1, 1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettradecontainer-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-gettradecontainer-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ours = UO.GetTradeContainer(1, 1);
    var theirs = UO.GetTradeContainer(1, 2);
    UO.Print(Hex(ours) + " / " + Hex(theirs));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-gettradecontainer-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeContainer(index, 1);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettradeopponent"></a>
## UO.GetTradeOpponent

[Українська](UO-Topic-trade#uo-gettradeopponent) · [Русский](RU-UO-Topic-trade#uo-gettradeopponent) · [English](EN-UO-Topic-trade#uo-gettradeopponent) · [Deutsch](DE-UO-Topic-trade#uo-gettradeopponent) · [Français](FR-UO-Topic-trade#uo-gettradeopponent) · [Italiano](IT-UO-Topic-trade#uo-gettradeopponent) · [Español](ES-UO-Topic-trade#uo-gettradeopponent) · [繁體中文](ZH-TW-UO-Topic-trade#uo-gettradeopponent) · [日本語](JA-UO-Topic-trade#uo-gettradeopponent) · [한국어](KO-UO-Topic-trade#uo-gettradeopponent)

<a name="uo-gettradeopponent-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetTradeOpponent(object? arg0);
```

Повертає числовий serial персонажа-партнера.

<a name="uo-gettradeopponent-параметри"></a>
### Параметри

- `TradeNum` — ціле число: поточний номер вікна від 1 до TradeCount(). 0 та негативні значення неприпустимі. Це не serial.

<a name="uo-gettradeopponent-повернене-значення"></a>
### Повернене значення

int: serial персонажа з LocalSerial вікна; 0 за відсутності вікна. Чи не контейнер і не bool; перевіряйте != 0.

<a name="uo-gettradeopponent-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-gettradeopponent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-gettradeopponent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetTradeOpponent(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettradeopponent-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.GetTradeOpponent(1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-gettradeopponent-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Hex(value));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-gettradeopponent-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeOpponent(index);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettradeopponentname"></a>
## UO.GetTradeOpponentName

[Українська](UO-Topic-trade#uo-gettradeopponentname) · [Русский](RU-UO-Topic-trade#uo-gettradeopponentname) · [English](EN-UO-Topic-trade#uo-gettradeopponentname) · [Deutsch](DE-UO-Topic-trade#uo-gettradeopponentname) · [Français](FR-UO-Topic-trade#uo-gettradeopponentname) · [Italiano](IT-UO-Topic-trade#uo-gettradeopponentname) · [Español](ES-UO-Topic-trade#uo-gettradeopponentname) · [繁體中文](ZH-TW-UO-Topic-trade#uo-gettradeopponentname) · [日本語](JA-UO-Topic-trade#uo-gettradeopponentname) · [한국어](KO-UO-Topic-trade#uo-gettradeopponentname)

<a name="uo-gettradeopponentname-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetTradeOpponentName(object? arg0);
```

Повертає ім'я партнера, отримане разом із вікном обміну.

<a name="uo-gettradeopponentname-параметри"></a>
### Параметри

- `TradeNum` — ціле число: поточний номер вікна від 1 до TradeCount(). 0 та негативні значення неприпустимі. Це не serial.

<a name="uo-gettradeopponentname-повернене-значення"></a>
### Повернене значення

string: ім'я пакета відкриття обміну; порожній рядок за відсутності вікна чи імені. Чи не запитує ім'я заново.

<a name="uo-gettradeopponentname-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-gettradeopponentname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-gettradeopponentname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetTradeOpponentName(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettradeopponentname-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.GetTradeOpponentName(1);
UO.Print(Convert.ToString(value));
```

<a name="uo-gettradeopponentname-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponentName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="uo-gettradeopponentname-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var value = ReadTradeValue(1);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return "";
        }

        return UO.GetTradeOpponentName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-istrade"></a>
## UO.IsTrade

[Українська](UO-Topic-trade#uo-istrade) · [Русский](RU-UO-Topic-trade#uo-istrade) · [English](EN-UO-Topic-trade#uo-istrade) · [Deutsch](DE-UO-Topic-trade#uo-istrade) · [Français](FR-UO-Topic-trade#uo-istrade) · [Italiano](IT-UO-Topic-trade#uo-istrade) · [Español](ES-UO-Topic-trade#uo-istrade) · [繁體中文](ZH-TW-UO-Topic-trade#uo-istrade) · [日本語](JA-UO-Topic-trade#uo-istrade) · [한국어](KO-UO-Topic-trade#uo-istrade)

<a name="uo-istrade-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.IsTrade();
```

Перевіряє наявність відкритого вікна безпечного обміну.

<a name="uo-istrade-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-istrade-повернене-значення"></a>
### Повернене значення

int: 1 (умова виконана) - є відкритий обмін; 0 (умова не виконана) - ні.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-istrade-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-istrade-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-istrade-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.IsTrade();
UO.Print("IsTrade: " + Convert.ToString(result));
```

<a name="uo-istrade-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.IsTrade();
UO.Print(Convert.ToString(value));
```

<a name="uo-istrade-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- before/after — два окремі знімки з інтервалом 500 мілісекунд. Пауза не чекає на конкретний обмін; між читаннями стан може змінитися кілька разів.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.IsTrade();
    await Delay(500);
    var after = UO.IsTrade();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-istrade-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.IsTrade();
    }
}
```

---

<a name="uo-tradecheck"></a>
## UO.TradeCheck

[Українська](UO-Topic-trade#uo-tradecheck) · [Русский](RU-UO-Topic-trade#uo-tradecheck) · [English](EN-UO-Topic-trade#uo-tradecheck) · [Deutsch](DE-UO-Topic-trade#uo-tradecheck) · [Français](FR-UO-Topic-trade#uo-tradecheck) · [Italiano](IT-UO-Topic-trade#uo-tradecheck) · [Español](ES-UO-Topic-trade#uo-tradecheck) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradecheck) · [日本語](JA-UO-Topic-trade#uo-tradecheck) · [한국어](KO-UO-Topic-trade#uo-tradecheck)

<a name="uo-tradecheck-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TradeCheck(object? arg0);
dynamic UO.TradeCheck(object? arg0, object? arg1);
int UO.TradeCheck(object? arg0, object? arg1, object? arg2);
```

Читає прапорці згоди; Трипараметрова форма також змінює власний прапорець.

<a name="uo-tradecheck-параметри"></a>
### Параметри

- `windowIndex` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.
- `TradeNum` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.
- `Num` - Тільки двопараметрова форма: 1 - свій прапорець, 2 - прапорець партнера; інші значення дають 0. TradeNum тут починається з 0.
- `checkbox` — Лише трипараметрова форма: 0 — свій прапорець, 1 — партнера. Чужий прапор лише читається; інше значення дає 0.
- `stateValue` — Тільки при checkbox=0: 0/false знімає згоду, будь-яке ненульове число/true включає. При checkbox=1 значення ігнорується.

<a name="uo-tradecheck-повернене-значення"></a>
### Повернене значення

int: 1 (умова виконана) — вибраний прапорець встановлений; 0 (умова не виконано) - знято, вікно відсутня або сторона неправильна. У формі запису повертається стан, а чи не ознака успішної угоди: зняття прапорця повертає 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-tradecheck-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-tradecheck-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-tradecheck-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeCheck(0);
UO.Print("TradeCheck: " + Convert.ToString(result));
```

<a name="uo-tradecheck-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- UO.TradeCheck(0) та UO.TradeCheck(0,1) читають свою згоду першого вікна; UO.TradeCheck(0,2) - чуже. Тут немає запису та немає автоматичного підтвердження.

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

<a name="uo-tradecheck-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- UO.TradeCheck(0,0,false) знімає свою згоду. UO.TradeCheck(0,1,false) тільки читає згоду партнера: false не може змінити чужу сторону. Результат 0 після зняття очікуємо.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
```

<a name="uo-tradecheck-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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

---

<a name="uo-tradecontainer"></a>
## UO.TradeContainer

[Українська](UO-Topic-trade#uo-tradecontainer) · [Русский](RU-UO-Topic-trade#uo-tradecontainer) · [English](EN-UO-Topic-trade#uo-tradecontainer) · [Deutsch](DE-UO-Topic-trade#uo-tradecontainer) · [Français](FR-UO-Topic-trade#uo-tradecontainer) · [Italiano](IT-UO-Topic-trade#uo-tradecontainer) · [Español](ES-UO-Topic-trade#uo-tradecontainer) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradecontainer) · [日本語](JA-UO-Topic-trade#uo-tradecontainer) · [한국어](KO-UO-Topic-trade#uo-tradecontainer)

<a name="uo-tradecontainer-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.TradeContainer(object? arg0);
```

Повертає serial свого контейнера обміну як hex-рядок.

<a name="uo-tradecontainer-параметри"></a>
### Параметри

- `windowIndex` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.

<a name="uo-tradecontainer-повернене-значення"></a>
### Повернене значення

string: hex виду "0x40000011"; "0x00000000" за відсутності вікна. Це ID свого контейнера, не bool і не пустий рядок.

<a name="uo-tradecontainer-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-tradecontainer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-tradecontainer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeContainer(0);
UO.Print("TradeContainer: " + Convert.ToString(result));
```

<a name="uo-tradecontainer-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.TradeContainer(0);
UO.Print(Convert.ToString(value));
```

<a name="uo-tradecontainer-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-tradecontainer-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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

---

<a name="uo-tradecount"></a>
## UO.TradeCount

[Українська](UO-Topic-trade#uo-tradecount) · [Русский](RU-UO-Topic-trade#uo-tradecount) · [English](EN-UO-Topic-trade#uo-tradecount) · [Deutsch](DE-UO-Topic-trade#uo-tradecount) · [Français](FR-UO-Topic-trade#uo-tradecount) · [Italiano](IT-UO-Topic-trade#uo-tradecount) · [Español](ES-UO-Topic-trade#uo-tradecount) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradecount) · [日本語](JA-UO-Topic-trade#uo-tradecount) · [한국어](KO-UO-Topic-trade#uo-tradecount)

<a name="uo-tradecount-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TradeCount();
```

Повертає кількість відкритих вікон обміну.

<a name="uo-tradecount-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-tradecount-повернене-значення"></a>
### Повернене значення

int: кількість вікон від 0. Ця кількість, а не bool; використовуйте > 0 для перевірки наявності.

<a name="uo-tradecount-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-tradecount-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-tradecount-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeCount();
UO.Print("TradeCount: " + Convert.ToString(result));
```

<a name="uo-tradecount-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-tradecount-2-інший-сценарій-та-параметри---функція-сценарію"></a>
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

<a name="uo-tradecount-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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

---

<a name="uo-tradename"></a>
## UO.TradeName

[Українська](UO-Topic-trade#uo-tradename) · [Русский](RU-UO-Topic-trade#uo-tradename) · [English](EN-UO-Topic-trade#uo-tradename) · [Deutsch](DE-UO-Topic-trade#uo-tradename) · [Français](FR-UO-Topic-trade#uo-tradename) · [Italiano](IT-UO-Topic-trade#uo-tradename) · [Español](ES-UO-Topic-trade#uo-tradename) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradename) · [日本語](JA-UO-Topic-trade#uo-tradename) · [한국어](KO-UO-Topic-trade#uo-tradename)

<a name="uo-tradename-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.TradeName(object? arg0);
```

Повертає ім'я партнера із вікна обміну за індексом від нуля.

<a name="uo-tradename-параметри"></a>
### Параметри

- `windowIndex` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.

<a name="uo-tradename-повернене-значення"></a>
### Повернене значення

string: збережене ім'я партнера; порожній рядок за відсутності вікна/імені. Назва предмета-контейнера не використовується.

<a name="uo-tradename-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-tradename-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-tradename-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeName(0);
UO.Print("TradeName: " + Convert.ToString(result));
```

<a name="uo-tradename-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.TradeName(0);
UO.Print(Convert.ToString(value));
```

<a name="uo-tradename-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-tradename-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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

---

<a name="uo-tradeopponent"></a>
## UO.TradeOpponent

[Українська](UO-Topic-trade#uo-tradeopponent) · [Русский](RU-UO-Topic-trade#uo-tradeopponent) · [English](EN-UO-Topic-trade#uo-tradeopponent) · [Deutsch](DE-UO-Topic-trade#uo-tradeopponent) · [Français](FR-UO-Topic-trade#uo-tradeopponent) · [Italiano](IT-UO-Topic-trade#uo-tradeopponent) · [Español](ES-UO-Topic-trade#uo-tradeopponent) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradeopponent) · [日本語](JA-UO-Topic-trade#uo-tradeopponent) · [한국어](KO-UO-Topic-trade#uo-tradeopponent)

<a name="uo-tradeopponent-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.TradeOpponent(object? arg0);
```

Повертає serial контейнер партнера як hex-рядок; це не ID персонажа.

<a name="uo-tradeopponent-параметри"></a>
### Параметри

- `windowIndex` — Ціле число: поточний індекс вікна від 0 до TradeCount()-1. Негативний чи відсутній індекс дає порожній результат. Це не serial.

<a name="uo-tradeopponent-повернене-значення"></a>
### Повернене значення

string: hex serial чужого контейнера ID2; "0x00000000" за відсутності вікна. Для ID персонажа використовуйте GetTradeOpponent(index + 1).

<a name="uo-tradeopponent-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="uo-tradeopponent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-tradeopponent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TradeOpponent(0);
UO.Print("TradeOpponent: " + Convert.ToString(result));
```

<a name="uo-tradeopponent-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var value = UO.TradeOpponent(0);
UO.Print(Convert.ToString(value));
```

<a name="uo-tradeopponent-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- total - знімок числа вікон; index – поточний індекс/номер. Приклад перебору нічого не підтверджує. У GetTradeContainer два виклики читають свій контейнер (1) та чужий (2) першого вікна (1).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-tradeopponent-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
