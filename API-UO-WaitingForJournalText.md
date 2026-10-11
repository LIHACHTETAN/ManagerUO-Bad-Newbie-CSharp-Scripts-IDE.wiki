[Українська](API-UO-WaitingForJournalText) · [Русский](RU-API-UO-WaitingForJournalText) · [English](EN-API-UO-WaitingForJournalText) · [Deutsch](DE-API-UO-WaitingForJournalText) · [Français](FR-API-UO-WaitingForJournalText) · [Italiano](IT-API-UO-WaitingForJournalText) · [Español](ES-API-UO-WaitingForJournalText) · [繁體中文](ZH-TW-API-UO-WaitingForJournalText) · [日本語](JA-API-UO-WaitingForJournalText) · [한국어](KO-API-UO-WaitingForJournalText)

# UO.WaitingForJournalText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitingForJournalText(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Очікує текст із додатковими режимами порівняння та необов'язковим запуском навички/предмету.

## Параметри

- `startTime` - Обов'язкова мітка Now(), int мілісекунд від початку runtime. Перевіряються рядки з міткою не менше startTime; 0 включає записи з нульовою міткою.
- `maxDelay` — Обов'язковий максимум очікування в мілісекундах. 0 та негативні значення означають один негайний прохід, а не нескінченне очікування.
- `text` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `equals` - Необов'язковий int: 0 (за замовчуванням) - підрядок; ненульове значення - весь текст має збігатися з однією альтернативою.
- `ignoreCase` - Необов'язковий int: 0 (за замовчуванням) - враховувати регістр; ненульове - не враховувати.
- `skillNameOrObjectId` — Необов'язкова навичка по імені, serial/hex-рядок або аліас об'єкта, що дозволяється. Спочатку розпізнається назва навички, інакше використовується об'єкт. 0/порожній рядок відключають дію. Навичка/предмет запускається один раз перед пошуком.

## Повернене значення

void - значення, що повертається немає, не привласнюйте виклик змінної. Після завершення GetFoundedTextIndex >= 0 означає, що вибраний запис ще доступний; -1 — не знайдено/запис видалено. GetFoundedTextID показує відповідну альтернативу тільки при успішному виборі.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Опитування з паузою до 25 мс; зупинка скрипта перериває його. Порожній список альтернатив не знаходить тексту. Для bool результату використовуйте WaitJournalLine з його власними параметрами та змістом нульового тайм-ауту.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Чекати на один підрядок — прямий скрипт

**Параметри та порядок виконання:**

- startTime - мітка до очікування; maxDelay=2000 мс; порівняння підрядки з урахуванням регістру.
- Команда не повертає true/false: перевіряється обраний запис.

```csharp
var started = Now();
UO.WaitingForJournalText(started, 2000, "notice");
if (Truth(UO.GetFoundedTextIndex() >= 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Точний збіг без регістру – функція сценарію

**Параметри та порядок виконання:**

- startTime=0; maxDelay=0 - один прохід. equals = 1 - весь текст, ignoreCase - 1 - без регістра.
- Виводиться номер альтернативи 0 або 1; довгий рядок із додатковими словами не підійде.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitingForJournalText(0, 0, "success|failed", 1, 1);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(Convert.ToString(UO.GetFoundedTextID()));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Запустити навичку та чекати на результат — клас сценарію

**Параметри та порядок виконання:**

- Шостий аргумент Hiding запускає навичку один раз. equals = 0 - підрядок, ignoreCase - 1 - без регістра.
- Слова hidden/failed – приклади, замініть текст свого сервера. Замість навички можна вказати serial або lastobject для використання предмета.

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
        var started = Now();
        UO.WaitingForJournalText(started, 3000, "hidden|failed", 0, 1, "Hiding");
        if (Truth(UO.GetFoundedTextIndex() >= 0))
        {
            UO.Print(UO.GetFoundedText());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
