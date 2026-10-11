[Українська](API-UO-DeleteIgnoreList) · [Русский](RU-API-UO-DeleteIgnoreList) · [English](EN-API-UO-DeleteIgnoreList) · [Deutsch](DE-API-UO-DeleteIgnoreList) · [Français](FR-API-UO-DeleteIgnoreList) · [Italiano](IT-API-UO-DeleteIgnoreList) · [Español](ES-API-UO-DeleteIgnoreList) · [繁體中文](ZH-TW-API-UO-DeleteIgnoreList) · [日本語](JA-API-UO-DeleteIgnoreList) · [한국어](KO-API-UO-DeleteIgnoreList)

# UO.DeleteIgnoreList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

Удаляет весь именованный фильтр либо выбранные правила внутри него. Используйте, когда определённый type или hue снова нужно допускать к поиску, сохранив остальные исключения.

## Параметры

- `list` — Произвольное непустое имя, например "loot_skip". Имя не учитывает регистр. Это не имя предмета, не serial контейнера и не имя FindList.
- `type` — Graphic/type предмета либо body mobile. Например 0x0EED — золото, 0x0191 — женское человеческое тело. Число или числовая строка ("0x0EED", "3821"); -1/другое отрицательное/0xFFFF — любой type. Значения больше 65535 недопустимы. Для нескольких type добавьте несколько правил. Если не передан — удалить весь список; если передан без color — все правила именно этого type.
- `color` — Hue: 0 — только неокрашенные, 0x0044 — пример точного цвета; отрицательное или 0xFFFF — любой. Значения больше 65535 недопустимы. В Add по умолчанию -1. Type и hue внутри одного правила соединяются условием И; разные правила — ИЛИ. При удалении задаёт точную маску правила; -1 удаляет правило «любой цвет», а не все отдельные цвета.

## Возвращает

void — значения нет. Используйте отдельной строкой без var result = и без проверки =true. Команда изменяет локальный фильтр; не возвращает число предметов и ничего не отправляет серверу.

## Поведение

- Число 3821 и строка "0x0EED" обозначают один type. Удаление несуществующего правила ничего не меняет. Имя выбранного списка сохраняется, даже если сам список удалён; он становится пустым.
- Именованный список содержит правила graphic/type + hue, а обычный Ignore содержит конкретные serial. Это разные фильтры: они объединяются при поддерживающем их поиске. Объекты остаются видимыми и доступными прямому UseObject/MoveItem; это не Hide и не запрет действий.
- Имя списка не учитывает регистр; пробелы по краям удаляются. Активен один именованный список, первоначально default. AddIgnoreList не выбирает его автоматически. SelectIgnoreList("") отключает только именованный фильтр.
- Правила действуют на новые поиски, включая предметы, загруженные ПОСЛЕ их добавления. Уже полученный массив и предыдущий результат FindCount не пересчитываются до нового поиска. Не выбирайте список с правилом -1,-1, если не хотите исключить всё.
- Фильтр учитывают FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx и расширенные выборки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, где он предусмотрен, обходит и serial, и type/hue. Полное перечисление GetContent/GetEquipment, GetWorldItems() без аргументов и словесный FindMobile(human,near,...) не используют эти правила.
- GetIgnoreList возвращает только явно добавленные serial; строки именованного списка в этот массив не входят. IgnoreReset очищает весь serial-фильтр, IgnoreOff(serial) снимает одно serial-исключение; именованные правила сохраняются. ClearIgnoreList() без аргументов очищает оба вида.
- Состояние принадлежит общему состоянию скриптов профиля клиента; изменение влияет на другие скрипты с этим состоянием. Настройки входят в сохраняемый снимок. После изменения правил другой скрипт может уже выполнять поиск со снятым ранее снимком — следующий поиск увидит обновление.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Удалить весь набор — прямой скрипт

**Параметры и ход выполнения:**

- Удаляется только temporary. Другие списки и Ignore(serial) сохраняются.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

### 2. Разрешить все окраски одного type — функция сценария

**Параметры и ход выполнения:**

- Удалены оба правила робы, правило золота осталось. Общее правило -1,type-any другого вида, если было добавлено, само не удаляется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

### 3. Удалить только правило точного цвета — класс сценария

**Параметры и ход выполнения:**

- 68 = 0x0044: числовые формы совпадают. Неокрашенные робы остаются исключены. Если существует ещё правило этого type с hue=-1, оно продолжит исключать и цвет 68.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```
