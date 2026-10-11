[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

Создаёт или убирает локальную стрелку к координатам. Помогает отметить место возвращения. Не запускает навык Tracking, не ищет существ и не перемещает персонажа.

## Параметры

- `flag` — 0 — убрать локальную стрелку; любое другое целое — показать. UO.Track() и UO.Track(1) ставят её в текущих X/Y персонажа. UO.Track(1, x, y) ставит её в указанной точке; UO.Track(0, x, y) игнорирует координаты. Двухпараметровая форма не входит в зарегистрированный API.
- `flagRaw` — 0 — убрать локальную стрелку; любое другое целое — показать. UO.Track() и UO.Track(1) ставят её в текущих X/Y персонажа. UO.Track(1, x, y) ставит её в указанной точке; UO.Track(0, x, y) игнорирует координаты. Двухпараметровая форма не входит в зарегистрированный API.
- `x` — Координаты клетки на текущей карте, не пиксели окна. Z и номер карты не принимаются. Выберите существующую точку своей карты; команда не проверяет проходимость, не прокладывает маршрут и не следует за движущейся целью.
- `y` — Координаты клетки на текущей карте, не пиксели окна. Z и номер карты не принимаются. Выберите существующую точку своей карты; команда не проверяет проходимость, не прокладывает маршрут и не следует за движущейся целью.

## Возвращает

void — значения нет; команда не возвращает успех движения или bool. Изменяется только локальный маркер.

## Поведение

- Серверные и локальная стрелки хранятся отдельно. Track(0) не удаляет серверную стрелку. Без графики маркер сохраняется и появляется при открытии окна. Закрытие игрового окна не удаляет маркеры; разрыв соединения очищает их. Сервер может переместить или убрать свою стрелку. Координаты не доказывают, что цель достижима.
- Координаты клетки на текущей карте, не пиксели окна. Z и номер карты не принимаются. Выберите существующую точку своей карты; команда не проверяет проходимость, не прокладывает маршрут и не следует за движущейся целью.
- 0 — убрать локальную стрелку; любое другое целое — показать. UO.Track() и UO.Track(1) ставят её в текущих X/Y персонажа. UO.Track(1, x, y) ставит её в указанной точке; UO.Track(0, x, y) игнорирует координаты. Двухпараметровая форма не входит в зарегистрированный API.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямое применение — прямой скрипт

**Параметры и ход выполнения:**

- UO.Track() запоминает текущую точку: после ухода стрелка показывает назад. Точка не обновляется автоматически вслед за персонажем.

```csharp
UO.Track();
```

### 2. Игровое условие — функция сценария

**Параметры и ход выполнения:**

- Показывается локальная стрелка к 1450,1690 на текущей карте. Если вы уже в пределах одной клетки, Track(0) убирает её. Подставьте свои координаты.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Функция MarkIfDistant использует те же X/Y и distance: если цель дальше двух клеток, ставит стрелку, иначе убирает. Функция целиком приведена ниже; движения или ожидания достижения здесь нет.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
