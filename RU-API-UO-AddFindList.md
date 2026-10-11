[Українська](API-UO-AddFindList) · [Русский](RU-API-UO-AddFindList) · [English](EN-API-UO-AddFindList) · [Deutsch](DE-API-UO-AddFindList) · [Français](FR-API-UO-AddFindList) · [Italiano](IT-API-UO-AddFindList) · [Español](ES-API-UO-AddFindList) · [繁體中文](ZH-TW-API-UO-AddFindList) · [日本語](JA-API-UO-AddFindList) · [한국어](KO-API-UO-AddFindList)

# UO.AddFindList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

Добавляет правило type/hue в именованный набор для UO.FindList. Набор позволяет повторно искать несколько видов предметов или тел mobiles и задавать приоритет типов порядком добавления.

## Параметры

- `list` — Имя набора правил, например "loot". Передавайте строку без |: этот знак используется внутри записи как разделитель. Регистр имени не учитывается. Это не serial контейнера и не массив найденных предметов.
- `type` — Graphic/type предмета либо body mobile, а не его serial. Обычно int 0..65535, включая 0x0EED; -1 или 0xFFFF означают любой type при поиске. Указывайте одно значение на запись. Несколько типов добавляются отдельными вызовами.
- `color` — Hue предмета/тела, не RGB. int 0..65535; 0 — обычный hue 0, -1 или 0xFFFF — любой. В AddFindList пропуск color означает любой hue при поиске.

## Возвращает

void: возвращаемого значения нет. Не присваивайте вызов переменной и не проверяйте его на true/1. Состояние определений можно вывести UO.InfoFindList(); сам поиск запускается отдельно через UO.FindList().

## Поведение

- Определения находятся в состоянии данного скриптового runtime. Самостоятельный другой runtime имеет свой набор; закрытие окна IDE не является очисткой этих правил. Это не файл настроек и не список глобальных объектов игры.
- AddFindList дописывает запись в конец; повторения не удаляются. Для повторной подготовки своего набора сначала вызывайте ClearFindList("имя"). Изменение определений не очищает уже полученные FindItem/FindCount/GetFoundItems.
- Запись хранит текстовые поля. Числовой литерал 0x0EED сохраняется как "3821", строка "0x0EED" — как "0x0EED". Поиск преобразует оба варианта в число, а DeleteFindList сравнивает именно сохранённый текст. Используйте одинаковую форму при добавлении и удалении.
- Неизвестное имя в FindList не является пустым зарегистрированным набором: движок пытается разобрать его как список числовых типов. Нечисловое имя вызывает ошибку преобразования. После удаления последней записи создайте новый набор до поиска по этому имени.
- Аргументы сохраняются сразу; проверка числового type/hue выполняется при FindList. AddFindList не ищет, не переносит предметы и не добавляет serial в Ignore.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Подготовить собственный набор добычи и получить результаты — прямой скрипт

**Параметры и ход выполнения:**

- 0x0EED — золото, 0x0F7A — второй graphic набора. При других данных сервера замените graphics. Полная процедура BuildLoot приведена выше.
- FindCount(item) читает количество единиц конкретного стека; GetFoundItems содержит distinct serial. Никакого переноса этот пример не выполняет.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Искать только предмет нужной окраски в рюкзаке — функция сценария

**Параметры и ход выполнения:**

- 0x0044 фильтрует hue; это не serial. backpack ищет прямое содержимое рюкзака. AddObject сохраняет выбранный объект под именем в этом runtime.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Типы тел и несколько значений notoriety — класс сценария

**Параметры и ход выполнения:**

- В каждой записи отсутствующий color означает любой hue. Строка "5|6" разрешает два кода notoriety; этот фильтр исключает обычные Item. Поиск не атакует и не запускает Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
