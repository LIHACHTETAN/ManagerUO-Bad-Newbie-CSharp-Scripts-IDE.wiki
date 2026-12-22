# Команды UO 12

<a name="entry-api-uo-getfollowersmax"></a>

[Українська](UO-Commands-11#entry-api-uo-getfollowersmax) · [Русский](RU-UO-Commands-12#entry-api-uo-getfollowersmax) · [English](EN-UO-Commands-09#entry-api-uo-getfollowersmax) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfollowersmax) · [Français](FR-UO-Commands-10#entry-api-uo-getfollowersmax) · [Italiano](IT-UO-Commands-09#entry-api-uo-getfollowersmax) · [Español](ES-UO-Commands-10#entry-api-uo-getfollowersmax) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfollowersmax) · [日本語](JA-UO-Commands-10#entry-api-uo-getfollowersmax) · [한국어](KO-UO-Commands-10#entry-api-uo-getfollowersmax)

<a name="entry-api-uo-getfollowersmax-uogetfollowersmax"></a>
## UO.GetFollowersMax

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfollowersmax-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetFollowersMax();
```

Помогает заранее решить, хватит ли персонажу места для следующего приручённого или призванного существа. Followers показывает занятые слоты управления, FollowersMax — их общий предел. Это не число животных рядом и не команда движения Follow.
Читает счётчик статуса своего персонажа: максимум слотов управления питомцами.

<a name="entry-api-uo-getfollowersmax-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getfollowersmax-возвращает"></a>
### Возвращает

int — максимум слотов управления питомцами, 0..255 в модели клиента. 0 может быть реальным значением, отсутствием данных либо отсутствующим/уничтоженным Player. Это количество, не bool, ID или type: 1 означает одну единицу, а не успех. Команда не перебирает объекты и не возвращает массив.

<a name="entry-api-uo-getfollowersmax-поведение"></a>
### Поведение

- Например, занято 3 из 5 — свободно 2 слота. Значение 4 может означать четыре существа по одному слоту, одно на четыре либо другую комбинацию. Для существа на 2 слота проверки «занято < максимум» недостаточно: нужно maximum - current >= 2. Стоимость конкретного существа и лимит определяет сервер; не подставляйте постоянное 5 вместо FollowersMax.
- 0 не доказывает, что питомец потерян, умер или отпущен: это может быть пустой либо ещё не обновлённый статус. Увеличение счётчика — лишь дополнительный признак изменения контроля; оно не определяет, какое существо приручено. Проверяйте также сообщения сервера и самого питомца. Эти слоты не равны местам в конюшне.
- Команда не принимает аргументов. Используйте точные сигнатуры выше.
- Чтение в игровом потоке берёт Player.FollowersMax, если текущий Player существует и не уничтожен; иначе 0. Экипировка не перебирается, бонусы не пересчитываются, статус не запрашивается, ожидания обновления нет. Присутствующий призрак не равен уничтоженному Player.
- PetsMax/FollowersMax сообщает общий разрешённый сервером предел слотов из статуса type >= 3, а не свободные слоты. Занятых слотов может быть больше предела. Свободную ёмкость считайте как maximum - current, заменяя отрицательный результат на 0. Команда ничего не отпускает, не приручает и не призывает.
- CharacterStatus проверяет обязательное тело до обновления. Weight есть в собственном расширенном статусе, слоты — с type 3, Luck — с type 4, серверный WeightMax — с type 5. Компактный/старый пакет без необязательного счётчика оставляет его предыдущий кэш. Новый Player начинает с нулей; вызов не доказывает получение свежего статуса.
- Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды. C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="entry-api-uo-getfollowersmax-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfollowersmax-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFollowersMax();
UO.Print("GetFollowersMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfollowersmax-1-посчитать-доступные-слоты-перед-выходом--прямой-скрипт"></a>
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

<a name="entry-api-uo-getfollowersmax-2-проверить-вместимость-перед-animal-taming--функция-сценария"></a>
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

<a name="entry-api-uo-getfollowersmax-3-переиспользовать-проверку-для-существ-разной-стоимости--класс-сценария"></a>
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
<a name="entry-api-uo-getfollowersmax-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfollowersmax-uogetfollowersmax--uogetfollowersmax"></a>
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


<a name="entry-api-uo-getfounditems"></a>

[Українська](UO-Commands-11#entry-api-uo-getfounditems) · [Русский](RU-UO-Commands-12#entry-api-uo-getfounditems) · [English](EN-UO-Commands-09#entry-api-uo-getfounditems) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfounditems) · [Français](FR-UO-Commands-10#entry-api-uo-getfounditems) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfounditems) · [Español](ES-UO-Commands-10#entry-api-uo-getfounditems) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfounditems) · [日本語](JA-UO-Commands-10#entry-api-uo-getfounditems) · [한국어](KO-UO-Commands-10#entry-api-uo-getfounditems)

<a name="entry-api-uo-getfounditems-uogetfounditems"></a>
## UO.GetFoundItems

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfounditems-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetFoundItems();
```

Создаёт копию списка ID последнего обычного поиска.

<a name="entry-api-uo-getfounditems-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getfounditems-возвращает"></a>
### Возвращает

Array<int> — отдельный массив serial/ID в порядке последнего поиска. Пустой Array, если совпадений не было. Не содержит graphic, hue или Amount. Изменение возвращённого массива не редактирует сохранённый список поиска.

<a name="entry-api-uo-getfounditems-поведение"></a>
### Поведение

- Читаются данные, уже загруженные клиентом. Команда не открывает контейнер, не перемещает предметы и не загружает объекты со всего сервера.
- Array — массив с индексами от 0. Сохраняйте его в var, проверяйте ArrayLength перед доступом. Элементы могут исчезнуть из мира после создания снимка: перед действием проверяйте Exists(serial).
- Данные принадлежат последнему обычному поиску этого скрипта. FindType с 1–5 аргументами, FindTypeEx, Count/CountEx/CountGround заменяют результаты. Расширенные фильтрованные команды персонажей не обязаны менять этот снимок.
- Новый поиск без совпадений обнуляет FindItem, FindCount и FindFullQuantity и очищает GetFoundItems. Чтение результата само по себе новый поиск не запускает.

<a name="entry-api-uo-getfounditems-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfounditems-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getfounditems-1-получить-размер-списка--прямой-скрипт"></a>
#### 1. Получить размер списка — прямой скрипт

**Параметры и ход выполнения:**

- Предварительно выполнен обычный FindType для золота в рюкзаке. Параметров нет.
- Длина — число записей/ID. Это не сумма Amount в стопках. Пустой список даёт 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getfounditems-2-обойти-все-найденные-id--функция-сценария"></a>
#### 2. Обойти все найденные ID — функция сценария

**Параметры и ход выполнения:**

- Предварительно выполнен обычный FindType для золота в рюкзаке. Параметров нет.
- items[i] — числовой serial. Hex используется только для вывода. Цикл не обращается за последним индексом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfounditems-3-проверить-первую-запись-перед-чтением--класс-сценария"></a>
#### 3. Проверить первую запись перед чтением — класс сценария

**Параметры и ход выполнения:**

- Предварительно выполнен обычный FindType для золота в рюкзаке. Параметров нет.
- Проверяются две разные вещи: запись в снимке и существование объекта сейчас. Порядок без явной сортировки не означает близость.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFoundItems();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfounditems-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfounditems-uogetfounditems--uogetfounditems"></a>
#### `UO.GetFoundItems()` — `UO.GetFoundItems()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-2#helper-298d95c7a9af2f69).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](RU-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getfounditems":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtext"></a>

[Українська](UO-Commands-11#entry-api-uo-getfoundedtext) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtext) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtext) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtext) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtext) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtext) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtext) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtext) · [日本語](JA-UO-Commands-10#entry-api-uo-getfoundedtext) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtext)

<a name="entry-api-uo-getfoundedtext-uogetfoundedtext"></a>
## UO.GetFoundedText

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfoundedtext-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetFoundedText();
```

Возвращает текст выбранной записи журнала.

<a name="entry-api-uo-getfoundedtext-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getfoundedtext-возвращает"></a>
### Возвращает

string — текст выбранной записи; пустая строка без выбора. Пустой текст допустим у существующей записи.

<a name="entry-api-uo-getfoundedtext-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

<a name="entry-api-uo-getfoundedtext-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfoundedtext-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFoundedText();
UO.Print("GetFoundedText: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtext-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- string — текст выбранной записи; пустая строка без выбора. Пустой текст допустим у существующей записи.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedText();
    UO.Print("Text: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtext-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedText();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtext-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedText();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtext-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfoundedtext-uogetfoundedtext--uogetfoundedtext"></a>
#### `UO.GetFoundedText()` — `UO.GetFoundedText()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedText`](RU-Runtime-Helpers-5#helper-58d03a841356c8d0).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedText() => selectedJournalEntry?.Text ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtextcolor"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextcolor) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextcolor) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextcolor) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextcolor) · [日本語](JA-UO-Commands-10#entry-api-uo-getfoundedtextcolor) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextcolor)

<a name="entry-api-uo-getfoundedtextcolor-uogetfoundedtextcolor"></a>
## UO.GetFoundedTextColor

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfoundedtextcolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetFoundedTextColor();
```

Возвращает цвет выбранной записи журнала.

<a name="entry-api-uo-getfoundedtextcolor-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getfoundedtextcolor-возвращает"></a>
### Возвращает

string — UO hue в формате 0x0044 (4 hex-цифры). Без выбора — 0x0000; hue=0 также допустим у сообщения. Это не RGB.

<a name="entry-api-uo-getfoundedtextcolor-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

<a name="entry-api-uo-getfoundedtextcolor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfoundedtextcolor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFoundedTextColor();
UO.Print("GetFoundedTextColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextcolor-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- string — UO hue в формате 0x0044 (4 hex-цифры). Без выбора — 0x0000; hue=0 также допустим у сообщения. Это не RGB.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextColor();
    UO.Print("Hue: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextcolor-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextColor();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextcolor-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextColor();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextcolor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfoundedtextcolor-uogetfoundedtextcolor--uogetfoundedtextcolor"></a>
#### `UO.GetFoundedTextColor()` — `UO.GetFoundedTextColor()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor`](RU-Runtime-Helpers-2#helper-2b2c43d5b6c03355).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtextid"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextid) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextid) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextid) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextid) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextid) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextid) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextid) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextid) · [日本語](JA-UO-Commands-10#entry-api-uo-getfoundedtextid) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextid)

<a name="entry-api-uo-getfoundedtextid-uogetfoundedtextid"></a>
## UO.GetFoundedTextID

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfoundedtextid-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetFoundedTextID();
```

Возвращает номер совпавшей альтернативы поискового шаблона.

<a name="entry-api-uo-getfoundedtextid-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getfoundedtextid-возвращает"></a>
### Возвращает

int — индекс от 0 в списке непустых альтернатив через |: success|failed даёт 0 для success и 1 для failed. При нескольких подходящих альтернативах берётся первая в шаблоне. Без совпадения или после прямого Journal также 0. Это не serial автора, не номер строки и не type сообщения.

<a name="entry-api-uo-getfoundedtextid-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Сначала проверяйте результат поиска > 0. Значение 0 само по себе не подтверждает успех. Пробелы по краям и пустые альтернативы удаляются до нумерации.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . В этой адаптации ID означает альтернативу, поля автора и типа доступны отдельно через LineID/LineMsgType.

<a name="entry-api-uo-getfoundedtextid-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfoundedtextid-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFoundedTextID();
UO.Print("GetFoundedTextID: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextid-1-два-исхода--прямой-скрипт"></a>
#### 1. Два исхода — прямой скрипт

**Параметры и ход выполнения:**

- success — альтернатива 0, failed — альтернатива 1. Успех поиска проверяется отдельно.
- Это анализ текста, а не подтверждение игровой операции сервером.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.GetFoundedTextID();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextid-2-три-исхода-без-регистра--функция-сценария"></a>
#### 2. Три исхода без регистра — функция сценария

**Параметры и ход выполнения:**

- -1 отключает регистр. Результаты 0, 1, 2 соответствуют порядку альтернатив.
- Если строка содержит несколько вариантов, возвращается первый подходящий по порядку шаблона.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextid-3-сохранить-исход-перед-чтением-другой-строки--класс-сценария"></a>
#### 3. Сохранить исход перед чтением другой строки — класс сценария

**Параметры и ход выполнения:**

- Journal(0) меняет выбор и сбрасывает ID альтернативы, поэтому outcome сохраняется заранее.
- Новый вызов getter после Journal уже не описывает предыдущий шаблон.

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
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.GetFoundedTextID();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextid-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfoundedtextid-uogetfoundedtextid--uogetfoundedtextid"></a>
#### `UO.GetFoundedTextID()` — `UO.GetFoundedTextID()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID`](RU-Runtime-Helpers-7#helper-74a835b808fee54b).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextID() => foundedTextId >= 0 ? foundedTextId : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtextindex"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextindex) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextindex) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextindex) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextindex) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextindex) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtextindex) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextindex)

<a name="entry-api-uo-getfoundedtextindex-uogetfoundedtextindex"></a>
## UO.GetFoundedTextIndex

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfoundedtextindex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetFoundedTextIndex();
```

Возвращает текущий индекс выбранной записи, если она ещё хранится в журнале.

<a name="entry-api-uo-getfoundedtextindex-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getfoundedtextindex-возвращает"></a>
### Возвращает

int — текущий индекс от 0 (самая новая строка). -1 означает, что выбора нет либо выбранная запись уже удалена/вытеснена. Это не результат InJournal: из индекса не нужно вычитать 1.

<a name="entry-api-uo-getfoundedtextindex-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Индекс пересчитывается по идентичности записи. Новые сообщения увеличивают его. Старый сохранённый индекс не является постоянным ID; для текста безопаснее GetFoundedText.

<a name="entry-api-uo-getfoundedtextindex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfoundedtextindex-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFoundedTextIndex();
UO.Print("GetFoundedTextIndex: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextindex-1-индекс-найденной-записи--прямой-скрипт"></a>
#### 1. Индекс найденной записи — прямой скрипт

**Параметры и ход выполнения:**

- Getter без аргументов читает выбор текущего скрипта. 0 — новая строка, -1 — нет строки в текущем буфере.
- Текст берётся из сохранённой записи, чтобы новые сообщения не подменили его.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.GetFoundedTextIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextindex-2-проверить-прямое-чтение--функция-сценария"></a>
#### 2. Проверить прямое чтение — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает последнюю запись; проверка исключает пустой журнал.
- Пустой text допускается у действующей записи.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextindex-3-обновить-индекс-после-ожидания--класс-сценария"></a>
#### 3. Обновить индекс после ожидания — класс сценария

**Параметры и ход выполнения:**

- Ожидание 100 мс позволяет прийти новым сообщениям. after заново находит ту же запись.
- after может увеличиться или стать -1 при удалении; GetFoundedText всё ещё содержит сохранённый текст.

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
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.GetFoundedTextIndex();
            UO.Wait(100);
            var after = UO.GetFoundedTextIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextindex-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfoundedtextindex-uogetfoundedtextindex--uogetfoundedtextindex"></a>
#### `UO.GetFoundedTextIndex()` — `UO.GetFoundedTextIndex()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](RU-Runtime-Helpers-7#helper-79dc02fd3f22786f).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtextserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtextserial) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtextserial) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtextserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtextserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtextserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtextserial) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtextserial)

<a name="entry-api-uo-getfoundedtextserial-uogetfoundedtextserial"></a>
## UO.GetFoundedTextSerial

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfoundedtextserial-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetFoundedTextSerial();
```

Возвращает serial автора выбранной записи журнала.

<a name="entry-api-uo-getfoundedtextserial-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getfoundedtextserial-возвращает"></a>
### Возвращает

string — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type предмета и не индекс журнала.

<a name="entry-api-uo-getfoundedtextserial-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

<a name="entry-api-uo-getfoundedtextserial-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfoundedtextserial-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFoundedTextSerial();
UO.Print("GetFoundedTextSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtextserial-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- string — serial автора в формате 0x00001234 (8 hex-цифр). Без выбора — 0x00000000. Это не type предмета и не индекс журнала.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextSerial();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextserial-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextSerial();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtextserial-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextSerial();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtextserial-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfoundedtextserial-uogetfoundedtextserial--uogetfoundedtextserial"></a>
#### `UO.GetFoundedTextSerial()` — `UO.GetFoundedTextSerial()`

**Параметры:** Параметров нет.

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`](RU-Runtime-Helpers-7#helper-7bd938355a6f56f6).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfoundedtexttimer"></a>

[Українська](UO-Commands-12#entry-api-uo-getfoundedtexttimer) · [Русский](RU-UO-Commands-12#entry-api-uo-getfoundedtexttimer) · [English](EN-UO-Commands-09#entry-api-uo-getfoundedtexttimer) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Français](FR-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [Español](ES-UO-Commands-10#entry-api-uo-getfoundedtexttimer) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfoundedtexttimer) · [日本語](JA-UO-Commands-11#entry-api-uo-getfoundedtexttimer) · [한국어](KO-UO-Commands-10#entry-api-uo-getfoundedtexttimer)

<a name="entry-api-uo-getfoundedtexttimer-uogetfoundedtexttimer"></a>
## UO.GetFoundedTextTimer

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfoundedtexttimer-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetFoundedTextTimer();
```

Возвращает миллисекундную метку времени выбранной записи журнала.

<a name="entry-api-uo-getfoundedtexttimer-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getfoundedtexttimer-возвращает"></a>
### Возвращает

int — момент записи в миллисекундах от начала runtime, совместимый с Now(). Записи до начала дают 0. Без выбора также 0; неверная календарная метка даёт -1. Это не прошедшее время и не десятые доли секунды UO.Timer().

<a name="entry-api-uo-getfoundedtexttimer-поведение"></a>
### Поведение

- Поиск и Journal/GetJournal/LastJournalMessage сохраняют текст и поля одной записи в текущем скрипте. Новые сообщения не подменяют эти поля. Если запись вытеснена из ограниченного журнала, сохранённые поля остаются, но LineIndex/GetFoundedTextIndex возвращают -1. Следующий поиск или чтение выбирает другую запись; неудачный поиск, неверный индекс и очистка через этот скрипт сбрасывают выбор.
- Getter не запускает поиск и не выбирает самую новую строку. Нулевые/пустые значения могут быть действующими данными; учитывайте результат поиска.
- Первичный справочник: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

<a name="entry-api-uo-getfoundedtexttimer-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfoundedtexttimer-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFoundedTextTimer();
UO.Print("GetFoundedTextTimer: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfoundedtexttimer-1-читать-поле-после-поиска--прямой-скрипт"></a>
#### 1. Читать поле после поиска — прямой скрипт

**Параметры и ход выполнения:**

- notice — пример искомого текста. Getter вызывается без параметров только после успешного поиска.
- int — момент записи в миллисекундах от начала runtime, совместимый с Now(). Записи до начала дают 0. Без выбора также 0; неверная календарная метка даёт -1. Это не прошедшее время и не десятые доли секунды UO.Timer().

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.GetFoundedTextTimer();
    UO.Print("Timestamp ms: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtexttimer-2-прочитать-поле-конкретной-строки--функция-сценария"></a>
#### 2. Прочитать поле конкретной строки — функция сценария

**Параметры и ход выполнения:**

- Journal(0) выбирает новую запись. index и value читаются до Print.
- Проверка index позволяет отличить отсутствие записи от допустимого нулевого или пустого поля.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.GetFoundedTextTimer();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfoundedtexttimer-3-сохранить-поле-перед-следующим-поиском--класс-сценария"></a>
#### 3. Сохранить поле перед следующим поиском — класс сценария

**Параметры и ход выполнения:**

- Первый поиск выбирает success, второй заменяет или сбрасывает выбор. saved уже содержит копию нужного поля.
- Сохранённая var не меняется при новом поиске, очистке или поступлении сообщений.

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
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.GetFoundedTextTimer();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfoundedtexttimer-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfoundedtexttimer-uogetfoundedtexttimer--uogetfoundedtexttimer"></a>
#### `UO.GetFoundedTextTimer()` — `UO.GetFoundedTextTimer()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer`](RU-Runtime-Helpers-1#helper-1ec5610288d63166).
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](RU-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(selectedJournalEntry.Timestamp)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getfrozen"></a>

[Українська](UO-Commands-12#entry-api-uo-getfrozen) · [Русский](RU-UO-Commands-12#entry-api-uo-getfrozen) · [English](EN-UO-Commands-09#entry-api-uo-getfrozen) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getfrozen) · [Français](FR-UO-Commands-10#entry-api-uo-getfrozen) · [Italiano](IT-UO-Commands-10#entry-api-uo-getfrozen) · [Español](ES-UO-Commands-10#entry-api-uo-getfrozen) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getfrozen) · [日本語](JA-UO-Commands-11#entry-api-uo-getfrozen) · [한국어](KO-UO-Commands-10#entry-api-uo-getfrozen)

<a name="entry-api-uo-getfrozen-uogetfrozen"></a>
## UO.GetFrozen

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getfrozen-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetFrozen();
int UO.GetFrozen(object? value);
```

Проверяет известный клиенту флаг паралича персонажа.

<a name="entry-api-uo-getfrozen-параметры"></a>
### Параметры

- `value` — Необязательный serial/ID mobile: число, hex-строка, self, lasttarget либо другое стандартное имя объекта или имя AddObject. Это не graphic/type. Без аргумента используется self. Неизвестное имя разрешается в 0; target не открывается.

<a name="entry-api-uo-getfrozen-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено) — загруженный mobile имеет флаг IsParalyzed; 0 (условие не выполнено) — флага нет, mobile неизвестен, удалён либо объект является предметом. Это не время паралича и не гарантия возможности движения при результате 0.

<a name="entry-api-uo-getfrozen-поведение"></a>
### Поведение

- Используйте Paralyzed для проверки флага паралича. Варианты Is/Get, GetParalisa, Frozen и GetLocked читают тот же флаг.
- Команда только читает локальные данные. Она не накладывает и не снимает паралич, не ждёт его окончания и не отправляет запрос обновления серверу.
- Результат этой команды имеет тип int: используйте if (value != 0) или if (value == 0). Прямое сравнение с true/false и if (value) в C# недопустимы. Значение сохраняет смысл флага, а не количества или ID.

<a name="entry-api-uo-getfrozen-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getfrozen-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetFrozen();
UO.Print("GetFrozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-getfrozen-1-проверить-себя-через-true--прямой-скрипт"></a>
#### 1. Проверить себя через true — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки выбирают self. state сохраняет один снимок флага; true — числовая константа 1.
- Результат false не исключает стену, отсутствие выносливости или другую причину остановки.

```csharp
var state = UO.GetFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfrozen-2-проверить-выбранного-mobile--функция-сценария"></a>
#### 2. Проверить выбранного mobile — функция сценария

**Параметры и ход выполнения:**

- target сохраняет hex-строку serial последней цели. IsNpc проверяет, что это загруженный mobile, включая игроков.
- Команда с аргументом читает именно target. Она не выбирает нового персонажа и не меняет lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getfrozen-3-ограниченно-подождать-снятия-паралича--класс-сценария"></a>
#### 3. Ограниченно подождать снятия паралича — класс сценария

**Параметры и ход выполнения:**

- Не больше 10 пауз по 100 мс. Каждый вызов без аргумента заново читает self.
- После цикла отдельно проверяется наличие self. Это наблюдение примерно на секунду плюс исполнение команд, а не гарантированное снятие паралича.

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
        var attempts = 0;
        while (Truth(Truth(UO.GetFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getfrozen-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getfrozen-uogetfrozen--uogetfrozen"></a>
#### `UO.GetFrozen()` — `UO.GetFrozen()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](RU-Runtime-Helpers-9#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-D#helper-d35b2334249500dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](RU-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-getfrozen-uogetfrozenvalue--uogetfrozenany"></a>
#### `UO.GetFrozen(value)` — `UO.GetFrozen(Any)`

**Параметры:** `value` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFrozen]`](RU-Runtime-Helpers-9#helper-99e1fb1ecc35c432).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-6#helper-6b3c18c5dc157f6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](RU-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgold"></a>

[Українська](UO-Commands-12#entry-api-uo-getgold) · [Русский](RU-UO-Commands-12#entry-api-uo-getgold) · [English](EN-UO-Commands-09#entry-api-uo-getgold) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgold) · [Français](FR-UO-Commands-10#entry-api-uo-getgold) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgold) · [Español](ES-UO-Commands-10#entry-api-uo-getgold) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgold) · [日本語](JA-UO-Commands-11#entry-api-uo-getgold) · [한국어](KO-UO-Commands-10#entry-api-uo-getgold)

<a name="entry-api-uo-getgold-uogetgold"></a>
## UO.GetGold

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgold-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetGold();
```

Читает количество золота из статуса текущего персонажа.

<a name="entry-api-uo-getgold-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getgold-возвращает"></a>
### Возвращает

int/double — неотрицательная сумма 0..4294967295. До 2147483647 включительно возвращается int, выше — double (Double), точно представляющий любое 32-битное беззнаковое целое. 0 также означает отсутствие текущего неудалённого Player или полученной суммы. Это не bool, ID, число стопок или обход рюкзака/банка.

<a name="entry-api-uo-getgold-поведение"></a>
### Поведение

- Параметров нет. Читает кэш Player.Gold из CharacterStatus (0x11). Сервер определяет, какое золото входит в его счётчик; команда не перебирает вложенные сумки и не запрашивает банковский баланс. Нет/уничтожен Player — 0; присутствующий призрак может сохранять сумму статуса.
- ReadGoldValue один раз читает bridge.Gold. Старый C# bridge сохраняет сигнатуру Int32 и передаёт биты UInt32. unchecked-преобразование восстанавливает беззнаковую сумму; малая сумма оборачивается в int, большая — в double. Старший бит больше не превращает баланс в отрицательный. Преобразование локальное, пакетов нет.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.

<a name="entry-api-uo-getgold-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgold-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetGold();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgold-1-вывести-полученную-сумму--прямой-скрипт"></a>
#### 1. Вывести полученную сумму — прямой скрипт

**Параметры и ход выполнения:**

- amount хранит один результат; Convert.ToString форматирует его для журнала. Золото не ищется, не переносится и не тратится.

```csharp
var amount = UO.GetGold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

<a name="entry-api-uo-getgold-2-полная-функция-canafford-с-большой-ценой--функция-сценария"></a>
#### 2. Полная функция CanAfford с большой ценой — функция сценария

**Параметры и ход выполнения:**

- price=3000000000.0 — пример цены, не предел. CanAfford(price) отвергает отрицательную цену или отсутствие Player, один раз читает сумму и возвращает bool: true либо false по условию amount >= price. Сама сумма не bool. Функция полностью определена ниже.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.GetGold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgold-3-наблюдать-изменение-баланса--класс-сценария"></a>
#### 3. Наблюдать изменение баланса — класс сценария

**Параметры и ход выполнения:**

- before/after разделяет UO.Wait(500) миллисекунд. difference=after-before может быть отрицательной при уменьшении баланса; это не исправленное переполнение беззнакового счётчика. Промежуточные обновления и смена персонажа могут быть пропущены.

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
        var before = UO.GetGold();
        await Delay(500);
        var after = UO.GetGold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgold-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgold-uogetgold--uogetgold"></a>
#### `UO.GetGold()` — `UO.GetGold()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`](RU-Runtime-Helpers-A#helper-a0aed13176f44d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`](RU-Runtime-Helpers-B#helper-bf63232c3c816c67): `bridge.Gold`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private InjectionValue ReadGoldValue()

        {

            // The existing bridge carries all 32 unsigned status-counter bits in

            // an Int32. Keep small results Integer; Double exactly represents

            // every UInt32 and avoids returning a negative large gold amount.

            uint amount = unchecked((uint)bridge.Gold);

            return amount <= int.MaxValue ? new InjectionValue((int)amount)

                : new InjectionValue((double)amount);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgraphic"></a>

[Українська](UO-Commands-12#entry-api-uo-getgraphic) · [Русский](RU-UO-Commands-12#entry-api-uo-getgraphic) · [English](EN-UO-Commands-09#entry-api-uo-getgraphic) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgraphic) · [Français](FR-UO-Commands-10#entry-api-uo-getgraphic) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgraphic) · [Español](ES-UO-Commands-10#entry-api-uo-getgraphic) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgraphic) · [日本語](JA-UO-Commands-11#entry-api-uo-getgraphic) · [한국어](KO-UO-Commands-10#entry-api-uo-getgraphic)

<a name="entry-api-uo-getgraphic-uogetgraphic"></a>
## UO.GetGraphic

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgraphic-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? id);
```

Читает graphic предмета или body персонажа и возвращает его в шестнадцатеричном тексте.

<a name="entry-api-uo-getgraphic-параметры"></a>
### Параметры

- `id` — Serial конкретного объекта либо разрешаемый алиас, например "self", "backpack", "lasttarget" или имя, сохранённое AddObject. Graphic/type сюда не передаётся. В форме без аргументов используется self.

<a name="entry-api-uo-getgraphic-возвращает"></a>
### Возвращает

string вида "0x0EED" — графический type/body объекта. Это не уникальный ID/serial. Для неизвестного объекта bridge возвращает graphic 0, который форматируется как "0x0000". Команда не возвращает true/false.

<a name="entry-api-uo-getgraphic-поведение"></a>
### Поведение

- Команда читает локальные данные клиента. Она не посылает target и не меняет объект на сервере.
- Число 0 может быть допустимым значением данных. Отсутствие объекта проверяйте Exists(serial), а не только значением его свойства.

<a name="entry-api-uo-getgraphic-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgraphic-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetGraphic();
UO.Print("GetGraphic: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgraphic-1-проверить-type-найденного-предмета--прямой-скрипт"></a>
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

<a name="entry-api-uo-getgraphic-2-прочитать-body-своего-персонажа--функция-сценария"></a>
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

<a name="entry-api-uo-getgraphic-3-передать-прочитанный-graphic-в-новый-поиск--класс-сценария"></a>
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
<a name="entry-api-uo-getgraphic-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgraphic-uogetgraphic--uogetgraphic"></a>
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

<a name="entry-api-uo-getgraphic-uogetgraphicid--uogetgraphicinteger"></a>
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

<a name="entry-api-uo-getgraphic-uogetgraphicid--uogetgraphicstring"></a>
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


<a name="entry-api-uo-getgumpbuttonsdescription"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpbuttonsdescription) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpbuttonsdescription) · [English](EN-UO-Commands-09#entry-api-uo-getgumpbuttonsdescription) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpbuttonsdescription) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpbuttonsdescription) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription)

<a name="entry-api-uo-getgumpbuttonsdescription-uogetgumpbuttonsdescription"></a>
## UO.GetGumpButtonsDescription

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgumpbuttonsdescription-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetGumpButtonsDescription(object? gumpIndex);
```

Возвращает описания обычных кнопок серверного гампа.

<a name="entry-api-uo-getgumpbuttonsdescription-параметры"></a>
### Параметры

- `gumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpbuttonsdescription-возвращает"></a>
### Возвращает

Array<string> — описания обычных кнопок. [] — недействительный индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID контроля.

<a name="entry-api-uo-getgumpbuttonsdescription-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Каждая строка содержит ButtonID, action, toPage и графику. Радиокнопки не являются обычными кнопками ответа.
- При SilentMode=0 непустой результат также добавляется в текстовое окно и открывает его. SetSilentMode(1) оставляет только возврат массива.

<a name="entry-api-uo-getgumpbuttonsdescription-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgumpbuttonsdescription-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetGumpButtonsDescription(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpbuttonsdescription-1-прочитать-первую-строку--прямой-скрипт"></a>
#### 1. Прочитать первую строку — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс окна. ArrayLength проверяет наличие строки до обращения к lines[0].

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpbuttonsdescription-2-обойти-все-строки-без-автоматического-окна--функция-сценария"></a>
#### 2. Обойти все строки без автоматического окна — функция сценария

**Параметры и ход выполнения:**

- SetSilentMode(1) отключает дополнительное текстовое окно. Явный Print в примере всё равно выводит строки.
- i — индекс массива; ID нужной кнопки/переключателя берите из соответствующего описания.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpbuttonsdescription-3-прочитать-данные-последнего-открытого-серверного-окна--класс-сценария"></a>
#### 3. Прочитать данные последнего открытого серверного окна — класс сценария

**Параметры и ход выполнения:**

- Количество преобразуется в индекс последнего окна. Данные читаются из загруженного серверного гампа; локальные окна сюда не входят.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpbuttonsdescription-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgumpbuttonsdescription-uogetgumpbuttonsdescriptiongumpindex--uogetgumpbuttonsdescriptionany"></a>
#### `UO.GetGumpButtonsDescription(gumpIndex)` — `UO.GetGumpButtonsDescription(Any)`

**Параметры:** `gumpIndex` (Any)

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-efc928b1f1a7bcd8).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](RU-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](RU-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpcount"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpcount) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpcount) · [English](EN-UO-Commands-09#entry-api-uo-getgumpcount) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpcount) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpcount) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpcount) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpcount) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpcount) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpcount) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpcount)

<a name="entry-api-uo-getgumpcount-uogetgumpcount"></a>
## UO.GetGumpCount

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgumpcount-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetGumpCount();
```

Короткий вариант GetGumpsCount: число активных серверных гампов.

<a name="entry-api-uo-getgumpcount-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getgumpcount-возвращает"></a>
### Возвращает

int >= 0 — количество окон, не индекс последнего окна. 0 — список пуст.

<a name="entry-api-uo-getgumpcount-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.

<a name="entry-api-uo-getgumpcount-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgumpcount-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetGumpCount();
UO.Print("GetGumpCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpcount-1-проверить-наличие-серверных-окон--прямой-скрипт"></a>
#### 1. Проверить наличие серверных окон — прямой скрипт

**Параметры и ход выполнения:**

- Это количество серверных гампов, а не индекс окна; локальные рюкзак и карта сюда не входят.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

<a name="entry-api-uo-getgumpcount-2-прочитать-идентификаторы-открытых-окон--функция-сценария"></a>
#### 2. Прочитать идентификаторы открытых окон — функция сценария

**Параметры и ход выполнения:**

- Индексы начинаются с нуля. Между вызовами список может измениться, поэтому перед чтением проверяется актуальное количество.

```csharp
return  RunScenario();
 object? RunScenario()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

<a name="entry-api-uo-getgumpcount-3-ожидать-окно-с-ограничением-времени--класс-сценария"></a>
#### 3. Ожидать окно с ограничением времени — класс сценария

**Параметры и ход выполнения:**

- Ожидание ограничено тайм-аутом. Само наличие окна не доказывает, что это нужный гамп; для выбора проверяйте его ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpcount-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgumpcount-uogetgumpcount--uogetgumpcount"></a>
#### `UO.GetGumpCount()` — `UO.GetGumpCount()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGumpCount`](RU-Runtime-Helpers-A#helper-a606847703f4d62d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](RU-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => bridge.GetGumpCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpfulllines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpfulllines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpfulllines) · [English](EN-UO-Commands-09#entry-api-uo-getgumpfulllines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpfulllines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpfulllines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpfulllines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpfulllines) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpfulllines)

<a name="entry-api-uo-getgumpfulllines-uogetgumpfulllines"></a>
## UO.GetGumpFullLines

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgumpfulllines-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetGumpFullLines(object? gumpIndex);
```

Возвращает описания всех живых элементов, в том числе вложенных серверного гампа.

<a name="entry-api-uo-getgumpfulllines-параметры"></a>
### Параметры

- `gumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpfulllines-возвращает"></a>
### Возвращает

Array<string> — описания всех живых элементов, в том числе вложенных. [] — недействительный индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID контроля.

<a name="entry-api-uo-getgumpfulllines-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Описания текущего дерева контролов: тип, page, ID, X/Y, размеры и поддерживаемые поля. Это не сырой пакет серверной разметки.
- При SilentMode=0 непустой результат также добавляется в текстовое окно и открывает его. SetSilentMode(1) оставляет только возврат массива.

<a name="entry-api-uo-getgumpfulllines-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgumpfulllines-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetGumpFullLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpfulllines-1-прочитать-первую-строку--прямой-скрипт"></a>
#### 1. Прочитать первую строку — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс окна. ArrayLength проверяет наличие строки до обращения к lines[0].

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpfulllines-2-обойти-все-строки-без-автоматического-окна--функция-сценария"></a>
#### 2. Обойти все строки без автоматического окна — функция сценария

**Параметры и ход выполнения:**

- SetSilentMode(1) отключает дополнительное текстовое окно. Явный Print в примере всё равно выводит строки.
- i — индекс массива; ID нужной кнопки/переключателя берите из соответствующего описания.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpfulllines-3-прочитать-данные-последнего-открытого-серверного-окна--класс-сценария"></a>
#### 3. Прочитать данные последнего открытого серверного окна — класс сценария

**Параметры и ход выполнения:**

- Количество преобразуется в индекс последнего окна. Данные читаются из загруженного серверного гампа; локальные окна сюда не входят.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpfulllines-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgumpfulllines-uogetgumpfulllinesgumpindex--uogetgumpfulllinesany"></a>
#### `UO.GetGumpFullLines(gumpIndex)` — `UO.GetGumpFullLines(Any)`

**Параметры:** `gumpIndex` (Any)

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-98563d7c34c76b81).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](RU-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpFullLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpFullLines`](RU-Runtime-Helpers-B#helper-b325a22fb70e6175): `bridge.GetGumpFullLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpid"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpid) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpid) · [English](EN-UO-Commands-09#entry-api-uo-getgumpid) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpid) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpid) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpid) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpid) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpid) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpid) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpid)

<a name="entry-api-uo-getgumpid-uogetgumpid"></a>
## UO.GetGumpID

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgumpid-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetGumpID(object? gumpIndex);
```

Читает идентификатор типа окна GumpID по индексу серверного гампа.

<a name="entry-api-uo-getgumpid-параметры"></a>
### Параметры

- `gumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpid-возвращает"></a>
### Возвращает

int — 32-битный идентификатор типа окна GumpID. 0 — недействительный индекс (serial=0 также может присутствовать в самом окне). При установленном старшем бите int отрицателен: используйте Hex(value) для отображения. Это не type предмета и не индекс.

<a name="entry-api-uo-getgumpid-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Для согласованной пары serial/GumpID используйте один GetGumpInfo: поля info[0] и info[1].

<a name="entry-api-uo-getgumpid-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgumpid-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetGumpID(0);
UO.Print("GetGumpID: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpid-1-показать-id-в-hex--прямой-скрипт"></a>
#### 1. Показать ID в hex — прямой скрипт

**Параметры и ход выполнения:**

- 0 — первый индекс серверного списка. Hex сохраняет битовое представление отрицательного int.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpid-2-проверить-границу-списка--функция-сценария"></a>
#### 2. Проверить границу списка — функция сценария

**Параметры и ход выполнения:**

- При неизменном списке count находится за последним индексом, поэтому missing=0. Последний допустимый индекс — count-1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpid-3-найти-открытое-окно-по-известному-id--класс-сценария"></a>
#### 3. Найти открытое окно по известному ID — класс сценария

**Параметры и ход выполнения:**

- 0x999 — пример ID; замените его реальным ID нужного окна. Индекс, ID и serial владельца — разные значения.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpid-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgumpid-uogetgumpidgumpindex--uogetgumpidany"></a>
#### `UO.GetGumpID(gumpIndex)` — `UO.GetGumpID(Any)`

**Параметры:** `gumpIndex` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#helper-928dbd5956640094).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`](RU-Runtime-Helpers-F#helper-f0d69cebbaf39a63): `bridge.GetGumpId(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpserial"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpserial) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpserial) · [English](EN-UO-Commands-09#entry-api-uo-getgumpserial) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpserial) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpserial) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpserial) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpserial) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpserial) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpserial) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpserial)

<a name="entry-api-uo-getgumpserial-uogetgumpserial"></a>
## UO.GetGumpSerial

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgumpserial-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetGumpSerial(object? gumpIndex);
```

Читает serial экземпляра/владельца окна по индексу серверного гампа.

<a name="entry-api-uo-getgumpserial-параметры"></a>
### Параметры

- `gumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpserial-возвращает"></a>
### Возвращает

int — 32-битный serial экземпляра/владельца окна. 0 — недействительный индекс (serial=0 также может присутствовать в самом окне). При установленном старшем бите int отрицателен: используйте Hex(value) для отображения. Это не type предмета и не индекс.

<a name="entry-api-uo-getgumpserial-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Для согласованной пары serial/GumpID используйте один GetGumpInfo: поля info[0] и info[1].

<a name="entry-api-uo-getgumpserial-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgumpserial-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetGumpSerial(0);
UO.Print("GetGumpSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpserial-1-показать-id-в-hex--прямой-скрипт"></a>
#### 1. Показать ID в hex — прямой скрипт

**Параметры и ход выполнения:**

- 0 — первый индекс серверного списка. Hex сохраняет битовое представление отрицательного int.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpserial-2-проверить-границу-списка--функция-сценария"></a>
#### 2. Проверить границу списка — функция сценария

**Параметры и ход выполнения:**

- При неизменном списке count находится за последним индексом, поэтому missing=0. Последний допустимый индекс — count-1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-getgumpserial-3-показать-владельцев-всех-загруженных-серверных-окон--класс-сценария"></a>
#### 3. Показать владельцев всех загруженных серверных окон — класс сценария

**Параметры и ход выполнения:**

- Serial принадлежит серверному окну или его владельцу по контракту команды. Его нельзя использовать вместо индекса гампа.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpserial-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgumpserial-uogetgumpserialgumpindex--uogetgumpserialany"></a>
#### `UO.GetGumpSerial(gumpIndex)` — `UO.GetGumpSerial(Any)`

**Параметры:** `gumpIndex` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-2#helper-28cf92173b32bd1e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](RU-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpshortlines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpshortlines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpshortlines) · [English](EN-UO-Commands-09#entry-api-uo-getgumpshortlines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Français](FR-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpshortlines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpshortlines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpshortlines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpshortlines) · [한국어](KO-UO-Commands-10#entry-api-uo-getgumpshortlines)

<a name="entry-api-uo-getgumpshortlines-uogetgumpshortlines"></a>
## UO.GetGumpShortLines

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgumpshortlines-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetGumpShortLines(object? gumpIndex);
```

Возвращает описания текстовых элементов и кнопок серверного гампа.

<a name="entry-api-uo-getgumpshortlines-параметры"></a>
### Параметры

- `gumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumpshortlines-возвращает"></a>
### Возвращает

Array<string> — описания текстовых элементов и кнопок. [] — недействительный индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID контроля.

<a name="entry-api-uo-getgumpshortlines-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Краткий список исключает декорации без текста и без типа Button; включает радиокнопки.
- При SilentMode=0 непустой результат также добавляется в текстовое окно и открывает его. SetSilentMode(1) оставляет только возврат массива.

<a name="entry-api-uo-getgumpshortlines-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgumpshortlines-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetGumpShortLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumpshortlines-1-прочитать-первую-строку--прямой-скрипт"></a>
#### 1. Прочитать первую строку — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс окна. ArrayLength проверяет наличие строки до обращения к lines[0].

```csharp
var lines = UO.GetGumpShortLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpshortlines-2-обойти-все-строки-без-автоматического-окна--функция-сценария"></a>
#### 2. Обойти все строки без автоматического окна — функция сценария

**Параметры и ход выполнения:**

- SetSilentMode(1) отключает дополнительное текстовое окно. Явный Print в примере всё равно выводит строки.
- i — индекс массива; ID нужной кнопки/переключателя берите из соответствующего описания.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpShortLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpshortlines-3-прочитать-данные-последнего-открытого-серверного-окна--класс-сценария"></a>
#### 3. Прочитать данные последнего открытого серверного окна — класс сценария

**Параметры и ход выполнения:**

- Количество преобразуется в индекс последнего окна. Данные читаются из загруженного серверного гампа; локальные окна сюда не входят.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpShortLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpshortlines-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgumpshortlines-uogetgumpshortlinesgumpindex--uogetgumpshortlinesany"></a>
#### `UO.GetGumpShortLines(gumpIndex)` — `UO.GetGumpShortLines(Any)`

**Параметры:** `gumpIndex` (Any)

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e6c24ae8d103f910).
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](RU-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](RU-Runtime-Helpers-C#helper-c945c64a1da5990f): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumptextlines"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumptextlines) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumptextlines) · [English](EN-UO-Commands-09#entry-api-uo-getgumptextlines) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumptextlines) · [Français](FR-UO-Commands-11#entry-api-uo-getgumptextlines) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumptextlines) · [Español](ES-UO-Commands-10#entry-api-uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumptextlines) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumptextlines) · [한국어](KO-UO-Commands-11#entry-api-uo-getgumptextlines)

<a name="entry-api-uo-getgumptextlines-uogetgumptextlines"></a>
## UO.GetGumpTextLines

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgumptextlines-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetGumpTextLines(object? gumpIndex);
```

Возвращает непустые тексты меток, HTML, полей ввода и подписей переключателей серверного гампа.

<a name="entry-api-uo-getgumptextlines-параметры"></a>
### Параметры

- `gumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

<a name="entry-api-uo-getgumptextlines-возвращает"></a>
### Возвращает

Array<string> — непустые тексты меток, HTML, полей ввода и подписей переключателей. [] — недействительный индекс или отсутствие подходящих элементов. Индекс строки начинается с 0; он не является ID контроля.

<a name="entry-api-uo-getgumptextlines-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Только текст; ButtonID, размеры и структура не включаются. Ничего дополнительно не печатает.
- GetGumpTextLines не открывает текстовое окно.

<a name="entry-api-uo-getgumptextlines-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgumptextlines-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getgumptextlines-1-прочитать-первую-строку--прямой-скрипт"></a>
#### 1. Прочитать первую строку — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс окна. ArrayLength проверяет наличие строки до обращения к lines[0].

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumptextlines-2-обойти-все-строки-без-автоматического-окна--функция-сценария"></a>
#### 2. Обойти все строки без автоматического окна — функция сценария

**Параметры и ход выполнения:**

- SetSilentMode(1) отключает дополнительное текстовое окно. Явный Print в примере всё равно выводит строки.
- i — индекс массива; ID нужной кнопки/переключателя берите из соответствующего описания.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumptextlines-3-прочитать-данные-последнего-открытого-серверного-окна--класс-сценария"></a>
#### 3. Прочитать данные последнего открытого серверного окна — класс сценария

**Параметры и ход выполнения:**

- Количество преобразуется в индекс последнего окна. Данные читаются из загруженного серверного гампа; локальные окна сюда не входят.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumptextlines-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgumptextlines-uogetgumptextlinesgumpindex--uogetgumptextlinesany"></a>
#### `UO.GetGumpTextLines(gumpIndex)` — `UO.GetGumpTextLines(Any)`

**Параметры:** `gumpIndex` (Any)

**Результат:** `dynamic` / `Array`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-e929db72c8b3576f).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](RU-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](RU-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getgumpscount"></a>

[Українська](UO-Commands-12#entry-api-uo-getgumpscount) · [Русский](RU-UO-Commands-12#entry-api-uo-getgumpscount) · [English](EN-UO-Commands-09#entry-api-uo-getgumpscount) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getgumpscount) · [Français](FR-UO-Commands-11#entry-api-uo-getgumpscount) · [Italiano](IT-UO-Commands-10#entry-api-uo-getgumpscount) · [Español](ES-UO-Commands-10#entry-api-uo-getgumpscount) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getgumpscount) · [日本語](JA-UO-Commands-11#entry-api-uo-getgumpscount) · [한국어](KO-UO-Commands-11#entry-api-uo-getgumpscount)

<a name="entry-api-uo-getgumpscount-uogetgumpscount"></a>
## UO.GetGumpsCount

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getgumpscount-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetGumpsCount();
```

Возвращает число активных серверных гампов.

<a name="entry-api-uo-getgumpscount-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getgumpscount-возвращает"></a>
### Возвращает

int >= 0 — количество окон, не индекс последнего окна. 0 — список пуст.

<a name="entry-api-uo-getgumpscount-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.

<a name="entry-api-uo-getgumpscount-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getgumpscount-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getgumpscount-1-проверить-наличие-окон--прямой-скрипт"></a>
#### 1. Проверить наличие окон — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. count=0 означает отсутствие серверных окон в текущем списке.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpscount-2-перечислить-id--функция-сценария"></a>
#### 2. Перечислить ID — функция сценария

**Параметры и ход выполнения:**

- i — индекс с 0. Полученные ID идентифицируют типы окон, а не позиции в списке.
- Если окна меняются во время обхода, список нужно перечитать; count не блокирует интерфейс.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getgumpscount-3-прочитать-крайний-элемент-списка--класс-сценария"></a>
#### 3. Прочитать крайний элемент списка — класс сценария

**Параметры и ход выполнения:**

- count-1 — последний индекс текущего списка, не гарантия самого нового окна. info пуст, если окно исчезло до чтения.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getgumpscount-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getgumpscount-uogetgumpscount--uogetgumpscount"></a>
#### `UO.GetGumpsCount()` — `UO.GetGumpsCount()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-3787d50e993604b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](RU-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gethp"></a>

[Українська](UO-Commands-12#entry-api-uo-gethp) · [Русский](RU-UO-Commands-12#entry-api-uo-gethp) · [English](EN-UO-Commands-10#entry-api-uo-gethp) · [Deutsch](DE-UO-Commands-10#entry-api-uo-gethp) · [Français](FR-UO-Commands-11#entry-api-uo-gethp) · [Italiano](IT-UO-Commands-10#entry-api-uo-gethp) · [Español](ES-UO-Commands-10#entry-api-uo-gethp) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-gethp) · [日本語](JA-UO-Commands-11#entry-api-uo-gethp) · [한국어](KO-UO-Commands-11#entry-api-uo-gethp)

<a name="entry-api-uo-gethp-uogethp"></a>
## UO.GetHP

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gethp-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetHP();
int UO.GetHP(object? id);
```

Читает текущее здоровье из локальной модели.

<a name="entry-api-uo-gethp-параметры"></a>
### Параметры

- `id` — Необязательный объект в показанных формах: serial числом/hex-строкой, self, lasttarget или зарегистрированное имя AddObject. Это не type. Без аргумента читается self. Неизвестный текст в некоторых формах вызывает ошибку преобразования; проверяйте имя перед вызовом.

<a name="entry-api-uo-gethp-возвращает"></a>
### Возвращает

int — значение поля Hits, не процент и не bool. 0 бывает настоящим значением или признаком отсутствующих данных. Нулевой максимум нельзя использовать как делитель. У чужого mobile значения могут быть неизвестны. HP/HitsMax могут содержать относительную шкалу сервера вместо точных очков. HP=0 не доказывает смерть; для этого есть Dead/IsDead.

<a name="entry-api-uo-gethp-поведение"></a>
### Поведение

- Команда не открывает status и не запрашивает обновление сервера. Клиент только читает уже загруженные данные. Не меняет характеристики и не отправляет пакеты.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.
- При чтении объекта World.Get отвергает отсутствующий или IsDestroyed и получается 0. HP/HitsMax читаются у Entity, включая предметы с этими полями; Mana/Stamina — только у Mobile. Без аргумента читается self. Одноимённый вариант без параметров не обязательно имеет вариант с ID: смотрите сигнатуры.
- Чтение без аргументов тоже возвращает 0 для отсутствующего или уничтоженного Player. Это относится и к прямым Mana/Stamina и их максимумам, а не только к формам через World.Get. Присутствующий мёртвый персонаж может сохранять значения.

<a name="entry-api-uo-gethp-пример-csx"></a>
### Пример .csx

```csharp
int hp = UO.GetHP();
UO.Print($"HP = {hp}");
```

<a name="entry-api-uo-gethp-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gethp-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-gethp-1-вывести-значение-своего-персонажа--прямой-скрипт"></a>
#### 1. Вывести значение своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Вызов без аргументов читает self. value сохраняет одно число, Convert.ToString преобразует его только для сообщения.

```csharp
var value = UO.GetHP();
UO.Print("GetHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-gethp-2-применить-значение-в-проверке-или-расчёте--функция-сценария"></a>
#### 2. Применить значение в проверке или расчёте — функция сценария

**Параметры и ход выполнения:**

- Показан прикладной порог или расчёт для этого поля. Числа в условии — настройки примера, не пределы сервера. Перед делением на максимум проверяется его положительность.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetHP();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethp-3-полная-вспомогательная-функция-readvalue--класс-сценария"></a>
#### 3. Полная вспомогательная функция ReadValue — класс сценария

**Параметры и ход выполнения:**

- lasttarget — ранее выбранный объект; Exists проверяет наличие. obj — единственный параметр ReadValue. Функция возвращает число команды без изменений и приведена целиком.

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
            var value = ReadValue("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadValue(dynamic obj)
    {
        return UO.GetHP(obj);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gethp-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gethp-uogethp--uogethp"></a>
#### `UO.GetHP()` — `UO.GetHP()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](RU-Runtime-Helpers-B#helper-b164bb20724f34d7).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](RU-Runtime-Helpers-5#helper-598b9c96f2cbf2d3): `GetHP("self")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP() => GetHP("self");
```

<a name="entry-api-uo-gethp-uogethpid--uogethpany"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Any)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-2#helper-2e7fc7566c0f8715).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](RU-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a name="entry-api-uo-gethp-uogethpid--uogethpinteger"></a>
#### `UO.GetHP(id)` — `UO.GetHP(Integer)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](RU-Runtime-Helpers-9#helper-9edd066e9d76d807).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](RU-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => bridge.GetHP(id);
```

<a name="entry-api-uo-gethp-uogethpid--uogethpstring"></a>
#### `UO.GetHP(id)` — `UO.GetHP(String)`

**Параметры:** `id` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](RU-Runtime-Helpers-5#helper-598b9c96f2cbf2d3).
- [`InjectionScript.Runtime.InjectionApiUO.GetHP`](RU-Runtime-Helpers-9#helper-9edd066e9d76d807): `GetHP(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP(string id) => GetHP(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gethidden"></a>

[Українська](UO-Commands-12#entry-api-uo-gethidden) · [Русский](RU-UO-Commands-12#entry-api-uo-gethidden) · [English](EN-UO-Commands-10#entry-api-uo-gethidden) · [Deutsch](DE-UO-Commands-10#entry-api-uo-gethidden) · [Français](FR-UO-Commands-11#entry-api-uo-gethidden) · [Italiano](IT-UO-Commands-10#entry-api-uo-gethidden) · [Español](ES-UO-Commands-10#entry-api-uo-gethidden) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-gethidden) · [日本語](JA-UO-Commands-11#entry-api-uo-gethidden) · [한국어](KO-UO-Commands-11#entry-api-uo-gethidden)

<a name="entry-api-uo-gethidden-uogethidden"></a>
## UO.GetHidden

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-gethidden-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetHidden();
int UO.GetHidden(object? value);
```

Проверяет скрытность персонажа.

<a name="entry-api-uo-gethidden-параметры"></a>
### Параметры

- `value` — Необязательный объект в показанных формах: serial числом/hex-строкой, self, lasttarget или зарегистрированное имя AddObject. Это не type. Без аргумента читается self. Неизвестный текст в некоторых формах вызывает ошибку преобразования; проверяйте имя перед вызовом.

<a name="entry-api-uo-gethidden-возвращает"></a>
### Возвращает

Числовой флаг int: 1 (условие выполнено), 0 (условие не выполнено). Это числовой флаг: в C# проверяйте result != 0 либо result == 0. Прямое сравнение int с true/false и if (result) недопустимо. 1 — mobile имеет IsHidden, 0 — флага нет или mobile отсутствует. Это серверный флаг, а не видимость за стеной.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="entry-api-uo-gethidden-поведение"></a>
### Поведение

- Читает локальную модель: не открывает target, не запрашивает status, не меняет флаг и не отправляет пакет. Уничтоженный объект считается отсутствующим ещё до удаления записи из словаря.
- Результат — отдельное чтение. Мир может измениться между Exists и следующим вызовом; несколько запросов не образуют атомарный снимок.

<a name="entry-api-uo-gethidden-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-gethidden-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetHidden();
UO.Print("GetHidden: " + Convert.ToString(result));
```

<a name="entry-api-uo-gethidden-1-проверить-собственное-состояние--прямой-скрипт"></a>
#### 1. Проверить собственное состояние — прямой скрипт

**Параметры и ход выполнения:**

- Пустые скобки читают self. active сохраняет результат один раз; true и false задают две ветви. Print только выводит пример сообщения.

```csharp
var active = UO.GetHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethidden-2-выбранный-объект-и-полная-функция-readstate--функция-сценария"></a>
#### 2. Выбранный объект и полная функция ReadState — функция сценария

**Параметры и ход выполнения:**

- lasttarget — ранее выбранный объект. Exists проверяет его наличие. obj — единственный параметр ReadState; функция возвращает результат команды без изменения. Её определение входит в копируемый код.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.GetHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gethidden-3-заметить-изменение-за-полсекунды--класс-сценария"></a>
#### 3. Заметить изменение за полсекунды — класс сценария

**Параметры и ход выполнения:**

- Два вызова без аргументов читают self, UO.Wait(500) задаёт 500 миллисекунд. Сравниваются два снимка; промежуточные переходы могут быть пропущены. Бесконечного ожидания нет.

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
        var before = UO.GetHidden();
        await Delay(500);
        var after = UO.GetHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gethidden-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-gethidden-uogethidden--uogethidden"></a>
#### `UO.GetHidden()` — `UO.GetHidden()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](RU-Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-D#helper-d11307f8bb1ac9c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](RU-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-gethidden-uogethiddenvalue--uogethiddenany"></a>
#### `UO.GetHidden(value)` — `UO.GetHidden(Any)`

**Параметры:** `value` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`](RU-Runtime-Helpers-F#helper-fb415a648c9de4cd).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](RU-Runtime-Helpers-6#helper-6b134ee3752c3ee2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](RU-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](RU-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getignorelist"></a>

[Українська](UO-Commands-12#entry-api-uo-getignorelist) · [Русский](RU-UO-Commands-12#entry-api-uo-getignorelist) · [English](EN-UO-Commands-10#entry-api-uo-getignorelist) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getignorelist) · [Français](FR-UO-Commands-11#entry-api-uo-getignorelist) · [Italiano](IT-UO-Commands-10#entry-api-uo-getignorelist) · [Español](ES-UO-Commands-10#entry-api-uo-getignorelist) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getignorelist) · [日本語](JA-UO-Commands-11#entry-api-uo-getignorelist) · [한국어](KO-UO-Commands-11#entry-api-uo-getignorelist)

<a name="entry-api-uo-getignorelist-uogetignorelist"></a>
## UO.GetIgnoreList

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getignorelist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetIgnoreList();
```

Показывает конкретные ID, добавленные в serial-фильтр через Ignore. Помогает проверить, какие уже обработанные предметы исключены из повторного поиска. Именованные правила type/hue из AddIgnoreList в этот массив не входят.

<a name="entry-api-uo-getignorelist-параметры"></a>
### Параметры

Параметров нет.

<a name="entry-api-uo-getignorelist-возвращает"></a>
### Возвращает

Array<int> — serial из Ignore-списка по возрастанию числового ID. Пустой Array при пустом списке. ID могут уже не существовать в мире; это правила поиска, не список видимых предметов.

<a name="entry-api-uo-getignorelist-поведение"></a>
### Поведение

- Читаются данные, уже загруженные клиентом. Команда не открывает контейнер, не перемещает предметы и не загружает объекты со всего сервера.
- Array — массив с индексами от 0. Сохраняйте его в var, проверяйте ArrayLength перед доступом. Элементы могут исчезнуть из мира после создания снимка: перед действием проверяйте Exists(serial).
- В клиенте набор принадлежит общему состоянию скриптов профиля. Массив является копией: IgnoreOff(serial) снимает одно исключение, IgnoreReset очищает все serial. Они не отключают выбранные правила type/hue; для них нужны SelectIgnoreList, DeleteIgnoreList или ClearIgnoreList. GetContent/GetEquipment и GetWorldItems без аргументов сами этот фильтр не применяют.

<a name="entry-api-uo-getignorelist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getignorelist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getignorelist-1-получить-размер-списка--прямой-скрипт"></a>
#### 1. Получить размер списка — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет; читается снимок явных serial-исключений. Пустой массив не означает, что именованные правила type/hue отсутствуют.
- Длина — число записей/ID. Это не сумма Amount в стопках. Пустой список даёт 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getignorelist-2-обойти-все-найденные-id--функция-сценария"></a>
#### 2. Обойти все найденные ID — функция сценария

**Параметры и ход выполнения:**

- Параметров нет; читается снимок явных serial-исключений. Пустой массив не означает, что именованные правила type/hue отсутствуют.
- items[i] — числовой serial. Hex используется только для вывода. Цикл не обращается за последним индексом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getignorelist-3-проверить-первую-запись-перед-чтением--класс-сценария"></a>
#### 3. Проверить первую запись перед чтением — класс сценария

**Параметры и ход выполнения:**

- Параметров нет; читается снимок явных serial-исключений. Пустой массив не означает, что именованные правила type/hue отсутствуют.
- Проверяются две разные вещи: запись в снимке и существование объекта сейчас. Порядок без явной сортировки не означает близость.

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getignorelist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getignorelist-uogetignorelist--uogetignorelist"></a>
#### `UO.GetIgnoreList()` — `UO.GetIgnoreList()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#helper-4b08700f5a626ef4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](RU-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getinfo"></a>

[Українська](UO-Commands-12#entry-api-uo-getinfo) · [Русский](RU-UO-Commands-12#entry-api-uo-getinfo) · [English](EN-UO-Commands-10#entry-api-uo-getinfo) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getinfo) · [Français](FR-UO-Commands-11#entry-api-uo-getinfo) · [Italiano](IT-UO-Commands-10#entry-api-uo-getinfo) · [Español](ES-UO-Commands-10#entry-api-uo-getinfo) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getinfo) · [日本語](JA-UO-Commands-11#entry-api-uo-getinfo) · [한국어](KO-UO-Commands-11#entry-api-uo-getinfo)

<a name="entry-api-uo-getinfo-uogetinfo"></a>
## UO.GetInfo

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getinfo-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
string UO.GetInfo(object? arg);
```

Возвращает имя персонажа только для точного селектора character.

<a name="entry-api-uo-getinfo-параметры"></a>
### Параметры

- `arg` — string. Точное регистрозависимое значение character вызывает GetName("self"); любое другое значение не распознаётся.

<a name="entry-api-uo-getinfo-возвращает"></a>
### Возвращает

string — имя своего персонажа для character; строковый литерал UNKNOWN для всех остальных аргументов. При отсутствии персонажа имя может быть пустым.

<a name="entry-api-uo-getinfo-поведение"></a>
### Поведение

- Сравнение StringComparison.Ordinal регистрозависимо. Поддерживается только селектор character. Команда не отправляет сетевых запросов: она читает имя из локальной модели персонажа. Окно FillInfoWindow управляется отдельно.

<a name="entry-api-uo-getinfo-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getinfo-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="entry-api-uo-getinfo-1-имя-персонажа--прямой-скрипт"></a>
#### 1. Имя персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Точный литерал character читает self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="entry-api-uo-getinfo-2-другой-регистр--функция-сценария"></a>
#### 2. Другой регистр — функция сценария

**Параметры и ход выполнения:**

- Character не совпадает и возвращает UNKNOWN.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="entry-api-uo-getinfo-3-неизвестный-селектор--класс-сценария"></a>
#### 3. Неизвестный селектор — класс сценария

**Параметры и ход выполнения:**

- profile не поддерживается этой реализацией.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getinfo-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getinfo-uogetinfoarg--uogetinfostring"></a>
#### `UO.GetInfo(arg)` — `UO.GetInfo(String)`

**Параметры:** `arg` (String)

**Результат:** `string` / `String`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetInfo`](RU-Runtime-Helpers-F#helper-f4bc12154782bfdc).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](RU-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getint"></a>

[Українська](UO-Commands-12#entry-api-uo-getint) · [Русский](RU-UO-Commands-12#entry-api-uo-getint) · [English](EN-UO-Commands-10#entry-api-uo-getint) · [Deutsch](DE-UO-Commands-10#entry-api-uo-getint) · [Français](FR-UO-Commands-11#entry-api-uo-getint) · [Italiano](IT-UO-Commands-10#entry-api-uo-getint) · [Español](ES-UO-Commands-10#entry-api-uo-getint) · [繁體中文](ZH-TW-UO-Commands-09#entry-api-uo-getint) · [日本語](JA-UO-Commands-11#entry-api-uo-getint) · [한국어](KO-UO-Commands-11#entry-api-uo-getint)

<a name="entry-api-uo-getint-uogetint"></a>
## UO.GetInt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

<a name="entry-api-uo-getint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.GetInt();
int UO.GetInt(object? objID);
```

Читает текущий интеллект (Intelligence, INT) персонажа.

<a name="entry-api-uo-getint-параметры"></a>
### Параметры

- `objID` — ObjID только в показанной форме с одним аргументом: serial персонажа числом, десятичной/0x hex-строкой, "self", "lasttarget" или именем AddObject. Выбирает объект, не graphic/type. Без аргумента читается текущий персонаж.

<a name="entry-api-uo-getint-возвращает"></a>
### Возвращает

int — текущие очки характеристики, 0..65535 в модели клиента; не процент, ID, навык, режим блокировки или bool. 0 также означает отсутствие/удаление персонажа или недоступный объект. Сравнивайте с числовым требованием, не == true. Это не предел характеристики и не гарантированное базовое значение без модификаторов.

<a name="entry-api-uo-getint-поведение"></a>
### Поведение

- Поддерживаются () для self и (ObjID) для явного объекта. Других необязательных аргументов нет.
- Читает Player.Intelligence, если Player существует и не уничтожен; иначе 0. Присутствующий мёртвый персонаж не является удалённым объектом. Характеристика не вычисляется из HP, маны или выносливости.
- GetStr/GetInt/GetDex принимают ObjID. Данные PlayerMobile доступны только для self; для другого serial — 0, даже для загруженного mobile. Чужая характеристика не подставляется и не угадывается.
- Invoke читает на игровом потоке с возможностью отменить ожидание скриптом. Не запрашивает status, не открывает target, не посылает пакет, не меняет характеристику и не добавляет задержку.
- Каждый вызов читает локальные данные заново. Переменная хранит снимок; отдельные чтения могут получить разные обновления сервера. Ненулевой результат не проверяет подключение. Ноль может быть значением либо отсутствием данных.
- C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool. `UO.Int()`, `UO.Intelligence()`, `UO.GetInt()`, `UO.GetIntelligence()`.
- ExecuteClientApiCompatibility.Arg сначала разрешает имя объекта, затем преобразует число. Неизвестная нечисловая строка вызывает ошибку преобразования, не прицел. double приводится к int, Array/void — к 0. Для выбора персонажа используйте корректный serial, не такие преобразования.

<a name="entry-api-uo-getint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="entry-api-uo-getint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.GetInt();
UO.Print("GetInt: " + Convert.ToString(result));
```

<a name="entry-api-uo-getint-1-прочитать-и-вывести-очки--прямой-скрипт"></a>
#### 1. Прочитать и вывести очки — прямой скрипт

**Параметры и ход выполнения:**

- value сохраняет числовой результат; Convert.ToString лишь форматирует его для журнала. Аргументов и действия персонажа нет.

```csharp
var value = UO.GetInt();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="entry-api-uo-getint-2-сравнить-два-снимка--функция-сценария"></a>
#### 2. Сравнить два снимка — функция сценария

**Параметры и ход выполнения:**

- before и after разделяет 1000 мс; UO.Wait добавлен в пример. change=after-before бывает положительным, нулевым или отрицательным. Сам по себе он не различает все промежуточные обновления и выход из мира.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetInt();
    await Delay(1000);
    var after = UO.GetInt();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getint-3-полная-функция-проверки-требования--класс-сценария"></a>
#### 3. Полная функция проверки требования — класс сценария

**Параметры и ход выполнения:**

- minimum=80 — пример требования, не предел клиента. AttributeAtLeast(minimum) отвергает отсутствующего персонажа, один раз читает характеристику и возвращает bool: true или false по условию >= minimum. Логическое значение даёт сравнение, не сама характеристика.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetInt();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getint-4-выбрать-персонажа-по-serial-и-имени-объекта--прямой-скрипт"></a>
#### 4. Выбрать персонажа по serial и имени объекта — прямой скрипт

**Параметры и ход выполнения:**

- id — результат UO.Self(), не type. AddObject сохраняет ID под именем statSubject без прицела, поскольку второй аргумент указан. Оба вызова выбирают одного персонажа, но чтения не атомарны.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetInt(id);
    var byName = UO.GetInt("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="entry-api-uo-getint-uogetint--uogetint"></a>
#### `UO.GetInt()` — `UO.GetInt()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`](RU-Runtime-Helpers-3#helper-32d7aea6182bd4ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](RU-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

**Создание API:** Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getint-uogetintobjid--uogetintany"></a>
#### `UO.GetInt(objID)` — `UO.GetInt(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#helper-7cb9ade25d5acaf0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](RU-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](RU-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


