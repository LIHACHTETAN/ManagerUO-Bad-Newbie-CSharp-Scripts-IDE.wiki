[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearBadObjectList();
```

Видаляє всі правила type/hue/radius, додані SetBadObject у поточному runtime.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

## Поведінка

- Параметрів немає. Повторний дзвінок при порожньому списку є безпечним.
- Не очищає SetBadLocation і не прибирає природних перешкод. Новий рух або запит на шляху використовує очищений список; Раніше запущений маршрут зберігає власний знімок.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Скинути правила предметів – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; дзвінок записується окремим рядком.
- Немає результату true/false та немає кількості віддалених правил.

```csharp
UO.ClearBadObjectList();
```

### 2. Замінити набір правил – функція сценарію

**Параметри та порядок виконання:**

- Після очищення додається лише type=0x398C будь-якого кольору.
- Radius=2 виключає квадрат 5×5 навколо відповідних предметів при наступному маршруті.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3. Перерахувати шлях після повного скидання прикладних заборон – клас сценарію

**Параметри та порядок виконання:**

- Два списки є незалежними: для скидання обох викликаються обидві команди.
- Три клітини на схід — приклад мети. Прохідність картки, висота та ліміт пошуку зберігаються; порожній масив залишається допустимим результатом.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
