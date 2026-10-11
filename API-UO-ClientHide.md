[Українська](API-UO-ClientHide) · [Русский](RU-API-UO-ClientHide) · [English](EN-API-UO-ClientHide) · [Deutsch](DE-API-UO-ClientHide) · [Français](FR-API-UO-ClientHide) · [Italiano](IT-API-UO-ClientHide) · [Español](ES-API-UO-ClientHide) · [繁體中文](ZH-TW-API-UO-ClientHide) · [日本語](JA-API-UO-ClientHide) · [한국어](KO-API-UO-ClientHide)

# UO.ClientHide

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.ClientHide(object? arg0);
```

Приховує по serial завантажений предмет або інший персонаж тільки у відображенні ClassicUO, включаючи контейнери, paperdoll і одягнені речі.

## Параметри

- `ObjID` - Serial конкретного завантаженого об'єкта: int або hex/десятковий рядок. Це не graphic/type. Для збереженого імені використовуйте GetSerial(name). Параметр обов'язковий; приціл не з'являється.

## Повернене значення

int 1 після передачі команди bridge. Історичний результат не підтверджує наявність об'єкта: навіть для невідомого serial або self bridge виводить відмову, а runtime повертає 1. Не використовуйте це значення як перевірку успішного приховання. У метаданих сумісності вказано object?.

## Поведінка

- Потрібно рівно один аргумент. Для вибору мишею використовуйте UO.Hide().
- Hide(serial) діє відразу на відомий завантажений об'єкт. Передавайте serial конкретної стопки/предмета, а чи не graphic/type. Вибраний стос ховається повністю незалежно від Amount.
- Предмет залишається в контейнері: кількість, власник, вміст та серверний стан не змінюються. FindType/GetContent, як і раніше, можуть його знайти. Приховування не є фільтром пошуку, перенесенням, видаленням, навичкою Hiding або серверною невидимістю.
- Звичайний контейнер, торгове вікно та сітка видобутку не малюють прихований предмет і не приймають кліки/перетягування. Прапор зберігається при перебудові та повторному відкриванні вікна, поки використовується той самий завантажений об'єкт.
- Надіта річ зникає з paperdoll, з маленького слота і зображення персонажа. Вона залишається одягненою: шар, броня та стан на сервері не змінюються. Прихована роба більше не перекриває нижній одяг. Зображення персонажа в менеджері оновлюється тим самим прапором; список цього екіпірування залишається доступним.
- Власного персонажа, землю та статику Hide не приховує. Неіснуючий serial дає повідомлення. Якщо приховати саму сумку, це не закриває відкрите вікно її вмісту і не приховує кожен вкладений предмет автоматично.
- Окремої команди Unhide у поточному API немає. Приховування належить завантаженому екземпляру об'єкта: його видалення зі світу клієнта та нове завантаження (наприклад, при перепідключенні) скидають прапор. Просте закриття/відкриття скрині не гарантований спосіб повернути предмет.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Приховати предмет за відомим ID — прямий скрипт

**Параметри та порядок виконання:**

- ObjID - конкретний предмет, який не його type. Він зникає з відображення, залишаючись у контейнері.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Приховати знайдену стопку – функція сценарію

**Параметри та порядок виконання:**

- FindType шукає graphic 0x0EED будь-якого кольору в backpack. У ClientHide передається повернутий serial; весь стос ховається цілком.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Використовувати іменований об'єкт – клас сценарію

**Параметри та порядок виконання:**

- GetSerial дозволяє раніше збережене ім'я decoration. Предмет потрібно завантажити, наприклад відкрити його контейнер.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
