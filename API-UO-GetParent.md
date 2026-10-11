[Українська](API-UO-GetParent) · [Русский](RU-API-UO-GetParent) · [English](EN-API-UO-GetParent) · [Deutsch](DE-API-UO-GetParent) · [Français](FR-API-UO-GetParent) · [Italiano](IT-API-UO-GetParent) · [Español](ES-API-UO-GetParent) · [繁體中文](ZH-TW-API-UO-GetParent) · [日本語](JA-API-UO-GetParent) · [한국어](KO-API-UO-GetParent)

# UO.GetParent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetParent(object? arg0);
```

Читає безпосереднього батька предмета.

## Параметри

- `ObjID` — Serial/ID конкретного об'єкта: int, десятковий/hex-рядок або встановлений аліас self, backpack, lasttarget, lastobject або ім'я AddObject. Це не graphic/type.

## Повернене значення

int - serial контейнера / персонажа-власника. Для предмета на землі це 0 або -1 (біти 0xFFFFFFFF), залежно від запису клієнта. Для невідомого об'єкта або Mobile - 0. Це не graphic контейнер, не ID самого предмета та не кореневий власник вкладеної сумки.

## Поведінка

- Читається поле Container локального предмета без рекурсивного обходу і звернення до сервера. Перевіряйте Exists до інтерпретації нульового результату. Ground використовує два допустимі уявлення.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Дізнатись контейнер предмета — прямий скрипт

**Параметри та порядок виконання:**

- item - serial знайденої стопки. type=0x0EED передається лише FindType.
- parent означає безпосередній рюкзак, не персонажа, в якому знаходиться рюкзак.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.GetParent(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Дізнатись власника рюкзака — функція сценарію

**Параметри та порядок виконання:**

- Аргументом є рюкзак.
- Батьком екіпірованого рюкзака буде serial персонажа.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.GetParent(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Перевірити предмет на землі - клас сценарію

**Параметри та порядок виконання:**

- GetContent("ground") дає ID предметів поза контейнерами.
- Обидва уявлення землі допустимі. Одного нульового батька без Exists недостатньо для виведення положення предмета.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.GetParent(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
