[Українська](API-UO-GListPosValue) · [Русский](RU-API-UO-GListPosValue) · [English](EN-API-UO-GListPosValue) · [Deutsch](DE-API-UO-GListPosValue) · [Français](FR-API-UO-GListPosValue) · [Italiano](IT-API-UO-GListPosValue) · [Español](ES-API-UO-GListPosValue) · [繁體中文](ZH-TW-API-UO-GListPosValue) · [日本語](JA-API-UO-GListPosValue) · [한국어](KO-API-UO-GListPosValue)

# UO.GListPosValue

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GListPosValue(object? arg0);
```

Читає значення запису за позицією, наприклад graphic із заздалегідь заповненого списку.

## Параметри

- `index` — int: індекс від 0 до GListSize()-1 включно. Це не serial, graphic або кількість одиниць у стопці.

## Повернене значення

object? - Значення зі збереженим типом; неприпустимий індекс повертає int 0. Перевіряйте межі, оскільки справжній 0 допустимо.

## Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. GListPosValue - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Індекс 1 вибирає друге правило gold. Перевірка кордонів передує читання значення.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListPosValue — 2 — функція сценарію

**Параметри та порядок виконання:**

- Перебір шукає graphic бинта у правилах, а не предмет у світі; жодних ігрових запитів не надсилається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListPosValue - 3 - клас сценарію

**Параметри та порядок виконання:**

- Індекс 0 існує, тому значення 0 є дійсним лічильником; перевірка значення на ненульове тут була б помилкою.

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
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
