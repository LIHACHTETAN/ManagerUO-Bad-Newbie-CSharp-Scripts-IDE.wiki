[Українська](UO-Topic-movement-Part-2) · [Русский](RU-UO-Topic-movement-Part-2) · [English](EN-UO-Topic-movement-Part-2) · [Deutsch](DE-UO-Topic-movement-Part-2) · [Français](FR-UO-Topic-movement-Part-2) · [Italiano](IT-UO-Topic-movement-Part-2) · [Español](ES-UO-Topic-movement-Part-2) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2) · [日本語](JA-UO-Topic-movement-Part-2) · [한국어](KO-UO-Topic-movement-Part-2)

# Рух персонажа — 2

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

## Частини довідника

[1](UO-Topic-movement) · [2](UO-Topic-movement-Part-2)

## Повний опис команд

---

<a name="uo-newmovexy"></a>
## UO.NewMoveXY

[Українська](UO-Topic-movement-Part-2#uonewmovexy) · [Русский](RU-UO-Topic-movement-Part-2#uonewmovexy) · [English](EN-UO-Topic-movement-Part-2#uonewmovexy) · [Deutsch](DE-UO-Topic-movement-Part-2#uonewmovexy) · [Français](FR-UO-Topic-movement-Part-2#uonewmovexy) · [Italiano](IT-UO-Topic-movement-Part-2#uonewmovexy) · [Español](ES-UO-Topic-movement-Part-2#uonewmovexy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uonewmovexy) · [日本語](JA-UO-Topic-movement-Part-2#uonewmovexy) · [한국어](KO-UO-Topic-movement-Part-2#uonewmovexy)

<a name="uo-newmovexy-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors, object? stopOnStuck);
```

Переміщає персонажа до X/Y, чекає закінчення та перевіряє досягнення мети; підтримує додаткові обмеження та callback.

<a name="uo-newmovexy-параметри"></a>
### Параметри

- `xdst` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `ydst` - Світова координата Y призначення, 0..65535.
- `optimized` - true - звичайний режим пошуку та перевірки шляху вперед; false — зменшена евристика та перевірка найближчого кроку. false не вимикає обхід перешкод.
- `accuracy` — Допуск X і Y у клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.
- `running` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.
- `timeout` — необов'язкова межа очікування в мілісекундах; відсутній аргумент, 0 та негативне значення означають відсутність цієї додаткової межі.
- `maxSteps` — Необов'язкова межа помічених змін позиції, не мережних пакетів. 0/негативне/відсутність — без цього ліміту. Між опитуваннями може пройти кілька кроків, тому це не точний лічильник клітин.
- `maxDistance` — Необов'язкова межа вихідної відстані max(abs(dx),abs(dy)) до мети. 0/відсутність відключають його. Це не дозволене відхилення при обході та не довжина знайденого шляху.
- `accuracyZ` — Допуск висоти: abs(фактична Z - потрібна Z), обмежується 0..255. Нуль потребує точної висоти; 255 практично відключає обмеження Z. Для NewMoveXY цільовий Z дорівнює Z персонажа під час виклику; за промовчанням допуск 255.
- `avoidMobiles` — Необов'язковий прапор: true забороняє прохід крізь персонажів, що враховуються; false дозволяє спробу. Без аргументу використовується moveThroughNPC. Сервер може заборонити прохід.
- `openDoors` — Необов'язковий прапор відчинення дверей по дорозі. Без аргументу використовується moveOpenDoor; true не надає доступу до замкнених дверей.
- `stopOnStuck` — true завершує рух з 0, якщо після планування приблизно 1000 мс не змінювалися X/Y/Z. Активні порції пошуку та перерахунку скидають цей таймер; окремий timeout продовжує діяти. За замовчуванням false.

<a name="uo-newmovexy-повернене-значення"></a>
### Повернене значення

int 1 — наприкінці перевірки персонаж перебуває у заданому допуску X/Y/Z, зокрема коли був там до виклику. int 0 — неприпустимі координати, відмова запуску, недосягнута точка або умова зупинки, що спрацювала. Це не число кроків та не serial; при аварійному скасуванні процедура переривається замість звичайного повернення 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-newmovexy-поведінка"></a>
### Поведінка

- Повний маршрут A* будується до першого кроку, короткими порціями між оновленнями клієнта. За Optimized=true перевіряються наступні 4 клітинки шляху; за false — найближчий крок. Це перевірка вже розрахованого шляху, не дальність усього маршруту й не повзунки обходу під час руху мишею.
- Відмова сервера DenyWalk або нова перешкода запитує перерахунок від поточної позиції після завершення черги кроків. Число повторів та частота перерахунку обмежені; відсутність шляху може завершити рух з 0.
- Маршрут належить процедурі, що запустила: її аварійна зупинка скасовує автоматичний шлях, що залишився. Якщо інший запуск або користувач замінив маршрут, скасування колишнього власника новий маршрут не торкається. Вже надіслані кроки не відгукуються.
- SetBadLocation та SetBadObject застосовуються як знімок заборон поточного runtime при запуску маршруту. Вони зберігаються за його внутрішньому перерахунку. Зміна чи очищення списків впливає на наступний маршрут, а не переписує той, що вже виконується.
- Для дальності використовується UO.LimitMove: 2000 за промовчанням, 0 — без межі. Прихованих меж 4096 кроків/вузлів та 10000 вузлів немає. Робота розбита на порції з можливістю Stop. GetPathArray враховує числовий поріг moveThroughNPC і налаштування moveOpenDoor.
- timeout відраховується після прийняття запиту та включає наступні порції пошуку та перерахунку. stopOnStuck не вважає працюючий пошук застряганням персонажа; після завершення планування відсутність змін позиції знову враховується. Підсумковий 1/0 перевіряє фактичні координати, а не лише готовність шляху.
- Результат враховує локальну позицію клієнта; наступна серверна корекція все ще можлива. Запуск конкуруючих команд руху із різних процедур змінює загальний маршрут персонажа.
- Налаштування moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost і moveBetweenTwoCorners впливають на виконання. Явні avoidMobiles/openDoors замінюють відповідні значення для цього дзвінка.
- Результат 0 не повідомляє точну причину. Перевіряйте координати, з'єднання, витривалість та журнал; не повторюйте рух нескінченно без UO.Wait та ліміту спроб.
- Основний bridge фіксує номер запиту, екземпляри гравця/Pathfinder/карти та індекс картки. Новий запит, зміна контексту або остаточна відмова дають 0; Перевірка повторюється після читання координат та останнього callback. Timeout, maxSteps та callback=0 зупиняють лише збережений запит, не новий чужий маршрут. Тимчасовий Blocked при ще активному відновленні не втрачає володіння: очікування продовжується. Для зовнішнього legacy-bridge без IApiMovementOwnershipBridge збережено колишній сумісний механізм.
- Загальний Pathfinder зберігає до 8 тимчасових заборон спрямованості X/Y/Z на 2000 мс, лише якщо відхилений рух відповідного активного запиту. Ротація, невідома послідовність, повторна синхронізація та старий/чужий запит не створюють такої заборони. Новий зовнішній запит і втрата контексту карти/програвача очищає їх. Пошук завантаженої геометрії намагається обійти перехід; це не знання всіх перешкод на сервері. Без зміни X/Y/Z гравця дозволено внутрішні перерахунки до 8 з паузою щонайменше 40 мс. Немає повного шляху або цей бюджет вичерпано – маршрут закінчується. Потім завдання координат завершується після обробки поданих кроків; mobile-Follow може повторити спробу через затримку.

Callback кроку у C# явно реєструється через RegisterStepCallback(name, Func<int,int,int,bool>) або Func<int,int,int,int>. Координати x/y/z передаються як int; false/0 зупиняє маршрут, true/ненульове число продовжує. Реєстрація діє у поточному виконанні та звільняється разом із ним.

<a name="uo-newmovexy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-newmovexy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.NewMoveXY((UO.GetX() + 3), UO.GetY(), true, 0, false);
UO.Print("NewMoveXY: " + Convert.ToString(result));
```

<a name="uo-newmovexy-1-дійти-до-сусідньої-точки-та-перевірити-результат--прямий-скрипт"></a>
#### 1. Дійти до сусідньої точки та перевірити результат — прямий скрипт

**Параметри та порядок виконання:**

- x/y - світова мета; Optimized=true, Accuracy=0 вимагають точних X/Y, Running=false задає ходьбу.
- ok — int 1 або 0, а не кількість пройдених клітин. Ціль повинна бути доступна на поточній карті.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-newmovexy-2-біг-з-межею-часу-та-відстані--функція-сценарію"></a>
#### 2. Біг з межею часу та відстані – функція сценарію

**Параметри та порядок виконання:**

- 1445/1690 - приклад мети; Accuracy=1 дозволяє зупинку поряд. Running = true. StepCallback=0 відключає callback.
- timeout=5000 мс; maxSteps=100 спостережуваних переміщень; maxDistance=30 перевіряється від вихідної точки.
- AccuracyZ=255 не вимагає поверху; avoidMobiles=true, openDoors=true, stopOnStuck=true включають ці умови.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

<a name="uo-newmovexy-3-перевіряти-витривалість-у-callback---клас-сценарію"></a>
#### 3. Перевіряти витривалість у callback - клас сценарію

**Параметри та порядок виконання:**

- StepCallback="AfterStep" отримує три координати. Реєстрація RegisterStepCallback пов'язує ім'я з bool-делегатом. При Stamina <= 10 він повертає false і припиняє рух; true продовжує маршрут.
- timeout=5000 мс обмежує очікування. Callback викликається після поміченого зміни, а чи не гарантовано кожен мережевий крок; не виконуйте в ньому довге очікування або новий маршрут.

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
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

<a name="uo-newmovexy-4-gotopoint-повний-код-допоміжної-функції-та-main---прямий-скрипт"></a>
#### 4. GoToPoint: повний код допоміжної функції та Main - прямий скрипт

**Параметри та порядок виконання:**

- GoToPoint — допоміжна функція цього прикладу. Її чотири параметри x/y/accuracy/running описані над оголошенням функції; повне тіло функції знаходиться в тому ж копіюваному блоці.
- Main обчислює ціль і викликає GoToPoint. Вона додає optimized=true, callback=0, timeout=8000 та maxSteps=100, викликає NewMoveXY один раз і передає повернутий int назад у Main.
- NewMoveXY є вбудованою командою клієнта. Її пошук A*, перевірка прохідності та обробка серверних кроків реалізовані в клієнті, а не додаткових прихованих процедур цього скрипту.
- У цьому прикладі callback вимкнено. Якщо в іншому прикладі задається ім'я callback або викликається додаткова функція скрипта, її визначення також має бути наведене цілком.
- У C# перевіряйте if (reached != 0); числовий результат 0 означає неуспіх. Пряме порівняння int з bool неприпустиме. Аварійне скасування перериває виконання і має повертати false.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-newmovexy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running--uonewmovexyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running)` — `UO.NewMoveXY(Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback--uonewmovexyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout--uonewmovexyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps--uonewmovexyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance--uonewmovexyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz--uonewmovexyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles--uonewmovexyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles-opendoors--uonewmovexyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles, openDoors)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles-opendoors-stoponstuck--uonewmovexyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles, openDoors, stopOnStuck)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any), `openDoors` (Any), `stopOnStuck` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregister-newmovexy).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-opendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uoopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uoopendoor) · [English](EN-UO-Topic-movement-Part-2#uoopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uoopendoor) · [Français](FR-UO-Topic-movement-Part-2#uoopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uoopendoor) · [Español](ES-UO-Topic-movement-Part-2#uoopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uoopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uoopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uoopendoor)

<a name="uo-opendoor-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.OpenDoor();
```

Запитує відчинення дверей перед персонажем.

<a name="uo-opendoor-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-opendoor-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-opendoor-поведінка"></a>
### Поведінка

- OpenDoor викликає GameActions.OpenDoor через Invoke. Serial двері не приймається; пошук та правила відкриття належать GameActions/серверу.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-opendoor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-opendoor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує відчинення дверей перед персонажем.

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- OpenDoor викликає GameActions.OpenDoor через Invoke. Serial двері не приймається; пошук та правила відкриття належать GameActions/серверу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opendoor-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opendoor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeopendoor): `bridge.OpenDoor()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-pmove"></a>
## UO.PMove

PMove очікує завершення звичайного пошуку шляху. Форма X/Y перевіряє точні X/Y, форма X/Y/Z також вимагає вказану висоту. Результат void; успіх перевіряйте за фактичними координатами. Для числового результату використовуйте NewMoveXY або MoveXYZ. Неявної межі 30 секунд немає.

[UO.PMove](API-UO-PMove)

<a name="uo-predicteddirection"></a>
## UO.PredictedDirection
[Українська](UO-Topic-movement-Part-2#uopredicteddirection) · [Русский](RU-UO-Topic-movement-Part-2#uopredicteddirection) · [English](EN-UO-Topic-movement-Part-2#uopredicteddirection) · [Deutsch](DE-UO-Topic-movement-Part-2#uopredicteddirection) · [Français](FR-UO-Topic-movement-Part-2#uopredicteddirection) · [Italiano](IT-UO-Topic-movement-Part-2#uopredicteddirection) · [Español](ES-UO-Topic-movement-Part-2#uopredicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uopredicteddirection) · [日本語](JA-UO-Topic-movement-Part-2#uopredicteddirection) · [한국어](KO-UO-Topic-movement-Part-2#uopredicteddirection)

<a name="uo-predicteddirection-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedDirection();
```

Читає прогнозовану сторону напряму після вже поставлених у чергу кроків персонажа.

<a name="uo-predicteddirection-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predicteddirection-повернене-значення"></a>
### Повернене значення

int напрямки 0..7, без біта бігу. 0 - північ чи відсутність персонажа.

<a name="uo-predicteddirection-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- Напрямки світу: 0 північ, 1 північний схід, 2 схід, 3 південний схід, 4 південь, 5 південний захід, 6 захід, 7 північний захід. Ізометричний екран. Direction.Mask прибирає прапор бігу; швидкість не повертається.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predicteddirection-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predicteddirection-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predicteddirection-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predicteddirection-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
#### `UO.PredictedDirection()` — `UO.PredictedDirection()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-18).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(3)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement-Part-2#uopredictedx) · [Русский](RU-UO-Topic-movement-Part-2#uopredictedx) · [English](EN-UO-Topic-movement-Part-2#uopredictedx) · [Deutsch](DE-UO-Topic-movement-Part-2#uopredictedx) · [Français](FR-UO-Topic-movement-Part-2#uopredictedx) · [Italiano](IT-UO-Topic-movement-Part-2#uopredictedx) · [Español](ES-UO-Topic-movement-Part-2#uopredictedx) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uopredictedx) · [日本語](JA-UO-Topic-movement-Part-2#uopredictedx) · [한국어](KO-UO-Topic-movement-Part-2#uopredictedx)

<a name="uo-predictedx-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedX();
```

Читає прогнозовану координату X після вже поставлених у чергу кроків персонажа.

<a name="uo-predictedx-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedx-повернене-значення"></a>
### Повернене значення

int X у клітинках картки. 0 - допустима координата або відсутність персонажа.

<a name="uo-predictedx-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedx-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedx-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedx-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedx-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-predictedx-uopredictedx--uopredictedx"></a>
#### `UO.PredictedX()` — `UO.PredictedX()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-13).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement-Part-2#uopredictedy) · [Русский](RU-UO-Topic-movement-Part-2#uopredictedy) · [English](EN-UO-Topic-movement-Part-2#uopredictedy) · [Deutsch](DE-UO-Topic-movement-Part-2#uopredictedy) · [Français](FR-UO-Topic-movement-Part-2#uopredictedy) · [Italiano](IT-UO-Topic-movement-Part-2#uopredictedy) · [Español](ES-UO-Topic-movement-Part-2#uopredictedy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uopredictedy) · [日本語](JA-UO-Topic-movement-Part-2#uopredictedy) · [한국어](KO-UO-Topic-movement-Part-2#uopredictedy)

<a name="uo-predictedy-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedY();
```

Читає прогнозовану координату Y після вже поставлених у чергу кроків персонажа.

<a name="uo-predictedy-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedy-повернене-значення"></a>
### Повернене значення

int Y у клітинках картки. 0 - допустима координата або відсутність персонажа.

<a name="uo-predictedy-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedy-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-predictedy-uopredictedy--uopredictedy"></a>
#### `UO.PredictedY()` — `UO.PredictedY()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-13).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement-Part-2#uopredictedz) · [Русский](RU-UO-Topic-movement-Part-2#uopredictedz) · [English](EN-UO-Topic-movement-Part-2#uopredictedz) · [Deutsch](DE-UO-Topic-movement-Part-2#uopredictedz) · [Français](FR-UO-Topic-movement-Part-2#uopredictedz) · [Italiano](IT-UO-Topic-movement-Part-2#uopredictedz) · [Español](ES-UO-Topic-movement-Part-2#uopredictedz) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uopredictedz) · [日本語](JA-UO-Topic-movement-Part-2#uopredictedz) · [한국어](KO-UO-Topic-movement-Part-2#uopredictedz)

<a name="uo-predictedz-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.PredictedZ();
```

Читає прогнозовану висоту Z після поставлених у чергу кроків персонажа.

<a name="uo-predictedz-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-predictedz-повернене-значення"></a>
### Повернене значення

int Z, знакова висота - 128..127; негативне значення зберігається. 0 - допустима висота або відсутність персонажа.

<a name="uo-predictedz-поведінка"></a>
### Поведінка

- Тільки показана у синтаксисі функція UO без аргументів. Немає параметрів target, serial, type, мети, дистанції або timeout. Число не bool, ID або запис tile: 1 не означає досягнення мети.
- GetEndPosition читає X/Y/Z/напрямок останнього вже доданого Mobile.Step. При порожній черзі читає поточне положення/напрямок персонажа. Це читання O(1): крок не витягується, рух та пакет не відправляються, маршрут не розраховується, досягнення команда не чекає.
- X і Y — координати світу/карти, не пікселі гампа контейнера. Z — висота, не номер поверху. Повертається один компонент, не масив і не кінцева ціль усього маршруту.
- Це локальний прогноз, що не підтверджене прибуття. Нові/завершені кроки, відмова сервера, очищення черги або телепорт можуть його змінити. Окремі виклики компонентів не є атомарними; збіг X не доводить збіг Y/Z або підтвердження сервера.
- Invoke виконує читання на ігровому потоці; з робочого потоку очікується обробка запиту менеджером. Скасування скрипта перериває очікування. Паузи та додаткові запити мережі не додаються.
- Зовнішні реалізації IApiBridge без IPredictedMovementBridge зберігають запасне читання поточних координат/напряму. Classic UO реалізує інтерфейс з урахуванням черги.

<a name="uo-predictedz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-predictedz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1-прочитати-один-компонент---прямий-скрипт"></a>
#### 1. Прочитати один компонент - прямий скрипт

**Параметри та порядок виконання:**

- predicted зберігає один виклик без аргументів; Convert.ToString форматує число для журналу.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2-спостерігати-зміну-прогнозу--функція-сценарію"></a>
#### 2. Спостерігати зміну прогнозу – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait(100) призупиняє приклад на 100 мс. before і after можуть збігтися навіть за проміжному русі; ці читання рух не запускають.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedz-3-повна-функція-порівняння---клас-сценарію"></a>
#### 3. Повна функція порівняння - клас сценарію

**Параметри та порядок виконання:**

- expected - приклад координати/висоти/напряму, не аргумент нативної команди. PredictionEquals перевіряє UO.Self(), читає значення один раз і повертає 1 (умова виконано) при рівності, інакше 0 (умова не виконано). Весь код функції показано нижче Main. Збіг одного компонента означає прибуття.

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedz-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-predictedz-uopredictedz--uopredictedz"></a>
#### `UO.PredictedZ()` — `UO.PredictedZ()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-22).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uosetrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uosetrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uosetrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uosetrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uosetrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uosetrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uosetrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uosetrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uosetrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uosetrunmounttimer)

<a name="uo-setrunmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetRunMountTimer(object? value);
```

Задає інтервал кроку бігу верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="uo-setrunmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 100..2000; менші значення, включаючи 0 і негативні, піднімаються до 100, великі зменшуються до 2000.

<a name="uo-setrunmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetRunMountTimer(). Не підтвердження кроку сервером.

<a name="uo-setrunmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу верхи. Стандартне та мінімально дозволене значення - 100 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-setrunmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setrunmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 100 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
#### 2. Тимчасово уповільнити один запит руху – функція сценарію

**Параметри та порядок виконання:**

- Value=200 додає 100 мс до стандартного інтервалу. Зміна діє тільки на бігу верхи. Наприклад, виберіть вільний напрямок.
- UO.Step отримує Direction=2 та Running=true. Код 7 може означати лише поворот; інші коди не є true/false. `finally` відновлює попереднє налаштування при звичайному завершенні або обробці помилки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrunmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
#### 3. Перевірити захист від малого значення - клас сценарію

**Параметри та порядок виконання:**

- Після Value=1 applied дорівнює 100. Приклад не рухає персонажа та відновлює вихідний інтервал.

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrunmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-17).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uosetrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uosetrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uosetrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uosetrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uosetrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uosetrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uosetrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uosetrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uosetrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uosetrununmounttimer)

<a name="uo-setrununmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetRunUnmountTimer(object? value);
```

Задає інтервал кроку бігу пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="uo-setrununmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 200..2000; менші значення, включаючи 0 і негативні, піднімаються до 200, великі зменшуються до 2000.

<a name="uo-setrununmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetRunUnmountTimer(). Не підтвердження кроку сервером.

<a name="uo-setrununmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу пішки. Стандартне та мінімально дозволене значення - 200 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-setrununmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setrununmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 200 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
#### 2. Тимчасово уповільнити один запит руху – функція сценарію

**Параметри та порядок виконання:**

- Value=300 додає 100 мс до стандартного інтервалу. Зміна діє тільки на бігу пішки. Наприклад, виберіть вільний напрямок.
- UO.Step отримує Direction=2 та Running=true. Код 7 може означати лише поворот; інші коди не є true/false. `finally` відновлює попереднє налаштування при звичайному завершенні або обробці помилки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrununmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
#### 3. Перевірити захист від малого значення - клас сценарію

**Параметри та порядок виконання:**

- Після Value=1 applied дорівнює 200. Приклад не рухає персонажа та відновлює вихідний інтервал.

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrununmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uosetwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uosetwalkmounttimer)

<a name="uo-setwalkmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetWalkMountTimer(object? value);
```

Задає інтервал кроку ходьби верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="uo-setwalkmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 200..2000; менші значення, включаючи 0 і негативні, піднімаються до 200, великі зменшуються до 2000.

<a name="uo-setwalkmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetWalkMountTimer(). Не підтвердження кроку сервером.

<a name="uo-setwalkmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму ходьби верхи. Стандартне та мінімально дозволене значення - 200 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-setwalkmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setwalkmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 200 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
#### 2. Тимчасово уповільнити один запит руху – функція сценарію

**Параметри та порядок виконання:**

- Value=300 додає 100 мс до стандартного інтервалу. Зміна діє лише на ходьби верхи. Наприклад, виберіть вільний напрямок.
- UO.Step отримує Direction=2 та Running=false. Код 7 може означати лише поворот; інші коди не є true/false. `finally` відновлює попереднє налаштування при звичайному завершенні або обробці помилки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
#### 3. Перевірити захист від малого значення - клас сценарію

**Параметри та порядок виконання:**

- Після Value=1 applied дорівнює 200. Приклад не рухає персонажа та відновлює вихідний інтервал.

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
#### `UO.SetWalkMountTimer(value)` — `UO.SetWalkMountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-30).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uosetwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uosetwalkunmounttimer)

<a name="uo-setwalkunmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetWalkUnmountTimer(object? value);
```

Задає інтервал кроку пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="uo-setwalkunmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 400..2000; менші значення, включаючи 0 і негативні, піднімаються до 400, великі зменшуються до 2000.

<a name="uo-setwalkunmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetWalkUnmountTimer(). Не підтвердження кроку сервером.

<a name="uo-setwalkunmounttimer-поведінка"></a>
### Поведінка

- Налаштування стосується режиму ходьби пішки. Стандартне та мінімально дозволене значення - 400 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-setwalkunmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setwalkunmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 400 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
#### 2. Тимчасово уповільнити один запит руху – функція сценарію

**Параметри та порядок виконання:**

- Value=500 додає 100 мс до стандартного інтервалу. Зміна діє лише на ходьби пішки. Наприклад, виберіть вільний напрямок.
- UO.Step отримує Direction=2 та Running=false. Код 7 може означати лише поворот; інші коди не є true/false. `finally` відновлює попереднє налаштування при звичайному завершенні або обробці помилки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkunmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
#### 3. Перевірити захист від малого значення - клас сценарію

**Параметри та порядок виконання:**

- Після Value=1 applied дорівнює 400. Приклад не рухає персонажа та відновлює вихідний інтервал.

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkunmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
#### `UO.SetWalkUnmountTimer(value)` — `UO.SetWalkUnmountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-14).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-step"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uostep) · [Русский](RU-UO-Topic-movement-Part-2#uostep) · [English](EN-UO-Topic-movement-Part-2#uostep) · [Deutsch](DE-UO-Topic-movement-Part-2#uostep) · [Français](FR-UO-Topic-movement-Part-2#uostep) · [Italiano](IT-UO-Topic-movement-Part-2#uostep) · [Español](ES-UO-Topic-movement-Part-2#uostep) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uostep) · [日本語](JA-UO-Topic-movement-Part-2#uostep) · [한국어](KO-UO-Topic-movement-Part-2#uostep)

<a name="uo-step-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.Step(object? direction, object? running);
```

Запитує одиночний крок/поворот і, якщо був відправлений крок, чекає на підтвердження сервера.

<a name="uo-step-параметри"></a>
### Параметри

- `direction` - Напрямок 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Реалізація застосовує побітове &7; використовуйте 0..7 для ясності.
- `running` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.

<a name="uo-step-повернене-значення"></a>
### Повернене значення

int: 7 - підтверджений крок або виконаний тільки поворот; 5 - сервер відхилив крок; 4 — закінчилося очікування підтвердження (до 10000 мс); 3 - крок заблокований клієнтом; 2 - черга переповнена; 0 — загальна відмова, вимкнення або недостатня витривалість. Це не true/false: наприклад, ненульовий код 5 означає відмову.

<a name="uo-step-поведінка"></a>
### Поведінка

- Одна команда спочатку може повернути персонажа; це не обов'язково переміщення наступної клітини.
- Враховуються moveCheckStamina, moveExitOnDisconnect та moveOpenDoor. Серверна заборона та локальна перешкода різняться.
- Не повторюйте команду в циклі без аналізу результату та UO.Wait: черга руху та швидкість сервера обмежені.
- QueueStep на ігровому потоці перевіряє гравця, з'єднання, напрямок, чергу, темп та локальну прохідність. Перед Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence та Walker; потім повертає Result разом із цим знімком. Step і чекаючий StepControlled перевіряють тільки цю збережену пару, а не загальні поля наступного запиту; заміна гравця/Walker припиняє очікування загальною відмовою. Підтвердження іншої чергової команди не підтверджує цього кроку. Поворот без переміщення залишається окремим випадком.

<a name="uo-step-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-step-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-step-1-крок-на-схід--прямий-скрипт"></a>
#### 1. Крок на схід – прямий скрипт

**Параметри та порядок виконання:**

- Direction=2 — E, Running=false — крок.
- Перевіряється точний код 7; Для підтвердження переміщення порівняйте X/Y до та після.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-2-відрізнити-поворот-від-переміщення--функція-сценарію"></a>
#### 2. Відрізнити поворот від переміщення – функція сценарію

**Параметри та порядок виконання:**

- Direction = 0 - N. Координати зчитуються до і після виклику.
- Постійна позиція можлива при повороті або відмові, тому результат потрібен окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-3-обробити-серверну-відмову-під-час-бігу---клас-сценарію"></a>
#### 3. Обробити серверну відмову під час бігу - клас сценарію

**Параметри та порядок виконання:**

- Direction=4 — S, Running=true.
- Код 5 – відмова сервера. UO.Wait=250 мс задає паузу скрипта і не гарантує, що наступна спроба буде успішною.

<a name="uo-step-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-step-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-step-uostepdirection-running--uostepanyany"></a>
#### `UO.Step(direction, running)` — `UO.Step(Any,Any)`

**Параметри:** `direction` (Any), `running` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeopendoor): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgestep): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgestamina): `bridge.Stamina`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uostepq) · [Русский](RU-UO-Topic-movement-Part-2#uostepq) · [English](EN-UO-Topic-movement-Part-2#uostepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uostepq) · [Français](FR-UO-Topic-movement-Part-2#uostepq) · [Italiano](IT-UO-Topic-movement-Part-2#uostepq) · [Español](ES-UO-Topic-movement-Part-2#uostepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uostepq) · [日本語](JA-UO-Topic-movement-Part-2#uostepq) · [한국어](KO-UO-Topic-movement-Part-2#uostepq)

<a name="uo-stepq-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

Запитує один крок через чергу; додаткова форма може чекати на звільнення черги та підтвердження.

<a name="uo-stepq-параметри"></a>
### Параметри

- `direction` - Напрямок 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Реалізація застосовує побітове &7; використовуйте 0..7 для ясності.
- `run` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.
- `timeout` — Необов'язковий термін очікування черги в мс. 0/негативне не чекає звільнення; при waitForAck=true та timeout=0 підтвердження очікується до 10000 мс. При позитивному значенні очікування на підтвердження отримує окремий такий самий термін.
- `queue` — Необов'язковий прапор за промовчанням true. false передає forcePacket при запиті кроку; не скасовує серверні обмеження та не очищає накопичену чергу.
- `waitForAck` - false/відсутність - повернути результат постановки відразу. true — для відправленого кроку чекати на підтвердження/відмову.

<a name="uo-stepq-повернене-значення"></a>
### Повернене значення

int без waitForAck: 0..255 — sequence надісланого запиту, включаючи допустимий 0; 256 - тільки поворот; -2 - перешкода на клієнті; -1 — загальна відмова/повна черга/відключення/витривалість. З waitForAck=true: 7 - підтвердження, 5 - відмова сервера, 4 - тайм-аут; -1/-2/256 зберігають попередній зміст. Число 7 у формі без очікування - sequence, а не підтвердження. Перевіряйте конкретні числові коди; if (result) для int у C# неприпустимо.

<a name="uo-stepq-поведінка"></a>
### Поведінка

- Одна команда спочатку може повернути персонажа; це не обов'язково переміщення наступної клітини.
- Враховуються moveCheckStamina, moveExitOnDisconnect та moveOpenDoor. Серверна заборона та локальна перешкода різняться.
- Не повторюйте команду в циклі без аналізу результату та UO.Wait: черга руху та швидкість сервера обмежені.
- Без очікування команда не підтверджує зміни позиції. LastStepQUsedDoor показує спробу відкриття дверей, не результат кроку.
- QueueStep на ігровому потоці перевіряє гравця, з'єднання, напрямок, чергу, темп та локальну прохідність. Перед Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence та Walker; потім повертає Result разом із цим знімком. Step і чекаючий StepControlled перевіряють тільки цю збережену пару, а не загальні поля наступного запиту; заміна гравця/Walker припиняє очікування загальною відмовою. Підтвердження іншої чергової команди не підтверджує цього кроку. Поворот без переміщення залишається окремим випадком.

<a name="uo-stepq-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-stepq-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="uo-stepq-1-отримати-sequence-без-очікування---прямий-скрипт"></a>
#### 1. Отримати sequence без очікування - прямий скрипт

**Параметри та порядок виконання:**

- direction = 2 - E, run = false. Два аргументи означають звичайну постановку без очікування на підтвердження.
- sequence=0 є допустимим успіхом постановки; sequence=256 означає поворот.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-2-дочекатися-підтвердження--функція-сценарію"></a>
#### 2. Дочекатися підтвердження – функція сценарію

**Параметри та порядок виконання:**

- direction=4 — S, run=true, timeout=1500 мс. queue=true, waitForAck=true.
- Очікування місця та підтвердження може зайняти до двох інтервалів по 1500 мс. 256 вимагає окремого обліку повороту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-3-окремо-обробити-локальну-стіну--клас-сценарію"></a>
#### 3. Окремо обробити локальну стіну – клас сценарію.

**Параметри та порядок виконання:**

- direction=6 - W, run=false; timeout=0 не чекає на чергу; queue=false запитує forcePacket, waitForAck=false.
- ForcePacket не дає права пройти через стіну. При -2 розраховуйте інший маршрут замість повторного відправлення до тієї ж клітки.

<a name="uo-stepq-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stepq-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**Параметри:** `direction` (Any), `run` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoregister-stepq).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocompactstepq): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoregister-stepq).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocompactstepq): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoregister-stepq).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocompactstepq): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoregister-stepq).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocompactstepq): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uomovebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uomovebetweentwocorners)

<a name="uo-movebetweentwocorners-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? value);
```

Роздільна здатність діагоналі при двох заблокованих бічних клітинах.

<a name="uo-movebetweentwocorners-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. 0 забороняє, ненульове стає 1. Сервер може відкинути такий прохід незалежно від налаштування клієнта.

<a name="uo-movebetweentwocorners-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-movebetweentwocorners-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-movebetweentwocorners-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movebetweentwocorners-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movebetweentwocorners-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="uo-movebetweentwocorners-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=0. 0 забороняє, ненульове стає 1. Сервер може відкинути такий прохід незалежно від налаштування клієнта.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movebetweentwocorners-3-застосувати-на-одну-ділянку-скрипта--клас-сценарію"></a>
#### 3. Застосувати на одну ділянку скрипта – клас сценарію

**Параметри та порядок виконання:**

- попередній зберігає початкове налаштування; NewMoveXY обмежено 3000 мс.
- Остання команда відновлює налаштування після повернення.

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
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movebetweentwocorners-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
#### `UO.moveBetweenTwoCorners()` — `UO.moveBetweenTwoCorners()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-24).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a name="uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
#### `UO.moveBetweenTwoCorners(value)` — `UO.moveBetweenTwoCorners(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-24).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movecheckstamina"></a>
## UO.moveCheckStamina

[Українська](UO-Topic-movement-Part-2#uomovecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uomovecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uomovecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uomovecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uomovecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uomovecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uomovecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomovecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uomovecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uomovecheckstamina)

### C#-сигнатури

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? value);
```

### Призначення

мінімальна витривалість для руху цього виконання.

### Параметри

`value` — мінімальна витривалість для руху цього виконання. `0…int.MaxValue`.

### Повернене значення

`dynamic` → CLR `int`: `UO.moveCheckStamina()` / `UO.moveCheckStamina(value)`.

Початкове значення: `0`.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

`InjectionRuntimeState.MoveCheckStamina → Pathfinder / PlayerMobile.Walk`.

У поточному виконанні true встановлює `moveCheckStamina=0`, false — 1. Перевірки персонажів задаються окремим `moveThroughNPC`; явний поріг цієї команди не замінюється IgnoreStamina GUI. Сервер може відхилити рух.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int threshold = Convert.ToInt32(UO.moveCheckStamina());
UO.Print("Local minimum stamina: " + threshold);
```

```csharp
UO.moveCheckStamina(25);
UO.Print("Explicit minimum: " + UO.moveCheckStamina());
UO.IgnoreStaminaCheck(true);
UO.Print("Ignore maps to zero: " + UO.moveCheckStamina());
```

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,moveCheckStamina 0
```

---

<a name="uo-moveexitondisconnect"></a>
## UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uomoveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uomoveexitondisconnect)

<a name="uo-moveexitondisconnect-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? value);
```

Припинення/відмова при відключеному з'єднанні.

<a name="uo-moveexitondisconnect-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. 0 вимикає, ненульове стає 1. Вимкнення перевірки не дозволяє рухатись на сервері без з'єднання.

<a name="uo-moveexitondisconnect-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveexitondisconnect-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveexitondisconnect-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveexitondisconnect-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=1. 0 вимикає, ненульове стає 1. Вимкнення перевірки не дозволяє рухатись на сервері без з'єднання.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-3-застосувати-на-одну-ділянку-скрипта--клас-сценарію"></a>
#### 3. Застосувати на одну ділянку скрипта – клас сценарію

**Параметри та порядок виконання:**

- попередній зберігає початкове налаштування; NewMoveXY обмежено 3000 мс.
- Остання команда відновлює налаштування після повернення.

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
        var previous = UO.moveExitOnDisconnect();
        UO.moveExitOnDisconnect(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveExitOnDisconnect(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveexitondisconnect-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveexitondisconnect-uomoveexitondisconnect--uomoveexitondisconnect"></a>
#### `UO.moveExitOnDisconnect()` — `UO.moveExitOnDisconnect()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a name="uo-moveexitondisconnect-uomoveexitondisconnectvalue--uomoveexitondisconnectany"></a>
#### `UO.moveExitOnDisconnect(value)` — `UO.moveExitOnDisconnect(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveheuristicmult"></a>
## UO.moveHeuristicMult


<!-- PATHFINDING-INITIAL-SETTINGS -->
### Типові налаштування пошуку шляху

Для нового контексту скрипту `UO.moveHeuristicMult()` дорівнює `120`, а `UO.moveTurnCost()` — `14`. Явне значення, задане скриптом, зберігається для його наступних команд руху. Множник `100` означає звичайну оцінку відстані з діагоналями; більший множник зазвичай прискорює пошук, але не гарантує найкоротшого шляху. Менше значення може суттєво збільшити час розрахунку. Вартість повороту `0` вимикає додатковий штраф за зміну напрямку. Це налаштування пошуку шляху, а не швидкості персонажа чи ліміту `UO.LimitMove`.

```csharp
int previousHeuristic = (int)UO.moveHeuristicMult();
int previousTurnCost = (int)UO.moveTurnCost();
try
{
    UO.moveHeuristicMult(120);
    UO.moveTurnCost(14);
    UO.Print($"Heuristic: {UO.moveHeuristicMult()}, turn cost: {UO.moveTurnCost()}");
}
finally
{
    UO.moveHeuristicMult(previousHeuristic);
    UO.moveTurnCost(previousTurnCost);
}
```
<!-- /PATHFINDING-INITIAL-SETTINGS -->


[Українська](UO-Topic-movement-Part-2#uomoveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uomoveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uomoveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uomoveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uomoveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uomoveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uomoveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomoveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uomoveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uomoveheuristicmult)

<a name="uo-moveheuristicmult-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? value);
```

Чисельник евристики Pathfinder у відсотках.

<a name="uo-moveheuristicmult-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. Ціле >=0 зберігається; перед пошуком мінімум 1. Значення 100 відповідає звичайній оцінці; >100 може віддати перевагу більш швидкому пошуку без гарантії мінімальної вартості. При Optimized=false використовується 1.

<a name="uo-moveheuristicmult-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveheuristicmult-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveheuristicmult-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveheuristicmult-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveheuristicmult-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveheuristicmult-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=100. Ціле >=0 зберігається; перед пошуком мінімум 1. Значення 100 відповідає звичайній оцінці; >100 може віддати перевагу швидшому пошуку без гарантії мінімальної вартості. Optimized=false використовується 1.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveheuristicmult-3-застосувати-на-одну-ділянку-скрипта--клас-сценарію"></a>
#### 3. Застосувати на одну ділянку скрипта – клас сценарію

**Параметри та порядок виконання:**

- попередній зберігає початкове налаштування; NewMoveXY обмежено 3000 мс.
- Остання команда відновлює налаштування після повернення.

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
        var previous = UO.moveHeuristicMult();
        UO.moveHeuristicMult(100);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveHeuristicMult(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveheuristicmult-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
#### `UO.moveHeuristicMult()` — `UO.moveHeuristicMult()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a name="uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
#### `UO.moveHeuristicMult(value)` — `UO.moveHeuristicMult(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uomoveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uomoveopendoor) · [English](EN-UO-Topic-movement-Part-2#uomoveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uomoveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uomoveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uomoveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uomoveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomoveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uomoveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uomoveopendoor)

<a name="uo-moveopendoor-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? value);
```

Спроби відкрити двері під час руху.

<a name="uo-moveopendoor-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. 0 вимикає, ненульове стає 1. Явний openDoors у NewMoveXY/MoveXYZ замінює цей прапорець на час дзвінка.

<a name="uo-moveopendoor-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveopendoor-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- За замовчуванням 0. При 1 клітини дверей вважаються прохідними під час A*; Спроба відкрити конкретні сусідні двері виконується перед кроком. За відсутності відомого об'єкта дверей використовується запит OpenDoor.
- Цей прапор сам не зачиняє двері. Автоматичне зачинення під час руху цього виконання вмикає `UO.AutoCloseDoors(true)`; затримку задає `UO.AutoCloseDoorDelayMs(...)`. Ці налаштування скрипта незалежні від GUI. Замкнені двері або серверна заборона можуть зірвати маршрут.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveopendoor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveopendoor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveopendoor-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveopendoor-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=1. 0 вимикає, ненульове стає 1. Явний openDoors в NewMoveXY/MoveXYZ замінює цей прапорець під час дзвінка.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveopendoor-3-застосувати-на-одну-ділянку-скрипта--клас-сценарію"></a>
#### 3. Застосувати на одну ділянку скрипта – клас сценарію

**Параметри та порядок виконання:**

- попередній зберігає початкове налаштування; NewMoveXY обмежено 3000 мс.
- Остання команда відновлює налаштування після повернення.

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
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-moveopendoor-autoclose-example"></a>
### Приклад: відчинення й автоматичне зачинення

```csharp
UO.moveOpenDoor(1);
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
var moved = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, true, 0, 3000);
UO.Wait(500);
UO.Print("Movement result: " + Convert.ToString(moved));
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveopendoor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
#### `UO.moveOpenDoor()` — `UO.moveOpenDoor()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a name="uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
#### `UO.moveOpenDoor(value)` — `UO.moveOpenDoor(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uomovethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uomovethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uomovethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uomovethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uomovethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uomovethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uomovethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomovethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uomovethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uomovethroughcorner)

<a name="uo-movethroughcorner-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? value);
```

Роздільна здатність діагоналі між клітинами при одній заблокованій бічній клітині.

<a name="uo-movethroughcorner-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. 0 забороняє, ненульове стає 1. Якщо обидві бічні клітини заблоковані, застосовується moveBetweenTwoCorners.

<a name="uo-movethroughcorner-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-movethroughcorner-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-movethroughcorner-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movethroughcorner-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughcorner-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughcorner-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=0. 0 забороняє, ненульове стає 1. Якщо обидві бічні клітини заблоковані, застосовується moveBetweenTwoCorners.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughcorner-3-застосувати-на-одну-ділянку-скрипта--клас-сценарію"></a>
#### 3. Застосувати на одну ділянку скрипта – клас сценарію

**Параметри та порядок виконання:**

- попередній зберігає початкове налаштування; NewMoveXY обмежено 3000 мс.
- Остання команда відновлює налаштування після повернення.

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
        var previous = UO.moveThroughCorner();
        UO.moveThroughCorner(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughCorner(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movethroughcorner-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-movethroughcorner-uomovethroughcorner--uomovethroughcorner"></a>
#### `UO.moveThroughCorner()` — `UO.moveThroughCorner()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a name="uo-movethroughcorner-uomovethroughcornervalue--uomovethroughcornerany"></a>
#### `UO.moveThroughCorner(value)` — `UO.moveThroughCorner(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uomovethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uomovethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uomovethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uomovethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uomovethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uomovethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uomovethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomovethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uomovethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uomovethroughnpc)

<a name="uo-movethroughnpc-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? value);
```

Дозвіл спроби проходу крізь персонажів.

<a name="uo-movethroughnpc-параметри"></a>
### Параметри

- Числовий поріг витривалості: спроба проходу через персонажа дозволена лише коли поточна Stamina >= поріг. Початкове значення 1000; 0 дозволяє спробу незалежно від витривалості. Сервер може заборонити прохід.

<a name="uo-movethroughnpc-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-movethroughnpc-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Числовий поріг витривалості: спроба проходу через персонажа дозволена лише коли поточна Stamina >= поріг. Початкове значення 1000; 0 дозволяє спробу незалежно від витривалості. Сервер може заборонити прохід.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-movethroughnpc-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movethroughnpc-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughnpc-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughnpc-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=0. Ціле >=0, негативне стає 0; позитивне дозволяє спробу. Явний avoidMobiles визначає зворотне обмеження для окремого дзвінка.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughnpc-3-застосувати-на-одну-ділянку-скрипта--клас-сценарію"></a>
#### 3. Застосувати на одну ділянку скрипта – клас сценарію

**Параметри та порядок виконання:**

- попередній зберігає початкове налаштування; NewMoveXY обмежено 3000 мс.
- Остання команда відновлює налаштування після повернення.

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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movethroughnpc-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-movethroughnpc-uomovethroughnpc--uomovethroughnpc"></a>
#### `UO.moveThroughNPC()` — `UO.moveThroughNPC()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-28).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a name="uo-movethroughnpc-uomovethroughnpcvalue--uomovethroughnpcany"></a>
#### `UO.moveThroughNPC(value)` — `UO.moveThroughNPC(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-28).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uomoveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uomoveturncost) · [English](EN-UO-Topic-movement-Part-2#uomoveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uomoveturncost) · [Français](FR-UO-Topic-movement-Part-2#uomoveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uomoveturncost) · [Español](ES-UO-Topic-movement-Part-2#uomoveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uomoveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uomoveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uomoveturncost)

<a name="uo-moveturncost-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? value);
```

Додаткова вартість зміни напрямку під час пошуку шляху.

<a name="uo-moveturncost-параметри"></a>
### Параметри

- `value` — необов'язкове нове значення. Ціле >=0, негативне стає 0. Це вага маршруту, не мілісекунди: прямий крок коштує 10, діагональний 14, а це добавка за поворот.

<a name="uo-moveturncost-повернене-значення"></a>
### Повернене значення

int — поточне збережене значення. Без аргументу лише читає; з аргументом повертає значення після застосування вище правил. Це налаштування, не результат руху.

<a name="uo-moveturncost-поведінка"></a>
### Поведінка

- Налаштування зберігається в стані runtime і використовується відповідними командами під час запуску; зміна не переписує вже побудований шлях автоматично.
- Повернення вихідного значення показане для звичайного завершення. Після аварійної зупинки наступні рядки відновлення не виконуються.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="uo-moveturncost-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-moveturncost-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveturncost-1-прочитати-налаштування--прямий-скрипт"></a>
#### 1. Прочитати налаштування — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає, стан не змінюється.
- value – числове значення цієї настройки.

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveturncost-2-встановити-явне-значення--функція-сценарію"></a>
#### 2. Встановити явне значення – функція сценарію

**Параметри та порядок виконання:**

- value=14. Ціле >=0, негативне стає 0. Це вага маршруту, не мілісекунди: прямий крок стоїть 10, діагональний 14а це добавка за поворот.
- applied показує збережене значення, а чи не успішне досягнення мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveturncost-3-застосувати-на-одну-ділянку-скрипта--клас-сценарію"></a>
#### 3. Застосувати на одну ділянку скрипта – клас сценарію

**Параметри та порядок виконання:**

- попередній зберігає початкове налаштування; NewMoveXY обмежено 3000 мс.
- Остання команда відновлює налаштування після повернення.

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
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveturncost-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-moveturncost-uomoveturncost--uomoveturncost"></a>
#### `UO.moveTurnCost()` — `UO.moveTurnCost()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-27).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a name="uo-moveturncost-uomoveturncostvalue--uomoveturncostany"></a>
#### `UO.moveTurnCost(value)` — `UO.moveTurnCost(Any)`

**Параметри:** `value` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-27).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](API-UO-LimitMove) — Межа дальності руху. Для дальності використовується UO.LimitMove: 2000 за промовчанням, 0 — без межі. Прихованих меж 4096 кроків/вузлів та 10000 вузлів немає. Робота розбита на порції з можливістю Stop. GetPathArray враховує числовий поріг moveThroughNPC і налаштування moveOpenDoor.
