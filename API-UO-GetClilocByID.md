[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

Перекладає шаблон cliloc з ігрових файлів та підставляє передані параметри.

## Параметри

- `ClilocID` - Обов'язковий int - ID локалізованого повідомлення, не serial об'єкта і не graphic. Наприклад, номер із row[0] результату GetTooltipRec.
- `Params` — Обов'язковий Array<string> підстановок у порядку ~1_...~, ~2_...~. Допускається одне скалярне значення: воно перетворюється на масив із одного рядка. Для шаблону без параметрів можна передати порожній рядок. Елемент #число посилається на інший cliloc. Елементи перетворюються на рядки; краще передавати рядки явно.

## Повернене значення

string — переведений шаблон із підстановками з Params. За відсутності завантажувача cliloc повертається порожній рядок. При невідомому ID завантажений ClilocLoader повертає діагностичний текст MegaCliloc: missing із цим номером та підставленими параметрами. Не повертає cliloc ID чи ознака успіху.

## Поведінка

- Для властивостей об'єкта спочатку GetTooltipRec(ObjID): номер повідомлення та об'єкт — різні ID. Для готового тексту всіх властивостей використовуйте GetTooltip(ObjID).

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Шаблон без символів підстановки - прямий скрипт

**Параметри та порядок виконання:**

- ClilocID=1042971 - приклад номера; замініть потрібним. Params — порожній рядок, який передається як єдине порожнє значення.
- Для шаблону без маркерів встановлення порожній параметр не змінює текст. Якщо шаблон чекає на дані, передайте масив як у наступному прикладі.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2. Передати два значення – функція сценарію

**Параметри та порядок виконання:**

- ClilocID=1042971 є прикладом шаблону. args[0] і args[1] займають позиції першого та другого параметрів.
- Індекс оголошення змінної [1] створює два елементи: від 0 до 1. Використовуйте ID шаблону, який очікує на відповідні параметри.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3. Перекласти першу реальну властивість — клас сценарію

**Параметри та порядок виконання:**

- Перший аргумент - clilocID властивості; другий - його готовий масив Params.
- Перевіряється наявність хоча б одного запису. Усі параметри отримані від сервера і передаються разом з ID.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
