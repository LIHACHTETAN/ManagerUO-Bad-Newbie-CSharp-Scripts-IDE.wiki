[Українська](API-UO-NumGumpButton) · [Русский](RU-API-UO-NumGumpButton) · [English](EN-API-UO-NumGumpButton) · [Deutsch](DE-API-UO-NumGumpButton) · [Français](FR-API-UO-NumGumpButton) · [Italiano](IT-API-UO-NumGumpButton) · [Español](ES-API-UO-NumGumpButton) · [繁體中文](ZH-TW-API-UO-NumGumpButton) · [日本語](JA-API-UO-NumGumpButton) · [한국어](KO-API-UO-NumGumpButton)

# UO.NumGumpButton

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.NumGumpButton(object? arg0, object? arg1);
```

Активує існуючу кнопку серверного гампа по строгому індексу вікна та точному ButtonID.

## Параметри

- `GumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.
- `Value` — int — ButtonID із опису звичайної кнопки. Чи не номер рядка, не graphic кнопки, не GumpID.

## Повернене значення

int (bool) — 1, якщо вікно та кнопка знайдені та локальна дія виконана; 0, якщо немає вікна/кнопки. Зміна сторінки теж повертає 1. Це не є підтвердженням обробки сервером.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Кнопка SwitchPage перемикає сторінку локально. Кнопка Activate викликає відповідь гампа; вікно зазвичай закривається. На відміну від SendGumpSelect, ця команда вимагає існуючого ButtonID у дереві контролів.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Натиснути відому кнопку - прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна, 77 - приклад ButtonID з інспектора. Для вашої форми потрібен її реальний ID.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Спочатку перевірити тип вікна – функція сценарію

**Параметри та порядок виконання:**

- 0x12345678 - очікуваний GumpID, 100 - ButtonID. Ці два числа відносяться до різних просторів ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Змінити прапорець перед кнопкою – клас сценарію

**Параметри та порядок виконання:**

- 33 — ID прапорець, 1 — увімкнути, 100 — ID кнопки. Стан прапорця потрапить у відповідь лише кнопці Activate.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
