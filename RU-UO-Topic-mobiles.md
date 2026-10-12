[Українська](UO-Topic-mobiles) · [Русский](RU-UO-Topic-mobiles) · [English](EN-UO-Topic-mobiles) · [Deutsch](DE-UO-Topic-mobiles) · [Français](FR-UO-Topic-mobiles) · [Italiano](IT-UO-Topic-mobiles) · [Español](ES-UO-Topic-mobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles) · [日本語](JA-UO-Topic-mobiles) · [한국어](KO-UO-Topic-mobiles)

# Персонажи и существа

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Персонажи, NPC, монстры и питомцы, уже известные клиенту. Serial определяет конкретное существо, body/type — его графику; это разные значения.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Players | [UO.GetMobiles](RU-UO-Topic-mobiles#uo-getmobiles) · [UO.FindMobile](RU-UO-Topic-search-Part-2#uo-findmobile) |
| NPC | [UO.IsNpc](RU-UO-Topic-mobiles#uo-isnpc) · [UO.FindMobile](RU-UO-Topic-search-Part-2#uo-findmobile) |
| Monsters | [UO.FindType](RU-UO-Topic-search-Part-2#uo-findtype) · [UO.FindMobile](RU-UO-Topic-search-Part-2#uo-findmobile) |
| Pets | [UO.GetPetsCurrent](RU-UO-Topic-mobiles#uo-getpetscurrent) · [UO.GetPetsMax](RU-UO-Topic-mobiles#uo-getpetsmax) |
| Followers | [UO.GetFollowers](RU-UO-Topic-mobiles#uo-getfollowers) · [UO.GetFollowersMax](RU-UO-Topic-mobiles#uo-getfollowersmax) |
| Name / Serial / Body | [UO.GetName](RU-UO-Topic-items#uo-getname) · [UO.GetSerial](RU-UO-Topic-items#uo-getserial) · [UO.GetType](RU-UO-Topic-items#uo-gettype) |
| Координаты | [UO.GetX](RU-UO-Topic-world-geometry#uo-getx) · [UO.GetY](RU-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](RU-UO-Topic-world-geometry-Part-2#uo-getz) |
| Distance | [UO.GetDistance](RU-UO-Topic-world-geometry#uo-getdistance) |
| Notoriety | [UO.Notoriety](RU-UO-Topic-mobiles#uo-notoriety) |
| Status | [UO.GetStatus](RU-UO-Topic-character-Part-3#uo-getstatus) · [UO.Alive](RU-UO-Topic-character#uo-alive) · [UO.Dead](RU-UO-Topic-character#uo-dead) · [UO.Hidden](RU-UO-Topic-character-Part-3#uo-hidden) · [UO.Poisoned](RU-UO-Topic-character-Part-4#uo-poisoned) · [UO.Paralyzed](RU-UO-Topic-character-Part-4#uo-paralyzed) |
| Rename | [UO.Rename](RU-UO-Topic-mobiles#uo-rename) |

<a id="все-команды-темы"></a>
## Все команды темы

### Игроки / NPC / Монстры

[UO.GetMobile](RU-UO-Topic-mobiles#uo-getmobile) · [UO.GetMobiles](RU-UO-Topic-mobiles#uo-getmobiles) · [UO.IsNpc](RU-UO-Topic-mobiles#uo-isnpc)

### Домашние животные / Followers

[UO.Followers](RU-UO-Topic-mobiles#uo-followers) · [UO.GetFollowers](RU-UO-Topic-mobiles#uo-getfollowers) · [UO.FollowersMax](RU-UO-Topic-mobiles#uo-followersmax) · [UO.GetFollowersMax](RU-UO-Topic-mobiles#uo-getfollowersmax) · [UO.PetsCurrent](RU-UO-Topic-mobiles#uo-petscurrent) · [UO.GetPetsCurrent](RU-UO-Topic-mobiles#uo-getpetscurrent) · [UO.PetsMax](RU-UO-Topic-mobiles#uo-petsmax) · [UO.GetPetsMax](RU-UO-Topic-mobiles#uo-getpetsmax)

### Notoriety

[UO.Notoriety](RU-UO-Topic-mobiles#uo-notoriety) · [UO.GetNotoriety](RU-UO-Topic-mobiles#uo-getnotoriety)

### Rename

[UO.CanChangeName](RU-UO-Topic-mobiles#uo-canchangename) · [UO.MobileCanBeRenamed](RU-UO-Topic-mobiles#uo-mobilecanberenamed) · [UO.Rename](RU-UO-Topic-mobiles#uo-rename) · [UO.RenameMobile](RU-UO-Topic-mobiles#uo-renamemobile)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetMobiles

[Параметры, результат и все сценарии](RU-UO-Topic-mobiles#uo-getmobiles)

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetNotoriety

[Параметры, результат и все сценарии](RU-UO-Topic-mobiles#uo-getnotoriety)

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

## Полное описание команд

---

<a name="uo-canchangename"></a>
## UO.CanChangeName

[Українська](UO-Topic-mobiles#uo-canchangename) · [Русский](RU-UO-Topic-mobiles#uo-canchangename) · [English](EN-UO-Topic-mobiles#uo-canchangename) · [Deutsch](DE-UO-Topic-mobiles#uo-canchangename) · [Français](FR-UO-Topic-mobiles#uo-canchangename) · [Italiano](IT-UO-Topic-mobiles#uo-canchangename) · [Español](ES-UO-Topic-mobiles#uo-canchangename) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-canchangename) · [日本語](JA-UO-Topic-mobiles#uo-canchangename) · [한국어](KO-UO-Topic-mobiles#uo-canchangename)

<a name="uo-canchangename-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.CanChangeName(object? id);
```

Проверяет известный клиенту признак возможности переименовать mobile.

<a name="uo-canchangename-параметры"></a>
### Параметры

- `id` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.

<a name="uo-canchangename-возвращает"></a>
### Возвращает

int 1 — загруженный mobile имеет признак IsRenamable. int 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Это последнее серверное разрешение, например для питомца. Команда не переименовывает объект и не гарантирует, что последующий запрос будет принят сервером.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-canchangename-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Это последнее серверное разрешение, например для питомца. Команда не переименовывает объект и не гарантирует, что последующий запрос будет принят сервером.

<a name="uo-canchangename-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-canchangename-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="uo-canchangename-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент self явно выбирает своего персонажа. state — только 1/0.
- Это последнее серверное разрешение, например для питомца. Команда не переименовывает объект и не гарантирует, что последующий запрос будет принят сервером.

```csharp
var state = UO.CanChangeName("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canchangename-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю IsRenamable. Данные обновляются только после получения соответствующего состояния клиентом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.CanChangeName(target);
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

<a name="uo-canchangename-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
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
            var before = UO.CanChangeName(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.CanChangeName(target);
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
<a name="uo-canchangename-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-canchangename-uocanchangenameid--uocanchangenameany"></a>
#### `UO.CanChangeName(id)` — `UO.CanChangeName(Any)`

**Параметры:** `id` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CanChangeName`](RU-Runtime-Helpers-E#helper-ef0b888b7853bffc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](RU-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-followers"></a>
## UO.Followers

[Українська](UO-Topic-mobiles#uo-followers) · [Русский](RU-UO-Topic-mobiles#uo-followers) · [English](EN-UO-Topic-mobiles#uo-followers) · [Deutsch](DE-UO-Topic-mobiles#uo-followers) · [Français](FR-UO-Topic-mobiles#uo-followers) · [Italiano](IT-UO-Topic-mobiles#uo-followers) · [Español](ES-UO-Topic-mobiles#uo-followers) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-followers) · [日本語](JA-UO-Topic-mobiles#uo-followers) · [한국어](KO-UO-Topic-mobiles#uo-followers)

<a name="uo-followers-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Followers();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: занятые слоты управления питомцами.

<a name="uo-followers-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-followers-возвращает"></a>
### Возвращает

int — занятые слоты управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-followers-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.Followers, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsCurrent/Followers сообщает занятые слоты управления из своего статуса type >= 3. Один питомец может занимать несколько слотов; правила для призванных и приручённых существ задаёт сервер. Это не число видимых mobile, не список ID питомцев и не число животных рядом.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-followers-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-followers-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Followers();
UO.Print("Followers: " + Convert.ToString(result));
```

<a name="uo-followers-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
#### 1. Посчитать доступные слоты перед выходом — прямой скрипт

**Параметры и ход выполнения:**

- current — занято, maximum — предел, freeSlots — разница. При неизвестном/нулевом пределе или противоречивых данных пример прекращается, не утверждая, что место свободно. Команда только читает последний статус, не запрашивает новое обновление.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followers-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
#### 2. Проверить вместимость перед Animal Taming — функция сценария

**Параметры и ход выполнения:**

- Сначала выберите нужное животное, чтобы его ID был в lasttarget. requiredSlots=2 — настройка примера, замените её реальной стоимостью этого существа на вашем сервере. При нехватке места не ставится target и не вызывается навык. Иначе очередь цели готовится ДО единственного аргумента UseSkill("Animal Taming"). Начало попытки не гарантирует успеха: важны навык, дальность, приручаемость и ответ сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followers-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
#### 3. Переиспользовать проверку для существ разной стоимости — класс сценария

**Параметры и ход выполнения:**

- CanAddFollower — полностью объявленный пользовательский помощник, не новая UO-команда. Он возвращает 1/true при достаточном кэшированном лимите, иначе 0/false. Параметр extraSlots — стоимость ДОБАВЛЯЕМОГО существа, не его type/ID. 2 — пример; функция не приручает и не призывает. Проверку следует повторить непосредственно перед действием.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Followers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-followers-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-followers-uofollowers--uofollowers"></a>
#### `UO.Followers()` — `UO.Followers()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Followers]`](RU-Runtime-Helpers-F#helper-f2cd726d2294c454).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](RU-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-followersmax"></a>
## UO.FollowersMax

[Українська](UO-Topic-mobiles#uo-followersmax) · [Русский](RU-UO-Topic-mobiles#uo-followersmax) · [English](EN-UO-Topic-mobiles#uo-followersmax) · [Deutsch](DE-UO-Topic-mobiles#uo-followersmax) · [Français](FR-UO-Topic-mobiles#uo-followersmax) · [Italiano](IT-UO-Topic-mobiles#uo-followersmax) · [Español](ES-UO-Topic-mobiles#uo-followersmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-followersmax) · [日本語](JA-UO-Topic-mobiles#uo-followersmax) · [한국어](KO-UO-Topic-mobiles#uo-followersmax)

<a name="uo-followersmax-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.FollowersMax();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: максимум слотов управления питомцами.

<a name="uo-followersmax-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-followersmax-возвращает"></a>
### Возвращает

int — максимум слотов управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-followersmax-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.FollowersMax, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsMax/FollowersMax сообщает общий разрешённый сервером предел слотов из статуса type >= 3, а не свободные слоты. Занятых слотов может быть больше предела. Свободную ёмкость считайте как maximum - current, заменяя отрицательный результат на 0. Команда ничего не отпускает, не приручает и не призывает.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-followersmax-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-followersmax-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.FollowersMax();
UO.Print("FollowersMax: " + Convert.ToString(result));
```

<a name="uo-followersmax-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
#### 1. Посчитать доступные слоты перед выходом — прямой скрипт

**Параметры и ход выполнения:**

- current — занято, maximum — предел, freeSlots — разница. При неизвестном/нулевом пределе или противоречивых данных пример прекращается, не утверждая, что место свободно. Команда только читает последний статус, не запрашивает новое обновление.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followersmax-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
#### 2. Проверить вместимость перед Animal Taming — функция сценария

**Параметры и ход выполнения:**

- Сначала выберите нужное животное, чтобы его ID был в lasttarget. requiredSlots=2 — настройка примера, замените её реальной стоимостью этого существа на вашем сервере. При нехватке места не ставится target и не вызывается навык. Иначе очередь цели готовится ДО единственного аргумента UseSkill("Animal Taming"). Начало попытки не гарантирует успеха: важны навык, дальность, приручаемость и ответ сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-followersmax-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
#### 3. Переиспользовать проверку для существ разной стоимости — класс сценария

**Параметры и ход выполнения:**

- CanAddFollower — полностью объявленный пользовательский помощник, не новая UO-команда. Он возвращает 1/true при достаточном кэшированном лимите, иначе 0/false. Параметр extraSlots — стоимость ДОБАВЛЯЕМОГО существа, не его type/ID. 2 — пример; функция не приручает и не призывает. Проверку следует повторить непосредственно перед действием.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.FollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-followersmax-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-followersmax-uofollowersmax--uofollowersmax"></a>
#### `UO.FollowersMax()` — `UO.FollowersMax()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`](RU-Runtime-Helpers-0#helper-0105e30390d979e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](RU-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfollowers"></a>
## UO.GetFollowers

[Українська](UO-Topic-mobiles#uo-getfollowers) · [Русский](RU-UO-Topic-mobiles#uo-getfollowers) · [English](EN-UO-Topic-mobiles#uo-getfollowers) · [Deutsch](DE-UO-Topic-mobiles#uo-getfollowers) · [Français](FR-UO-Topic-mobiles#uo-getfollowers) · [Italiano](IT-UO-Topic-mobiles#uo-getfollowers) · [Español](ES-UO-Topic-mobiles#uo-getfollowers) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getfollowers) · [日本語](JA-UO-Topic-mobiles#uo-getfollowers) · [한국어](KO-UO-Topic-mobiles#uo-getfollowers)

<a name="uo-getfollowers-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetFollowers();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: занятые слоты управления питомцами.

<a name="uo-getfollowers-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getfollowers-возвращает"></a>
### Возвращает

int — занятые слоты управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-getfollowers-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.Followers, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsCurrent/Followers сообщает занятые слоты управления из своего статуса type >= 3. Один питомец может занимать несколько слотов; правила для призванных и приручённых существ задаёт сервер. Это не число видимых mobile, не список ID питомцев и не число животных рядом.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-getfollowers-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getfollowers-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFollowers();
UO.Print("GetFollowers: " + Convert.ToString(result));
```

<a name="uo-getfollowers-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
#### 1. Посчитать доступные слоты перед выходом — прямой скрипт

**Параметры и ход выполнения:**

- current — занято, maximum — предел, freeSlots — разница. При неизвестном/нулевом пределе или противоречивых данных пример прекращается, не утверждая, что место свободно. Команда только читает последний статус, не запрашивает новое обновление.

```csharp
var current = UO.GetFollowers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowers-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
#### 2. Проверить вместимость перед Animal Taming — функция сценария

**Параметры и ход выполнения:**

- Сначала выберите нужное животное, чтобы его ID был в lasttarget. requiredSlots=2 — настройка примера, замените её реальной стоимостью этого существа на вашем сервере. При нехватке места не ставится target и не вызывается навык. Иначе очередь цели готовится ДО единственного аргумента UseSkill("Animal Taming"). Начало попытки не гарантирует успеха: важны навык, дальность, приручаемость и ответ сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.GetFollowers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowers-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
#### 3. Переиспользовать проверку для существ разной стоимости — класс сценария

**Параметры и ход выполнения:**

- CanAddFollower — полностью объявленный пользовательский помощник, не новая UO-команда. Он возвращает 1/true при достаточном кэшированном лимите, иначе 0/false. Параметр extraSlots — стоимость ДОБАВЛЯЕМОГО существа, не его type/ID. 2 — пример; функция не приручает и не призывает. Проверку следует повторить непосредственно перед действием.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetFollowers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfollowers-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getfollowers-uogetfollowers--uogetfollowers"></a>
#### `UO.GetFollowers()` — `UO.GetFollowers()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowers]`](RU-Runtime-Helpers-8#helper-80b49df5e3c4b298).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](RU-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getfollowersmax"></a>
## UO.GetFollowersMax

[Українська](UO-Topic-mobiles#uo-getfollowersmax) · [Русский](RU-UO-Topic-mobiles#uo-getfollowersmax) · [English](EN-UO-Topic-mobiles#uo-getfollowersmax) · [Deutsch](DE-UO-Topic-mobiles#uo-getfollowersmax) · [Français](FR-UO-Topic-mobiles#uo-getfollowersmax) · [Italiano](IT-UO-Topic-mobiles#uo-getfollowersmax) · [Español](ES-UO-Topic-mobiles#uo-getfollowersmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getfollowersmax) · [日本語](JA-UO-Topic-mobiles#uo-getfollowersmax) · [한국어](KO-UO-Topic-mobiles#uo-getfollowersmax)

<a name="uo-getfollowersmax-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetFollowersMax();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: максимум слотов управления питомцами.

<a name="uo-getfollowersmax-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getfollowersmax-возвращает"></a>
### Возвращает

int — максимум слотов управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-getfollowersmax-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.FollowersMax, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsMax/FollowersMax сообщает общий разрешённый сервером предел слотов из статуса type >= 3, а не свободные слоты. Занятых слотов может быть больше предела. Свободную ёмкость считайте как maximum - current, заменяя отрицательный результат на 0. Команда ничего не отпускает, не приручает и не призывает.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-getfollowersmax-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getfollowersmax-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFollowersMax();
UO.Print("GetFollowersMax: " + Convert.ToString(result));
```

<a name="uo-getfollowersmax-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
#### 1. Посчитать доступные слоты перед выходом — прямой скрипт

**Параметры и ход выполнения:**

- current — занято, maximum — предел, freeSlots — разница. При неизвестном/нулевом пределе или противоречивых данных пример прекращается, не утверждая, что место свободно. Команда только читает последний статус, не запрашивает новое обновление.

```csharp
var current = UO.Followers();
var maximum = UO.GetFollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowersmax-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
#### 2. Проверить вместимость перед Animal Taming — функция сценария

**Параметры и ход выполнения:**

- Сначала выберите нужное животное, чтобы его ID был в lasttarget. requiredSlots=2 — настройка примера, замените её реальной стоимостью этого существа на вашем сервере. При нехватке места не ставится target и не вызывается навык. Иначе очередь цели готовится ДО единственного аргумента UseSkill("Animal Taming"). Начало попытки не гарантирует успеха: важны навык, дальность, приручаемость и ответ сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetFollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfollowersmax-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
#### 3. Переиспользовать проверку для существ разной стоимости — класс сценария

**Параметры и ход выполнения:**

- CanAddFollower — полностью объявленный пользовательский помощник, не новая UO-команда. Он возвращает 1/true при достаточном кэшированном лимите, иначе 0/false. Параметр extraSlots — стоимость ДОБАВЛЯЕМОГО существа, не его type/ID. 2 — пример; функция не приручает и не призывает. Проверку следует повторить непосредственно перед действием.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetFollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getfollowersmax-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getfollowersmax-uogetfollowersmax--uogetfollowersmax"></a>
#### `UO.GetFollowersMax()` — `UO.GetFollowersMax()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowersMax]`](RU-Runtime-Helpers-6#helper-65f249dc3519389d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](RU-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmobile"></a>
## UO.GetMobile

[Українська](UO-Topic-mobiles#uo-getmobile) · [Русский](RU-UO-Topic-mobiles#uo-getmobile) · [English](EN-UO-Topic-mobiles#uo-getmobile) · [Deutsch](DE-UO-Topic-mobiles#uo-getmobile) · [Français](FR-UO-Topic-mobiles#uo-getmobile) · [Italiano](IT-UO-Topic-mobiles#uo-getmobile) · [Español](ES-UO-Topic-mobiles#uo-getmobile) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getmobile) · [日本語](JA-UO-Topic-mobiles#uo-getmobile) · [한국어](KO-UO-Topic-mobiles#uo-getmobile)

<a name="uo-getmobile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetMobile(object? id);
```

Собирает компактную запись свойств по одному ID.

<a name="uo-getmobile-параметры"></a>
### Параметры

- `id` — Serial/ID конкретного объекта: int, десятичная/hex-строка или установленный алиас self, backpack, lasttarget, lastobject либо имя AddObject. Это не graphic/type.

<a name="uo-getmobile-возвращает"></a>
### Возвращает

Array из 9 полей: [0] int serial, [1] string имя, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notoriety, [8] int направление 0..7. Для неизвестного ID массив тоже имеет 9 полей: переданный ID сохраняется, имя пустое, недоступные числовые свойства равны 0. Это не полный Pascal record TMobile.

<a name="uo-getmobile-поведение"></a>
### Поведение

- Читаются данные, уже загруженные клиентом. Команда не открывает контейнер, не перемещает предметы и не загружает объекты со всего сервера.
- Array — массив с индексами от 0. Сохраняйте его в var, проверяйте ArrayLength перед доступом. Элементы могут исчезнуть из мира после создания снимка: перед действием проверяйте Exists(serial).
- Наличие девяти полей не подтверждает существование персонажа; используйте Exists. Команда сама не проверяет, что ID принадлежит именно Mobile. Для предмета могут вернуться его имя/координаты и нулевые свойства персонажа.
- HP/MaxHP другого персонажа зависят от присланной сервером шкалы. Z — высота, не слой экипировки.

<a name="uo-getmobile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getmobile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetMobile("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmobile-1-прочитать-имя-и-здоровье-своего-персонажа--прямой-скрипт"></a>
#### 1. Прочитать имя и здоровье своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- ID=self. [1] — имя, [5]/[6] — текущие и максимальные HP, а не Mana.
- Массив имеет фиксированные девять полей. Пустое имя и 0/0 возможны до входа в мир.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

<a name="uo-getmobile-2-прочитать-координаты-выбранного-персонажа--функция-сценария"></a>
#### 2. Прочитать координаты выбранного персонажа — функция сценария

**Параметры и ход выполнения:**

- lasttarget должен указывать на персонажа. [2]/[3]/[4] — X/Y/Z мира.
- Сначала проверяется наличие объекта. Если target — предмет в сумке, координаты относятся к его гампу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobile-3-проверить-состояние-выбранного-mobile--класс-сценария"></a>
#### 3. Проверить состояние выбранного Mobile — класс сценария

**Параметры и ход выполнения:**

- [7] — значение notoriety, [8] — направление 0..7. Ни одно поле не является type.
- Команда читает известные данные, не направляет персонажа и не переключает боевой режим.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmobile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getmobile-uogetmobileid--uogetmobileany"></a>
#### `UO.GetMobile(id)` — `UO.GetMobile(Any)`

**Параметры:** `id` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-af1b3c5f8d25a804).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](RU-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](RU-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](RU-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](RU-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](RU-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](RU-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmobile":

                {

                    int id = Arg(0);

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),

                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),

                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))

                    });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmobiles"></a>
## UO.GetMobiles

[Українська](UO-Topic-mobiles#uo-getmobiles) · [Русский](RU-UO-Topic-mobiles#uo-getmobiles) · [English](EN-UO-Topic-mobiles#uo-getmobiles) · [Deutsch](DE-UO-Topic-mobiles#uo-getmobiles) · [Français](FR-UO-Topic-mobiles#uo-getmobiles) · [Italiano](IT-UO-Topic-mobiles#uo-getmobiles) · [Español](ES-UO-Topic-mobiles#uo-getmobiles) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getmobiles) · [日本語](JA-UO-Topic-mobiles#uo-getmobiles) · [한국어](KO-UO-Topic-mobiles#uo-getmobiles)

<a name="uo-getmobiles-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetMobiles();
dynamic UO.GetMobiles(object? distance);
dynamic UO.GetMobiles(object? distance, object? notoriety);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf, object? aliveOnly);
dynamic UO.GetMobiles(object? distance, object? notoriety, object? body, object? maxZ, object? nearest, object? includeSelf, object? aliveOnly, object? visibleOnly);
```

Получает массив ID подходящих загруженных персонажей/NPC. Нужен, когда скрипту надо проверить несколько целей, выбрать свою, посчитать окружение или добавить собственное условие перед действием.

<a name="uo-getmobiles-параметры"></a>
### Параметры

- `distance` — Горизонтальный радиус в клетках включительно: 5 допускает расстояние 0..5. Расстояние — max(abs(dx),abs(dy)), поэтому соседняя диагональ тоже 1. По умолчанию или при отрицательном числе берётся UO.FindDistance(), а не безлимитный поиск. 0 оставляет ту же клетку X/Y. Не длина маршрута; препятствия и этажи этим параметром не проверяются.
- `notoriety` — Статус отношения к персонажу, полученный от сервера: 0 — неизвестный, 1 — Innocent, 2 — Ally, 3 — Gray, 4 — Criminal, 5 — Enemy, 6 — Murderer, 7 — Invulnerable. Число означает один статус; "5|6" или массив чисел — любой из перечисленных. Это не цвет одежды и не класс. Отрицательное число (обычно -1), 0xFFFF, "any", пустая строка или пустой массив отдельно отключают этот фильтр. Некорректная строка без допустимых чисел не находит никого. Порядок статусов приоритет не задаёт. Фильтр 5 выбирает Enemy, а не автоматически любого NPC/монстра; реальные значения зависят от сервера.
- `body` — Graphic тела персонажа/NPC, не ID конкретного персонажа и не type надетой брони. Число, hex-строка, строка "0x0190|0x0191" или массив чисел. 0x0190 (400) — мужчина-человек; 0x0191 (401) — женщина-человек. Маска объединяет оба тела. Список не включает автоматически другие расы, призраков или превращения; таблица стандартных графических типов тела. Отрицательное число (-1 по умолчанию), 0xFFFF, "any", пустая строка или пустой массив отдельно — любое тело. Неизвестный текст без допустимого числа даёт пустой результат.
- `maxZ` — Максимум abs(Z цели - Z своего персонажа) включительно, в единицах Z мира. Это не число этажей и не клетки X/Y. maxZ=4 при Z игрока 10 допускает Z цели 6..14; 0 требует ровно одинаковую высоту. По умолчанию/при отрицательном числе берётся UO.FindVertical(). На лестнице равная Z может исключить нужную цель. Даже малая разность Z не доказывает доступность этажа.
- `nearest` — true/1 сортирует массив от ближнего к дальнему, затем по serial при равенстве. false/0 по умолчанию сохраняет порядок клиента. Это не дополнительный радиус и не выбор одного объекта.
- `includeSelf` — true/1 позволяет включить self, если все остальные фильтры и Ignore это допускают. false/0 по умолчанию исключает self. Включение не гарантирует наличие self в результате.
- `aliveOnly` — true/1 исключает mobiles с IsDead != 0; false/0 по умолчанию не добавляет это условие. Не сравнение HP с нулём, не поиск трупов-предметов и не гарантия, что цель останется живой после вызова.
- `visibleOnly` — true/1 требует IsVisible=1 по текущему состоянию ClassicUO; false/0 по умолчанию не добавляет условие. Это видимость загруженного объекта клиенту, а не проверка стен/линии обзора. Для геометрической проверки есть отдельная UO.CheckLOS с координатами; сервер всё равно может отклонить действие.

<a name="uo-getmobiles-возвращает"></a>
### Возвращает

Array<int> — serial mobiles. Пустой массив означает отсутствие совпадений; проверяйте ArrayLength перед targets[0]. Не body/type, не суммарные HP, не 1/0. Форма без аргументов всё равно применяет FindDistance/FindVertical/Ignore и исключает self.

<a name="uo-getmobiles-поведение"></a>
### Поведение

- Поиск локальный: только уже загруженные mobiles. Учитывается Ignore; self исключён, кроме явного includeSelf=true в поддерживающих его командах. Контейнеры и предметы не являются mobiles.
- Условия применяются вместе (AND). Допустимые альтернативы внутри body/notoriety объединены через OR. Поиск не меняет FindItem, FindCount и GetFoundItems.
- В body/notoriety маска с допустимыми числами использует именно их: "any|5" всё равно ограничивает значением 5. Пустые/неверные элементы рядом с допустимыми числами игнорируются. Для отсутствия ограничения передайте -1 отдельно. Не переносите это правило на classMask: неизвестное имя класса отклоняет весь список.
- Команды не открывают область мира, не бегут к цели и не проверяют проходимость маршрута. Между выбором и обработкой сервером состояние мира может измениться.
- Передача true и 1 равнозначна для флагов, false и 0 также. Другие ненулевые числа тоже преобразуются в true, но 8/9 не являются отдельными режимами; используйте понятные true/false.
- Поддерживаются 0..8 позиционных аргументов. classMask и color в этой команде отсутствуют; не переносите сюда порядок аргументов AttackNearest.
- Массив — снимок ID. Цель может исчезнуть позднее; повторно проверьте Exists, если между поиском и действием было ожидание. Ничего не атакует самостоятельно.

<a name="uo-getmobiles-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getmobiles-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetMobiles(5, 2, -1, 8, true, false, true, true);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmobiles-1-выбрать-ближайшего-союзника-и-включить-следование--прямой-скрипт"></a>
#### 1. Выбрать ближайшего союзника и включить следование — прямой скрипт

**Параметры и ход выполнения:**

- nearestFirst=true делает allies[0] ближайшим союзником. Follow включает фоновую ходьбу; останавливается UO.Follow(0). Название/класс союзника не определяются этой командой.

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobiles-2-посчитать-опасные-цели-и-выбрать-действие-по-их-числу--функция-сценария"></a>
#### 2. Посчитать опасные цели и выбрать действие по их числу — функция сценария

**Параметры и ход выполнения:**

- Здесь nearest=false уместен: важен счётчик. ArrayLength — число mobiles, не количество предметов в стопке. Alarm печатает уведомление в журнал.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true);
    var count = ArrayLength(enemies);
    if (Truth(count == 1))
    {
        UO.Attack(enemies[0]);
    }
    else if (Truth(count > 1))
    {
        UO.Alarm();
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmobiles-3-список-на-той-же-клетке-и-высоте-с-включением-себя--класс-сценария"></a>
#### 3. Список на той же клетке и высоте с включением себя — класс сценария

**Параметры и ход выполнения:**

- distance=0 — одинаковые X/Y, maxZ=0 — одинаковый Z. body ограничен двумя graphic. includeSelf=true разрешает self, но он по-прежнему должен подходить по body и aliveOnly. Пример сообщает о других персонажах на той же клетке.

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
        var sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false);
        var i = 0;
        var others = 0;
        while (Truth(i < ArrayLength(sameCell)))
        {
            if (Truth(sameCell[i] != UO.GetSerial("self")))
            {
                others += 1;
            }

            i += 1;
        }

        if (Truth(others > 0))
        {
            UO.Alarm();
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmobiles-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getmobiles-uogetmobiles--uogetmobiles"></a>
#### `UO.GetMobiles()` — `UO.GetMobiles()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance--uogetmobilesany"></a>
#### `UO.GetMobiles(distance)` — `UO.GetMobiles(Any)`

**Параметры:** `distance` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety--uogetmobilesanyany"></a>
#### `UO.GetMobiles(distance, notoriety)` — `UO.GetMobiles(Any,Any)`

**Параметры:** `distance` (Any), `notoriety` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body--uogetmobilesanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body)` — `UO.GetMobiles(Any,Any,Any)`

**Параметры:** `distance` (Any), `notoriety` (Any), `body` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz--uogetmobilesanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ)` — `UO.GetMobiles(Any,Any,Any,Any)`

**Параметры:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest--uogetmobilesanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest)` — `UO.GetMobiles(Any,Any,Any,Any,Any)`

**Параметры:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself--uogetmobilesanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any)`

**Параметры:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself-aliveonly--uogetmobilesanyanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf, aliveOnly)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a name="uo-getmobiles-uogetmobilesdistance-notoriety-body-maxz-nearest-includeself-aliveonly-visibleonly--uogetmobilesanyanyanyanyanyanyanyany"></a>
#### `UO.GetMobiles(distance, notoriety, body, maxZ, nearest, includeSelf, aliveOnly, visibleOnly)` — `UO.GetMobiles(Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `distance` (Any), `notoriety` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`](RU-Runtime-Helpers-2#helper-28fa8b3532f8368e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](RU-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getnotoriety"></a>
## UO.GetNotoriety

[Українська](UO-Topic-mobiles#uo-getnotoriety) · [Русский](RU-UO-Topic-mobiles#uo-getnotoriety) · [English](EN-UO-Topic-mobiles#uo-getnotoriety) · [Deutsch](DE-UO-Topic-mobiles#uo-getnotoriety) · [Français](FR-UO-Topic-mobiles#uo-getnotoriety) · [Italiano](IT-UO-Topic-mobiles#uo-getnotoriety) · [Español](ES-UO-Topic-mobiles#uo-getnotoriety) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getnotoriety) · [日本語](JA-UO-Topic-mobiles#uo-getnotoriety) · [한국어](KO-UO-Topic-mobiles#uo-getnotoriety)

<a name="uo-getnotoriety-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetNotoriety();
int UO.GetNotoriety(object? id);
```

Читает репутацию персонажа из модели клиента.

<a name="uo-getnotoriety-параметры"></a>
### Параметры

- `id` — Необязательный объект только в указанных однопараметрических формах: serial числом/hex-строкой, "self", "lasttarget" или имя AddObject. Это не graphic/type. Без аргумента читается собственный персонаж. Перед чтением другого объекта проверяйте UO.Exists; неизвестное имя не открывает прицел.

<a name="uo-getnotoriety-возвращает"></a>
### Возвращает

int — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Это код состояния, а не hue, karma или fame. Неизвестный mobile даёт 0.

<a name="uo-getnotoriety-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getnotoriety-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getnotoriety-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(result));
```

<a name="uo-getnotoriety-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Репутацию персонажа сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

<a name="uo-getnotoriety-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Репутацию персонажа используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetNotoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getnotoriety-3-прочитать-свойство-выбранного-объекта--класс-сценария"></a>
#### 3. Прочитать свойство выбранного объекта — класс сценария

**Параметры и ход выполнения:**

- Единственный аргумент выбирает объект lasttarget; его serial должен быть известен клиенту. Graphic/type сюда не передаётся.
- Данные другого объекта могут быть неизвестны даже при положительном Exists. Для координат предмета в сумке получается позиция контейнера, а не точка мира.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetNotoriety("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getnotoriety-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getnotoriety-uogetnotoriety--uogetnotoriety"></a>
#### `UO.GetNotoriety()` — `UO.GetNotoriety()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`](RU-Runtime-Helpers-4#helper-417c2f66cdb83cef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](RU-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietyany"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Any)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e3a4bb53caaf97e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](RU-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietyinteger"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Integer)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](RU-Runtime-Helpers-2#helper-233922806957f2b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](RU-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

<a name="uo-getnotoriety-uogetnotorietyid--uogetnotorietystring"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(String)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](RU-Runtime-Helpers-3#helper-3d1ad995edb94a90).
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](RU-Runtime-Helpers-2#helper-233922806957f2b4): `GetNotoriety(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpetscurrent"></a>
## UO.GetPetsCurrent

[Українська](UO-Topic-mobiles#uo-getpetscurrent) · [Русский](RU-UO-Topic-mobiles#uo-getpetscurrent) · [English](EN-UO-Topic-mobiles#uo-getpetscurrent) · [Deutsch](DE-UO-Topic-mobiles#uo-getpetscurrent) · [Français](FR-UO-Topic-mobiles#uo-getpetscurrent) · [Italiano](IT-UO-Topic-mobiles#uo-getpetscurrent) · [Español](ES-UO-Topic-mobiles#uo-getpetscurrent) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getpetscurrent) · [日本語](JA-UO-Topic-mobiles#uo-getpetscurrent) · [한국어](KO-UO-Topic-mobiles#uo-getpetscurrent)

<a name="uo-getpetscurrent-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetPetsCurrent();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: занятые слоты управления питомцами.

<a name="uo-getpetscurrent-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getpetscurrent-возвращает"></a>
### Возвращает

int — занятые слоты управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-getpetscurrent-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.Followers, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsCurrent/Followers сообщает занятые слоты управления из своего статуса type >= 3. Один питомец может занимать несколько слотов; правила для призванных и приручённых существ задаёт сервер. Это не число видимых mobile, не список ID питомцев и не число животных рядом.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-getpetscurrent-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getpetscurrent-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetPetsCurrent();
UO.Print("GetPetsCurrent: " + Convert.ToString(result));
```

<a name="uo-getpetscurrent-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
#### 1. Посчитать доступные слоты перед выходом — прямой скрипт

**Параметры и ход выполнения:**

- current — занято, maximum — предел, freeSlots — разница. При неизвестном/нулевом пределе или противоречивых данных пример прекращается, не утверждая, что место свободно. Команда только читает последний статус, не запрашивает новое обновление.

```csharp
var current = UO.GetPetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetscurrent-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
#### 2. Проверить вместимость перед Animal Taming — функция сценария

**Параметры и ход выполнения:**

- Сначала выберите нужное животное, чтобы его ID был в lasttarget. requiredSlots=2 — настройка примера, замените её реальной стоимостью этого существа на вашем сервере. При нехватке места не ставится target и не вызывается навык. Иначе очередь цели готовится ДО единственного аргумента UseSkill("Animal Taming"). Начало попытки не гарантирует успеха: важны навык, дальность, приручаемость и ответ сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.GetPetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetscurrent-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
#### 3. Переиспользовать проверку для существ разной стоимости — класс сценария

**Параметры и ход выполнения:**

- CanAddFollower — полностью объявленный пользовательский помощник, не новая UO-команда. Он возвращает 1/true при достаточном кэшированном лимите, иначе 0/false. Параметр extraSlots — стоимость ДОБАВЛЯЕМОГО существа, не его type/ID. 2 — пример; функция не приручает и не призывает. Проверку следует повторить непосредственно перед действием.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetPetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpetscurrent-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getpetscurrent-uogetpetscurrent--uogetpetscurrent"></a>
#### `UO.GetPetsCurrent()` — `UO.GetPetsCurrent()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`](RU-Runtime-Helpers-D#helper-de42215e00170610).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](RU-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getpetsmax"></a>
## UO.GetPetsMax

[Українська](UO-Topic-mobiles#uo-getpetsmax) · [Русский](RU-UO-Topic-mobiles#uo-getpetsmax) · [English](EN-UO-Topic-mobiles#uo-getpetsmax) · [Deutsch](DE-UO-Topic-mobiles#uo-getpetsmax) · [Français](FR-UO-Topic-mobiles#uo-getpetsmax) · [Italiano](IT-UO-Topic-mobiles#uo-getpetsmax) · [Español](ES-UO-Topic-mobiles#uo-getpetsmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-getpetsmax) · [日本語](JA-UO-Topic-mobiles#uo-getpetsmax) · [한국어](KO-UO-Topic-mobiles#uo-getpetsmax)

<a name="uo-getpetsmax-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetPetsMax();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: максимум слотов управления питомцами.

<a name="uo-getpetsmax-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getpetsmax-возвращает"></a>
### Возвращает

int — максимум слотов управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-getpetsmax-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.FollowersMax, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsMax/FollowersMax сообщает общий разрешённый сервером предел слотов из статуса type >= 3, а не свободные слоты. Занятых слотов может быть больше предела. Свободную ёмкость считайте как maximum - current, заменяя отрицательный результат на 0. Команда ничего не отпускает, не приручает и не призывает.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-getpetsmax-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getpetsmax-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetPetsMax();
UO.Print("GetPetsMax: " + Convert.ToString(result));
```

<a name="uo-getpetsmax-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
#### 1. Посчитать доступные слоты перед выходом — прямой скрипт

**Параметры и ход выполнения:**

- current — занято, maximum — предел, freeSlots — разница. При неизвестном/нулевом пределе или противоречивых данных пример прекращается, не утверждая, что место свободно. Команда только читает последний статус, не запрашивает новое обновление.

```csharp
var current = UO.Followers();
var maximum = UO.GetPetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetsmax-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
#### 2. Проверить вместимость перед Animal Taming — функция сценария

**Параметры и ход выполнения:**

- Сначала выберите нужное животное, чтобы его ID был в lasttarget. requiredSlots=2 — настройка примера, замените её реальной стоимостью этого существа на вашем сервере. При нехватке места не ставится target и не вызывается навык. Иначе очередь цели готовится ДО единственного аргумента UseSkill("Animal Taming"). Начало попытки не гарантирует успеха: важны навык, дальность, приручаемость и ответ сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetPetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpetsmax-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
#### 3. Переиспользовать проверку для существ разной стоимости — класс сценария

**Параметры и ход выполнения:**

- CanAddFollower — полностью объявленный пользовательский помощник, не новая UO-команда. Он возвращает 1/true при достаточном кэшированном лимите, иначе 0/false. Параметр extraSlots — стоимость ДОБАВЛЯЕМОГО существа, не его type/ID. 2 — пример; функция не приручает и не призывает. Проверку следует повторить непосредственно перед действием.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetPetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getpetsmax-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getpetsmax-uogetpetsmax--uogetpetsmax"></a>
#### `UO.GetPetsMax()` — `UO.GetPetsMax()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`](RU-Runtime-Helpers-2#helper-285bed8c2820be8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](RU-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isnpc-explicit"></a>
## UO.IsNPC

[Українська](UO-Topic-mobiles#uo-isnpc-explicit) · [Русский](RU-UO-Topic-mobiles#uo-isnpc-explicit) · [English](EN-UO-Topic-mobiles#uo-isnpc-explicit) · [Deutsch](DE-UO-Topic-mobiles#uo-isnpc-explicit) · [Français](FR-UO-Topic-mobiles#uo-isnpc-explicit) · [Italiano](IT-UO-Topic-mobiles#uo-isnpc-explicit) · [Español](ES-UO-Topic-mobiles#uo-isnpc-explicit) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-isnpc-explicit) · [日本語](JA-UO-Topic-mobiles#uo-isnpc-explicit) · [한국어](KO-UO-Topic-mobiles#uo-isnpc-explicit)

<a name="uo-isnpc-explicit-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsNPC(object? objID);
```

Проверяет загруженный mobile по явно переданному serial.

<a name="uo-isnpc-explicit-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Только у IsNpc также зарегистрирована форма без аргументов: используется self.

<a name="uo-isnpc-explicit-возвращает"></a>
### Возвращает

int 1 — загруженный, не удалённый mobile. int 0 — предмет, неизвестный serial или удалённый объект. Название IsNPC не означает «только неигровой персонаж»: собственный персонаж и другие игроки тоже дают 1.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-isnpc-explicit-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Игровой диспетчер обрабатывает IsNpc и IsNPC как варианты одного имени; в исходном коде C# используйте точное написание публичной формы. По этому результату нельзя надёжно отличить игрока от NPC; правила такого различения зависят от сервера.

В C# регистр символов имени значим: UO.IsNPC требует аргумент; форма UO.IsNpc() без аргументов выбирает self. Оба имени проверяют mobile, включая игроков, а не исключительно NPC.

<a name="uo-isnpc-explicit-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-isnpc-explicit-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsNPC(UO.Self());
UO.Print("IsNPC: " + Convert.ToString(result));
```

<a name="uo-isnpc-explicit-1-проверить-serial-собственного-персонажа--прямой-скрипт"></a>
#### 1. Проверить serial собственного персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Эта C#-форма требует аргумент. Собственный персонаж также даёт 1; это проверка mobile, а не исключительно NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

<a name="uo-isnpc-explicit-2-отобрать-загруженную-цель-перед-чтением-координат--функция-сценария"></a>
#### 2. Отобрать загруженную цель перед чтением координат — функция сценария

**Параметры и ход выполнения:**

- Serial берётся из lasttarget. Координаты читаются только при наличии известного клиенту mobile.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

<a name="uo-isnpc-explicit-3-сравнить-персонажа-и-рюкзак--класс-сценария"></a>
#### 3. Сравнить персонажа и рюкзак — класс сценария

**Параметры и ход выполнения:**

- Вошедший в мир персонаж является mobile, а рюкзак — предметом. Результат относится к моменту локального чтения.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isnpc-explicit-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-isnpc-explicit-uoisnpcobjid--uoisnpcany"></a>
#### `UO.IsNPC(objID)` — `UO.IsNPC(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-4f9734a5644faf2e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](RU-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isnpc"></a>
## UO.IsNpc

[Українська](UO-Topic-mobiles#uo-isnpc) · [Русский](RU-UO-Topic-mobiles#uo-isnpc) · [English](EN-UO-Topic-mobiles#uo-isnpc) · [Deutsch](DE-UO-Topic-mobiles#uo-isnpc) · [Français](FR-UO-Topic-mobiles#uo-isnpc) · [Italiano](IT-UO-Topic-mobiles#uo-isnpc) · [Español](ES-UO-Topic-mobiles#uo-isnpc) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-isnpc) · [日本語](JA-UO-Topic-mobiles#uo-isnpc) · [한국어](KO-UO-Topic-mobiles#uo-isnpc)

<a name="uo-isnpc-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsNpc();
int UO.IsNpc(object? id);
```

<a name="uo-isnpc-параметры"></a>
### Параметры

- `id` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Только у IsNpc также зарегистрирована форма без аргументов: используется self.

<a name="uo-isnpc-возвращает"></a>
### Возвращает

int 1 — загруженный, не удалённый mobile. int 0 — предмет, неизвестный serial или удалённый объект. Название IsNPC не означает «только неигровой персонаж»: собственный персонаж и другие игроки тоже дают 1.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-isnpc-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Игровой диспетчер обрабатывает IsNpc и IsNPC как варианты одного имени; в исходном коде C# используйте точное написание публичной формы. По этому результату нельзя надёжно отличить игрока от NPC; правила такого различения зависят от сервера.

<a name="uo-isnpc-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-isnpc-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsNpc();
UO.Print("IsNpc: " + Convert.ToString(result));
```

<a name="uo-isnpc-1-проверить-собственного-персонажа--прямой-скрипт"></a>
#### 1. Проверить собственного персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Форма без аргументов выбирает self. Результат 1/0 не является serial и не отличает NPC от игрока.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

<a name="uo-isnpc-2-различить-mobile-предмет-и-неизвестную-цель--функция-сценария"></a>
#### 2. Различить mobile, предмет и неизвестную цель — функция сценария

**Параметры и ход выполнения:**

- Предварительно выберите lasttarget. Сначала проверяется загрузка объекта; классификация mobile не определяет его враждебность.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

<a name="uo-isnpc-3-читать-известные-клиенту-хиты-только-у-mobile--класс-сценария"></a>
#### 3. Читать известные клиенту хиты только у mobile — класс сценария

**Параметры и ход выполнения:**

- Чужие хиты могут быть нормализованы сервером. Проверка не запрашивает полный статус.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isnpc-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-isnpc-uoisnpc--uoisnpc"></a>
#### `UO.IsNpc()` — `UO.IsNpc()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](RU-Runtime-Helpers-C#helper-cced734cec54aba1).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](RU-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```

<a name="uo-isnpc-uoisnpcid--uoisnpcinteger"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(Integer)`

**Параметры:** `id` (Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](RU-Runtime-Helpers-1#helper-1c54dea33128cbd9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](RU-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a name="uo-isnpc-uoisnpcid--uoisnpcstring"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(String)`

**Параметры:** `id` (Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](RU-Runtime-Helpers-9#helper-98435102d41d37e9).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](RU-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-mobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[Українська](UO-Topic-mobiles#uo-mobilecanberenamed) · [Русский](RU-UO-Topic-mobiles#uo-mobilecanberenamed) · [English](EN-UO-Topic-mobiles#uo-mobilecanberenamed) · [Deutsch](DE-UO-Topic-mobiles#uo-mobilecanberenamed) · [Français](FR-UO-Topic-mobiles#uo-mobilecanberenamed) · [Italiano](IT-UO-Topic-mobiles#uo-mobilecanberenamed) · [Español](ES-UO-Topic-mobiles#uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-mobilecanberenamed) · [日本語](JA-UO-Topic-mobiles#uo-mobilecanberenamed) · [한국어](KO-UO-Topic-mobiles#uo-mobilecanberenamed)

<a name="uo-mobilecanberenamed-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.MobileCanBeRenamed(object? mobID);
```

Проверяет известный клиенту признак возможности переименовать mobile.

<a name="uo-mobilecanberenamed-параметры"></a>
### Параметры

- `mobID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает. Аргумент обязателен; для себя передайте self.

<a name="uo-mobilecanberenamed-возвращает"></a>
### Возвращает

int 1 — загруженный mobile имеет признак IsRenamable. int 0 — признак отсутствует, объект не является mobile, неизвестен или удалён. Это последнее серверное разрешение, например для питомца. Команда не переименовывает объект и не гарантирует, что последующий запрос будет принят сервером.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-mobilecanberenamed-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- Это последнее серверное разрешение, например для питомца. Команда не переименовывает объект и не гарантирует, что последующий запрос будет принят сервером.

<a name="uo-mobilecanberenamed-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-mobilecanberenamed-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="uo-mobilecanberenamed-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Аргумент self явно выбирает своего персонажа. state — только 1/0.
- Это последнее серверное разрешение, например для питомца. Команда не переименовывает объект и не гарантирует, что последующий запрос будет принят сервером.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mobilecanberenamed-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- IsNpc исключает предмет и неизвестный объект. target сохраняет один serial, а не живую ссылку на меняющийся lasttarget.
- Результат относится к полю IsRenamable. Данные обновляются только после получения соответствующего состояния клиентом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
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

<a name="uo-mobilecanberenamed-3-сравнить-состояние-до-и-после-паузы--класс-сценария"></a>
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
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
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
<a name="uo-mobilecanberenamed-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-mobilecanberenamed-uomobilecanberenamedmobid--uomobilecanberenamedany"></a>
#### `UO.MobileCanBeRenamed(mobID)` — `UO.MobileCanBeRenamed(Any)`

**Параметры:** `mobID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-4af8e6f6754d7046).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](RU-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-notoriety"></a>
## UO.Notoriety

[Українська](UO-Topic-mobiles#uo-notoriety) · [Русский](RU-UO-Topic-mobiles#uo-notoriety) · [English](EN-UO-Topic-mobiles#uo-notoriety) · [Deutsch](DE-UO-Topic-mobiles#uo-notoriety) · [Français](FR-UO-Topic-mobiles#uo-notoriety) · [Italiano](IT-UO-Topic-mobiles#uo-notoriety) · [Español](ES-UO-Topic-mobiles#uo-notoriety) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-notoriety) · [日本語](JA-UO-Topic-mobiles#uo-notoriety) · [한국어](KO-UO-Topic-mobiles#uo-notoriety)

<a name="uo-notoriety-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Notoriety();
```

Читает репутацию персонажа из модели клиента.

<a name="uo-notoriety-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-notoriety-возвращает"></a>
### Возвращает

int — 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Это код состояния, а не hue, karma или fame. Неизвестный mobile даёт 0.

<a name="uo-notoriety-поведение"></a>
### Поведение

- Читаются уже полученные локальные данные. Запрос не открывает status и не заставляет сервер прислать обновление. После смерти, перехода карты или удаления объекта значения могут измениться между двумя вызовами.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-notoriety-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-notoriety-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="uo-notoriety-1-вывести-текущее-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести текущее значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов относится к self. Репутацию персонажа сохраняется в value.
- Convert.ToString преобразует число для вывода и не меняет смысл результата.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="uo-notoriety-2-использовать-значение-в-прикладной-проверке--функция-сценария"></a>
#### 2. Использовать значение в прикладной проверке — функция сценария

**Параметры и ход выполнения:**

- Значение читается один раз без аргументов. Репутацию персонажа используется в показанном расчёте или условии.
- Числовые пороги — пример условий скрипта, а не новые пределы клиента. Поле сохраняет серверные единицы и ограничения, описанные выше.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-notoriety-3-наблюдать-изменение-за-одну-секунду--класс-сценария"></a>
#### 3. Наблюдать изменение за одну секунду — класс сценария

**Параметры и ход выполнения:**

- Оба вызова без аргумента читают своё текущее значение. UO.Wait(1000) даёт паузу в миллисекундах между снимками.
- Сравнивается изменение: репутацию персонажа. Пример ничего не изменяет в мире и не ждёт бесконечно. События внутри этой секунды могут быть пропущены.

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-notoriety-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-notoriety-uonotoriety--uonotoriety"></a>
#### `UO.Notoriety()` — `UO.Notoriety()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`](RU-Runtime-Helpers-3#helper-3f96de6c201325eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](RU-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-petscurrent"></a>
## UO.PetsCurrent

[Українська](UO-Topic-mobiles#uo-petscurrent) · [Русский](RU-UO-Topic-mobiles#uo-petscurrent) · [English](EN-UO-Topic-mobiles#uo-petscurrent) · [Deutsch](DE-UO-Topic-mobiles#uo-petscurrent) · [Français](FR-UO-Topic-mobiles#uo-petscurrent) · [Italiano](IT-UO-Topic-mobiles#uo-petscurrent) · [Español](ES-UO-Topic-mobiles#uo-petscurrent) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-petscurrent) · [日本語](JA-UO-Topic-mobiles#uo-petscurrent) · [한국어](KO-UO-Topic-mobiles#uo-petscurrent)

<a name="uo-petscurrent-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.PetsCurrent();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: занятые слоты управления питомцами.

<a name="uo-petscurrent-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-petscurrent-возвращает"></a>
### Возвращает

int — занятые слоты управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-petscurrent-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.Followers, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsCurrent/Followers сообщает занятые слоты управления из своего статуса type >= 3. Один питомец может занимать несколько слотов; правила для призванных и приручённых существ задаёт сервер. Это не число видимых mobile, не список ID питомцев и не число животных рядом.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-petscurrent-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-petscurrent-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.PetsCurrent();
UO.Print("PetsCurrent: " + Convert.ToString(result));
```

<a name="uo-petscurrent-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
#### 1. Посчитать доступные слоты перед выходом — прямой скрипт

**Параметры и ход выполнения:**

- current — занято, maximum — предел, freeSlots — разница. При неизвестном/нулевом пределе или противоречивых данных пример прекращается, не утверждая, что место свободно. Команда только читает последний статус, не запрашивает новое обновление.

```csharp
var current = UO.PetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petscurrent-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
#### 2. Проверить вместимость перед Animal Taming — функция сценария

**Параметры и ход выполнения:**

- Сначала выберите нужное животное, чтобы его ID был в lasttarget. requiredSlots=2 — настройка примера, замените её реальной стоимостью этого существа на вашем сервере. При нехватке места не ставится target и не вызывается навык. Иначе очередь цели готовится ДО единственного аргумента UseSkill("Animal Taming"). Начало попытки не гарантирует успеха: важны навык, дальность, приручаемость и ответ сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.PetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petscurrent-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
#### 3. Переиспользовать проверку для существ разной стоимости — класс сценария

**Параметры и ход выполнения:**

- CanAddFollower — полностью объявленный пользовательский помощник, не новая UO-команда. Он возвращает 1/true при достаточном кэшированном лимите, иначе 0/false. Параметр extraSlots — стоимость ДОБАВЛЯЕМОГО существа, не его type/ID. 2 — пример; функция не приручает и не призывает. Проверку следует повторить непосредственно перед действием.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-petscurrent-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-petscurrent-uopetscurrent--uopetscurrent"></a>
#### `UO.PetsCurrent()` — `UO.PetsCurrent()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-eca220c08b7a2a78).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](RU-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-petsmax"></a>
## UO.PetsMax

[Українська](UO-Topic-mobiles#uo-petsmax) · [Русский](RU-UO-Topic-mobiles#uo-petsmax) · [English](EN-UO-Topic-mobiles#uo-petsmax) · [Deutsch](DE-UO-Topic-mobiles#uo-petsmax) · [Français](FR-UO-Topic-mobiles#uo-petsmax) · [Italiano](IT-UO-Topic-mobiles#uo-petsmax) · [Español](ES-UO-Topic-mobiles#uo-petsmax) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-petsmax) · [日本語](JA-UO-Topic-mobiles#uo-petsmax) · [한국어](KO-UO-Topic-mobiles#uo-petsmax)

<a name="uo-petsmax-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.PetsMax();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: максимум слотов управления питомцами.

<a name="uo-petsmax-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-petsmax-возвращает"></a>
### Возвращает

int — максимум слотов управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="uo-petsmax-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.FollowersMax, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsMax/FollowersMax сообщает общий разрешённый сервером предел слотов из статуса type >= 3, а не свободные слоты. Занятых слотов может быть больше предела. Свободную ёмкость считайте как maximum - current, заменяя отрицательный результат на 0. Команда ничего не отпускает, не приручает и не призывает.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="uo-petsmax-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-petsmax-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.PetsMax();
UO.Print("PetsMax: " + Convert.ToString(result));
```

<a name="uo-petsmax-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
#### 1. Посчитать доступные слоты перед выходом — прямой скрипт

**Параметры и ход выполнения:**

- current — занято, maximum — предел, freeSlots — разница. При неизвестном/нулевом пределе или противоречивых данных пример прекращается, не утверждая, что место свободно. Команда только читает последний статус, не запрашивает новое обновление.

```csharp
var current = UO.Followers();
var maximum = UO.PetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petsmax-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
#### 2. Проверить вместимость перед Animal Taming — функция сценария

**Параметры и ход выполнения:**

- Сначала выберите нужное животное, чтобы его ID был в lasttarget. requiredSlots=2 — настройка примера, замените её реальной стоимостью этого существа на вашем сервере. При нехватке места не ставится target и не вызывается навык. Иначе очередь цели готовится ДО единственного аргумента UseSkill("Animal Taming"). Начало попытки не гарантирует успеха: важны навык, дальность, приручаемость и ответ сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.PetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-petsmax-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
#### 3. Переиспользовать проверку для существ разной стоимости — класс сценария

**Параметры и ход выполнения:**

- CanAddFollower — полностью объявленный пользовательский помощник, не новая UO-команда. Он возвращает 1/true при достаточном кэшированном лимите, иначе 0/false. Параметр extraSlots — стоимость ДОБАВЛЯЕМОГО существа, не его type/ID. 2 — пример; функция не приручает и не призывает. Проверку следует повторить непосредственно перед действием.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-petsmax-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-petsmax-uopetsmax--uopetsmax"></a>
#### `UO.PetsMax()` — `UO.PetsMax()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#helper-f40b6fb3331204e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](RU-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-rename"></a>
## UO.Rename

[Українська](UO-Topic-mobiles#uo-rename) · [Русский](RU-UO-Topic-mobiles#uo-rename) · [English](EN-UO-Topic-mobiles#uo-rename) · [Deutsch](DE-UO-Topic-mobiles#uo-rename) · [Français](FR-UO-Topic-mobiles#uo-rename) · [Italiano](IT-UO-Topic-mobiles#uo-rename) · [Español](ES-UO-Topic-mobiles#uo-rename) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-rename) · [日本語](JA-UO-Topic-mobiles#uo-rename) · [한국어](KO-UO-Topic-mobiles#uo-rename)

<a name="uo-rename-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Rename(object? mobile, object? newName);
```

Запрашивает изменение имени персонажа/питомца.

<a name="uo-rename-параметры"></a>
### Параметры

- `mobile` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `newName` — Текст через ToString; сохраняется как передан.

<a name="uo-rename-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-rename-поведение"></a>
### Поведение

- Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.
- Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed; запрос не гарантирует принятия имени.

<a name="uo-rename-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-rename-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Rename");
UO.Rename(UO.GetSerial("lasttarget"), "Companion");
```

<a name="uo-rename-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает изменение имени персонажа/питомца.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.Rename(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-rename-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.Rename(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-rename-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed; запрос не гарантирует принятия имени.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.Rename(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rename-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-rename-uorenamemobile-newname--uorenameanyany"></a>
#### `UO.Rename(mobile, newName)` — `UO.Rename(Any,Any)`

**Параметры:** `mobile` (Any), `newName` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-1#helper-1387a61308ce822c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](RU-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-renamemobile"></a>
## UO.RenameMobile

[Українська](UO-Topic-mobiles#uo-renamemobile) · [Русский](RU-UO-Topic-mobiles#uo-renamemobile) · [English](EN-UO-Topic-mobiles#uo-renamemobile) · [Deutsch](DE-UO-Topic-mobiles#uo-renamemobile) · [Français](FR-UO-Topic-mobiles#uo-renamemobile) · [Italiano](IT-UO-Topic-mobiles#uo-renamemobile) · [Español](ES-UO-Topic-mobiles#uo-renamemobile) · [繁體中文](ZH-TW-UO-Topic-mobiles#uo-renamemobile) · [日本語](JA-UO-Topic-mobiles#uo-renamemobile) · [한국어](KO-UO-Topic-mobiles#uo-renamemobile)

<a name="uo-renamemobile-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.RenameMobile(object? mobID, object? newName);
```

Запрашивает изменение имени персонажа/питомца.

<a name="uo-renamemobile-параметры"></a>
### Параметры

- `mobID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `newName` — Текст через ToString; сохраняется как передан.

<a name="uo-renamemobile-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-renamemobile-поведение"></a>
### Поведение

- Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.
- Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed; запрос не гарантирует принятия имени.

<a name="uo-renamemobile-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-renamemobile-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.RenameMobile");
UO.RenameMobile(UO.GetSerial("lasttarget"), "Companion");
```

<a name="uo-renamemobile-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает изменение имени персонажа/питомца.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.MobileCanBeRenamed(id)))
{
    UO.RenameMobile(id, "Companion");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-renamemobile-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Порядок — serial, затем новое имя. Bridge.RenameMobile вызывает GameActions.Rename(serial, name). API не проверяет CanChangeName и не меняет локальное Name сам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)) && Truth(UO.MobileCanBeRenamed(id)))
    {
        UO.RenameMobile(id, "Guardian");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-renamemobile-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Сервер проверяет право переименования. Для питомца сначала проверьте MobileCanBeRenamed; запрос не гарантирует принятия имени.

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
        RenamePet(UO.GetSerial("lasttarget"), "Companion");
        return null;
    }

    void RenamePet(dynamic id, dynamic name)
    {
        if (Truth(UO.MobileCanBeRenamed(id)) && Truth(Len(name) > 0))
        {
            UO.RenameMobile(id, name);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-renamemobile-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-renamemobile-uorenamemobilemobid-newname--uorenamemobileanyany"></a>
#### `UO.RenameMobile(mobID, newName)` — `UO.RenameMobile(Any,Any)`

**Параметры:** `mobID` (Any), `newName` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-0#helper-06692ce79f3865ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](RU-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "renamemobile": bridge.RenameMobile(Arg(0), Text(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
