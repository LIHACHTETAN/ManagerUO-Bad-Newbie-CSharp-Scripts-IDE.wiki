[Українська](API-UO-GetGumpID) · [Русский](RU-API-UO-GetGumpID) · [English](EN-API-UO-GetGumpID) · [Deutsch](DE-API-UO-GetGumpID) · [Français](FR-API-UO-GetGumpID) · [Italiano](IT-API-UO-GetGumpID) · [Español](ES-API-UO-GetGumpID) · [繁體中文](ZH-TW-API-UO-GetGumpID) · [日本語](JA-API-UO-GetGumpID) · [한국어](KO-API-UO-GetGumpID)

# UO.GetGumpID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetGumpID(object? arg0);
```

Читає ідентифікатор типу вікна GumpID індексу серверного гампа.

## Параметри

- `GumpIndex` — Обов'язковий int — індекс активного серверного гампа, від 0 до GetGumpsCount()-1. Це не GumpID/serial. Негативне число та індекс поза списком недійсні. Відкриття, закриття та зміна порядку вікон можуть змінити індекс; перед дією перевіряйте GetGumpID/GetGumpSerial.

## Повернене значення

int — 32-бітний ідентифікатор типу вікна GumpID. 0 — недійсний індекс (serial=0 також може бути у самому вікні). При встановленому старшому биті int від'ємний: використовуйте Hex(value) для відображення. Це не type предмета і не індекс.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- Для узгодженої пари serial/GumpID використовуйте один GetGumpInfo: поля info[0] та info[1].

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Показати ID у hex — прямий скрипт

**Параметри та порядок виконання:**

- 0 - перший індекс серверного списку. Hex зберігає бітове уявлення негативного int.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Перевірити межу списку – функція сценарію

**Параметри та порядок виконання:**

- При незмінному списку count знаходиться за останнім індексом, тому missing = 0. Останній допустимий індекс - count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Знайдіть відкрите вікно за відомим ID - класом сценарію

**Параметри та порядок виконання:**

- 0x999 — приклад ID; замініть його реальним ID потрібного вікна. Індекс, ID та serial власника – різні значення.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```
