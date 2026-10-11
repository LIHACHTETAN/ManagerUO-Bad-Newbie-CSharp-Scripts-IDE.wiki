[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Показывает сведения о земле/статическом объекте текущей карты.

## Параметры

- `x` — Мировая координата X. В форме с одним аргументом Y берётся у персонажа.
- `y` — Мировая координата Y. Два аргумента задают X/Y; параметров Z или map у этой команды нет.

## Возвращает

void — возвращаемого значения нет. Результат нельзя присвоить как serial, graphic/type, количество или true/false. Информация выводится в интерфейс/журнал, а не возвращается скрипту.

## Поведение

- Интерактивная команда без аргументов открывает прицел для земли/статики; выбор предмета или персонажа отклоняется. Выбранный тайл показывается в окне и журнале.
- Обычный скрипт без аргументов читает X/Y персонажа без прицела. Координатные формы ищут именно землю (Land) указанной клетки: они не выбирают статический слой по Z.
- В командном режиме найденная земля показывается также в окне. В обычном скрипте сведения выводятся в журнал. Для чтения статических записей массивом используйте GetStaticTileData/GetWorldCell.
- Карта должна быть загружена. При отсутствии земли возвращаемого объекта нет — выводится сообщение.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Земля под персонажем — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет; в процедуре X/Y берутся у персонажа.
- Это вывод информации, а не Array или номер слоя.

```csharp
UO.InfoTile();
```

### 2. Заданная клетка — функция сценария

**Параметры и ход выполнения:**

- x=1445, y=1690 — клетка текущей карты.
- Команда описывает землю этой клетки; для статического объекта нужен интерактивный выбор либо API чтения статик.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3. Соседняя клетка по X — класс сценария

**Параметры и ход выполнения:**

- Передан только x; Y остаётся координатой персонажа.
- Высота и map аргументами не задаются.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
