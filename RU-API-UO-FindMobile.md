[Українська](API-UO-FindMobile) · [Русский](RU-API-UO-FindMobile) · [English](EN-API-UO-FindMobile) · [Deutsch](DE-API-UO-FindMobile) · [Français](FR-API-UO-FindMobile) · [Italiano](IT-API-UO-FindMobile) · [Español](ES-API-UO-FindMobile) · [繁體中文](ZH-TW-API-UO-FindMobile) · [日本語](JA-API-UO-FindMobile) · [한국어](KO-API-UO-FindMobile)

# UO.FindMobile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Находит одного ближайшего загруженного персонажа/существо по совместным строковым фильтрам. Самого игрока исключает.

## Параметры

- `stateFilter` — Обычно all / alive / dead; необязателен. Все аргументы в реализации являются строками фильтров, поэтому допустимо объединить несколько слов в одном аргументе.
- `rangeFilter` — Обычно all / near (0..4) / medium (5..9) / far (от 10 до общего радиуса). Числовой радиус в этой позиции не принимается; общий предел меняется через UO.FindDistance(value).
- `verticalFilter` — all / above / below. above: candidate.Z > self.Z, below: candidate.Z < self.Z. Это не этаж и не числовой допуск Z.
- `directionOrKind` — Четвёртая позиция формы с четырьмя аргументами: all, north/south/east/west или human/npc/mob. Может быть составной строкой.
- `directionFilter` — Четвёртая позиция формы с пятью аргументами: all или сравнение X/Y north/south/east/west. Это расположение относительно self, а не направление взгляда.
- `kindFilter` — Пятая позиция: all / human / npc / mob. human включает мужские И женские тела: 0x0190 — мужчина-человек, 0x0191 — женщина-человек, а также стандартные тела эльфов/горгулий и призраков. Полный список: human. npc — IsNpc и human; mob — IsNpc и НЕ human. Слова monster и female не принимаются.

## Возвращает

int: serial одного mobile, либо 0, если совпадений нет. Это не количество, не массив, не type и не bool. Проверка found != 0 означает наличие результата; сравнение found == true недопустимо в C#: int не сравнивается с bool.

## Поведение

- Применяется в UO.FindMobile: от 0 до 5 аргументов. Пропущенные хвостовые аргументы равны all. Каждый аргумент может содержать одно слово или несколько слов, разделённых пробелом, табуляцией, запятой, точкой с запятой, | или +. Все условия объединяются через AND; символ | здесь не означает OR.
- Поиск просматривает только загруженные mobiles, исключает self и ограничивает расстояние величиной max(1, UO.FindDistance()). Расстояние измеряется по правилу max(abs(dx), abs(dy)); диагональная клетка считается одной. Для движущихся объектов дистанция может учитывать очередь шагов, а сравнения X/Y/Z читают текущие координаты.
- Из подходящих выбирается ближайший; при равной дистанции — меньший serial. Возвращается int serial или 0, а не true/false, количество или массив.
- UO.FindMobile не меняет FindItem/FindCount/GetFoundItems, не применяет Ignore и UO.FindVertical, не проверяет видимость, проходимость или линию обзора. Он не выполняет перемещение, выбор target либо загрузку удалённых объектов.
- Числовые радиусы/Z/направления, слова monster, northeast, northwest, southeast, southwest не являются фильтрами. Неизвестное слово вызывает ошибку при проверке кандидата; если кандидатов нет, этот участок может не выполниться. Для диагональной области объединяйте north east и т. п.; для числовой проверки используйте свойства найденных объектов или UO.GetMobiles().

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Поиск и проверка результата — прямой скрипт

**Параметры и ход выполнения:**

- Передано all, all, above: Высота объекта строго больше Z персонажа. Равная Z не подходит.
- 0 обрабатывается до чтения свойств. Print показывает ID, имя и высоты; никакое игровое действие не запускается.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Сочетание условий с временным радиусом — функция сценария

**Параметры и ход выполнения:**

- 18 — внешний предел; alive, near, all, all, mob задаёт совместные условия. near остаётся диапазоном до 4, medium — 5..9, far — от 10.
- Finally возвращает прежний радиус при обычном завершении или обрабатываемой ошибке. Скрипт не расширяет загрузку мира.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная функция для составного фильтра — класс сценария

**Параметры и ход выполнения:**

- В helper передаётся строка "north east". Это несколько условий одного запроса, а не последовательный поиск разных целей.
- FindAndDescribe объявлена целиком. Она возвращает ID/0, не меняя target или персонажа.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Найти существо и отдельно проверить точную дистанцию — прямой скрипт

**Параметры и ход выполнения:**

- alive/all/all/all/mob — пять поддерживаемых позиций. Дистанция 2 проверяется после получения ближайшего результата.
- Такой скрипт не проверяет путь до существа и не начинает движение.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
