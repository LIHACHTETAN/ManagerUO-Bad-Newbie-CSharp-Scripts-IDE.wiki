[Українська](API-UO-WaitForTarget) · [Русский](RU-API-UO-WaitForTarget) · [English](EN-API-UO-WaitForTarget) · [Deutsch](DE-API-UO-WaitForTarget) · [Français](FR-API-UO-WaitForTarget) · [Italiano](IT-API-UO-WaitForTarget) · [Español](ES-API-UO-WaitForTarget) · [繁體中文](ZH-TW-API-UO-WaitForTarget) · [日本語](JA-API-UO-WaitForTarget) · [한국어](KO-API-UO-WaitForTarget)

# UO.WaitForTarget

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.WaitForTarget(object? arg0);
```

Чекає на появу активного курсора мети в межах тайм-ауту.

## Параметри

- `MaxWaitTimeMS` — Максимальне очікування в мілісекундах. Нуль та негативні значення дають одну негайну перевірку; це не нескінченне очікування.

## Повернене значення

int 1 - курсор був активний під час перевірки; 0 - тайм-аут без курсору. Локальний callback-приціл також задовольняє цю перевірку. Це не підтвердження застосування підготовленого WaitTarget: автоматична відповідь може вже витратити курсор до перевірки.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Перевірка виконується з паузами до 25 мс у потоці скрипту і може бути перервана його зупинкою.
- Сам метод не створює приціл і не вибирає ціль.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Чекати на приціл навички — прямий скрипт

**Параметри та порядок виконання:**

- MaxWaitTimeMS=3000, потім вибирається self.
- WaitTargetSelf заздалегідь не ставиться: цей приклад відповідає явно.

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Одна перевірка – функція сценарію

**Параметри та порядок виконання:**

- MaxWaitTimeMS=0.
- ready - 1 або 0; ніякої тривалої паузи немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

### 3. Обробити тайм-аут – клас сценарію

**Параметри та порядок виконання:**

- 500 - половина секунди.
- Відсутність прицілу може означати відмову дії або її автоматичну обробку: звіряйте ігровий журнал.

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
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
