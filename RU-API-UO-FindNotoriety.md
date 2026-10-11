[Українська](API-UO-FindNotoriety) · [Русский](RU-API-UO-FindNotoriety) · [English](EN-API-UO-FindNotoriety) · [Deutsch](DE-API-UO-FindNotoriety) · [Français](FR-API-UO-FindNotoriety) · [Italiano](IT-API-UO-FindNotoriety) · [Español](ES-API-UO-FindNotoriety) · [繁體中文](ZH-TW-API-UO-FindNotoriety) · [日本語](JA-API-UO-FindNotoriety) · [한국어](KO-API-UO-FindNotoriety)

# UO.FindNotoriety

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Ищет другого mobile по одному body/type и разрешённой notoriety. Подходит, когда нужен определённый вид персонажа с нужным отношением; расширенные формы позволяют ограничить радиус, высоту и hue. Это только выбор объекта, не атака.

## Параметры

- `type` — Один числовой graphic тела или hex-строка; не serial, не type надетой вещи и не массив. 0x0190 (400) — мужчина-человек, 0x0191 (401) — женщина-человек; это разные точные фильтры. Для двух body нужны отдельные вызовы или GetMobiles с маской. -1 или 0xFFFF — любое тело.
- `notoriety` — Статус отношения к персонажу, полученный от сервера: 0 — неизвестный, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означает один статус; "5|6" или массив чисел — любой из перечисленных. Это не цвет одежды и не класс. Отрицательное число (обычно -1), 0xFFFF, "any", пустая строка или пустой массив отдельно отключают этот фильтр. Некорректная строка без допустимых чисел не находит никого. Порядок статусов приоритет не задаёт. Фильтр 5 выбирает Enemy, а не автоматически любого NPC/монстра; реальные значения зависят от сервера. Несколько значений объединяются как OR: число 5, строка "5|6" либо плоский массив чисел/числовых строк. Можно смешать плоский массив и отдельные аргументы. Порядок значений приоритет не задаёт. Нечисловые токены исключаются; полностью ошибочная маска не находит ничего. Вложенные массивы не являются числами и игнорируются как ошибочные элементы; многомерные маски не поддерживаются. Особенность двухаргументной числовой формы: только отрицательный код отключает фильтр, числовой 0xFFFF считается буквальным кодом и обычно не находит никого.
- `distance` — Горизонтальный радиус в клетках включительно: 5 допускает расстояние 0..5. Расстояние — max(abs(dx),abs(dy)), поэтому соседняя диагональ тоже 1. По умолчанию или при отрицательном числе берётся UO.FindDistance(), а не безлимитный поиск. 0 оставляет ту же клетку X/Y. Не длина маршрута; препятствия и этажи этим параметром не проверяются.
- `nearest` — false/0 по умолчанию: первый подходящий в порядке перечисления мира, без гарантии ближайшего или меньшего ID. true/1: ближайший, при равенстве меньший serial.
- `maxZ` — Максимум abs(Z цели - Z своего персонажа) включительно, в единицах Z мира. Это не число этажей и не клетки X/Y. maxZ=4 при Z игрока 10 допускает Z цели 6..14; 0 требует ровно одинаковую высоту. По умолчанию/при отрицательном числе берётся UO.FindVertical(). На лестнице равная Z может исключить нужную цель. Даже малая разность Z не доказывает доступность этажа.
- `color` — Hue самого mobile: int или числовая/hex-строка. Отрицательное число (-1 по умолчанию) и 0xFFFF — любой hue; 0 — именно hue 0, а не любое значение. Не цвет полоски notoriety и не оттенок одежды. Цвет надетой вещи этот параметр не проверяет.
- `container` — Отсутствует по умолчанию: мир. При указании допустимы ground/"ground"/UO.Ground(), числа 0/1, а также -1/"my" как совместимые обозначения мира именно в этой команде. Явный serial контейнера или "backpack" возвращает 0: внутри контейнера нет mobiles. Не добавляет поиск вещей.

## Возвращает

int — serial выбранного mobile или 0, если подходящего нет. Это ID, а не graphic/type, число найденных объектов или true/false: используйте if (found != 0) { ... }, не found == true. Найденный ID можно передать UO.AddObject, UO.Attack или UO.Follow, но каждое игровое действие вызывается отдельно.

## Поведение

- Поиск читает только mobiles, уже загруженные клиентом; уничтоженные записи и Ignore исключены. Сам вызов не открывает target, не атакует, не идёт к цели и не запрашивает у сервера удалённые объекты.
- Расстояние — геометрическое max(abs(dx),abs(dy)), не длина маршрута. Близость не гарантирует отсутствие стены или доступность другого этажа. Состояние может измениться после возврата.
- Жизнь, скрытность и линия обзора автоматически не проверяются. Если они важны, используйте GetMobiles с aliveOnly/visibleOnly либо свои проверки. Наличие у сервера статуса Enemy не делает любого NPC подходящим.
- От 2 до 7 аргументов. Для передачи maxZ нужно указать предыдущие distance и nearest. Для нескольких notoriety в этой команде используйте одну маску "5|6" или плоский массив во втором аргументе; третий аргумент — distance, не второй статус.
- Важное различие форм: два аргумента с ЧИСЛОВОЙ notoriety вызывают bridge.FindNotoriety, сбрасывают старые FindItem/FindCount/GetFoundItems и записывают все совпадения. Два аргумента со СТРОКОЙ/МАССИВОМ, а также любые формы с 3..7 аргументами возвращают только ID, сохраняя прежние поля Find*. Не читайте FindCount как итог расширенного запроса.
- Все формы исключают self и Ignore, используют предел Z; фильтры жив/видим и линия обзора отсутствуют. Отсутствие совпадений возвращает 0. Нечитаемый type/distance/maxZ/color вызывает ошибку преобразования.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Посчитать мужчин и женщин с репутацией Enemy — прямой скрипт

**Параметры и ход выполнения:**

- 0x0190 (400) — мужское человеческое тело, 0x0191 (401) — женское. 5 — Enemy. Каждый вызов принимает ОДИН body; строка 0x0190|0x0191 в этой позиции не поддерживается. Используются текущие FindDistance/FindVertical.
- После второго вызова FindItem/FindCount/GetFoundItems относятся только к женским телам; первое количество сохранено в menCount. Возвращённые man/woman — первый serial или 0, не количество. NPC с такими телами тоже могут попасть в результат; призраки и другие расы в эти два body не входят.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

### 2. Ближайший из двух статусов с ограничением высоты — функция сценария

**Параметры и ход выполнения:**

- -1 в первом параметре — любое тело; -1 в шестом — любой hue. ground — мир. FindCount после этой формы не обновлён; используйте found.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Массив статусов во втором параметре — класс сценария

**Параметры и ход выполнения:**

- Массив содержит два кода. Отсутствующие хвостовые аргументы означают текущий радиус/Z, nearest=false и любой hue. Это не запись UO.FindNotoriety(type,5,6): там 6 было бы радиусом.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
