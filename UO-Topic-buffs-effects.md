[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Ефекти та стани персонажа

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Перевірка отруєння, паралічу, польоту та інших станів, а також читання панелі ефектів. Кожна перевірка описує конкретний стан: результат «ні» не означає відсутності всіх інших ефектів.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Панель ефектів | [UO.GetBuffBarInfo](UO-Topic-buffs-effects#uo-getbuffbarinfo) |
| Отруєння | [UO.Poisoned](UO-Topic-character-Part-3#uo-poisoned) |
| Параліч | [UO.Paralyzed](UO-Topic-character-Part-3#uo-paralyzed) |
| Знерухомлення | [UO.Frozen](UO-Topic-character#uo-frozen) |
| Політ | [UO.Flying](UO-Topic-character#uo-flying) |
| Опір | [UO.GetResist](UO-Topic-character-Part-2#uo-getresist) · [UO.GetPhysicalResist](UO-Topic-character-Part-2#uo-getphysicalresist) · [UO.GetFireResist](UO-Topic-character#uo-getfireresist) · [UO.GetColdResist](UO-Topic-character#uo-getcoldresist) · [UO.GetPoisonResist](UO-Topic-character-Part-2#uo-getpoisonresist) · [UO.GetEnergyResist](UO-Topic-character#uo-getenergyresist) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Панель ефектів

[UO.GetBuffBarInfo](UO-Topic-buffs-effects#uo-getbuffbarinfo)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.GetBuffBarInfo

[Параметри, результат та всі сценарії](UO-Topic-buffs-effects#uo-getbuffbarinfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Параметри, результат та всі сценарії](UO-Topic-character-Part-3#uo-paralyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Повний опис команд

---

<a name="uo-getbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Українська](UO-Topic-buffs-effects#uo-getbuffbarinfo) · [Русский](RU-UO-Topic-buffs-effects#uo-getbuffbarinfo) · [English](EN-UO-Topic-buffs-effects#uo-getbuffbarinfo) · [Deutsch](DE-UO-Topic-buffs-effects#uo-getbuffbarinfo) · [Français](FR-UO-Topic-buffs-effects#uo-getbuffbarinfo) · [Italiano](IT-UO-Topic-buffs-effects#uo-getbuffbarinfo) · [Español](ES-UO-Topic-buffs-effects#uo-getbuffbarinfo) · [繁體中文](ZH-TW-UO-Topic-buffs-effects#uo-getbuffbarinfo) · [日本語](JA-UO-Topic-buffs-effects#uo-getbuffbarinfo) · [한국어](KO-UO-Topic-buffs-effects#uo-getbuffbarinfo)

<a name="uo-getbuffbarinfo-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetBuffBarInfo();
```

Повертає знімок buff icons поточного персонажа.

<a name="uo-getbuffbarinfo-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getbuffbarinfo-повернене-значення"></a>
### Повернене значення

Array рядків формату type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 для Timer=uint.MaxValue; інакше max(0,Timer-Time.Ticks). Немає персонажа/іконок – порожній масив.

<a name="uo-getbuffbarinfo-поведінка"></a>
### Поведінка

- Дані беруться з Player.BuffIcons.Values, без запиту на сервер. Значення remainingMilliseconds відноситься до клієнтського таймера і може бути застарілим; -1 означає необмежений таймер, а не помилку. Text може містити символи |, тому передбачається рівно чотири простих слова.

<a name="uo-getbuffbarinfo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getbuffbarinfo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getbuffbarinfo-1-вивести-знімок-buff-bar--прямий-скрипт"></a>
#### 1. Вивести знімок buff bar — прямий скрипт

**Параметри та порядок виконання:**

- Кожен рядок містить type, graphic, залишок таймера та текст.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-2-число-відомих-buffs---функція-сценарію"></a>
#### 2. Число відомих buffs - функція сценарію

**Параметри та порядок виконання:**

- Розмір відбиває поточні клієнтські іконки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-3-свіжий-знімок-після-паузи--клас-сценарію"></a>
#### 3. Свіжий знімок після паузи – клас сценарію

**Параметри та порядок виконання:**

- Новий дзвінок перечитує поточний набір; Старий масив залишається знімком.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
