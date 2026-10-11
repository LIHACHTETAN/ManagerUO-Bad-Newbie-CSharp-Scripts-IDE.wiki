[Українська](API-UO-GetGumpInfo) · [Русский](RU-API-UO-GetGumpInfo) · [English](EN-API-UO-GetGumpInfo) · [Deutsch](DE-API-UO-GetGumpInfo) · [Français](FR-API-UO-GetGumpInfo) · [Italiano](IT-API-UO-GetGumpInfo) · [Español](ES-API-UO-GetGumpInfo) · [繁體中文](ZH-TW-API-UO-GetGumpInfo) · [日本語](JA-API-UO-GetGumpInfo) · [한국어](KO-API-UO-GetGumpInfo)

# UO.GetGumpInfo

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

Повертає узгоджений знімок ідентифікаторів та елементів одного серверного гампа.

## Параметри

- `GumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

## Повернене значення

Array - рівно п'ять елементів: [0] int serial; [1] int GumpID; [2] Array<string> непустих текстів; [3] Array<string> описів звичайних кнопок; [4] Array<string> опис всіх живих елементів, включаючи вкладені. Недійсний/закритий або ігмпований цим скриптом гамп дає порожній масив []. ID зі старшим бітом представлені негативним int. Порожній текстовий масив сам собою означає відсутність вікна.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Увесь знімок копіюється в одному запиті ігрового потоку. Зміни/закриття вікна після повернення не змінюють збережений масив.
- В описі контролю вказано тип, сторінка, ID, X/Y, розміри. Кнопки додатково містять ButtonID, action, toPage та graphic; перемикачі - ID, checked, inactive/active. Тексти можуть містити пробіли та знаки =; Рядок не можна безумовно розбирати за пробілами.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial приховують результат тільки цього читання у поточному скрипті; ClearGumpsIgnore знімає ці фільтри. GetGumpsCount не зменшується.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати обидва ID — прямий скрипт

**Параметри та порядок виконання:**

- GumpIndex=0 - перший серверний гамп. Перевірка довжини захищає доступ до полів відсутнього вікна.
- info[0] — serial, info[1] — GumpID; обидва належать до одного запису.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Перерахувати реальні ButtonID – функція сценарію

**Параметри та порядок виконання:**

- info[3] - масив описів кнопок; поле ButtonID у рядку задає ID для відповіді. i — лише індекс рядка, не ButtonID.
- Кнопки радіо відносяться до перемикачів і присутні в info[4], а не у списку звичайних кнопок.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Зберегти текст до закриття клас сценарію

**Параметри та порядок виконання:**

- info[2] - копія текстів. Закриття допускається лише для вікна без заборони NoClose.
- Закриття не очищає збережені тексти; порожній масив текстів допустимо і у вікна.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
