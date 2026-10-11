[Українська](API-UO-SetBadLocation) · [Русский](RU-API-UO-SetBadLocation) · [English](EN-API-UO-SetBadLocation) · [Deutsch](DE-API-UO-SetBadLocation) · [Français](FR-API-UO-SetBadLocation) · [Italiano](IT-API-UO-SetBadLocation) · [Español](ES-API-UO-SetBadLocation) · [繁體中文](ZH-TW-API-UO-SetBadLocation) · [日本語](JA-API-UO-SetBadLocation) · [한국어](KO-API-UO-SetBadLocation)

# UO.SetBadLocation

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

Добавляет X/Y в список запрещённых клеток для следующих маршрутов MoveXY, NewMoveXY, MoveXYZ, PMove и запросов GetPathArray/GetPathArray3D.

## Параметры

- `X` — Мировой X исключаемой клетки.
- `Y` — Мировой Y исключаемой клетки.

## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; это не true/false и не число шагов.

## Поведение

- Ключ состоит из X/Y, без карты и Z. Координаты должны быть целыми в пределах 0..65535; выход за диапазон вызывает ошибку скрипта.
- Запреты относятся к runtime вызвавшего скрипта. Новый маршрут или запрос получает их снимок. Уже идущий маршрут сохраняет свой снимок, включая внутренний перерасчёт. После изменения списка запустите новый маршрут.
- Это не изменение карты: обычное ручное движение и маршруты другого runtime не получают этот запрет. Исходную клетку можно покинуть, даже если она отмечена запрещённой.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Исключить соседнюю клетку из расчёта — прямой скрипт

**Параметры и ход выполнения:**

- X/Y — клетка восточнее персонажа.
- Если возможен обход, возвращается другой полный путь; персонаж не двигается.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Добавить две клетки — функция сценария

**Параметры и ход выполнения:**

- Каждый вызов добавляет одну пару X/Y.
- Повтор пары не создаёт второй отдельный запрет; Z не является параметром.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

### 3. Задать известное препятствие в соседней клетке — класс сценария

**Параметры и ход выполнения:**

- Координаты замените реально непроходимой клеткой. Команда настраивает локальные данные маршрута и не создаёт объект в мире.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```
