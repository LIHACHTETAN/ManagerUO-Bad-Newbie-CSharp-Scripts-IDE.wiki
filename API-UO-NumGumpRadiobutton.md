[Українська](API-UO-NumGumpRadiobutton) · [Русский](RU-API-UO-NumGumpRadiobutton) · [English](EN-API-UO-NumGumpRadiobutton) · [Deutsch](DE-API-UO-NumGumpRadiobutton) · [Français](FR-API-UO-NumGumpRadiobutton) · [Italiano](IT-API-UO-NumGumpRadiobutton) · [Español](ES-API-UO-NumGumpRadiobutton) · [繁體中文](ZH-TW-API-UO-NumGumpRadiobutton) · [日本語](JA-API-UO-NumGumpRadiobutton) · [한국어](KO-API-UO-NumGumpRadiobutton)

# UO.NumGumpRadiobutton

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

Встановлює стан радіокнопки у серверному гампі за індексом.

## Параметри

- `GumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.
- `RadiobuttonID` - int - точний ID елемент з опису гампа. Це порядковий номер елемента; відсутній ID не замінюється індексом.
- `Value` — int — 1 увімкнути/вибрати, 0 вимкнути. Також розпізнаються числові ненульові значення, true та checked. Рекомендуються 0 та 1.

## Повернене значення

int (bool) - 1, якщо потрібний елемент знайдено і його підсумкове значення відповідає заданому; 0 при недійсному індексі, відсутності ID/типу елемента або якщо поле не набуло точного значення. Повторная установка уже заданного значения также успешна.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Змінює локальний стан. Поля та зазначені перемикачі відправляються з наступною відповіддю кнопки.
- Вибір радіокнопки знімає вибір сусідньої радіокнопки тієї ж групи; Звичайні прапорці незалежні.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Встановити значення та перевірити результат – прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс вікна; 33 - точний RadiobuttonID; 1 - нове значення. Замініть 33 ID зі свого гампа.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Очистити значення – функція сценарію

**Параметри та порядок виконання:**

- 0 очищає поле або знімає позначку. Повертається успіх зміни, а чи не нове значення поля.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

### 3. Заповнити перед відповіддю – клас сценарію

**Параметри та порядок виконання:**

- 100 - приклад серверного ButtonID підтвердження; його потрібно замінити ID вашого вікна. 0 в SendGumpSelect(0,100) - індекс вікна.
- Відповідь може закрити гамп та змінити індекси. sent означає локальне надсилання, не підтверджений сервером результат операції.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
