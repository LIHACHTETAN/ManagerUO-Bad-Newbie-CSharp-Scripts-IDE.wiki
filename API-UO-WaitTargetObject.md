[Українська](API-UO-WaitTargetObject) · [Русский](RU-API-UO-WaitTargetObject) · [English](EN-API-UO-WaitTargetObject) · [Deutsch](DE-API-UO-WaitTargetObject) · [Français](FR-API-UO-WaitTargetObject) · [Italiano](IT-API-UO-WaitTargetObject) · [Español](ES-API-UO-WaitTargetObject) · [繁體中文](ZH-TW-API-UO-WaitTargetObject) · [日本語](JA-API-UO-WaitTargetObject) · [한국어](KO-API-UO-WaitTargetObject)

# UO.WaitTargetObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.WaitTargetObject(object? arg0);
void UO.WaitTargetObject(object? arg0, object? arg1);
```

Готує одну чи дві послідовні відповіді serial на серверні приціли.

## Параметри

- `id` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0. Єдиний аргумент ставить одну мету. Числова та рядкова форми оновлюють TicksTarget однаково.
- `ObjID` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0. Єдиний аргумент ставить одну мету. Числова та рядкова форми оновлюють TicksTarget однаково.
- `id1` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0. Перша мета форми із двома рядками.
- `id2` — Serial/ID предмета або персонажа, число або hex/десятковий рядок, self/backpack/lasttarget/lastobject або збережене ім'я AddObject. Це не type. Перед дією з іменованим об'єктом перевіряйте Exists; недозволений аліас дає serial 0. Друга мета форми із двома рядками; застосовується до наступного окремого прицілу.

## Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

## Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера її не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Попередньо вибрати себе для навички - прямий скрипт

**Параметри та порядок виконання:**

- id="self" - serial свого персонажа. CancelWaitTarget прибирає раніше підготовлені відповіді.
- UseSkill запитує навичку; його серверний приціл отримує підготовлену мету.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### 2. Вибрати відомий об'єкт за числовим serial - функція сценарію

**Параметри та порядок виконання:**

- objectId - приклад serial: замініть своїм. Це не graphic/type.
- Тут ціль лише підготовлена. Наступний крок скрипта повинен викликати дію, яка дійсно очікує на target.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Два приціли: перший об'єкт і другий об'єкт — клас сценарію

**Параметри та порядок виконання:**

- source та destination - попередньо задані імена AddObject. GetSerial повертає рядки, які підходять для форми id1/id2.
- Перший серверний приціл використовує перший, другий - second. Підходить тільки до дії з двома послідовними прицілами; перед іншою дією очищайте непотрібну другу мету.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
