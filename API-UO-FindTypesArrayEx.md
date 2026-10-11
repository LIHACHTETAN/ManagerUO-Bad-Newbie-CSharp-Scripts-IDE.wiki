[Українська](API-UO-FindTypesArrayEx) · [Русский](RU-API-UO-FindTypesArrayEx) · [English](EN-API-UO-FindTypesArrayEx) · [Deutsch](DE-API-UO-FindTypesArrayEx) · [Français](FR-API-UO-FindTypesArrayEx) · [Italiano](IT-API-UO-FindTypesArrayEx) · [Español](ES-API-UO-FindTypesArrayEx) · [繁體中文](ZH-TW-API-UO-FindTypesArrayEx) · [日本語](JA-API-UO-FindTypesArrayEx) · [한국어](KO-API-UO-FindTypesArrayEx)

# UO.FindTypesArrayEx

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

За один обхід шукає різні графіки, кольори та контейнери та повертає один знайдений ID. Повний список читається через GetFoundItems.

## Параметри

- `ObjTypes` - Graphic/body, не serial предмета. 0..65534 - конкретна графіка; -1 або 0xFFFF - будь-яка. Інші негативні int у цьому клієнті також знімають фільтр.
- `Colors` - Hue, не кількість предметів. 0 - незабарвлений предмет; -1 або 0xFFFF - будь-який hue. Інші негативні int теж знімають кольоровий фільтр.
- `Containers` - Земля: ?UO.Ground()?, ?0?, -?1?, ?0xFFFFFFFF? або рядок ground. Рюкзак: рядок backpack або його serial. Приймаються десятковий/hex serial та ім'я AddObject. my вибирає весь інвентар свого персонажа, включаючи екіпірування та вкладені сумки. Невідоме ім'я спричиняє помилку скрипта. Перевіряйте отриманий serial: явний 0 вибирає землю. Імена ground/backpack зрозуміліші числових позначень, які різняться між сімействами команд.
- `InSub` — Обов'язковий true/false (1/0). false - прямий вміст конкретного контейнера; true — також завантажені вкладені сумки. Для землі рекурсія нічого не змінює. my вже вибирає весь інвентар, що належить персонажу.

## Повернене значення

int: serial першого збігу в локальному порядку обходу; 0, якщо збігів немає. Не graphic, кількість, масив або bool. Перевіряйте result = 0, а не result == true або result == 1. Стоп вважається одним об'єктом; Mobile – одним об'єктом та однією одиницею. Порядок не означає близькості та не гарантований між пошуками.

## Поведінка

- Передається Array; окреме значення також приймається як масив з одного елемента. оголошення змінної values[1] створює індекси 0 та 1: заповніть кожен. Типи та кольори – незалежні варіанти, а не пари за індексом. Маска «будь-який» у будь-якій позиції або порожній масив типів/квітів знімають цей фільтр. Порожній масив контейнерів вибирає інструмент персонажа. Повтори та перетину контейнерів не дублюють ID.
- Потрібні всі чотири позиційні аргументи. Необов'язкових аргументів немає.
- Земля використовує FindDistance та FindVertical цього скрипту, виключає self і включає відповідні Item та Mobile. Пошук у конкретному контейнері ці межі відстані/висоти не застосовує. В обох випадках виключаються Ignore та знищені об'єкти.
- До обходу очищаються FindItem, FindCount, FindFullQuantity і GetFoundItems. Потім вони належать до цього пошуку; порожній пошук залишає нулі та порожній масив. FindFullQuantity підсумовує max(1, Amount) предметів та по 1 для Mobile. FindQuantity читає поточну кількість FindItem. Збережіть GetFoundItems, якщо після пошуку ще потрібний список.
- Bridge один раз обходить завантажені предмети, потім Mobile, якщо вибрано землю. Повинні збігатися тип, колір і хоча б один контейнер. Один об'єкт враховується один раз, навіть якщо він відповідає кільком умовам. Повторного повного обходу світу кожної комбінації немає.
- Читаються лише дані, отримані клієнтом. Контейнери не відкриваються, клітини картки не завантажуються, перенесення немає. Порожній результат не доводить порожнечу скрині на сервері. Якщо потрібний активний зв'язок, перевіряйте Connected: сам пошук читає локальний стан.
- Тут зберігається перший локальний збіг; невідоме ім'я не перемикає пошук на рюкзак. Ground також приймає 0; свій FindDistance за замовчуванням 18, максимум 255. Це особливості даного клієнта.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Дві графіки на землі – прямий скрипт

**Параметри та порядок виконання:**

- types містить золото 0x0EED і чорні перли 0x0F7A; один color=-1 - будь-який hue, один Ground - земля. false на землі нічого не змінює. Діють поточні межі пошуку. Виводяться ID, кількість об'єктів та сума одиниць.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Золото в рюкзаку та на землі - функція сценарію

**Параметри та порядок виконання:**

- types - лише золото; colors - будь-який hue. Containers - backpack та земля; true включає вкладені сумки. Виводяться об'єкти/стопки та одиниці з обох областей, кожен об'єкт враховується один раз.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

### 3. Повна функція зі списком результату – клас сценарію

**Параметри та порядок виконання:**

- SearchTypesIn(container,firstType,secondType) повертає Array<int>, тоді як вбудована команда повертає один int ID. Цілком наведена функція заповнює масиви, шукає рекурсивно і відразу копіює GetFoundItems. Main перевіряє кожен збережений ID та виводить його.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
