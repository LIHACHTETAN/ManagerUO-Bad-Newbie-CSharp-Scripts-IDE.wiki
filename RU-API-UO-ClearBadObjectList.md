[Українська](API-UO-ClearBadObjectList) · [Русский](RU-API-UO-ClearBadObjectList) · [English](EN-API-UO-ClearBadObjectList) · [Deutsch](DE-API-UO-ClearBadObjectList) · [Français](FR-API-UO-ClearBadObjectList) · [Italiano](IT-API-UO-ClearBadObjectList) · [Español](ES-API-UO-ClearBadObjectList) · [繁體中文](ZH-TW-API-UO-ClearBadObjectList) · [日本語](JA-API-UO-ClearBadObjectList) · [한국어](KO-API-UO-ClearBadObjectList)

# UO.ClearBadObjectList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ClearBadObjectList();
```

Удаляет все правила type/hue/radius, добавленные SetBadObject в текущем runtime.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

## Поведение

- Параметров нет. Повторный вызов при пустом списке безопасен.
- Не очищает SetBadLocation и не убирает естественные препятствия. Новое движение или запрос пути использует очищенный список; ранее запущенный маршрут сохраняет собственный снимок.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Сбросить правила предметов — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет; вызов записывается отдельной строкой.
- Нет результата true/false и нет количества удалённых правил.

```csharp
UO.ClearBadObjectList();
```

### 2. Заменить набор правил — функция сценария

**Параметры и ход выполнения:**

- После очистки добавляется только type=0x398C любого цвета.
- Radius=2 исключает квадрат 5×5 вокруг подходящих предметов при следующем маршруте.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

### 3. Пересчитать путь после полного сброса прикладных запретов — класс сценария

**Параметры и ход выполнения:**

- Два списка независимы: для сброса обоих вызываются обе команды.
- Три клетки восточнее — пример цели. Проходимость карты, высота и лимит поиска сохраняются; пустой массив остаётся допустимым результатом.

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
