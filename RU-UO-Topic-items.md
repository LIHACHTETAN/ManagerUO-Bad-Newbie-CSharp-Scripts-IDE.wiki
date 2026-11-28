[Українська](UO-Topic-items) · [Русский](RU-UO-Topic-items) · [English](EN-UO-Topic-items) · [Deutsch](DE-UO-Topic-items) · [Français](FR-UO-Topic-items) · [Italiano](IT-UO-Topic-items) · [Español](ES-UO-Topic-items) · [繁體中文](ZH-TW-UO-Topic-items) · [日本語](JA-UO-Topic-items) · [한국어](KO-UO-Topic-items)

# Предметы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Свойства, использование и перенос предметов. Serial выбирает конкретный предмет; type/graphic выбирает вид. Перенос единиц стека и число переносимых items имеют разные параметры.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Item Properties | [UO.GetSerial](RU-UO-Topic-items#uo-getserial) · [UO.GetType](RU-UO-Topic-items#uo-gettype) · [UO.GetGraphic](RU-UO-Topic-items#uo-getgraphic) · [UO.GetColor](RU-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](RU-UO-Topic-items#uo-getquantity) · [UO.GetName](RU-UO-Topic-items#uo-getname) · [UO.GetTooltip](RU-UO-Topic-items#uo-gettooltip) · [UO.ContainerOf](RU-UO-Topic-containers#uo-containerof) · [UO.GetParent](RU-UO-Topic-containers#uo-getparent) · [UO.GetLayer](RU-UO-Topic-items#uo-getlayer) · [UO.IsMovable](RU-UO-Topic-items#uo-ismovable) · [UO.GetX](RU-UO-Topic-world-geometry#uo-getx) · [UO.GetY](RU-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](RU-UO-Topic-world-geometry-Part-2#uo-getz) |
| Поиск предметов | [UO.FindType](RU-UO-Topic-search-Part-2#uo-findtype) · [UO.FindTypeEx](RU-UO-Topic-search-Part-2#uo-findtypeex) · [UO.FindTypesArrayEx](RU-UO-Topic-search-Part-2#uo-findtypesarrayex) · [UO.FindItem](RU-UO-Topic-search#uo-finditem) · [UO.FindAnyType](RU-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](RU-UO-Topic-search#uo-findatcoord) · [UO.FindList](RU-UO-Topic-search#uo-findlist) · [UO.FindDistance](RU-UO-Topic-search#uo-finddistance) · [UO.FindVertical](RU-UO-Topic-search-Part-2#uo-findvertical) |
| Использование предметов | [UO.UseObject](RU-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](RU-UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](RU-UO-Topic-items-Part-2#uo-usefromground) · [UO.UseWorldObject](RU-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](RU-UO-Topic-items-Part-2#uo-useitemonmobile) |
| Moving Предметы | [UO.Grab](RU-UO-Topic-items#uo-grab) · [UO.Drag](RU-UO-Topic-items#uo-drag) · [UO.Drop](RU-UO-Topic-items#uo-drop) · [UO.MoveItem](RU-UO-Topic-items-Part-2#uo-moveitem) · [UO.MoveItems](RU-UO-Topic-items-Part-2#uo-moveitems) · [UO.MassMove](RU-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](RU-UO-Topic-items#uo-emptycontainer) |
| Ground Предметы | [UO.GetWorldItems](RU-UO-Topic-search-Part-2#uo-getworlditems) · [UO.FindType](RU-UO-Topic-search-Part-2#uo-findtype) · [UO.CountGround](RU-UO-Topic-search#uo-countground) · [UO.MoveItem](RU-UO-Topic-items-Part-2#uo-moveitem) |
| Контейнерные предметы | [UO.GetContent](RU-UO-Topic-containers#uo-getcontent) · [UO.FindTypeEx](RU-UO-Topic-search-Part-2#uo-findtypeex) · [UO.OpenContainer](RU-UO-Topic-containers#uo-opencontainer) |
| Поддельные/клиентские товары | [UO.MakeFakeItem](RU-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](RU-UO-Topic-items#uo-deleteobject) |
| Dye | [UO.Dye](RU-UO-Topic-items#uo-dye) |

<a id="все-команды-темы"></a>
## Все команды темы

### Свойства предмета

[UO.Exists](RU-UO-Topic-items#uo-exists) · [UO.IsObjectExists](RU-UO-Topic-items#uo-isobjectexists) · [UO.GetSerial](RU-UO-Topic-items#uo-getserial) · [UO.GetType](RU-UO-Topic-items#uo-gettype) · [UO.GetGraphic](RU-UO-Topic-items#uo-getgraphic) · [UO.GetColor](RU-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](RU-UO-Topic-items#uo-getquantity) · [UO.Name](RU-UO-Topic-items-Part-2#uo-name) · [UO.GetName](RU-UO-Topic-items#uo-getname) · [UO.GetAltName](RU-UO-Topic-items#uo-getaltname) · [UO.GetTooltip](RU-UO-Topic-items#uo-gettooltip) · [UO.GetTooltipRec](RU-UO-Topic-items#uo-gettooltiprec) · [UO.GetLayer](RU-UO-Topic-items#uo-getlayer) · [UO.GetLocked](RU-UO-Topic-items#uo-getlocked) · [UO.IsMovable](RU-UO-Topic-items#uo-ismovable) · [UO.GetFlags](RU-UO-Topic-items#uo-getflags) · [UO.ReceiveObjectName](RU-UO-Topic-items-Part-2#uo-receiveobjectname) · [UO.UpdateObject](RU-UO-Topic-items-Part-2#uo-updateobject)

### Использование предметов

[UO.UseObject](RU-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](RU-UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](RU-UO-Topic-items-Part-2#uo-usefromground) · [UO.UseWorldObject](RU-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](RU-UO-Topic-items-Part-2#uo-useitemonmobile) · [UO.ClickOnObject](RU-UO-Topic-items#uo-clickonobject) · [UO.TicksUse](RU-UO-Topic-items-Part-2#uo-ticksuse)

### Moving Предметы

[UO.Grab](RU-UO-Topic-items#uo-grab) · [UO.Drag](RU-UO-Topic-items#uo-drag) · [UO.DragItem](RU-UO-Topic-items#uo-dragitem) · [UO.Drop](RU-UO-Topic-items#uo-drop) · [UO.DropHere](RU-UO-Topic-items#uo-drophere) · [UO.DropItem](RU-UO-Topic-items#uo-dropitem) · [UO.MoveItem](RU-UO-Topic-items-Part-2#uo-moveitem) · [UO.MoveItems](RU-UO-Topic-items-Part-2#uo-moveitems) · [UO.MassMove](RU-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](RU-UO-Topic-items#uo-emptycontainer) · [UO.DropDelay](RU-UO-Topic-items#uo-dropdelay) · [UO.DropCheckCoord](RU-UO-Topic-items#uo-dropcheckcoord) · [UO.Picking](RU-UO-Topic-items-Part-2#uo-picking)

### Поддельные/клиентские предметы

[UO.MakeFakeItem](RU-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](RU-UO-Topic-items#uo-deleteobject)

### Dye

[UO.Dye](RU-UO-Topic-items#uo-dye)

### Сохраненные объекты

[UO.AddObject](RU-UO-Topic-items#uo-addobject) · [UO.AddType](RU-UO-Topic-items#uo-addtype) · [UO.EasyObject](RU-UO-Topic-items#uo-easyobject) · [UO.UserObject](RU-UO-Topic-items-Part-2#uo-userobject) · [UO.LastObject](RU-UO-Topic-items#uo-lastobject) · [UO.Forget](RU-UO-Topic-items#uo-forget)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.MoveItem

[Параметры, результат и все сценарии](RU-UO-Topic-items-Part-2#uo-moveitem)

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### UO.MassMove

[Параметры, результат и все сценарии](RU-UO-Topic-items#uo-massmove)

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

## Части справочника

[1](RU-UO-Topic-items) · [2](RU-UO-Topic-items-Part-2)

## Полное описание команд

---

<a name="uo-addobject"></a>
## UO.AddObject

[Українська](UO-Topic-items#uo-addobject) · [Русский](RU-UO-Topic-items#uo-addobject) · [English](EN-UO-Topic-items#uo-addobject) · [Deutsch](DE-UO-Topic-items#uo-addobject) · [Français](FR-UO-Topic-items#uo-addobject) · [Italiano](IT-UO-Topic-items#uo-addobject) · [Español](ES-UO-Topic-items#uo-addobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-addobject) · [日本語](JA-UO-Topic-items#uo-addobject) · [한국어](KO-UO-Topic-items#uo-addobject)

<a name="uo-addobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.AddObject(object? name);
void UO.AddObject(object? name, object? objectRawId);
```

Сохраняет именованный serial объекта для последующего использования скриптами. Двухаргументная форма задаёт объект сразу; одноаргументная запускает выбор объекта курсором.

<a name="uo-addobject-параметры"></a>
### Параметры

- `name` — непустое имя, по которому объект будет доступен в runtime.
- `objectRawId` — serial или уже сохранённое имя объекта. Одноаргументная перегрузка этот параметр не принимает, а запрашивает выбор объекта.

<a name="uo-addobject-возвращает"></a>
### Возвращает

`void`. Проверяйте сохранённую привязку чтением объекта по имени; вызов не возвращает serial.

<a name="uo-addobject-поведение"></a>
### Поведение

- При двух аргументах runtime разрешает `objectRawId` и сохраняет serial под `name`. При одном аргументе клиент запрашивает выбор объекта: выбирается предмет или mobile, но не клетка карты. Перед выбором прежняя привязка с таким именем удаляется; отмена/потеря курсора не восстанавливает её.

<a name="uo-addobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-addobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="uo-addobject-1-сохранить-serial-известного-предмета-под-удобным-именем--прямой-скрипт"></a>
#### 1. Сохранить serial известного предмета под удобным именем. — прямой скрипт

**Параметры и ход выполнения:**

- Сохранить serial известного предмета под удобным именем.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="uo-addobject-2-запросить-выбор-предмета-или-mobile-курсором-и-назвать-его-target--функция-сценария"></a>
#### 2. Запросить выбор предмета или mobile курсором и назвать его target. — функция сценария

**Параметры и ход выполнения:**

- Запросить выбор предмета или mobile курсором и назвать его target.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("target");
    return null;
}
```

<a name="uo-addobject-3-повторное-сохранение-имени-заменяет-привязку-на-новый-serial--класс-сценария"></a>
#### 3. Повторное сохранение имени заменяет привязку на новый serial. — класс сценария

**Параметры и ход выполнения:**

- Повторное сохранение имени заменяет привязку на новый serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addobject-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-addobject-uoaddobjectname--uoaddobjectstring"></a>
#### `UO.AddObject(name)` — `UO.AddObject(String)`

**Параметры:** `name` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](RU-Runtime-Helpers-8#helper-812cbe9bfc200785).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](RU-Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a name="uo-addobject-uoaddobjectname-objectrawid--uoaddobjectanyany"></a>
#### `UO.AddObject(name, objectRawId)` — `UO.AddObject(Any,Any)`

**Параметры:** `name` (Any), `objectRawId` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](RU-Runtime-Helpers-C#helper-c27bb2a862356f8d).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](RU-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](RU-Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addtype"></a>
## UO.AddType

[Українська](UO-Topic-items#uo-addtype) · [Русский](RU-UO-Topic-items#uo-addtype) · [English](EN-UO-Topic-items#uo-addtype) · [Deutsch](DE-UO-Topic-items#uo-addtype) · [Français](FR-UO-Topic-items#uo-addtype) · [Italiano](IT-UO-Topic-items#uo-addtype) · [Español](ES-UO-Topic-items#uo-addtype) · [繁體中文](ZH-TW-UO-Topic-items#uo-addtype) · [日本語](JA-UO-Topic-items#uo-addtype) · [한국어](KO-UO-Topic-items#uo-addtype)

<a name="uo-addtype-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.AddType(object? name);
void UO.AddType(object? name, object? @type);
```

Сохраняет понятное имя для графического типа предмета или тела mobile. Например, после UO.AddType("bandage", 0x0E21) можно искать или использовать бинты через имя "bandage", не повторяя числовой type в каждой строке. Это настройка соответствия имя → Graphic, а не создание предмета и не запоминание одного конкретного ID.

<a name="uo-addtype-параметры"></a>
### Параметры

- `name` — Обязательная строка в кавычках — ваше имя типа. Пробелы по краям удаляются, регистр не важен: "Bandage" и "bandage" — одна запись. Пустая строка, числовое имя, слово any, символ | и управляющие символы запрещены. Это значение параметра, а не новая переменная или UO-команда: в последующих вызовах также нужны кавычки.
- `type` — Необязательный int 0..65535: Graphic/type, например 0x0E21 или 3617. Допустима строка с десятичным/шестнадцатеричным числом либо имя уже сохранённого типа; последнее копирует его текущее число, не создаёт связь между именами. ID вида 0x40001001, отрицательное число, дробь и неизвестное имя не принимаются. Если аргумент отсутствует, появляется курсор выбора: щёлкните по загруженному предмету, в том числе внутри контейнера, или mobile. Сохраняется Graphic выбранного объекта; поверхность земли и статический тайл не подходят.

<a name="uo-addtype-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Пишите отдельной строкой, без var result = и без сравнения с true/1. Команда не возвращает выбранный type, serial или признак успешного выбора. При отмене мышью старая запись сохраняется; если имени раньше не было, оно остаётся неопределённым. Следующая строка скрипта выполняется и после обычной отмены, поэтому не запускайте действие автоматически, предполагая, что пользователь обязательно выбрал новый предмет.

<a name="uo-addtype-поведение"></a>
### Поведение

- Форма AddType(name, type) сохраняет число сразу, без курсора и без сетевого действия. Повтор с тем же именем заменяет его тип. Ошибочное значение не уничтожает прежнюю запись. Форма AddType(name) ждёт выбора; Esc, замена курсора другим действием или неподходящая цель оставляют запись без изменения. Принудительная остановка скрипта прерывает ожидание и освобождает только принадлежащий ему курсор.
- Имена типов хранятся отдельно от AddObject: одинаковое слово может обозначать type в FindType и serial в UseObject. AddType("supply", 0x0E21) само по себе не делает UseObject("supply") допустимым. Для конкретного предмета применяйте AddObject/GetSerial; для семейства предметов — AddType и параметр type.
- Имена разрешаются в параметрах type у FindType (все формы), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround и WaitTargetObjectType. В масках типов GetMobiles/FindAnyType/WaitTarget можно комбинировать имена через | или массив; правила notoriety остаются отдельными. Слова human/near и другие фильтры FindMobile не переопределяются.
- Сохраняется только Graphic, без цвета, количества, контейнера, имени предмета, слоя или свойств. Два предмета одного типа разных цветов требуют отдельного color в поиске. Запись не подтверждает, что предмет сейчас существует, доступен или что сервер разрешит действие.

<a name="uo-addtype-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-addtype-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="uo-addtype-1-поднять-одну-найденную-стопку-золота--прямой-скрипт"></a>
#### 1. Поднять одну найденную стопку золота — прямой скрипт

**Параметры и ход выполнения:**

- gold_stack — имя; 0x0EED — Graphic золота. FindType: -1 — любой цвет, ground — земля, 2 — радиус поиска. Возвращается строка serial или пустая строка.
- MoveItem получает найденный serial, 0 для всей стопки и backpack как назначение. Это одна стопка, а не все стопки в радиусе. Доступность переноса и реальный результат зависят от сервера; определение типа само ничего не переносит.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-2-использовать-бинт-только-при-нехватке-здоровья--функция-сценария"></a>
#### 2. Использовать бинт только при нехватке здоровья — функция сценария

**Параметры и ход выполнения:**

- Строковое число 0x0E21 сохраняется как int Graphic. Life/MaxHP сравнивают HP персонажа. FindType ищет любой цвет рекурсивно в рюкзаке; -1 в distance использует стандартное поведение поиска.
- self — цель применения, bandage после FindType — переменная с serial. Очередь таргета готовится до использования предмета. Скрипт отправляет использование и не утверждает, что лечение уже завершилось; таймер/правила лечения зависят от сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-3-назначить-свой-инструмент-мышью-применять-отдельной-процедурой--класс-сценария"></a>
#### 3. Назначить свой инструмент мышью, применять отдельной процедурой — класс сценария

**Параметры и ход выполнения:**

- В Main указан только name, поэтому открывается курсор. Сохраняется тип инструмента, не его ID и не цвет. UseSavedTool — обычная отдельная процедура C#, а не встроенная команда.
- UseType ищет экземпляр сохранённого типа любого цвета в рюкзаке и использует его; возвращает int serial или 0 при отсутствии. Если имя никогда не было определено, это ошибка аргумента, а не результат 0. После отмены назначения Main не вызывает UseSavedTool.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addtype-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-addtype-uoaddtypename--uoaddtypeany"></a>
#### `UO.AddType(name)` — `UO.AddType(Any)`

**Параметры:** `name` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](RU-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a name="uo-addtype-uoaddtypename-type--uoaddtypeanyany"></a>
#### `UO.AddType(name, type)` — `UO.AddType(Any,Any)`

**Параметры:** `name` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](RU-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clickonobject"></a>
## UO.ClickOnObject

[Українська](UO-Topic-items#uo-clickonobject) · [Русский](RU-UO-Topic-items#uo-clickonobject) · [English](EN-UO-Topic-items#uo-clickonobject) · [Deutsch](DE-UO-Topic-items#uo-clickonobject) · [Français](FR-UO-Topic-items#uo-clickonobject) · [Italiano](IT-UO-Topic-items#uo-clickonobject) · [Español](ES-UO-Topic-items#uo-clickonobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-clickonobject) · [日本語](JA-UO-Topic-items#uo-clickonobject) · [한국어](KO-UO-Topic-items#uo-clickonobject)

<a name="uo-clickonobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClickOnObject(object? objID);
```

Отправляет одиночный щелчок по объекту через GameActions.SingleClick.

<a name="uo-clickonobject-параметры"></a>
### Параметры

- `objID` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="uo-clickonobject-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-clickonobject-поведение"></a>
### Поведение

- Click разрешает ссылку через ObjectChecked. ClickOnObject сначала использует Arg для serial и вызывает Click(int). Это запрос подписи/информации объекта, а не DoubleClick и не использование предмета. Серверный ответ приходит асинхронно.

<a name="uo-clickonobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clickonobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-1-щёлкнуть-по-персонажу--прямой-скрипт"></a>
#### 1. Щёлкнуть по персонажу — прямой скрипт

**Параметры и ход выполнения:**

- Одиночный щелчок отправляется по self.

```csharp
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-2-щёлкнуть-по-последней-цели--функция-сценария"></a>
#### 2. Щёлкнуть по последней цели — функция сценария

**Параметры и ход выполнения:**

- Перед отправкой проверяется локальное существование цели.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clickonobject-3-щёлкнуть-по-рюкзаку--класс-сценария"></a>
#### 3. Щёлкнуть по рюкзаку — класс сценария

**Параметры и ход выполнения:**

- Одиночный щелчок по рюкзаку не открывает его как двойной щелчок.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clickonobject-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clickonobject-uoclickonobjectobjid--uoclickonobjectany"></a>
#### `UO.ClickOnObject(objID)` — `UO.ClickOnObject(Any)`

**Параметры:** `objID` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e06e1aab57c89ed6).
- [`InjectionScript.Runtime.InjectionApiUO.Click`](RU-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-deleteobject"></a>
## UO.DeleteObject

[Українська](UO-Topic-items#uo-deleteobject) · [Русский](RU-UO-Topic-items#uo-deleteobject) · [English](EN-UO-Topic-items#uo-deleteobject) · [Deutsch](DE-UO-Topic-items#uo-deleteobject) · [Français](FR-UO-Topic-items#uo-deleteobject) · [Italiano](IT-UO-Topic-items#uo-deleteobject) · [Español](ES-UO-Topic-items#uo-deleteobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-deleteobject) · [日本語](JA-UO-Topic-items#uo-deleteobject) · [한국어](KO-UO-Topic-items#uo-deleteobject)

<a name="uo-deleteobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.DeleteObject(object? name);
```

Удаляет сохранённое имя объекта из таблицы runtime.

<a name="uo-deleteobject-параметры"></a>
### Параметры

- `name` — string имени в таблице Objects; удаляется только эта запись.

<a name="uo-deleteobject-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-deleteobject-поведение"></a>
### Поведение

- При найденном имени удаляет запись и печатает подтверждение; при отсутствующем имени печатает сообщение not found. Серверный объект и его содержимое не удаляются.

<a name="uo-deleteobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-deleteobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.DeleteObject");
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-1-удалить-созданное-имя--прямой-скрипт"></a>
#### 1. Удалить созданное имя — прямой скрипт

**Параметры и ход выполнения:**

- Удаляется только связь temporary с serial персонажа.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-2-отсутствующее-имя--функция-сценария"></a>
#### 2. Отсутствующее имя — функция сценария

**Параметры и ход выполнения:**

- Отсутствующее имя вызывает диагностическое сообщение.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

<a name="uo-deleteobject-3-сохранить-имя-в-переменной--класс-сценария"></a>
#### 3. Сохранить имя в переменной — класс сценария

**Параметры и ход выполнения:**

- string-переменная определяет точную удаляемую запись.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-deleteobject-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-deleteobject-uodeleteobjectname--uodeleteobjectstring"></a>
#### `UO.DeleteObject(name)` — `UO.DeleteObject(String)`

**Параметры:** `name` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteObject`](RU-Runtime-Helpers-6#helper-685209be526cb232).
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](RU-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out int value)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](RU-Runtime-Helpers-C#helper-c398e54996674988): `objects.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"Object {name} has been deleted")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void DeleteObject(string name)

        {

            if (objects.TryGet(name, out int value))

            {

                objects.Remove(name);

                SystemMessage($"Object {name} has been deleted");

            }

            else

                SystemMessage($"Object {name} not found");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drag"></a>
## UO.Drag

[Українська](UO-Topic-items#uo-drag) · [Русский](RU-UO-Topic-items#uo-drag) · [English](EN-UO-Topic-items#uo-drag) · [Deutsch](DE-UO-Topic-items#uo-drag) · [Français](FR-UO-Topic-items#uo-drag) · [Italiano](IT-UO-Topic-items#uo-drag) · [Español](ES-UO-Topic-items#uo-drag) · [繁體中文](ZH-TW-UO-Topic-items#uo-drag) · [日本語](JA-UO-Topic-items#uo-drag) · [한국어](KO-UO-Topic-items#uo-drag)

<a name="uo-drag-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Drag(object? id);
int UO.Drag(object? id, object? amount);
int UO.Drag(object? id, object? amount, object? timeout);
void UO.Drag(object? fromX, object? fromY, object? toX, object? toY);
```

Поднимает конкретный предмет на курсор; отдельная четырёхаргументная форма перетаскивает мышь в окне Windows.

<a name="uo-drag-параметры"></a>
### Параметры

- `id` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.
- `amount` — Количество единиц внутри одного стека. 0 или отрицательное значение означает весь стек; положительное ограничивается доступным количеством. Это НЕ число стопок, которое ограничивает MassMove. При отсутствии равен 0.
- `timeout` — Необязательный третий аргумент: ожидание наблюдаемого Picking до указанного числа миллисекунд; по умолчанию 0. Отрицательное значение приравнивается к 0.
- `fromX` — Только форма из четырёх int: начальный X мыши в пикселях клиентского окна.
- `fromY` — Начальный Y мыши в пикселях клиентского окна.
- `toX` — Конечный X мыши в пикселях.
- `toY` — Конечный Y мыши в пикселях.

<a name="uo-drag-возвращает"></a>
### Возвращает

При 1..3 аргументах int: 1 — запрос подъёма принят клиентом (при timeout>0 также наблюдался занятый курсор); 0 — подъём отклонён или истёк тайм-аут. При четырёх аргументах null: возвращаемого значения нет. Это не ID предмета.

<a name="uo-drag-поведение"></a>
### Поведение

- Для игрового переноса предпочтительна форма id[,amount[,timeout]] и последующий DropItem либо единый MoveItem.
- Форма fromX/fromY/toX/toY использует события мыши Windows: перемещение, нажатие, перемещение, отпускание. Она не имеет серверного подтверждения и зависит от реального содержимого/фокуса окна.
- Занятый курсор не равнозначен успешному переносу в назначение. Захват и сброс — отдельные действия.

<a name="uo-drag-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-drag-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="uo-drag-1-поднять-весь-стек-и-положить-в-рюкзак--прямой-скрипт"></a>
#### 1. Поднять весь стек и положить в рюкзак — прямой скрипт

**Параметры и ход выполнения:**

- loot — serial через AddObject. amount=0 означает весь стек; -1/-1 задаёт автоматическое место в гампе.
- DropItem завершает захват того же runtime. Единица означает отправку запроса, а не подтверждение сервера.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-2-взять-часть-стека-с-ограниченным-ожиданием--функция-сценария"></a>
#### 2. Взять часть стека с ограниченным ожиданием — функция сценария

**Параметры и ход выполнения:**

- amount=10 — до десяти единиц одной стопки; timeout=500 мс.
- 44/55 — координаты внутри рюкзака, не карты. Если предмет взять нельзя, DropItem не вызывается.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-3-проверить-занятые-руки-до-захвата--класс-сценария"></a>
#### 3. Проверить занятые руки до захвата — класс сценария

**Параметры и ход выполнения:**

- Один аргумент Drag означает весь стек и timeout=0.
- Picking проверяет общий курсор клиента. Не запускайте два независимых переноса одновременно.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-drag-4-четыре-координаты-мыши--прямой-скрипт"></a>
#### 4. Четыре координаты мыши — прямой скрипт

**Параметры и ход выполнения:**

- Это пиксели окна: начало (100,120), конец (260,180). Здесь нет serial, amount или timeout.
- Используйте только когда нужные элементы находятся в этих местах; для предметов надёжнее адресация по serial.

```csharp
UO.Drag(100, 120, 260, 180);
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drag-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-drag-uodragid--uodragany"></a>
#### `UO.Drag(id)` — `UO.Drag(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](RU-Runtime-Helpers-0#helper-0022a330bcac4c5c).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](RU-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a name="uo-drag-uodragid-amount--uodraganyany"></a>
#### `UO.Drag(id, amount)` — `UO.Drag(Any,Any)`

**Параметры:** `id` (Any), `amount` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](RU-Runtime-Helpers-5#helper-550a8aec63d29d04).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](RU-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a name="uo-drag-uodragid-amount-timeout--uodraganyanyany"></a>
#### `UO.Drag(id, amount, timeout)` — `UO.Drag(Any,Any,Any)`

**Параметры:** `id` (Any), `amount` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](RU-Runtime-Helpers-F#helper-f319dd5066d7e4f9).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](RU-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](RU-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](RU-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```

<a name="uo-drag-uodragfromx-fromy-tox-toy--uodragintegerintegerintegerinteger"></a>
#### `UO.Drag(fromX, fromY, toX, toY)` — `UO.Drag(Integer,Integer,Integer,Integer)`

**Параметры:** `fromX` (Integer), `fromY` (Integer), `toX` (Integer), `toY` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](RU-Runtime-Helpers-1#helper-17fa6cdb215a19e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](RU-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dragitem"></a>
## UO.DragItem

[Українська](UO-Topic-items#uo-dragitem) · [Русский](RU-UO-Topic-items#uo-dragitem) · [English](EN-UO-Topic-items#uo-dragitem) · [Deutsch](DE-UO-Topic-items#uo-dragitem) · [Français](FR-UO-Topic-items#uo-dragitem) · [Italiano](IT-UO-Topic-items#uo-dragitem) · [Español](ES-UO-Topic-items#uo-dragitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dragitem) · [日本語](JA-UO-Topic-items#uo-dragitem) · [한국어](KO-UO-Topic-items#uo-dragitem)

<a name="uo-dragitem-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.DragItem(object? objID, object? count);
```

Поднимает конкретный предмет и запоминает его для DropItem этого runtime.

<a name="uo-dragitem-параметры"></a>
### Параметры

- `objID` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.
- `count` — Количество единиц внутри одного стека. 0 или отрицательное значение означает весь стек; положительное ограничивается доступным количеством. Это НЕ число стопок, которое ограничивает MassMove.

<a name="uo-dragitem-возвращает"></a>
### Возвращает

int 1 — клиент принял подъём; 0 — предмет не найден или PickUp отказал. Метадата совместимости object? не означает произвольный тип результата. Это не serial.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-dragitem-поведение"></a>
### Поведение

- Оба аргумента обязательны. Встроенного ожидания подтверждения нет; форма Drag(id,amount,timeout) добавляет ожидание локального Picking.
- После успешного захвата завершите действие DropItem. Предмет, вручную взятый мышью, не устанавливает память DragItem данного runtime.

<a name="uo-dragitem-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dragitem-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dragitem-1-поднять-весь-стек--прямой-скрипт"></a>
#### 1. Поднять весь стек — прямой скрипт

**Параметры и ход выполнения:**

- ObjID=loot через AddObject, Count=0 — весь стек.
- Вторая команда сбрасывает тот же поднятый предмет.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-2-поднять-пять-единиц--функция-сценария"></a>
#### 2. Поднять пять единиц — функция сценария

**Параметры и ход выполнения:**

- Замените ObjID своим serial. Count=5 относится к единицам одной стопки.
- Место 44/55 находится внутри гампа рюкзака.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-3-показать-неудачный-захват--класс-сценария"></a>
#### 3. Показать неудачный захват — класс сценария

**Параметры и ход выполнения:**

- picked — int 1/0.
- Не вызывайте DropItem после неудачного захвата: курсор может принадлежать другому действию.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dragitem-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dragitem-uodragitemobjid-count--uodragitemanyany"></a>
#### `UO.DragItem(objID, count)` — `UO.DragItem(Any,Any)`

**Параметры:** `objID` (Any), `count` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-302da9162eb9d8ad).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](RU-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drop"></a>
## UO.Drop

[Українська](UO-Topic-items#uo-drop) · [Русский](RU-UO-Topic-items#uo-drop) · [English](EN-UO-Topic-items#uo-drop) · [Deutsch](DE-UO-Topic-items#uo-drop) · [Français](FR-UO-Topic-items#uo-drop) · [Italiano](IT-UO-Topic-items#uo-drop) · [Español](ES-UO-Topic-items#uo-drop) · [繁體中文](ZH-TW-UO-Topic-items#uo-drop) · [日本語](JA-UO-Topic-items#uo-drop) · [한국어](KO-UO-Topic-items#uo-drop)

<a name="uo-drop-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Drop(object? @object);
int UO.Drop(object? @object, object? count);
int UO.Drop(object? @object, object? count, object? destination);
dynamic UO.Drop(object? objID, object? count, object? x, object? y, object? z);
```

Выполняет полный перенос указанного предмета, по умолчанию на землю под персонажем.

<a name="uo-drop-параметры"></a>
### Параметры

- `object` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.
- `objID` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.
- `count` — Количество единиц внутри одного стека. 0 или отрицательное значение означает весь стек; положительное ограничивается доступным количеством. Это НЕ число стопок, которое ограничивает MassMove. В короткой форме без count равен 0.
- `destination` — Только в форме с тремя аргументами: Serial контейнера или установленное имя AddObject; backpack/self/my выбирают рюкзак, receiving/catchbag — SetCatchBag, а без него рюкзак. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимы, когда разрешаются в нужный контейнер. ground или 0 явно выбирает землю; -1 — прежний селектор рюкзака. Неизвестное или неустановленное имя вызывает ошибку до захвата предмета. Без аргумента назначения используется рюкзак.
- `x` — Только в форме с пятью аргументами: мировая X назначения на земле.
- `y` — Мировая Y для пятиаргументной формы.
- `z` — Мировая высота для пятиаргументной формы.

<a name="uo-drop-возвращает"></a>
### Возвращает

int 1 — запрос полного переноса принят клиентом; 0 — не удалось. Пятиаргументная совместимая форма имеет метадату object?, но фактически также возвращает int 1/0. Это не сброс ранее взятого DragItem: для него используйте DropItem.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-drop-поведение"></a>
### Поведение

- Зарегистрированы формы с 1, 2, 3 и 5 аргументами. Формы с четырьмя аргументами нет.
- Drop(item) переносит весь стек на землю под собой; Drop(item,count) задаёт единицы; Drop(item,count,destination) позволяет контейнер.
- Drop(item,count,X,Y,Z) всегда означает землю. Для контейнера с координатами гампа используйте MoveItem.
- Действуют ограничения подъёма, DropCheckCoord и проверки сервера. Команда не ждёт отдельного подтверждения доставки.

<a name="uo-drop-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-drop-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="uo-drop-1-весь-стек-под-ноги--прямой-скрипт"></a>
#### 1. Весь стек под ноги — прямой скрипт

**Параметры и ход выполнения:**

- object=loot через AddObject, count=0 по умолчанию.
- Назначение — текущая точка персонажа на земле.

```csharp
var ok = UO.Drop("loot");
```

<a name="uo-drop-2-пять-единиц-в-рюкзак--функция-сценария"></a>
#### 2. Пять единиц в рюкзак — функция сценария

**Параметры и ход выполнения:**

- count=5 единиц одной стопки; destination=backpack.
- Третий аргумент здесь контейнер, не X.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="uo-drop-3-явная-точка-на-земле--класс-сценария"></a>
#### 3. Явная точка на земле — класс сценария

**Параметры и ход выполнения:**

- ObjID замените своим serial; Count=0 весь стек; X/Y/Z=1445/1690/0.
- Для этой формы третье значение — X. Предварительный Drag не нужен.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drop-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-drop-uodropobject--uodropany"></a>
#### `UO.Drop(object)` — `UO.Drop(Any)`

**Параметры:** `object` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](RU-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobject-count--uodropanyany"></a>
#### `UO.Drop(object, count)` — `UO.Drop(Any,Any)`

**Параметры:** `object` (Any), `count` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](RU-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobject-count-destination--uodropanyanyany"></a>
#### `UO.Drop(object, count, destination)` — `UO.Drop(Any,Any,Any)`

**Параметры:** `object` (Any), `count` (Any), `destination` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](RU-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobjid-count-x-y-z--uodropanyanyanyanyany"></a>
#### `UO.Drop(objID, count, x, y, z)` — `UO.Drop(Any,Any,Any,Any,Any)`

**Параметры:** `objID` (Any), `count` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-ab2cb9723154b58e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](RU-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropcheckcoord"></a>
## UO.DropCheckCoord

[Українська](UO-Topic-items#uo-dropcheckcoord) · [Русский](RU-UO-Topic-items#uo-dropcheckcoord) · [English](EN-UO-Topic-items#uo-dropcheckcoord) · [Deutsch](DE-UO-Topic-items#uo-dropcheckcoord) · [Français](FR-UO-Topic-items#uo-dropcheckcoord) · [Italiano](IT-UO-Topic-items#uo-dropcheckcoord) · [Español](ES-UO-Topic-items#uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropcheckcoord) · [日本語](JA-UO-Topic-items#uo-dropcheckcoord) · [한국어](KO-UO-Topic-items#uo-dropcheckcoord)

<a name="uo-dropcheckcoord-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? value);
```

Читает или меняет проверку дальности координат при сбросе предметов на землю.

<a name="uo-dropcheckcoord-параметры"></a>
### Параметры

- `value` — Необязательное значение: 0 выключает, ненулевой int включает. Без аргумента состояние только читается.

<a name="uo-dropcheckcoord-возвращает"></a>
### Возвращает

int 0/1 — текущее состояние после возможной записи; обе формы возвращают число.

<a name="uo-dropcheckcoord-поведение"></a>
### Поведение

- MoveItemChecked при наземном назначении и включённом флаге отклоняет Chebyshev-расстояние X/Y больше 2 клеток от персонажа. Проверка не меняет координаты и не проверяет серверное разрешение на перенос. Контейнерные назначения не ограничиваются этим флагом.

<a name="uo-dropcheckcoord-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dropcheckcoord-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropcheckcoord-1-прочитать-флаг--прямой-скрипт"></a>
#### 1. Прочитать флаг — прямой скрипт

**Параметры и ход выполнения:**

- Чтение возвращает текущую нормализованную настройку.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-dropcheckcoord-2-включить-защиту-дальности--функция-сценария"></a>
#### 2. Включить защиту дальности — функция сценария

**Параметры и ход выполнения:**

- Наземные переносы через MoveItemChecked теперь ограничены двумя клетками.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="uo-dropcheckcoord-3-восстановить-настройку--класс-сценария"></a>
#### 3. Восстановить настройку — класс сценария

**Параметры и ход выполнения:**

- Сохраняется исходное значение и восстанавливается явно.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropcheckcoord-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dropcheckcoord-uodropcheckcoord--uodropcheckcoord"></a>
#### `UO.DropCheckCoord()` — `UO.DropCheckCoord()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a name="uo-dropcheckcoord-uodropcheckcoordvalue--uodropcheckcoordany"></a>
#### `UO.DropCheckCoord(value)` — `UO.DropCheckCoord(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropdelay"></a>
## UO.DropDelay

[Українська](UO-Topic-items#uo-dropdelay) · [Русский](RU-UO-Topic-items#uo-dropdelay) · [English](EN-UO-Topic-items#uo-dropdelay) · [Deutsch](DE-UO-Topic-items#uo-dropdelay) · [Français](FR-UO-Topic-items#uo-dropdelay) · [Italiano](IT-UO-Topic-items#uo-dropdelay) · [Español](ES-UO-Topic-items#uo-dropdelay) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropdelay) · [日本語](JA-UO-Topic-items#uo-dropdelay) · [한국어](KO-UO-Topic-items#uo-dropdelay)

<a name="uo-dropdelay-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? value);
```

Читает или меняет задержку GrabDelay runtime, используемую переносами предметов.

<a name="uo-dropdelay-параметры"></a>
### Параметры

- `value` — Необязательная задержка в миллисекундах; bridge ограничивает до 50..10000.

<a name="uo-dropdelay-возвращает"></a>
### Возвращает

Без аргумента int с текущей GrabDelay. Форма записи возвращает null, хотя метаданные обеих форм содержат object?.

<a name="uo-dropdelay-поведение"></a>
### Поведение

- SetDropDelay и GetDropDelay используют State.GrabDelay. Настройка задаёт клиентскую задержку переносов, а не подтверждение их завершения сервером.

<a name="uo-dropdelay-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dropdelay-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropdelay-1-прочитать-задержку--прямой-скрипт"></a>
#### 1. Прочитать задержку — прямой скрипт

**Параметры и ход выполнения:**

- Чтение возвращает миллисекунды.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="uo-dropdelay-2-установить-задержку--функция-сценария"></a>
#### 2. Установить задержку — функция сценария

**Параметры и ход выполнения:**

- Запись устанавливает 250 мс.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="uo-dropdelay-3-граница-снизу--класс-сценария"></a>
#### 3. Граница снизу — класс сценария

**Параметры и ход выполнения:**

- Ноль ограничивается до 50 мс, после чего восстанавливается прежнее значение.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropdelay-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dropdelay-uodropdelay--uodropdelay"></a>
#### `UO.DropDelay()` — `UO.DropDelay()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](RU-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](RU-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a name="uo-dropdelay-uodropdelayvalue--uodropdelayany"></a>
#### `UO.DropDelay(value)` — `UO.DropDelay(Any)`

**Параметры:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](RU-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](RU-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drophere"></a>
## UO.DropHere

[Українська](UO-Topic-items#uo-drophere) · [Русский](RU-UO-Topic-items#uo-drophere) · [English](EN-UO-Topic-items#uo-drophere) · [Deutsch](DE-UO-Topic-items#uo-drophere) · [Français](FR-UO-Topic-items#uo-drophere) · [Italiano](IT-UO-Topic-items#uo-drophere) · [Español](ES-UO-Topic-items#uo-drophere) · [繁體中文](ZH-TW-UO-Topic-items#uo-drophere) · [日本語](JA-UO-Topic-items#uo-drophere) · [한국어](KO-UO-Topic-items#uo-drophere)

<a name="uo-drophere-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.DropHere(object? @object);
```

Переносит весь указанный предмет/стек на землю в текущую точку персонажа.

<a name="uo-drophere-параметры"></a>
### Параметры

- `object` — Serial конкретного предмета/персонажа: число, hex/десятичная строка, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus либо сохранённое имя AddObject. Это не type. Объект должен быть загружен; перед действием проверяйте Exists.

<a name="uo-drophere-возвращает"></a>
### Возвращает

int 1 — запрос переноса принят клиентом; 0 — не выполнен. Это не serial и не подтверждение сервера.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-drophere-поведение"></a>
### Поведение

- Зарегистрирована форма ровно с одним аргументом. Для части стека используйте Drop(item,count) либо MoveItem.
- X/Y/Z берутся у персонажа во время вызова. Предварительный DragItem не требуется.

<a name="uo-drophere-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-drophere-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="uo-drophere-1-бросить-известный-предмет--прямой-скрипт"></a>
#### 1. Бросить известный предмет — прямой скрипт

**Параметры и ход выполнения:**

- object — serial, замените реальным.
- Весь стек переносится под персонажа.

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="uo-drophere-2-использовать-сохранённое-имя--функция-сценария"></a>
#### 2. Использовать сохранённое имя — функция сценария

**Параметры и ход выполнения:**

- loot задан через AddObject.
- Exists проверяет доступность, а не разрешение сервера на перенос.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drophere-3-обработать-отказ-клиента--класс-сценария"></a>
#### 3. Обработать отказ клиента — класс сценария

**Параметры и ход выполнения:**

- ok — int 1/0.
- Для подтверждения серверного результата отдельно проверяйте положение и контейнер предмета.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drophere-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-drophere-uodrophereobject--uodrophereany"></a>
#### `UO.DropHere(object)` — `UO.DropHere(Any)`

**Параметры:** `object` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-9#helper-9209528cf2afebe5).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](RU-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](RU-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](RU-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](RU-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropitem"></a>
## UO.DropItem

[Українська](UO-Topic-items#uo-dropitem) · [Русский](RU-UO-Topic-items#uo-dropitem) · [English](EN-UO-Topic-items#uo-dropitem) · [Deutsch](DE-UO-Topic-items#uo-dropitem) · [Français](FR-UO-Topic-items#uo-dropitem) · [Italiano](IT-UO-Topic-items#uo-dropitem) · [Español](ES-UO-Topic-items#uo-dropitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropitem) · [日本語](JA-UO-Topic-items#uo-dropitem) · [한국어](KO-UO-Topic-items#uo-dropitem)

<a name="uo-dropitem-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.DropItem(object? moveIntoID, object? x, object? y, object? z);
```

Сбрасывает предмет, ранее успешно взятый Drag/DragItem в том же runtime.

<a name="uo-dropitem-параметры"></a>
### Параметры

- `moveIntoID` — Serial назначения, backpack либо установленное имя AddObject. Число 0 означает землю. Используйте backpack, а не self: этот низкоуровневый аргумент разрешает self в serial персонажа.
- `x` — Для контейнера — место внутри гампа (-1/65535 автоматически); для земли — мировая X.
- `y` — Для контейнера — место внутри гампа (-1/65535 автоматически); для земли — мировая Y.
- `z` — Высота сброса; в контейнере обычно 0, на земле фактическая Z точки.

<a name="uo-dropitem-возвращает"></a>
### Возвращает

int 1 — сброс отправлен и курсор отмечен Dropped; 0 — не было успешного DragItem, курсор изменился/недоступен или назначение недопустимо. Метадата object? совместимости не меняет этот результат. Это не количество и не serial.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-dropitem-поведение"></a>
### Поведение

- Требуются все четыре аргумента. Этот вариант не берёт предмет заново; Drop и MoveItem выполняют полный перенос по serial.
- Проверяется, что удерживается именно предмет, запомненный этим runtime. Чужой либо вручную взятый предмет не должен сбрасываться случайно.
- После отправки память захвата очищается. Установленный GrabDelay добавляет паузу в потоке скрипта. Серверный отказ возможен после возврата.

<a name="uo-dropitem-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dropitem-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropitem-1-автоматическое-место-в-рюкзаке--прямой-скрипт"></a>
#### 1. Автоматическое место в рюкзаке — прямой скрипт

**Параметры и ход выполнения:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Проверяется успешный захват до сброса.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-2-место-внутри-сундука--функция-сценария"></a>
#### 2. Место внутри сундука — функция сценария

**Параметры и ход выполнения:**

- chest задан через AddObject. X=60/Y=70 — координаты в его гампе.
- amount=10 относится к Drag, у DropItem собственного количества нет.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-3-положить-на-землю-под-персонажем--класс-сценария"></a>
#### 3. Положить на землю под персонажем — класс сценария

**Параметры и ход выполнения:**

- MoveIntoID=0 явно выбирает землю.
- X/Y/Z — точка мира, а не координаты контейнера.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropitem-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dropitem-uodropitemmoveintoid-x-y-z--uodropitemanyanyanyany"></a>
#### `UO.DropItem(moveIntoID, x, y, z)` — `UO.DropItem(Any,Any,Any,Any)`

**Параметры:** `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-37f9ac3837ce0734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](RU-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dye"></a>
## UO.Dye

[Українська](UO-Topic-items#uo-dye) · [Русский](RU-UO-Topic-items#uo-dye) · [English](EN-UO-Topic-items#uo-dye) · [Deutsch](DE-UO-Topic-items#uo-dye) · [Français](FR-UO-Topic-items#uo-dye) · [Italiano](IT-UO-Topic-items#uo-dye) · [Español](ES-UO-Topic-items#uo-dye) · [繁體中文](ZH-TW-UO-Topic-items#uo-dye) · [日本語](JA-UO-Topic-items#uo-dye) · [한국어](KO-UO-Topic-items#uo-dye)

<a name="uo-dye-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Dye(object? dyeObject);
void UO.Dye(object? dyeObject, object? target);
```

Использует переданный предмет окраски; при втором аргументе заранее ставит объектную UO.Wait-target.

<a name="uo-dye-параметры"></a>
### Параметры

- `dyeObject` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.
- `target` — Необязательный объект/serial следующей цели. Без второго аргумента новая цель не ставится.

<a name="uo-dye-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-dye-поведение"></a>
### Поведение

- Двухаргументная форма сначала вызывает WaitTargetObject(target), затем UseObject(dyeObject). Форма с одним аргументом только использует предмет. Это отправка действий; цвет, право окраски и итог определяются сервером.

<a name="uo-dye-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-dye-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="uo-dye-1-использовать-предмет-окраски--прямой-скрипт"></a>
#### 1. Использовать предмет окраски — прямой скрипт

**Параметры и ход выполнения:**

- Одноаргументный вызов не задаёт цель.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-2-окрасить-выбранную-цель--функция-сценария"></a>
#### 2. Окрасить выбранную цель — функция сценария

**Параметры и ход выполнения:**

- Target ставится перед двойным щелчком по dye.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-3-сохранённые-имена--класс-сценария"></a>
#### 3. Сохранённые имена — класс сценария

**Параметры и ход выполнения:**

- Пример использует предварительно сохранённые имена dye и cloth.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dye-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-dye-uodyedyeobject--uodyeany"></a>
#### `UO.Dye(dyeObject)` — `UO.Dye(Any)`

**Параметры:** `dyeObject` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](RU-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a name="uo-dye-uodyedyeobject-target--uodyeanyany"></a>
#### `UO.Dye(dyeObject, target)` — `UO.Dye(Any,Any)`

**Параметры:** `dyeObject` (Any), `target` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](RU-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-easyobject"></a>
## UO.EasyObject

[Українська](UO-Topic-items#uo-easyobject) · [Русский](RU-UO-Topic-items#uo-easyobject) · [English](EN-UO-Topic-items#uo-easyobject) · [Deutsch](DE-UO-Topic-items#uo-easyobject) · [Français](FR-UO-Topic-items#uo-easyobject) · [Italiano](IT-UO-Topic-items#uo-easyobject) · [Español](ES-UO-Topic-items#uo-easyobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-easyobject) · [日本語](JA-UO-Topic-items#uo-easyobject) · [한국어](KO-UO-Topic-items#uo-easyobject)

<a name="uo-easyobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
```

Сохраняет имя объекта без интерактивного запроса target.

<a name="uo-easyobject-параметры"></a>
### Параметры

- `name` — Имя записи runtime Objects, преобразуемое в string.
- `object` — Необязательный serial/ссылка. Без него сохраняется GetLastObject.

<a name="uo-easyobject-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-easyobject-поведение"></a>
### Поведение

- State.Objects.Set заменяет запись имени. Одноаргументная форма использует последний использованный объект, а не LastTarget. Наличие объекта в мире отдельно не проверяется этой веткой.

<a name="uo-easyobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-easyobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="uo-easyobject-1-сохранить-последний-объект--прямой-скрипт"></a>
#### 1. Сохранить последний объект — прямой скрипт

**Параметры и ход выполнения:**

- Имя получает текущий LastObject.

```csharp
UO.EasyObject("last-used");
```

<a name="uo-easyobject-2-сохранить-себя--функция-сценария"></a>
#### 2. Сохранить себя — функция сценария

**Параметры и ход выполнения:**

- Двухаргументная форма сохраняет переданный serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="uo-easyobject-3-удалить-временную-запись--класс-сценария"></a>
#### 3. Удалить временную запись — класс сценария

**Параметры и ход выполнения:**

- Forget удаляет только сохранённую связь имени.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-easyobject-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**Параметры:** `name` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**Параметры:** `name` (Any), `object` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-emptycontainer"></a>
## UO.EmptyContainer

[Українська](UO-Topic-items#uo-emptycontainer) · [Русский](RU-UO-Topic-items#uo-emptycontainer) · [English](EN-UO-Topic-items#uo-emptycontainer) · [Deutsch](DE-UO-Topic-items#uo-emptycontainer) · [Français](FR-UO-Topic-items#uo-emptycontainer) · [Italiano](IT-UO-Topic-items#uo-emptycontainer) · [Español](ES-UO-Topic-items#uo-emptycontainer) · [繁體中文](ZH-TW-UO-Topic-items#uo-emptycontainer) · [日本語](JA-UO-Topic-items#uo-emptycontainer) · [한국어](KO-UO-Topic-items#uo-emptycontainer)

<a name="uo-emptycontainer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

Переносит всё прямое содержимое сундука, сумки или трупа в заданный контейнер. Первый параметр всегда задержка в миллисекундах. Если источник не указан, появляется локальный прицел: выберите исходный контейнер. Назначение по умолчанию — рюкзак текущего персонажа.

<a name="uo-emptycontainer-параметры"></a>
### Параметры

- `delay` — Первый обязательный параметр: задержка между переносами, в миллисекундах. Например 350 — 0,35 секунды. Используются целые значения; отрицательные приводятся к 0. GrabDelay отдельно к этой задержке не добавляется. Последняя пауза сохраняется, чтобы следующая строка не обгоняла последний запрос.
- `source` — Второй необязательный параметр: serial исходного контейнера, числовая/hex-строка либо сохранённое имя объекта. Поддерживаются lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my. Если параметр отсутствует или равен 0, появляется прицел. Выберите предмет-контейнер или труп; Esc отменяет действие.
- `destination` — Третий необязательный параметр — serial или сохранённое имя контейнера назначения. backpack/self/my выбирают рюкзак персонажа. receiving/catchbag выбирают установленный SetCatchBag контейнер (или рюкзак, если не установлен). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus допустимы, если разрешаются в доступный контейнер. Неизвестный или не установленный псевдоним даёт ошибку. Если параметр не указан, используется рюкзак; настройка receiving container этот выбор не подменяет. Назначение должно существовать и отличаться от source. Земля/0 здесь не являются допустимым контейнером назначения.

<a name="uo-emptycontainer-возвращает"></a>
### Возвращает

int: 1, если источник был непустым и для каждого выбранного прямого предмета удалось отправить запрос переноса; 0 при пустом источнике, отмене прицела, неверном назначении, тайм-ауте загрузки или частичной/полной неудаче отправки. Это результат запросов клиента, не гарантия подтверждённого сервером опустошения.

<a name="uo-emptycontainer-поведение"></a>
### Поведение

- Точные формы: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). В игровом чате со стандартным префиксом: ,emptycontainer 350; из скрипта: UO.EmptyContainer(350).
- При выборе прицелом команда ждёт выбора, отмены или аварийной остановки. Клиент продолжает обновлять изображение и сеть. Esc не отправляет переносов, не использует старый объект и возвращает 0. Если другой прицел заменил этот выбор, действие также отменяется.
- Если содержимое ещё не загружено, клиент открывает источник и ждёт ответ сервера до 3000 мс. Скрытое от клиента содержимое невозможно перенести без получения данных сервера. Недоступный/слишком далёкий сундук или запрет сервера приводят к неудаче, а не к выбору другого контейнера.
- После получения данных создаётся список прямых предметов. Каждый стек переносится полностью, по одному запросу захвата и сброса. Вложенная сумка переносится целиком; её содержимое отдельно не перебирается. Новые предметы, добавленные позже, не входят в текущий список.
- Перед каждым запросом повторно проверяется, что предмет ещё в исходном контейнере. Нельзя вложить контейнер в самого себя или собственного потомка. Если курсор занят другим предметом, команда не сбрасывает его от вашего имени.
- Отсутствующий контейнер назначения не подменяется рюкзаком. Результат 1 не означает, что сервер принял все действия: при необходимости проверьте содержимое после обновления сервера. Аварийная остановка прерывает ожидание; уже отправленные действия не откатываются.
- Неизвестное сохранённое имя или недопустимый формат аргумента вызывает ошибку API, а не возврат 0. Отличайте это от корректного serial отсутствующего объекта: для него операция возвращает 0.

<a name="uo-emptycontainer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-emptycontainer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="uo-emptycontainer-1-выбрать-сундук-или-труп-прицелом-и-перенести-в-рюкзак--прямой-скрипт"></a>
#### 1. Выбрать сундук или труп прицелом и перенести в рюкзак — прямой скрипт

**Параметры и ход выполнения:**

- Единственный параметр delay=350 задаёт интервал 350 мс. source отсутствует, поэтому появляется прицел.
- destination также отсутствует: содержимое идёт в рюкзак персонажа. Выбирайте сам контейнер/труп, а не один предмет внутри него.
- sent получает 1 или 0. Значение 0 объединяет отмену, пустоту и неудачу; подробности также смотрите в журнале.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-emptycontainer-2-из-известного-сундука-в-рюкзак-без-прицела--функция-сценария"></a>
#### 2. Из известного сундука в рюкзак без прицела — функция сценария

**Параметры и ход выполнения:**

- delay=350; source — реальный serial сундука, замените примерный ID своим. Прицел не появляется.
- Третий параметр не указан, поэтому destination=backpack. Все типы прямых предметов и полные стеки включаются в перенос.
- Print выводит клиентский результат отправки, не число предметов и не подтверждение сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="uo-emptycontainer-3-между-двумя-выбранными-контейнерами--класс-сценария"></a>
#### 3. Между двумя выбранными контейнерами — класс сценария

**Параметры и ход выполнения:**

- AddObject с одним параметром предлагает выбрать объект и сохраняет его имя. Два выбора выполняются последовательно.
- У EmptyContainer delay=350; source=source_bag; destination=destination_bag. Третий параметр задаёт конкретную сумку вместо рюкзака.
- Имена должны указывать на разные контейнеры. Отменённый AddObject удаляет прежнее значение своего имени, поэтому старая сумка не используется случайно.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="uo-emptycontainer-4-из-последнего-открытого-контейнера-в-заданный-сундук--прямой-скрипт"></a>
#### 4. Из последнего открытого контейнера в заданный сундук — прямой скрипт

**Параметры и ход выполнения:**

- delay=500 — интервал полсекунды. source=lastcontainer — последний контейнер, открытый сервером в этом клиенте.
- destination — явный ID вашего сундука; замените пример. lastcontainer и lastobject имеют разный смысл: последний открытый контейнер и последний использованный объект.
- Перед запуском убедитесь, что последним открыли именно нужный источник. Перенос не открывает его вложенные сумки рекурсивно.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="uo-emptycontainer-5-выбрать-источник-прицелом-назначение-указать-заранее--функция-сценария"></a>
#### 5. Выбрать источник прицелом, назначение указать заранее — функция сценария

**Параметры и ход выполнения:**

- delay=350; source=0 специально вызывает прицел, сохраняя возможность передать третий параметр.
- destination=storage указывает на заранее сохранённый сундук. После выбора источника содержимое переносится туда.
- Esc возвращает sent=0 без переноса. Если storage неизвестен или не существует, другой контейнер автоматически не выбирается.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-emptycontainer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**Параметры:** `delay` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](RU-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**Параметры:** `delay` (Any), `source` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](RU-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**Параметры:** `delay` (Any), `source` (Any), `destination` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](RU-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-exists"></a>
## UO.Exists

[Українська](UO-Topic-items#uo-exists) · [Русский](RU-UO-Topic-items#uo-exists) · [English](EN-UO-Topic-items#uo-exists) · [Deutsch](DE-UO-Topic-items#uo-exists) · [Français](FR-UO-Topic-items#uo-exists) · [Italiano](IT-UO-Topic-items#uo-exists) · [Español](ES-UO-Topic-items#uo-exists) · [繁體中文](ZH-TW-UO-Topic-items#uo-exists) · [日本語](JA-UO-Topic-items#uo-exists) · [한국어](KO-UO-Topic-items#uo-exists)

<a name="uo-exists-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Exists(object? id);
```

Проверяет наличие не удалённого объекта в локальном мире клиента.

<a name="uo-exists-параметры"></a>
### Параметры

- `id` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.

<a name="uo-exists-возвращает"></a>
### Возвращает

int 1 — serial сейчас разрешается в загруженный предмет или mobile. int 0 — объект неизвестен клиенту, удалён либо алиас не установлен. Это не ответ сервера о существовании объекта: предмет вне видимой области может существовать на сервере и давать 0 здесь.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-exists-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.

<a name="uo-exists-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-exists-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="uo-exists-1-проверить-доступен-ли-рюкзак--прямой-скрипт"></a>
#### 1. Проверить, доступен ли рюкзак — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент backpack — алиас serial рюкзака собственного персонажа.
- 1 не означает, что содержимое рюкзака уже полностью получено или что он открыт.

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-2-повторно-проверить-сохранённый-serial--функция-сценария"></a>
#### 2. Повторно проверить сохранённый serial — функция сценария

**Параметры и ход выполнения:**

- target сохраняет конкретный serial. Новое значение lasttarget не подменит его.
- После паузы 500 мс объект мог уйти из видимости, поэтому проверка выполняется заново.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-3-отличить-форматирование-id-от-наличия-объекта--класс-сценария"></a>
#### 3. Отличить форматирование ID от наличия объекта — класс сценария

**Параметры и ход выполнения:**

- GetSerial форматирует число 1073746484 как 0x40001234, даже если объекта нет.
- Только следующая проверка сообщает о наличии этого serial в текущем локальном мире.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-exists-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**Параметры:** `id` (Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](RU-Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**Параметры:** `id` (Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](RU-Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](RU-Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-forget"></a>
## UO.Forget

[Українська](UO-Topic-items#uo-forget) · [Русский](RU-UO-Topic-items#uo-forget) · [English](EN-UO-Topic-items#uo-forget) · [Deutsch](DE-UO-Topic-items#uo-forget) · [Français](FR-UO-Topic-items#uo-forget) · [Italiano](IT-UO-Topic-items#uo-forget) · [Español](ES-UO-Topic-items#uo-forget) · [繁體中文](ZH-TW-UO-Topic-items#uo-forget) · [日本語](JA-UO-Topic-items#uo-forget) · [한국어](KO-UO-Topic-items#uo-forget)

<a name="uo-forget-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Forget(object? name);
```

Без сообщения удаляет сохранённое имя из runtime Objects.

<a name="uo-forget-параметры"></a>
### Параметры

- `name` — Имя записи, преобразуемое в string.

<a name="uo-forget-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-forget-поведение"></a>
### Поведение

- Ветка вызывает state.Objects.Remove. В отличие от DeleteObject, эта форма не печатает подтверждение и не сообщает об отсутствующем имени. Объект игрового мира не удаляется.

<a name="uo-forget-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-forget-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Forget");
UO.Forget("temporary");
```

<a name="uo-forget-1-удалить-временное-имя--прямой-скрипт"></a>
#### 1. Удалить временное имя — прямой скрипт

**Параметры и ход выполнения:**

- Удаляется только связь имени с serial.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

<a name="uo-forget-2-отсутствующее-имя--функция-сценария"></a>
#### 2. Отсутствующее имя — функция сценария

**Параметры и ход выполнения:**

- Отсутствующее имя допускается без сообщения.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Forget("missing-example-name");
    return null;
}
```

<a name="uo-forget-3-имя-из-переменной--класс-сценария"></a>
#### 3. Имя из переменной — класс сценария

**Параметры и ход выполнения:**

- Удаление относится к точной строке name.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-forget-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-forget-uoforgetname--uoforgetany"></a>
#### `UO.Forget(name)` — `UO.Forget(Any)`

**Параметры:** `name` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-D#helper-d3a33f11dfa9fd9d).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](RU-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getaltname"></a>
## UO.GetAltName

[Українська](UO-Topic-items#uo-getaltname) · [Русский](RU-UO-Topic-items#uo-getaltname) · [English](EN-UO-Topic-items#uo-getaltname) · [Deutsch](DE-UO-Topic-items#uo-getaltname) · [Français](FR-UO-Topic-items#uo-getaltname) · [Italiano](IT-UO-Topic-items#uo-getaltname) · [Español](ES-UO-Topic-items#uo-getaltname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getaltname) · [日本語](JA-UO-Topic-items#uo-getaltname) · [한국어](KO-UO-Topic-items#uo-getaltname)

<a name="uo-getaltname-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetAltName(object? objID);
```

Читает известный клиенту титул персонажа: например, профессию или подпись после имени.

<a name="uo-getaltname-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID объекта, не type и не cliloc. Допускается int, десятичная/hex-строка, self, backpack, lasttarget, finditem или имя AddObject. 0 означает отсутствие объекта.

<a name="uo-getaltname-возвращает"></a>
### Возвращает

string — текст поля Title у Mobile. Пустая строка, если титул неизвестен, объект не является персонажем или ID отсутствует. Это не serial, не полное имя и не массив свойств. GetAltName использует то же поле, что GetTitle.

<a name="uo-getaltname-поведение"></a>
### Поведение

- Сам вызов читает локальные данные, не ждёт сервер и не отправляет одиночный клик. Для запроса имени/титула используйте ClickOnObject отдельно; ответ приходит асинхронно.
- Пустая строка допустима и у существующего персонажа. Проверка Exists отвечает на другой вопрос — загружен ли объект.
- В этой реализации альтернативное имя сопоставлено полю Title персонажа.

<a name="uo-getaltname-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getaltname-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetAltName("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getaltname-1-титул-своего-персонажа--прямой-скрипт"></a>
#### 1. Титул своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- ObjID=self — персонаж текущего клиента.
- title содержит только титул; пустое поле не означает ошибку скрипта.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

<a name="uo-getaltname-2-проверить-выбранного-персонажа--функция-сценария"></a>
#### 2. Проверить выбранного персонажа — функция сценария

**Параметры и ход выполнения:**

- ObjID=id — serial последней цели. GetName и титул читаются отдельно.
- Цель-предмет не имеет поля Title и даст пустую строку.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getaltname-3-запросить-имя-перед-чтением--класс-сценария"></a>
#### 3. Запросить имя перед чтением — класс сценария

**Параметры и ход выполнения:**

- 350 — пример паузы в миллисекундах после одиночного клика; это не параметр getter.
- Сервер может ответить позже или не передать титул. Сохраняйте обработку пустой строки.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getaltname-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getaltname-uogetaltnameobjid--uogetaltnameany"></a>
#### `UO.GetAltName(objID)` — `UO.GetAltName(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-05c7e88d15fedf6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](RU-Runtime-Helpers-2#helper-2fc6d2aa3b88d988): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcolor"></a>
## UO.GetColor

[Українська](UO-Topic-items#uo-getcolor) · [Русский](RU-UO-Topic-items#uo-getcolor) · [English](EN-UO-Topic-items#uo-getcolor) · [Deutsch](DE-UO-Topic-items#uo-getcolor) · [Français](FR-UO-Topic-items#uo-getcolor) · [Italiano](IT-UO-Topic-items#uo-getcolor) · [Español](ES-UO-Topic-items#uo-getcolor) · [繁體中文](ZH-TW-UO-Topic-items#uo-getcolor) · [日本語](JA-UO-Topic-items#uo-getcolor) · [한국어](KO-UO-Topic-items#uo-getcolor)

<a name="uo-getcolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetColor();
string UO.GetColor(object? id);
```

Читает hue объекта и форматирует его как шестнадцатеричную строку.

<a name="uo-getcolor-параметры"></a>
### Параметры

- `id` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

<a name="uo-getcolor-возвращает"></a>
### Возвращает

string вида "0x0481" — код hue/цвета, четыре hex-цифры после 0x. Для отсутствующего объекта возвращается "0x0000"; этот же код бывает у неокрашенного предмета. Цвет не является graphic/type или уникальным serial.

<a name="uo-getcolor-поведение"></a>
### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

<a name="uo-getcolor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getcolor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetColor("lastobject");
UO.Print("GetColor: " + Convert.ToString(result));
```

<a name="uo-getcolor-1-узнать-цвет-последнего-предмета--прямой-скрипт"></a>
#### 1. Узнать цвет последнего предмета — прямой скрипт

**Параметры и ход выполнения:**

- id=lastobject — последний использованный объект.
- Результат уже является hex-строкой и не требует Int2Hex.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

<a name="uo-getcolor-2-искать-предмет-того-же-цвета--функция-сценария"></a>
#### 2. Искать предмет того же цвета — функция сценария

**Параметры и ход выполнения:**

- type и hue — разные признаки образца; FindType принимает оба hex-представления.
- match — найденный serial или пустая строка. Цвет не заменяет type.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcolor-3-перевести-hue-в-целое-для-сравнения--класс-сценария"></a>
#### 3. Перевести hue в целое для сравнения — класс сценария

**Параметры и ход выполнения:**

- GetColor читает self; Hex2Int преобразует hex-текст в int.
- Нулевой hue сам по себе не сообщает, присутствует ли персонаж в мире.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcolor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getcolor-uogetcolor--uogetcolor"></a>
#### `UO.GetColor()` — `UO.GetColor()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](RU-Runtime-Helpers-A#helper-a117d7a67f05eab0).
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](RU-Runtime-Helpers-4#helper-49b7f200a40f5edb): `GetColor(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

<a name="uo-getcolor-uogetcolorid--uogetcolorany"></a>
#### `UO.GetColor(id)` — `UO.GetColor(Any)`

**Параметры:** `id` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](RU-Runtime-Helpers-4#helper-49b7f200a40f5edb).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-6#helper-622a4c7af2221548): `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](RU-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getflags"></a>
## UO.GetFlags

[Українська](UO-Topic-items#uo-getflags) · [Русский](RU-UO-Topic-items#uo-getflags) · [English](EN-UO-Topic-items#uo-getflags) · [Deutsch](DE-UO-Topic-items#uo-getflags) · [Français](FR-UO-Topic-items#uo-getflags) · [Italiano](IT-UO-Topic-items#uo-getflags) · [Español](ES-UO-Topic-items#uo-getflags) · [繁體中文](ZH-TW-UO-Topic-items#uo-getflags) · [日本語](JA-UO-Topic-items#uo-getflags) · [한국어](KO-UO-Topic-items#uo-getflags)

<a name="uo-getflags-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetFlags(object? id);
```

Читает битовую маску Entity.Flags из локального известного объекта.

<a name="uo-getflags-параметры"></a>
### Параметры

- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="uo-getflags-возвращает"></a>
### Возвращает

int — исходная Entity.Flags. Неизвестный/отсутствующий Entity возвращает 0; это маска, а не логический результат.

<a name="uo-getflags-поведение"></a>
### Поведение

- GetObject разрешает ссылку, затем bridge.World.Get читает Entity.Flags на игровом потоке. Нулевое значение может означать объект без флагов или отсутствие модели; Exists отделяет эти случаи. Команда не запрашивает обновление статуса.

<a name="uo-getflags-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getflags-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFlags("self");
UO.Print("GetFlags: " + Convert.ToString(result));
```

<a name="uo-getflags-1-флаги-себя--прямой-скрипт"></a>
#### 1. Флаги себя — прямой скрипт

**Параметры и ход выполнения:**

- Выводится маска текущего персонажа.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

<a name="uo-getflags-2-флаги-известной-цели--функция-сценария"></a>
#### 2. Флаги известной цели — функция сценария

**Параметры и ход выполнения:**

- Проверка Exists отличает отсутствующую модель.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getflags-3-отсутствующий-serial--класс-сценария"></a>
#### 3. Отсутствующий serial — класс сценария

**Параметры и ход выполнения:**

- Нулевой serial обычно не соответствует Entity и возвращает 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getflags-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getflags-uogetflagsid--uogetflagsany"></a>
#### `UO.GetFlags(id)` — `UO.GetFlags(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFlags`](RU-Runtime-Helpers-3#helper-3927ec42cdd5cad2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags`](RU-Runtime-Helpers-6#helper-6bd5b8fe6baef9ce): `bridge.GetFlags(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgraphic"></a>
## UO.GetGraphic

[Українська](UO-Topic-items#uo-getgraphic) · [Русский](RU-UO-Topic-items#uo-getgraphic) · [English](EN-UO-Topic-items#uo-getgraphic) · [Deutsch](DE-UO-Topic-items#uo-getgraphic) · [Français](FR-UO-Topic-items#uo-getgraphic) · [Italiano](IT-UO-Topic-items#uo-getgraphic) · [Español](ES-UO-Topic-items#uo-getgraphic) · [繁體中文](ZH-TW-UO-Topic-items#uo-getgraphic) · [日本語](JA-UO-Topic-items#uo-getgraphic) · [한국어](KO-UO-Topic-items#uo-getgraphic)

<a name="uo-getgraphic-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? id);
```

Читает graphic предмета или body персонажа и возвращает его в шестнадцатеричном тексте.

<a name="uo-getgraphic-параметры"></a>
### Параметры

- `id` — Serial конкретного объекта либо разрешаемый алиас, например "self", "backpack", "lasttarget" или имя, сохранённое AddObject. Graphic/type сюда не передаётся. В форме без аргументов используется self.

<a name="uo-getgraphic-возвращает"></a>
### Возвращает

string вида "0x0EED" — графический type/body объекта. Это не уникальный ID/serial. Для неизвестного объекта bridge возвращает graphic 0, который форматируется как "0x0000". Команда не возвращает true/false.

<a name="uo-getgraphic-поведение"></a>
### Поведение

- Команда читает локальные данные клиента. Она не посылает target и не меняет объект на сервере.
- Число 0 может быть допустимым значением данных. Отсутствие объекта проверяйте Exists(serial), а не только значением его свойства.

<a name="uo-getgraphic-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getgraphic-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetGraphic();
UO.Print("GetGraphic: " + Convert.ToString(result));
```

<a name="uo-getgraphic-1-проверить-type-найденного-предмета--прямой-скрипт"></a>
#### 1. Проверить type найденного предмета — прямой скрипт

**Параметры и ход выполнения:**

- FindType получает type золота и возвращает serial.
- GetGraphic(serial) возвращает текст "0x0EED"; переменные item и graphic имеют разный смысл.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgraphic-2-прочитать-body-своего-персонажа--функция-сценария"></a>
#### 2. Прочитать body своего персонажа — функция сценария

**Параметры и ход выполнения:**

- Форма без аргумента использует self.
- body — код внешнего вида персонажа, а не его serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

<a name="uo-getgraphic-3-передать-прочитанный-graphic-в-новый-поиск--класс-сценария"></a>
#### 3. Передать прочитанный graphic в новый поиск — класс сценария

**Параметры и ход выполнения:**

- lastobject — образец; graphic — строка hex, которую FindType принимает как type.
- -1 допускает любой цвет, backpack задаёт область поиска. sameType снова является serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgraphic-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getgraphic-uogetgraphic--uogetgraphic"></a>
#### `UO.GetGraphic()` — `UO.GetGraphic()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](RU-Runtime-Helpers-F#helper-f963441b411eda08).
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](RU-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics() => GetGraphics(bridge.Self);
```

<a name="uo-getgraphic-uogetgraphicid--uogetgraphicinteger"></a>
#### `UO.GetGraphic(id)` — `UO.GetGraphic(Integer)`

**Параметры:** `id` (Integer/String)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](RU-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](RU-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

<a name="uo-getgraphic-uogetgraphicid--uogetgraphicstring"></a>
#### `UO.GetGraphic(id)` — `UO.GetGraphic(String)`

**Параметры:** `id` (Integer/String)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](RU-Runtime-Helpers-7#helper-721b1565cbfbcc77).
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](RU-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlayer"></a>
## UO.GetLayer

[Українська](UO-Topic-items#uo-getlayer) · [Русский](RU-UO-Topic-items#uo-getlayer) · [English](EN-UO-Topic-items#uo-getlayer) · [Deutsch](DE-UO-Topic-items#uo-getlayer) · [Français](FR-UO-Topic-items#uo-getlayer) · [Italiano](IT-UO-Topic-items#uo-getlayer) · [Español](ES-UO-Topic-items#uo-getlayer) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlayer) · [日本語](JA-UO-Topic-items#uo-getlayer) · [한국어](KO-UO-Topic-items#uo-getlayer)

<a name="uo-getlayer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetLayer();
string UO.GetLayer(object? id);
```

<a name="uo-getlayer-параметры"></a>
### Параметры

- `id` — Serial конкретного объекта либо разрешаемый алиас, например "self", "backpack", "lasttarget" или имя, сохранённое AddObject. Graphic/type сюда не передаётся. В форме без аргументов используется self.

<a name="uo-getlayer-возвращает"></a>
### Возвращает

string — имя слоя, например "Rhand", "Lhand", "Hat", "Bpack" или "Mount". Возвращается первое каноническое имя для номера слоя, поэтому Helmet выводится как "Hat", а Backpack — как "Bpack". Нулевой слой, неизвестный предмет или self дают "Invalid". Неизвестный ненулевой номер форматируется как "0xNN". Это не serial, не graphic и не высота Z.

<a name="uo-getlayer-поведение"></a>
### Поведение

- Команда читает локальные данные клиента. Она не посылает target и не меняет объект на сервере.
- Число 0 может быть допустимым значением данных. Отсутствие объекта проверяйте Exists(serial), а не только значением его свойства.

<a name="uo-getlayer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getlayer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetLayer("backpack");
UO.Print("GetLayer: " + Convert.ToString(result));
```

<a name="uo-getlayer-1-определить-слой-предмета-в-правой-руке--прямой-скрипт"></a>
#### 1. Определить слой предмета в правой руке — прямой скрипт

**Параметры и ход выполнения:**

- ObjAtLayer("Rhand") выбирает предмет на правой руке; 0 означает пустой слот.
- GetLayer получает serial найденного предмета и возвращает строку "Rhand".

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayer-2-проверить-имя-слоя-рюкзака--функция-сценария"></a>
#### 2. Проверить имя слоя рюкзака — функция сценария

**Параметры и ход выполнения:**

- id="backpack" — serial рюкзака текущего персонажа.
- Проверяется каноническое имя Bpack, а не алиас Backpack.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayer-3-обработать-отсутствие-экипировки--класс-сценария"></a>
#### 3. Обработать отсутствие экипировки — класс сценария

**Параметры и ход выполнения:**

- lastobject должен быть актуальным алиасом предмета.
- Invalid означает нулевой слой. Само по себе это не доказывает отсутствие предмета: предмет в сумке тоже не экипирован.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlayer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getlayer-uogetlayer--uogetlayer"></a>
#### `UO.GetLayer()` — `UO.GetLayer()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](RU-Runtime-Helpers-5#helper-5a8ffc9d0e17bfde).
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](RU-Runtime-Helpers-7#helper-731645e8f7334e3c): `GetLayer(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

<a name="uo-getlayer-uogetlayerid--uogetlayerany"></a>
#### `UO.GetLayer(id)` — `UO.GetLayer(Any)`

**Параметры:** `id` (Any)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](RU-Runtime-Helpers-7#helper-731645e8f7334e3c).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](RU-Runtime-Helpers-F#helper-f2f5e82fcd56a770): `ConvertLayer(bridge.GetLayer(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](RU-Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlocked"></a>
## UO.GetLocked

[Українська](UO-Topic-items#uo-getlocked) · [Русский](RU-UO-Topic-items#uo-getlocked) · [English](EN-UO-Topic-items#uo-getlocked) · [Deutsch](DE-UO-Topic-items#uo-getlocked) · [Français](FR-UO-Topic-items#uo-getlocked) · [Italiano](IT-UO-Topic-items#uo-getlocked) · [Español](ES-UO-Topic-items#uo-getlocked) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlocked) · [日本語](JA-UO-Topic-items#uo-getlocked) · [한국어](KO-UO-Topic-items#uo-getlocked)

<a name="uo-getlocked-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetLocked(object? id);
```

Проверяет паралич mobile.

<a name="uo-getlocked-параметры"></a>
### Параметры

- `id` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.

<a name="uo-getlocked-возвращает"></a>
### Возвращает

int 1 — загруженный mobile имеет признак IsParalyzed. int 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Несмотря на название Locked, это не замок сундука, не закреплённость предмета и не любая причина невозможности движения. Читается тот же флаг, что у Paralyzed.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-getlocked-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Несмотря на название Locked, это не замок сундука, не закреплённость предмета и не любая причина невозможности движения. Читается тот же флаг, что у Paralyzed.

<a name="uo-getlocked-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getlocked-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetLocked("self");
UO.Print("GetLocked: " + Convert.ToString(result));
```

<a name="uo-getlocked-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент self явно выбирает своего персонажа. state — только 1/0.
- Несмотря на название Locked, это не замок сундука, не закреплённость предмета и не любая причина невозможности движения. Читается тот же флаг, что у Paralyzed.

```csharp
var state = UO.GetLocked("self");
var paralyzed = UO.Paralyzed();
UO.Print("GetLocked: " + Convert.ToString(state));
UO.Print("Paralyzed: " + Convert.ToString(paralyzed));
```

<a name="uo-getlocked-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю IsParalyzed. Данные обновляются только после получения соответствующего состояния клиентом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetLocked(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlocked-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
#### 3. Сравнить состояние до и после паузы — класс сценария

**Параметры и ход выполнения:**

- UO.Wait(500) — пауза в миллисекундах. После неё отдельно проверяется, что mobile ещё существует.
- Сравниваются два снимка. Промежуточные изменения могут быть пропущены, и это не непрерывная подписка на серверные события.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetLocked(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetLocked(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlocked-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getlocked-uogetlockedid--uogetlockedany"></a>
#### `UO.GetLocked(id)` — `UO.GetLocked(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLocked`](RU-Runtime-Helpers-4#helper-44f0788249c91f56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](RU-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getname"></a>
## UO.GetName

[Українська](UO-Topic-items#uo-getname) · [Русский](RU-UO-Topic-items#uo-getname) · [English](EN-UO-Topic-items#uo-getname) · [Deutsch](DE-UO-Topic-items#uo-getname) · [Français](FR-UO-Topic-items#uo-getname) · [Italiano](IT-UO-Topic-items#uo-getname) · [Español](ES-UO-Topic-items#uo-getname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getname) · [日本語](JA-UO-Topic-items#uo-getname) · [한국어](KO-UO-Topic-items#uo-getname)

<a name="uo-getname-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetName();
string UO.GetName(object? id);
```

Читает известное клиенту имя предмета или персонажа.

<a name="uo-getname-параметры"></a>
### Параметры

- `id` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self.

<a name="uo-getname-возвращает"></a>
### Возвращает

string — имя объекта. Неизвестный объект или ещё не полученное имя дают пустую строку "". Это не serial, не type и не полный список свойств из tooltip.

<a name="uo-getname-поведение"></a>
### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

<a name="uo-getname-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getname-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetName();
UO.Print("GetName: " + Convert.ToString(result));
```

<a name="uo-getname-1-вывести-имя-персонажа--прямой-скрипт"></a>
#### 1. Вывести имя персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Без аргумента используется self.
- Результат — текст имени, его можно выводить напрямую.

```csharp
var name = UO.GetName();
UO.Print(name);
```

<a name="uo-getname-2-обработать-неизвестное-имя-цели--функция-сценария"></a>
#### 2. Обработать неизвестное имя цели — функция сценария

**Параметры и ход выполнения:**

- lasttarget — алиас объекта. GetName не открывает новый target.
- Пустое имя не доказывает отсутствие объекта: сначала могла прийти информация о serial без имени.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getname-3-сравнить-имя-без-учёта-регистра--класс-сценария"></a>
#### 3. Сравнить имя без учёта регистра — класс сценария

**Параметры и ход выполнения:**

- ToLowerInvariant переводит строку в нижний регистр для сравнения.
- Имя задаёт сервер и оно может быть локализовано. Для отбора по графическому типу используйте FindType/GetGraphic.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getname-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getname-uogetname--uogetname"></a>
#### `UO.GetName()` — `UO.GetName()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](RU-Runtime-Helpers-9#helper-9170ed8d05c0fee2).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](RU-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetName() => GetName("self");
```

<a name="uo-getname-uogetnameid--uogetnameany"></a>
#### `UO.GetName(id)` — `UO.GetName(Any)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `string` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-91dd5170c7dc3a97).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](RU-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a name="uo-getname-uogetnameid--uogetnameinteger"></a>
#### `UO.GetName(id)` — `UO.GetName(Integer)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](RU-Runtime-Helpers-C#helper-c7c70e739cf45b1d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](RU-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => bridge.GetName(id);
```

<a name="uo-getname-uogetnameid--uogetnamestring"></a>
#### `UO.GetName(id)` — `UO.GetName(String)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](RU-Runtime-Helpers-B#helper-b0effe3373382b8d).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](RU-Runtime-Helpers-C#helper-c7c70e739cf45b1d): `GetName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetName(string id) => GetName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getquantity"></a>
## UO.GetQuantity

[Українська](UO-Topic-items#uo-getquantity) · [Русский](RU-UO-Topic-items#uo-getquantity) · [English](EN-UO-Topic-items#uo-getquantity) · [Deutsch](DE-UO-Topic-items#uo-getquantity) · [Français](FR-UO-Topic-items#uo-getquantity) · [Italiano](IT-UO-Topic-items#uo-getquantity) · [Español](ES-UO-Topic-items#uo-getquantity) · [繁體中文](ZH-TW-UO-Topic-items#uo-getquantity) · [日本語](JA-UO-Topic-items#uo-getquantity) · [한국어](KO-UO-Topic-items#uo-getquantity)

<a name="uo-getquantity-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetQuantity(object? id);
```

Читает количество единиц в одном стеке предмета.

<a name="uo-getquantity-параметры"></a>
### Параметры

- `id` — Serial/ID объекта, а не graphic/type. Число, hex-строка, стандартное имя self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse или имя AddObject. Алиас должен быть установлен; существование проверяется Exists. В зарегистрированной форме без аргументов используется self. Для этой команды id обязателен.

<a name="uo-getquantity-возвращает"></a>
### Возвращает

int — поле Amount конкретного предмета. Стек из 1000 единиц обычно возвращает 1000; одиночный предмет — 1. Для неизвестного serial и для персонажа возвращается 0. Это не число дочерних предметов сундука и не лимит items команды MassMove.

<a name="uo-getquantity-поведение"></a>
### Поведение

- Читаются последние данные, уже известные клиенту; запрос обновления серверу не отправляется.
- Неизвестный объект и ещё не полученное свойство могут иметь нулевое/пустое значение. Проверяйте Exists и условия конкретного действия.

<a name="uo-getquantity-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getquantity-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetQuantity("lastobject");
UO.Print("GetQuantity: " + Convert.ToString(result));
```

<a name="uo-getquantity-1-посмотреть-размер-найденной-стопки--прямой-скрипт"></a>
#### 1. Посмотреть размер найденной стопки — прямой скрипт

**Параметры и ход выполнения:**

- FindType ищет type золота любого цвета в рюкзаке.
- gold содержит один serial, поэтому amount относится только к одной найденной стопке.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-2-проверить-минимальное-количество--функция-сценария"></a>
#### 2. Проверить минимальное количество — функция сценария

**Параметры и ход выполнения:**

- id=sample — последний использованный предмет.
- 50 означает единицы в данном стеке. Здесь не подсчитываются 50 отдельных items.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-3-отличить-количество-стопок-от-единиц--класс-сценария"></a>
#### 3. Отличить количество стопок от единиц — класс сценария

**Параметры и ход выполнения:**

- FindCount относится к результатам последнего поиска; GetQuantity — к одному serial.
- Числа могут сильно различаться. MassMove quantity ограничивает целые items, включая стопки.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = UO.FindType(0x0EED, -1, "backpack");
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getquantity-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getquantity-uogetquantityid--uogetquantityany"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Any)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-58cc05a6e2682fcf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](RU-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

<a name="uo-getquantity-uogetquantityid--uogetquantityinteger"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Integer)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](RU-Runtime-Helpers-D#helper-db36dc7962fed657).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](RU-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

<a name="uo-getquantity-uogetquantityid--uogetquantitystring"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(String)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](RU-Runtime-Helpers-0#helper-0218717cf47a5805).
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](RU-Runtime-Helpers-D#helper-db36dc7962fed657): `GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getserial"></a>
## UO.GetSerial

[Українська](UO-Topic-items#uo-getserial) · [Русский](RU-UO-Topic-items#uo-getserial) · [English](EN-UO-Topic-items#uo-getserial) · [Deutsch](DE-UO-Topic-items#uo-getserial) · [Français](FR-UO-Topic-items#uo-getserial) · [Italiano](IT-UO-Topic-items#uo-getserial) · [Español](ES-UO-Topic-items#uo-getserial) · [繁體中文](ZH-TW-UO-Topic-items#uo-getserial) · [日本語](JA-UO-Topic-items#uo-getserial) · [한국어](KO-UO-Topic-items#uo-getserial)

<a name="uo-getserial-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetSerial();
string UO.GetSerial(object? id);
```

Разрешает имя объекта в его serial и форматирует serial как hex-строку.

<a name="uo-getserial-параметры"></a>
### Параметры

- `id` — Необязательная строка: стандартный алиас, имя AddObject или числовой текст (десятичный/hex). Без аргумента используется serial текущего персонажа.

<a name="uo-getserial-возвращает"></a>
### Возвращает

string вида "0x40001234" — уникальный serial/ID объекта, восемь hex-цифр после 0x. Неразрешённое имя даёт "0x00000000". Это не type. Числовой текст форматируется даже если такой объект не загружен; GetSerial сам по себе не проверяет Exists.

<a name="uo-getserial-поведение"></a>
### Поведение

- Имена алиасов читаются из текущего состояния скрипта/клиента. Сохранённая строка serial не меняется автоматически, если алиас впоследствии указывает на другой объект.

<a name="uo-getserial-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getserial-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="uo-getserial-1-получить-id-своего-персонажа--прямой-скрипт"></a>
#### 1. Получить ID своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет, выбран self.
- serial — hex-строка. Значение 0x00000000 означает отсутствие serial персонажа.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="uo-getserial-2-безопасно-использовать-последнее-выбранное-имя--функция-сценария"></a>
#### 2. Безопасно использовать последнее выбранное имя — функция сценария

**Параметры и ход выполнения:**

- id="lasttarget" разрешается в serial последней цели.
- Exists проверяет наличие объекта, GetName читает его известное клиенту имя.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getserial-3-сравнить-числовые-представления--класс-сценария"></a>
#### 3. Сравнить числовые представления — класс сценария

**Параметры и ход выполнения:**

- id — строка с десятичным serial 1073746484.
- Результат 0x40001234 показывает форматирование. Это пример числа, он не создаёт объект и не гарантирует его наличие.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getserial-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getserial-uogetserial--uogetserial"></a>
#### `UO.GetSerial()` — `UO.GetSerial()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](RU-Runtime-Helpers-0#helper-07f22fdbc32123e6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

<a name="uo-getserial-uogetserialid--uogetserialstring"></a>
#### `UO.GetSerial(id)` — `UO.GetSerial(String)`

**Параметры:** `id` (String)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](RU-Runtime-Helpers-F#helper-f6aaa9b12f9ebb7d).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettooltip"></a>
## UO.GetTooltip

[Українська](UO-Topic-items#uo-gettooltip) · [Русский](RU-UO-Topic-items#uo-gettooltip) · [English](EN-UO-Topic-items#uo-gettooltip) · [Deutsch](DE-UO-Topic-items#uo-gettooltip) · [Français](FR-UO-Topic-items#uo-gettooltip) · [Italiano](IT-UO-Topic-items#uo-gettooltip) · [Español](ES-UO-Topic-items#uo-gettooltip) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltip) · [日本語](JA-UO-Topic-items#uo-gettooltip) · [한국어](KO-UO-Topic-items#uo-gettooltip)

<a name="uo-gettooltip-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTooltip(object? objID);
```

Читает готовый текст свойств объекта из OPL. GetTooltip и GetCliloc являются синонимами.

<a name="uo-gettooltip-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID объекта, не type и не cliloc. Допускается int, десятичная/hex-строка, self, backpack, lasttarget, finditem или имя AddObject. 0 означает отсутствие объекта.

<a name="uo-gettooltip-возвращает"></a>
### Возвращает

string — имя и текст свойств, разделённые переводом строки, либо только непустая часть. Пустая строка при ObjID=0 или если свойства не получены. Это готовый текст; числовые ID cliloc и параметры возвращает GetTooltipRec.

<a name="uo-gettooltip-поведение"></a>
### Поведение

- Если запись уже есть в OPL, возвращается её текст сразу. При отсутствии записи отправляется запрос свойств и ожидается ответ до 200 мс с проверкой каждые 10 мс. Пауза не означает гарантированное получение ответа.
- Нужны доступный объект и поддержка свойств сервером. Пустой результат не является доказательством отсутствия объекта: используйте Exists отдельно.
- Текст может содержать разметку сервера. Не разбирайте числовые свойства по позиции строки; для этого используйте GetTooltipRec.

<a name="uo-gettooltip-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-gettooltip-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltip-1-свойства-предмета-в-рюкзаке--прямой-скрипт"></a>
#### 1. Свойства предмета в рюкзаке — прямой скрипт

**Параметры и ход выполнения:**

- FindType: золото 0x0EED, любой hue=-1, прямое содержимое backpack. ObjID=item — найденный serial.
- Результат getter — текст, а не количество золота. Для количества используйте FindCount(item).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltip-2-обработать-отсутствие-ответа--функция-сценария"></a>
#### 2. Обработать отсутствие ответа — функция сценария

**Параметры и ход выполнения:**

- ObjID=lasttarget должен указывать на нужный объект.
- Пустая строка обрабатывается отдельно; автоматически повторять запрос в бесконечном цикле не нужно.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetTooltip("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltip-3-сохранить-текст-до-следующего-действия--класс-сценария"></a>
#### 3. Сохранить текст до следующего действия — класс сценария

**Параметры и ход выполнения:**

- id и saved — отдельные переменные: уникальный ID объекта и снимок его текста.
- saved не изменится автоматически, если свойства на сервере позже поменяются.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettooltip-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-gettooltip-uogettooltipobjid--uogettooltipany"></a>
#### `UO.GetTooltip(objID)` — `UO.GetTooltip(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-fcebda33d6606690).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](RU-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettooltiprec"></a>
## UO.GetTooltipRec

[Українська](UO-Topic-items#uo-gettooltiprec) · [Русский](RU-UO-Topic-items#uo-gettooltiprec) · [English](EN-UO-Topic-items#uo-gettooltiprec) · [Deutsch](DE-UO-Topic-items#uo-gettooltiprec) · [Français](FR-UO-Topic-items#uo-gettooltiprec) · [Italiano](IT-UO-Topic-items#uo-gettooltiprec) · [Español](ES-UO-Topic-items#uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltiprec) · [日本語](JA-UO-Topic-items#uo-gettooltiprec) · [한국어](KO-UO-Topic-items#uo-gettooltiprec)

<a name="uo-gettooltiprec-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetTooltipRec(object? objID);
```

Читает структурированные свойства: cliloc ID и параметры каждой записи OPL.

<a name="uo-gettooltiprec-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID объекта, не type и не cliloc. Допускается int, десятичная/hex-строка, self, backpack, lasttarget, finditem или имя AddObject. 0 означает отсутствие объекта.

<a name="uo-gettooltiprec-возвращает"></a>
### Возвращает

Array<Array> — отдельный снимок строк свойств. Каждая строка равна [clilocID:int, parameters:Array<string>]. rows[i][0] — номер локализованного сообщения, rows[i][1] — массив параметров. ArrayLength(rows) — число свойств; ArrayLength(parameters) — число параметров одного свойства. Пустой массив при ObjID=0 или отсутствии полученных записей. Это не список ID предметов и не готовый текст.

<a name="uo-gettooltiprec-поведение"></a>
### Поведение

- Запись из кэша возвращается сразу. При отсутствии OPL запрашиваются свойства с ожиданием до 120 мс; отмена процедуры прерывает ожидание. Известная пустая OPL не вызывает ожидание.
- Начальные служебные табуляции пропускаются как в ClilocLoader. Пустые внутренние параметры сохраняют позиции; #число сохраняется строкой для последующей локализации. Неизвестные параметры дают пустой массив.
- Изменение возвращённого массива не меняет кэш клиента. Для текста используйте GetTooltip/GetCliloc; для перевода одной строки — GetClilocByID(clilocID, parameters).

<a name="uo-gettooltiprec-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-gettooltiprec-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltiprec-1-посмотреть-номера-всех-свойств--прямой-скрипт"></a>
#### 1. Посмотреть номера всех свойств — прямой скрипт

**Параметры и ход выполнения:**

- ObjID=lasttarget — объект. rows содержит свойства, i — индекс от 0. row[0] является cliloc, а не serial.
- Цикл не выполняется для пустого массива. Каждая запись обрабатывается один раз.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltiprec-2-перевести-каждую-запись-с-её-параметрами--функция-сценария"></a>
#### 2. Перевести каждую запись с её параметрами — функция сценария

**Параметры и ход выполнения:**

- GetClilocByID получает clilocID=row[0] и массив подстановок=row[1].
- Параметры сохраняют порядок. Не передавайте весь row вместо массива параметров.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettooltiprec-3-получить-числовой-параметр-известного-свойства--класс-сценария"></a>
#### 3. Получить числовой параметр известного свойства — класс сценария

**Параметры и ход выполнения:**

- wanted — пример ID свойства; замените нужным cliloc. args[0] — первый параметр, исходно string.
- Перед Val проверяются число параметров и числовой формат. Параметр может быть текстом или ссылкой #cliloc.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettooltiprec-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-gettooltiprec-uogettooltiprecobjid--uogettooltiprecany"></a>
#### `UO.GetTooltipRec(objID)` — `UO.GetTooltipRec(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-4d5a2ca7814a1250).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](RU-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettype"></a>
## UO.GetType

[Українська](UO-Topic-items#uo-gettype) · [Русский](RU-UO-Topic-items#uo-gettype) · [English](EN-UO-Topic-items#uo-gettype) · [Deutsch](DE-UO-Topic-items#uo-gettype) · [Français](FR-UO-Topic-items#uo-gettype) · [Italiano](IT-UO-Topic-items#uo-gettype) · [Español](ES-UO-Topic-items#uo-gettype) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettype) · [日本語](JA-UO-Topic-items#uo-gettype) · [한국어](KO-UO-Topic-items#uo-gettype)

<a name="uo-gettype-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetType(object? objID);
```

Читает числовой graphic предмета или body персонажа.

<a name="uo-gettype-параметры"></a>
### Параметры

<a name="uo-gettype-возвращает"></a>
### Возвращает

int — graphic/type предмета либо body персонажа, например 0x0EED (3821) для золота. Значение 0 возвращается, если объект не найден. GetType не возвращает serial или текст "0x…"; строковую форму даёт GetGraphic.

<a name="uo-gettype-поведение"></a>
### Поведение

- Команда читает локальные данные клиента. Она не посылает target и не меняет объект на сервере.
- Число 0 может быть допустимым значением данных. Отсутствие объекта проверяйте Exists(serial), а не только значением его свойства.

<a name="uo-gettype-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-gettype-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettype-1-сравнить-числовой-type-с-константой--прямой-скрипт"></a>
#### 1. Сравнить числовой type с константой — прямой скрипт

**Параметры и ход выполнения:**

- ObjID="lastobject" — алиас конкретного объекта.
- 0x0EED является числом graphic; сравнение не ищет объект с таким serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettype-2-получить-type-собственного-рюкзака--функция-сценария"></a>
#### 2. Получить type собственного рюкзака — функция сценария

**Параметры и ход выполнения:**

- ObjID="backpack" — текущий рюкзак.
- Convert.ToString форматирует возвращённое число для вывода.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="uo-gettype-3-проверить-существование-объекта-до-чтения-type--класс-сценария"></a>
#### 3. Проверить существование объекта до чтения type — класс сценария

**Параметры и ход выполнения:**

- Пустая строка FindType проверяется до Exists.
- Exists возвращает логическое 1/0; GetType возвращает номер graphic.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettype-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-gettype-uogettypeobjid--uogettypeany"></a>
#### `UO.GetType(objID)` — `UO.GetType(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-5#helper-5515e7422f2a4933).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](RU-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-grab"></a>
## UO.Grab

[Українська](UO-Topic-items#uo-grab) · [Русский](RU-UO-Topic-items#uo-grab) · [English](EN-UO-Topic-items#uo-grab) · [Deutsch](DE-UO-Topic-items#uo-grab) · [Français](FR-UO-Topic-items#uo-grab) · [Italiano](IT-UO-Topic-items#uo-grab) · [Español](ES-UO-Topic-items#uo-grab) · [繁體中文](ZH-TW-UO-Topic-items#uo-grab) · [日本語](JA-UO-Topic-items#uo-grab) · [한국어](KO-UO-Topic-items#uo-grab)

<a name="uo-grab-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Grab();
int UO.Grab(object? id);
int UO.Grab(object? amount, object? id);
int UO.Grab(object? amount, object? item, object? container);
int UO.Grab(object? amount, object? item, object? container, object? timeout);
```

Переносит предмет в заданный/приёмный контейнер, либо открывает выбор предмета.

<a name="uo-grab-параметры"></a>
### Параметры

- `id` — Serial/алиас предмета. Без аргументов начинается интерактивный выбор; с одним аргументом берётся ровно 1 единица этого предмета.
- `item` — Serial/алиас предмета. Без аргументов начинается интерактивный выбор; с одним аргументом берётся ровно 1 единица этого предмета.
- `id / item` — Serial/алиас предмета. Без аргументов начинается интерактивный выбор; с одним аргументом берётся ровно 1 единица этого предмета.
- `amount` — В формах 2..4 — количество первым аргументом, затем item. 0 означает весь стек по правилам MoveItem; не меняйте порядок с формой Grab(item).
- `container` — Только формы 3/4: явное назначение. Без него — state.ReceivingContainer, если >0, иначе backpack. Строки self/my/backpack в назначении означают рюкзак; ground — землю.
- `timeout` — Только форма 4, миллисекунды. Передаётся в CompactMoveItem с ожиданием подтверждения; координаты ground берутся из self, контейнера — 0xFFFF/0xFFFF/0.

<a name="uo-grab-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — интерактивный выбор принят, либо перенос принят/подтверждён согласно выбранной форме; 0 — неудача/нет подходящего предмета. Безаргументный результат не означает, что предмет уже перенесён.

<a name="uo-grab-поведение"></a>
### Поведение

- CompactGrab сохраняет историческую форму Grab(item)=1 единица. Формы без timeout используют CompactMoveItem без принудительного ожидания подтверждения; форма с timeout задаёт UO.Wait=true.
- Serial 0 сразу даёт 0. Неразрешённые/неподходящие объекты проверяются дальше путём MoveItem. Серверные правила, stack amount и текущий контейнер влияют на результат. Три/четыре аргумента не являются координатами drop.
- amount<=0 запрашивает весь стек. В форме с timeout отрицательная пауза становится 0, но выполняется минимум одна локальная проверка; между проверками UO.Wait(10). Частичный перенос подтверждается уменьшением исходного количества, полный — назначением и для ground X/Y/Z. Это наблюдение состояния мира, не свежий ответ протокола с ID запроса; уже подходящее состояние может дать 1 сразу. Timeout даёт 0, хотя запрос уже мог быть отправлен.

<a name="uo-grab-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-grab-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="uo-grab-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Переносит предмет в заданный/приёмный контейнер, либо открывает выбор предмета.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="uo-grab-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- CompactGrab сохраняет историческую форму Grab(item)=1 единица. Формы без timeout используют CompactMoveItem без принудительного ожидания подтверждения; форма с timeout задаёт UO.Wait=true.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-grab-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Serial 0 сразу даёт 0. Неразрешённые/неподходящие объекты проверяются дальше путём MoveItem. Серверные правила, stack amount и текущий контейнер влияют на результат. Три/четыре аргумента не являются координатами drop.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-grab-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-grab-uograb--uograb"></a>
#### `UO.Grab()` — `UO.Grab()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](RU-Runtime-Helpers-1#helper-1f5633265a73bcf9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](RU-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a name="uo-grab-uograbid--uograbany"></a>
#### `UO.Grab(id)` — `UO.Grab(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](RU-Runtime-Helpers-7#helper-788f5e1f7de35554).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](RU-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a name="uo-grab-uograbamount-id--uograbanyany"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Any,Any)`

**Параметры:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-1#helper-122342286e4d804c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](RU-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a name="uo-grab-uograbamount-id--uograbintegerinteger"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,Integer)`

**Параметры:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](RU-Runtime-Helpers-9#helper-9de25da214ad407a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](RU-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-id--uograbintegerstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,String)`

**Параметры:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](RU-Runtime-Helpers-2#helper-2a5f4d88b41ec552).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](RU-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-id--uograbstringstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(String,String)`

**Параметры:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](RU-Runtime-Helpers-C#helper-cb7addcb2c79b773).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](RU-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-item-container--uograbanyanyany"></a>
#### `UO.Grab(amount, item, container)` — `UO.Grab(Any,Any,Any)`

**Параметры:** `amount` (Any), `item` (Any), `container` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](Runtime-Helpers-A.md#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](RU-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a name="uo-grab-uograbamount-item-container-timeout--uograbanyanyanyany"></a>
#### `UO.Grab(amount, item, container, timeout)` — `UO.Grab(Any,Any,Any,Any)`

**Параметры:** `amount` (Any), `item` (Any), `container` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](Runtime-Helpers-A.md#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](RU-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ismovable"></a>
## UO.IsMovable

[Українська](UO-Topic-items#uo-ismovable) · [Русский](RU-UO-Topic-items#uo-ismovable) · [English](EN-UO-Topic-items#uo-ismovable) · [Deutsch](DE-UO-Topic-items#uo-ismovable) · [Français](FR-UO-Topic-items#uo-ismovable) · [Italiano](IT-UO-Topic-items#uo-ismovable) · [Español](ES-UO-Topic-items#uo-ismovable) · [繁體中文](ZH-TW-UO-Topic-items#uo-ismovable) · [日本語](JA-UO-Topic-items#uo-ismovable) · [한국어](KO-UO-Topic-items#uo-ismovable)

<a name="uo-ismovable-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsMovable(object? objID);
```

Проверяет локальные признаки переносимости известного предмета по правилам подбора Classic UO.

<a name="uo-ismovable-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.

<a name="uo-ismovable-возвращает"></a>
### Возвращает

int 1 — предмет не удалён, не multi и не заблокирован локальным правилом веса/Movable для предметов на земле. int 0 — mobile, multi, неизвестный/удалённый предмет либо заблокированный предмет на земле. 1 не гарантирует успешный Drag/MoveItem: дальность, доступ, состояние курсора и окончательное решение сервера проверяются отдельно.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-ismovable-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- На земле предмет считается заблокированным, когда вес его записи tiledata больше 90 и отсутствует серверный флаг Movable. Вес 90 и меньше не требует этого флага.
- Внутри контейнера правило блокировки предмета на земле не применяется. Вес tiledata здесь служебный признак, а не GetQuantity и не текущий вес персонажа.
- В документации других клиентов описание веса может отличаться. Здесь описано фактическое правило GameActions.PickUp этого клиента.

<a name="uo-ismovable-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ismovable-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="uo-ismovable-1-проверить-последний-предмет-без-перемещения--прямой-скрипт"></a>
#### 1. Проверить последний предмет без перемещения — прямой скрипт

**Параметры и ход выполнения:**

- item — serial последнего использованного предмета. Число movable не является его количеством.
- Пример ничего не поднимает и не отправляет серверу.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="uo-ismovable-2-отдельно-оценить-признак-и-расстояние--функция-сценария"></a>
#### 2. Отдельно оценить признак и расстояние — функция сценария

**Параметры и ход выполнения:**

- Для предмета на земле GetDistance показывает известную клиенту дальность.
- Даже при movable=1 предмет может быть слишком далеко. Положительный результат не является разрешением сервера на перенос.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismovable-3-проверить-целый-найденный-стек--класс-сценария"></a>
#### 3. Проверить целый найденный стек — класс сценария

**Параметры и ход выполнения:**

- FindType выбирает один serial золота любого цвета в рюкзаке.
- IsMovable проверяет предмет целиком. GetQuantity отдельно читает число единиц; результат IsMovable не заменяет этот счётчик.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ismovable-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-ismovable-uoismovableobjid--uoismovableany"></a>
#### `UO.IsMovable(objID)` — `UO.IsMovable(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-002b01986a2e192e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](RU-Runtime-Helpers-A#helper-afe81d0015a0c741): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isobjectexists"></a>
## UO.IsObjectExists

[Українська](UO-Topic-items#uo-isobjectexists) · [Русский](RU-UO-Topic-items#uo-isobjectexists) · [English](EN-UO-Topic-items#uo-isobjectexists) · [Deutsch](DE-UO-Topic-items#uo-isobjectexists) · [Français](FR-UO-Topic-items#uo-isobjectexists) · [Italiano](IT-UO-Topic-items#uo-isobjectexists) · [Español](ES-UO-Topic-items#uo-isobjectexists) · [繁體中文](ZH-TW-UO-Topic-items#uo-isobjectexists) · [日本語](JA-UO-Topic-items#uo-isobjectexists) · [한국어](KO-UO-Topic-items#uo-isobjectexists)

<a name="uo-isobjectexists-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsObjectExists(object? objID);
```

Проверяет наличие не удалённого объекта в локальном мире клиента.

<a name="uo-isobjectexists-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.

<a name="uo-isobjectexists-возвращает"></a>
### Возвращает

int 1 — serial сейчас разрешается в загруженный предмет или mobile. int 0 — объект неизвестен клиенту, удалён либо алиас не установлен. Это не ответ сервера о существовании объекта: предмет вне видимой области может существовать на сервере и давать 0 здесь.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-isobjectexists-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.

<a name="uo-isobjectexists-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-isobjectexists-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="uo-isobjectexists-1-проверить-доступен-ли-рюкзак--прямой-скрипт"></a>
#### 1. Проверить, доступен ли рюкзак — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент backpack — алиас serial рюкзака собственного персонажа.
- 1 не означает, что содержимое рюкзака уже полностью получено или что он открыт.

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-2-повторно-проверить-сохранённый-serial--функция-сценария"></a>
#### 2. Повторно проверить сохранённый serial — функция сценария

**Параметры и ход выполнения:**

- target сохраняет конкретный serial. Новое значение lasttarget не подменит его.
- После паузы 500 мс объект мог уйти из видимости, поэтому проверка выполняется заново.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-3-отличить-форматирование-id-от-наличия-объекта--класс-сценария"></a>
#### 3. Отличить форматирование ID от наличия объекта — класс сценария

**Параметры и ход выполнения:**

- GetSerial форматирует число 1073746484 как 0x40001234, даже если объекта нет.
- Только следующая проверка сообщает о наличии этого serial в текущем локальном мире.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isobjectexists-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-isobjectexists-uoisobjectexistsobjid--uoisobjectexistsany"></a>
#### `UO.IsObjectExists(objID)` — `UO.IsObjectExists(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#helper-77c6b6b10f4b9960).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastobject"></a>
## UO.LastObject

[Українська](UO-Topic-items#uo-lastobject) · [Русский](RU-UO-Topic-items#uo-lastobject) · [English](EN-UO-Topic-items#uo-lastobject) · [Deutsch](DE-UO-Topic-items#uo-lastobject) · [Français](FR-UO-Topic-items#uo-lastobject) · [Italiano](IT-UO-Topic-items#uo-lastobject) · [Español](ES-UO-Topic-items#uo-lastobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-lastobject) · [日本語](JA-UO-Topic-items#uo-lastobject) · [한국어](KO-UO-Topic-items#uo-lastobject)

<a name="uo-lastobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.LastObject();
```

Читает serial последнего использованного объекта.

<a name="uo-lastobject-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-lastobject-возвращает"></a>
### Возвращает

int — сохранённый serial; 0 означает, что serial не установлен. Это не bool и не graphic/type; ненулевой ID может уже отсутствовать в мире.

<a name="uo-lastobject-поведение"></a>
### Поведение

- Источник поля: _world.LastObject. Команда не выбирает, не использует и не атакует объект.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="uo-lastobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-lastobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.LastObject();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastobject-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает serial последнего использованного объекта.

```csharp
var id = UO.LastObject();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastobject-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Источник поля: _world.LastObject. Команда не выбирает, не использует и не атакует объект.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastObject();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastobject-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.LastObject();
        UO.Wait(500);
        var after = UO.LastObject();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastobject-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-lastobject-uolastobject--uolastobject"></a>
#### `UO.LastObject()` — `UO.LastObject()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e28fdf8994b49265).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lastobject": return new InjectionValue(bridge.GetLastObject());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-makefakeitem"></a>
## UO.MakeFakeItem

[Українська](UO-Topic-items#uo-makefakeitem) · [Русский](RU-UO-Topic-items#uo-makefakeitem) · [English](EN-UO-Topic-items#uo-makefakeitem) · [Deutsch](DE-UO-Topic-items#uo-makefakeitem) · [Français](FR-UO-Topic-items#uo-makefakeitem) · [Italiano](IT-UO-Topic-items#uo-makefakeitem) · [Español](ES-UO-Topic-items#uo-makefakeitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-makefakeitem) · [日本語](JA-UO-Topic-items#uo-makefakeitem) · [한국어](KO-UO-Topic-items#uo-makefakeitem)

<a name="uo-makefakeitem-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MakeFakeItem(object? @type);
void UO.MakeFakeItem(object? @type, object? serial);
void UO.MakeFakeItem(object? @type, object? serial, object? count);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x, object? y);
```

Создаёт или изменяет только локальный предмет клиента.

<a name="uo-makefakeitem-параметры"></a>
### Параметры

- `type` — Обязательный graphic 1..65535; не именованный type через ResolveType: эта legacy-ветка использует Arg/int.
- `serial` — Необязательный serial предмета. 0 (по умолчанию) выделяет свободный ID из локального диапазона около 0x7FFEFFFF; явный item serial может совпасть с уже загруженным предметом и изменить его локальную модель.
- `count` — Необязательное количество, по умолчанию 1. Неположительное становится 1; максимум 65535.
- `color` — Необязательный hue, по умолчанию 0; ограничивается до 0..65535.
- `x` — Необязательные мировые координаты, по умолчанию self; отрицательные используют self, затем ограничиваются 0..65535. Z всегда текущий Player.Z.
- `y` — Необязательные мировые координаты, по умолчанию self; отрицательные используют self, затем ограничиваются 0..65535. Z всегда текущий Player.Z.

<a name="uo-makefakeitem-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-makefakeitem-поведение"></a>
### Поведение

- CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.
- Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для примера оставляйте serial=0.

<a name="uo-makefakeitem-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-makefakeitem-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Создаёт или изменяет только локальный предмет клиента.

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- CreateFakeItem требует Player и допустимый graphic/item serial. GetOrCreateItem возвращает локальную модель; если она в контейнере, удаляет связь. Назначает ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false и IsMulti=false.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

<a name="uo-makefakeitem-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Legacy-команда отбрасывает возвращённый serial. При 0 выводит сообщение об ошибке. Сервер предмет не создаёт: действие не даёт реального предмета, добычи или права переноса. Для примера оставляйте serial=0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-makefakeitem-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-makefakeitem-uomakefakeitemtype--uomakefakeitemany"></a>
#### `UO.MakeFakeItem(type)` — `UO.MakeFakeItem(Any)`

**Параметры:** `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial--uomakefakeitemanyany"></a>
#### `UO.MakeFakeItem(type, serial)` — `UO.MakeFakeItem(Any,Any)`

**Параметры:** `type` (Any), `serial` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count--uomakefakeitemanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count)` — `UO.MakeFakeItem(Any,Any,Any)`

**Параметры:** `type` (Any), `serial` (Any), `count` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color--uomakefakeitemanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color)` — `UO.MakeFakeItem(Any,Any,Any,Any)`

**Параметры:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color-x--uomakefakeitemanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any)`

**Параметры:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color-x-y--uomakefakeitemanyanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x, y)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any,Any)`

**Параметры:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any), `y` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-massmove"></a>
## UO.MassMove

[Українська](UO-Topic-items#uo-massmove) · [Русский](RU-UO-Topic-items#uo-massmove) · [English](EN-UO-Topic-items#uo-massmove) · [Deutsch](DE-UO-Topic-items#uo-massmove) · [Français](FR-UO-Topic-items#uo-massmove) · [Italiano](IT-UO-Topic-items#uo-massmove) · [Español](ES-UO-Topic-items#uo-massmove) · [繁體中文](ZH-TW-UO-Topic-items#uo-massmove) · [日本語](JA-UO-Topic-items#uo-massmove) · [한국어](KO-UO-Topic-items#uo-massmove)

<a name="uo-massmove-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MassMove();
void UO.MassMove(object? delay);
void UO.MassMove(object? delay, object? quantity);
void UO.MassMove(object? delay, object? quantity, object? @type);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination, object? x, object? y, object? z);
```

Включает одноразовый массовый перенос предметов выбранного типа. После Activate MassMove перетащите один подходящий предмет мышью: из него определяется исходный контейнер. Остальные предметы этого типа из того же источника следуют автоматически. Третий параметр — TYPE/Graphic, не ID предмета. Все формы включают ожидание первого ручного переноса; явное назначение задаёт, куда он пойдёт.

<a name="uo-massmove-параметры"></a>
### Параметры

- `delay` — Первый параметр — задержка между запросами переноса в миллисекундах, целое число от 0 до 2147483647. 350 означает 0,35 секунды. При 0 отправляется не более одного очередного переноса за игровой кадр. Задержка не добавляется к GrabDelay. Отрицательное значение выключает режим и очищает очередь; для выключения предпочтительна ясная запись UO.MassMove().
- `quantity` — Второй параметр — ОБЩИЙ предел отдельных предметов-объектов (items), включая первый ручной перенос. Один стек/стопка считается одним item независимо от количества внутри. 50 означает до 50 целых стопок либо 50 одиночных предметов. Стек по этому лимиту НЕ разделяется. 0 или отсутствие параметра — все подходящие items. Отрицательные значения недопустимы.
- `type` — Третий параметр — код типа предмета (Graphic/Type), целое 0..65535, например 0x0EED или строка "0x0EED" для золота. Это НЕ serial/ID и НЕ имя AddObject. 0 или отсутствие определяет тип по первому ручному переносу. При явном типе перетаскивание другого типа не активирует очередь; режим продолжает ждать подходящий предмет.
- `destination` — Четвёртый параметр — назначение. Serial сундука (число/hex-строка) или сохранённое имя AddObject выбирает контейнер; X/Y — место внутри его окна. backpack, self и my выбирают рюкзак текущего персонажа, также с координатами внутри рюкзака. ground или 0 выбирает землю: X/Y/Z — абсолютная позиция на карте, все три параметра обязательны. lastcontainer — последний открытый контейнер; lastobject, lasttarget, lastcorpse, finditem, laststatus допустимы, если указывают на доступный контейнер. receiving и catchbag выбирают установленный SetCatchBag контейнер, а если он не установлен — рюкзак. self/my здесь означают именно рюкзак, хотя GetX(self) читает позицию персонажа. Имена сравниваются без учёта регистра; неизвестное или ещё не установленное имя даёт ошибку, а не сбрасывает предмет на землю. Без destination место запоминается из первого ручного сброса: можно положить образец как внутрь контейнера, так и на землю. Для земли запоминаются мировые X/Y/Z первого сброса.
- `x` — Пятый параметр. Для контейнера — координата внутри контейнера; -1 или 65535 означает автоматическое размещение. Для земли — абсолютная координата карты, от 0 до 65535. При форме без X/Y/Z в явном контейнере используется -1.
- `y` — Шестой параметр. Для контейнера — координата внутри контейнера, -1/65535 для автоматического размещения; для земли — абсолютная координата карты 0..65535. При форме без координат в явном контейнере используется -1.
- `z` — Седьмой параметр — высота назначения, целое -128..127. В контейнере обычно 0; на земле укажите реальную высоту. В короткой форме высота и X/Y берутся из ручного переноса.

<a name="uo-massmove-возвращает"></a>
### Возвращает

void: значения нет. Activate MassMove означает включение ожидания ручного переноса. Итоговая строка сообщает число отдельных items, для которых отправлены запросы, включая первый. Стек считается одним item; результат не подтверждает принятие каждого запроса сервером.

<a name="uo-massmove-поведение"></a>
### Поведение

- Зарегистрированы формы с 0, 1, 2, 3, 4 и 7 аргументами. X/Y/Z задаются только вместе. Формы с 5, 6 или 8 аргументами не поддерживаются. Порядок: delay, quantity, type, destination, x, y, z.
- Активируйте режим ДО захвата мышью. Первый ручной перенос считается одним item: стек из 1000 переносится целиком и расходует только одно место из лимита 50. Включённый режим берёт полные стеки без диалога разделения. Если часть стека была взята до включения, такой перенос отклоняется: положите часть обратно и начните заново.
- Одна активация относится к одному ручному переносу. После выбора образца режим выбора выключается; оставшаяся очередь обрабатывается автоматически. Обычный вызов MoveItem из другого скрипта не считается ручным выбором образца.
- Сравнивается тип Graphic. Цвет в этой команде не фильтруется. Обрабатывается только прямое содержимое исходного контейнера; вложенные сумки не раскрываются. Новые предметы, появившиеся после создания очереди, в неё не добавляются. Если образец лежал на земле, учитываются загруженные предметы того же типа в радиусе захвата.
- Количество — верхний предел запросов. Команда не повторяет отвергнутые сервером переносы автоматически. При отказе сервера, недоступном назначении, смерти персонажа или невозможности взять очередной предмет операция прекращается. При занятом курсоре очередь ждёт освобождения до 5 секунд.
- UO.MassMove() выключает режим и отменяет оставшуюся очередь. UO.TerminateAll() и выход с персонажа также отменяют её. Уже отправленный запрос отменой не откатывается. Очередь исполняется клиентом после возврата команды; следующая строка скрипта не означает, что сервер уже завершил перенос.
- Для полного переноса содержимого разных типов используйте EmptyContainer. Для переноса одного конкретного предмета — MoveItem. Восемь аргументов source, type, color, destination, x, y, z, delay относятся к MoveItems, а не к MassMove.
- Повторный корректный вызов этой же команды, пока режим ещё ждёт первого переноса мышью, выключает ожидание: Deactivate MassMove/MassPriceMove появляется прямо в игровом окне. Следующий вызов снова включает режим. После первого переноса для остановки оставшейся очереди используйте форму без аргументов. Уже отправленные запросы не откатываются.

<a name="uo-massmove-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-massmove-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="uo-massmove-1-включить-перенос-мышью-без-ограничения-количества--прямой-скрипт"></a>
#### 1. Включить перенос мышью без ограничения количества — прямой скрипт

**Параметры и ход выполнения:**

- delay=350: следующие запросы разделены минимум 350 мс. quantity=0: верхнего пользовательского лимита нет.
- type, destination и X/Y/Z не переданы. После Activate MassMove перетащите образец из сумки в сундук: тип и источник берутся из него, назначение — из места сброса.
- Если образец — золото, перемещаются загруженные стеки золота того же исходного контейнера. Предметы других типов остаются. Print только поясняет последующее ручное действие.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="uo-massmove-2-перенести-50-целых-стопок-из-100--функция-сценария"></a>
#### 2. Перенести 50 целых стопок из 100 — функция сценария

**Параметры и ход выполнения:**

- delay задаёт 350 мс. total передаётся во второй параметр quantity и ограничивает ВСЮ операцию 50 отдельными items.
- Если в источнике лежат 100 стопок одного типа, будут перенесены 50 стопок целиком: первая ручная и ещё 49. В каждой стопке может быть разное количество; оно не влияет на счётчик. Если это одиночные предметы, переносятся 50 одиночных предметов.
- Остальные параметры отсутствуют: первый захват и назначение выбираются мышью после вызова.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="uo-massmove-3-выбрать-тип-золота-и-задать-сундук-заранее--класс-сценария"></a>
#### 3. Выбрать тип золота и задать сундук заранее — класс сценария

**Параметры и ход выполнения:**

- goldType — TYPE золота, не ID отдельной стопки. AddObject сохраняет serial сундука в chest; замените 0x40005678 своим ID.
- delay=350 мс, quantity=50 отдельных items, type=0x0EED, destination=chest. В лимит входят первая стопка и ещё не более 49; все целиком.
- x=-1 и y=-1 задают автоматическое размещение в сундуке, z=0. Это все семь параметров.
- Очередь начнётся после ручного перетаскивания золота. Его исходная сумка станет источником. Явный chest заменяет место сброса мыши; предмет другого типа очередь не запускает.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="uo-massmove-4-выбрать-образец-мышью-но-заранее-задать-землю--прямой-скрипт"></a>
#### 4. Выбрать образец мышью, но заранее задать землю — прямой скрипт

**Параметры и ход выполнения:**

- delay=350 мс, quantity=0 — все подходящие items. type=0 берёт тип из будущего ручного переноса.
- destination=0 означает землю, поэтому указана полная тройка x,y,z. GetX/GetY/GetZ здесь возвращают текущую позицию персонажа.
- После вызова возьмите и сбросьте мышью образец. Команда отправит его и остальные подходящие items на указанные координаты, даже если мышь была над контейнером. Сервер проверяет доступность земли.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="uo-massmove-5-перенести-до-десяти-предметов-известного-типа-в-рюкзак--функция-сценария"></a>
#### 5. Перенести до десяти предметов известного типа в рюкзак — функция сценария

**Параметры и ход выполнения:**

- delay=500 — полсекунды; quantity=10 — десять отдельных предметов/стеков за всю операцию.
- type=0x0F7A — графический тип предмета. Укажите свой тип; серийный номер вида 0x40001234 здесь недопустим.
- destination=backpack — рюкзак персонажа. Координаты не переданы, поэтому внутри него используются x=-1, y=-1, z=0.
- Первым ручным переносом подходящего предмета выбирается источник. Если источник — уже рюкзак, выберите другую исходную сумку для полезного переноса.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="uo-massmove-6-выбрать-место-внутри-сундука-по-уже-лежащему-предмету--класс-сценария"></a>
#### 6. Выбрать место внутри сундука по уже лежащему предмету — класс сценария

**Параметры и ход выполнения:**

- Сначала вручную положите предмет в нужное место сундука. Первый AddObject выбирает сам сундук и сохраняет его ID в chest. Второй выбирает предмет внутри него и сохраняет ID в position_sample.
- GetX/GetY для предмета внутри контейнера возвращают его координаты внутри этого контейнера. Они не зависят от того, где на экране расположено окно сундука.
- delay=350 мс, quantity=50 целых items, type=0 определяется будущим ручным переносом из источника, destination=chest.
- x и y задают выбранное место внутри сундука, последний z=0. Предмет position_sample служит только для чтения координат; источник и переносимый тип определяются последующим ручным переносом.
- Для рюкзака замените chest на backpack или self. Для земли используйте ground и координаты карты, например UO.GetX(), UO.GetY(), UO.GetZ() без аргументов для текущей позиции персонажа.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="uo-massmove-7-из-сундука-на-землю-выбрать-место-мышью--прямой-скрипт"></a>
#### 7. Из сундука на землю: выбрать место мышью — прямой скрипт

**Параметры и ход выполнения:**

- delay=350 — не менее 350 мс между последующими запросами. quantity=50 — до 50 отдельных items/целых стопок, включая образец; это не 50 единиц из одного стека.
- После Activate MassMove возьмите предмет в открытом сундуке и положите мышью на землю. Его тип и исходный сундук определяются по образцу; мировые X/Y/Z назначения запоминаются по месту этого сброса.
- Остальные загруженные предметы того же типа из этого сундука направляются на ту же точку земли. Содержимое вложенных сумок и другие типы не затрагиваются. Для всех подходящих items вместо 50 укажите 0.
- У MassMove нет возвращаемого значения. Процедура завершается после включения режима, очередь продолжает работать в клиенте. Итоговое сообщение считает отправленные запросы, а не подтверждения сервера. Для отмены оставшейся очереди вызовите UO.MassMove().

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-massmove-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-massmove-uomassmove--uomassmove"></a>
#### `UO.MassMove()` — `UO.MassMove()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay--uomassmoveany"></a>
#### `UO.MassMove(delay)` — `UO.MassMove(Any)`

**Параметры:** `delay` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity--uomassmoveanyany"></a>
#### `UO.MassMove(delay, quantity)` — `UO.MassMove(Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type--uomassmoveanyanyany"></a>
#### `UO.MassMove(delay, quantity, type)` — `UO.MassMove(Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type-destination--uomassmoveanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination)` — `UO.MassMove(Any,Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type-destination-x-y-z--uomassmoveanyanyanyanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination, x, y, z)` — `UO.MassMove(Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
