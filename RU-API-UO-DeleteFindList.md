[Українська](API-UO-DeleteFindList) · [Русский](RU-API-UO-DeleteFindList) · [English](EN-API-UO-DeleteFindList) · [Deutsch](DE-API-UO-DeleteFindList) · [Français](FR-API-UO-DeleteFindList) · [Italiano](IT-API-UO-DeleteFindList) · [Español](ES-API-UO-DeleteFindList) · [繁體中文](ZH-TW-API-UO-DeleteFindList) · [日本語](JA-API-UO-DeleteFindList) · [한국어](KO-API-UO-DeleteFindList)

# UO.DeleteFindList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

Удаляет все определения, совпадающие с указанным префиксом list, list/type или list/type/color. Позволяет убрать один вид предметов или конкретный hue, сохранив остальные правила набора.

## Параметры

- `list` — Имя набора правил, например "loot". Передавайте строку без |: этот знак используется внутри записи как разделитель. Регистр имени не учитывается. Это не serial контейнера и не массив найденных предметов.
- `type` — Graphic/type предмета либо body mobile, а не его serial. Обычно int 0..65535, включая 0x0EED; -1 или 0xFFFF означают любой type при поиске. Указывайте одно значение на запись. Несколько типов добавляются отдельными вызовами. Для удаления сравнивается текст поля; пропуск удаляет все записи имени.
- `color` — Hue предмета/тела, не RGB. int 0..65535; 0 — обычный hue 0, -1 или 0xFFFF — любой. В AddFindList пропуск color означает любой hue при поиске. Для удаления это буквальное поле, не wildcard: -1 удаляет только записи с явно сохранённым -1. Пропуск color удаляет все записи list/type независимо от hue.

## Возвращает

void: возвращаемого значения нет. Не присваивайте вызов переменной и не проверяйте его на true/1. Состояние определений можно вывести UO.InfoFindList(); сам поиск запускается отдельно через UO.FindList().

## Поведение

- Определения находятся в состоянии данного скриптового runtime. Самостоятельный другой runtime имеет свой набор; закрытие окна IDE не является очисткой этих правил. Это не файл настроек и не список глобальных объектов игры.
- AddFindList дописывает запись в конец; повторения не удаляются. Для повторной подготовки своего набора сначала вызывайте ClearFindList("имя"). Изменение определений не очищает уже полученные FindItem/FindCount/GetFoundItems.
- Запись хранит текстовые поля. Числовой литерал 0x0EED сохраняется как "3821", строка "0x0EED" — как "0x0EED". Поиск преобразует оба варианта в число, а DeleteFindList сравнивает именно сохранённый текст. Используйте одинаковую форму при добавлении и удалении.
- Неизвестное имя в FindList не является пустым зарегистрированным набором: движок пытается разобрать его как список числовых типов. Нечисловое имя вызывает ошибку преобразования. После удаления последней записи создайте новый набор до поиска по этому имени.
- DeleteFindList(list,type,-1) не удаляет двухпараметрическую запись AddFindList(list,type): у неё нет третьего поля. Совпавшие дубликаты удаляются все; несуществующее совпадение ничего не меняет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Исключить все окраски одного типа — прямой скрипт

**Параметры и ход выполнения:**

- Два аргумента удаляют обе записи золота: и любой hue, и hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Убрать только один hue — функция сценария

**Параметры и ход выполнения:**

- Три аргумента: colors, graphic золота, конкретный hue. Остаётся только hue 0. В других наборах такой graphic не удаляется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

### 3. Удалить набор целиком и создать замену — класс сценария

**Параметры и ход выполнения:**

- Один аргумент удаляет все записи old. Если правила задавались строкой "0x0190", удаляйте той же строкой либо удалите набор по имени.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```
