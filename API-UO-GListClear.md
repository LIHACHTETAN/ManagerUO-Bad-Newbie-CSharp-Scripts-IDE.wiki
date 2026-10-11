[Українська](API-UO-GListClear) · [Русский](RU-API-UO-GListClear) · [English](EN-API-UO-GListClear) · [Deutsch](DE-API-UO-GListClear) · [Français](FR-API-UO-GListClear) · [Italiano](IT-API-UO-GListClear) · [Español](ES-API-UO-GListClear) · [繁體中文](ZH-TW-API-UO-GListClear) · [日本語](JA-API-UO-GListClear) · [한국어](KO-API-UO-GListClear)

# UO.GListClear

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.GListClear();
```

Очищає весь тимчасовий перелік перед новою серією дій.

## Параметри

Параметрів немає.

## Повернене значення

void - результату немає. Після очищення GListSize() повертає 0.

## Поведінка

- Список належить екземпляру runtime. Інші запуски скриптів мають списки. GList не є спільним міжпрофільним сховищем; ці команди не записують файл і не входять до збереженого стану профілю. Новому runtime дістається порожній список. Це також не var/оголошення змінної і не UO.SetGlobal.
- Нове ім'я додається до кінця. Повторне ім'я без урахування регістру замінює значення та написання імені на попередньому місці. Читання нічого не видаляє. Не можна очищати чи додавати записи серед перебору, якщо потрібні стабільні індекси.
- Операції локальні: без пакетів, пошуку об'єктів та затримки. Set/Get шукають ім'я послідовно; для великих наборів використовуйте Dictionary. Окремої команди видалення одного ключа у цій родині немає; Clear очищає усі записи.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. GListClear - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Clear видаляє обидва правила, Size підтверджує порожнечу. Предмети персонажа залишаються дома.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListClear — 2 — функція сценарію

**Параметри та порядок виконання:**

- Старі правила видаляються перед додаванням ore; перебір показує лише нове правило з graphic 0x19B9.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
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

### 3. GListClear - 3 - клас сценарію

**Параметри та порядок виконання:**

- Число, раніше прочитане в retained, залишається доступним після очищення списку. Список містить 0 записів.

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
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```
