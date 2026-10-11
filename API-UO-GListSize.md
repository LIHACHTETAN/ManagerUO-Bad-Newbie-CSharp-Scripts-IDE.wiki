[Українська](API-UO-GListSize) · [Русский](RU-API-UO-GListSize) · [English](EN-API-UO-GListSize) · [Deutsch](DE-API-UO-GListSize) · [Français](FR-API-UO-GListSize) · [Italiano](IT-API-UO-GListSize) · [Español](ES-API-UO-GListSize) · [繁體中文](ZH-TW-API-UO-GListSize) · [日本語](JA-API-UO-GListSize) · [한국어](KO-API-UO-GListSize)

# UO.GListSize

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GListSize();
```

Вважає іменовані записи тимчасового списку, щоб перевірити порожнечу або обмежити перебір.

## Параметри

Параметрів немає.

## Повернене значення

int >= 0 — кількість унікальних імен, не кількість предметів чи одиниць у стосах.

## Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. GListSize - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Порожній набір припиняє процедуру до обробки правил.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListSize — 2 — функція сценарію

**Параметри та порядок виконання:**

- Два правила перебираються за індексами 0 та 1; умова i < Size не допускає звернення до індексу 2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListSize - 3 - клас сценарію

**Параметри та порядок виконання:**

- Заміна BANDAGE не збільшує кількість імен; до та після Size дорівнює 2.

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
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
