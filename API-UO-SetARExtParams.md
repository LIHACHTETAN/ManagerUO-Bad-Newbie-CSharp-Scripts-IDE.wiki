[Українська](API-UO-SetARExtParams) · [Русский](RU-API-UO-SetARExtParams) · [English](EN-API-UO-SetARExtParams) · [Deutsch](DE-API-UO-SetARExtParams) · [Français](FR-API-UO-SetARExtParams) · [Italiano](IT-API-UO-SetARExtParams) · [Español](ES-API-UO-SetARExtParams) · [繁體中文](ZH-TW-API-UO-SetARExtParams) · [日本語](JA-API-UO-SetARExtParams) · [한국어](KO-API-UO-SetARExtParams)

# UO.SetARExtParams

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Задає сервер зі списку шардів та персонажа для наступного входу. Корисно, коли скрипт повинен перепідключити певним персонажем того ж облікового запису.

## Параметри

- `ShardName` — Необов'язкове ім'я сервера зі списку входу, не IP і не порт. Порожнє або пропущене значення набирає поточний ShardName. Прогалини з обох боків видаляються.
- `CharName` — Необов'язкове ім'я існуючого персонажа облікового запису. Порожнє або пропущене значення бере ім'я self, якщо воно відоме. Це ім'я, не номер слота та не serial; Непусте ім'я має пріоритет над слотом профілю.
- `UseAtEveryConnect` — Необов'язковий прапор: false/0 за умовчанням — одноразовий вибір; true/1 або інше ненульове ціле — зберігати вибір для подальших входів у цьому сеансі.

## Повернене значення

void - значення немає. Це налаштування наступного входу, а чи не підтвердження підключення чи існування персонажа.

## Поведінка

- У менеджері одноразові імена зберігаються через невдалі мережеві спроби і витрачаються лише після входження у світ. Наступне підключення повертається до параметрів профілю. Постійний вибір діє до нового настроювання або завершення власника сеансу; файл профілю менеджера не переписується. Нове налаштування під час входу відноситься до наступного входу і не втрачається при завершенні поточного.
- В окремому графічному клієнті сервер зберігається як LastServerName, персонаж - через LastCharacterManager. Після успішного входу персонаж також стає останнім використаним: одноразовість не означає автоматичного повернення до колишнього персонажа. Постійний override живе у поточному процесі.
- Сама команда не включає автореконнект і не розриває зв'язок. Для цього окремо використовують SetARStatus, Connect та Disconnect. Імена повинні бути присутніми у списках сервера, порівняння не враховує регістр. Якщо в менеджері вимкнено автоматичний вхід персонажем, залишається ручний вибір. Офлайн ім'я self може бути невідомим: вказуйте імена явно. Команда не змінює обліковий запис, пароль, IP, порт та Encryption; пусті значення без доступного поточного імені не очищають заданий вибір.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. SetARExtParams - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Перший приклад працює лише онлайн. Два порожні рядки беруть поточні імена; true зберігає їх для повторних входів, SetARStatus(true) включає політику автореконнекту. Негайного перепідключення немає.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. SetARExtParams — 2 — функція сценарію

**Параметри та порядок виконання:**

- Другий приклад вибирає Example Character тільки якщо це ім'я є реальним GetCharsListForShard. Масив індексується з 0; ToLowerInvariant порівнює імена без урахування регістру. false означає один успішний вхід, після налаштування включається автореконнект і викликається Disconnect. Замініть своє ім'я на своє. За відсутності імені зв'язок зберігається. Автопауза може затримати відновлення до відновлення зв'язку.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetARExtParams - 3 - клас сценарію

**Параметри та порядок виконання:**

- Третій приклад запускають із працюючого офлайн-скрипту. Явно задані Example Shard та Example Character; замініть їх на реальні імена. true зберігає вибір, false у SetARStatus відключає автоматичні повтори, Connect запитує один вхід. Потрібні збережені реквізити облікового запису. Connect не чекає на готовність світу; автоматично зупинений скрипт не дійде до цих рядків без відновлення.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
