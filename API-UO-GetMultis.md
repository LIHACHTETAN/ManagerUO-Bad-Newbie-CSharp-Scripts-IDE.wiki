[Українська](API-UO-GetMultis) · [Русский](RU-API-UO-GetMultis) · [English](EN-API-UO-GetMultis) · [Deutsch](DE-API-UO-GetMultis) · [Français](FR-API-UO-GetMultis) · [Italiano](IT-API-UO-GetMultis) · [Español](ES-API-UO-GetMultis) · [繁體中文](ZH-TW-API-UO-GetMultis) · [日本語](JA-API-UO-GetMultis) · [한국어](KO-API-UO-GetMultis)

# UO.GetMultis

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetMultis();
```

Список завантажених об'єктів, розпізнаних клієнтом як дома/multi.

## Параметри

Параметрів немає.

## Повернене значення

Array<int> — serial предметів світу, для яких IsHouse повертає 1. Порожній Array, якщо таких об'єктів немає. Це ID будинків, не список компонентів графіки, не координати і не список всіх будинків сервера.

## Поведінка

- Читаються дані, які вже завантажені клієнтом. Команда не відкриває контейнер, не переміщає предмети та не завантажує об'єкти з усього сервера.
- Array - масив з індексами від 0. Зберігайте його у var, перевіряйте ArrayLength перед доступом. Елементи можуть зникнути зі світу після зйомки: перед дією перевіряйте Exists(serial).
- Дані читаються із завантажених предметів світу. Для компонентів одного будинку використовуйте GetMultiAllParts(serial).

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Отримати розмір списку – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає; вибираються завантажені предмети будинків/multi.
- Довжина – число записів/ID. Це не сума Amount у стопках. Порожній список дає 0.

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Обійти всі знайдені ID — функція сценарію

**Параметри та порядок виконання:**

- Параметрів немає; вибираються завантажені предмети будинків/multi.
- items[i] - числовий serial. Hex використовується лише для виведення. Цикл не звертається за останнім індексом.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Перевірити перший запис перед читанням – клас сценарію

**Параметри та порядок виконання:**

- Параметрів немає; вибираються завантажені предмети будинків/multi.
- Перевіряються дві різні речі: запис у знімку та існування об'єкту зараз. Порядок без явного сортування означає близькість.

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
