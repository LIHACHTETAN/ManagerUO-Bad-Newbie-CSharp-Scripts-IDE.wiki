# UO.MoveXYZ

[Код і призначення внутрішніх функцій](Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-c-сигнатури"></a>
## C#-сигнатури

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

Переміщає персонажа до точки світу з окремими допусками по горизонталі та висоті.

<a name="uo-movexyz-параметри"></a>
## Параметри

- `x` — Обов'язковий int: світова координата X призначення, 0..65535, на поточній карті. Чи не координата гампа.
- `y` — Обов'язковий int: світова координата Y призначення, 0..65535, на поточній карті.
- `z` — Обов'язковий int: цільова світова висота -128..127. Це висота поверхні, а чи не номер поверху.
- `accuracyXY` - Обов'язковий int. Допуск X і Y в клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.
- `accuracyZ` - Обов'язковий int. Допуск висоти: abs(фактична Z - необхідна Z), обмежується 0..255. Нуль потребує точної висоти; 255 практично відключає обмеження Z.
- `running` - Обов'язковий логічний прапор. true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.
- `timeout` — необов'язкова межа очікування в мілісекундах; відсутній аргумент, 0 та негативне значення означають відсутність цієї додаткової межі. Відлік починається після ухвалення маршруту до виконання; це не жорстка межа тривалості всього виклику разом із підготовкою маршруту.
- `maxSteps` — Необов'язкова межа помічених змін позиції, не мережних пакетів. 0/негативне/відсутність — без цього ліміту. Між опитуваннями може пройти кілька кроків, тому це не точний лічильник клітин.
- `avoidMobiles` — Необов'язковий прапор: true забороняє прохід крізь персонажів, що враховуються; false дозволяє спробу. Без аргументу використовується moveThroughNPC. Сервер може заборонити прохід.
- `openDoors` — Необов'язковий прапор відчинення дверей по дорозі. Без аргументу використовується moveOpenDoor; true не надає доступу до замкнених дверей.

<a name="uo-movexyz-повернене-значення"></a>
## Повернене значення

int 1 — наприкінці перевірки персонаж перебуває у заданому допуску X/Y/Z, зокрема коли був там до виклику. int 0 — неприпустимі координати, відмова запуску, недосягнута точка або умова зупинки, що спрацювала. Це не число кроків та не serial; при аварійному скасуванні процедура переривається замість звичайного повернення 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-movexyz-поведінка"></a>
## Поведінка

- Як працює, крок 1: перевіряє координати, налаштовані умови з'єднання та витривалості. Якщо персонаж вже знаходиться в межах accuracyXY і accuracyZ, відразу повертає 1 без нового маршруту.
- Крок 2: будує маршрут на поточній карті з урахуванням висоти поверхні, перешкод та вибраних умов проходу. Режим Optimized тут включений усередині команди; передавати такий параметр у MoveXYZ не потрібно.
- Крок 3: запускає ходьбу або біг за маршрутом і чекає на результат у поточній процедурі. Рядок після дзвінка виконується після його завершення; інтерфейс клієнта продовжує працювати.
- Крок 4: у разі відмови кроку або нової перешкоди клієнт може перерахувати маршрут від поточного положення. Спроби обмежені. При тайм-ауті або досягненні ліміту переміщень, що спостерігаються, за межами мети рух зупиняється з 0.
- Крок 5: після закінчення руху порівнює фактичні X/Y/Z клієнта з метою. Потрібні одночасно abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY и abs(Z-z)<=accuracyZ. Наприклад, для мети 1279/540/20 з допусками 1 і 2 підходять X =1278..1280, Y=539..541, Z=18..22.
- Мінімальна форма містить шість аргументів: UO.MoveXYZ(1279,540,20,1,2,true). Додаткові аргументи додаються праворуч у порядку timeout, maxSteps, avoidMobiles, openDoors. Щоб вказати openDoors, потрібно передати попередні позиції; порожні місця між комами не підтримуються.
- Маршрут належить процедурі, що запустила: її аварійна зупинка скасовує автоматичний шлях, що залишився. Якщо інший запуск або користувач замінив маршрут, скасування колишнього власника новий маршрут не торкається. Вже надіслані кроки не відгукуються.
- SetBadLocation та SetBadObject застосовуються як знімок заборон поточного runtime при запуску маршруту. Вони зберігаються за його внутрішньому перерахунку. Зміна чи очищення списків впливає на наступний маршрут, а не переписує той, що вже виконується.
- Для дальності використовується UO.LimitMove: 2000 за промовчанням, 0 — без межі. Прихованих меж 4096 кроків/вузлів та 10000 вузлів немає. Робота розбита на порції з можливістю Stop. GetPathArray враховує числовий поріг moveThroughNPC і налаштування moveOpenDoor.
- timeout відраховується після прийняття запиту та включає наступні порції пошуку та перерахунку. Підсумковий 1/0 перевіряє фактичні координати, а не лише готовність шляху.
- Результат враховує локальну позицію клієнта; наступна серверна корекція все ще можлива. Запуск конкуруючих команд руху із різних процедур змінює загальний маршрут персонажа.
- Налаштування moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost і moveBetweenTwoCorners впливають на виконання. Явні avoidMobiles/openDoors замінюють відповідні значення для цього дзвінка.
- Результат 0 не повідомляє точну причину. Перевіряйте координати, з'єднання, витривалість та журнал; не повторюйте рух нескінченно без UO.Wait та ліміту спроб.
- Основний bridge фіксує номер запиту, екземпляри гравця/Pathfinder/карти та індекс картки. Новий запит, зміна контексту або остаточна відмова дають 0; Перевірка повторюється після читання координат. Timeout і maxSteps зупиняють лише збережений запит, не новий чужий маршрут. Тимчасовий Blocked при ще активному відновленні не втрачає володіння: очікування продовжується. Для зовнішнього legacy-bridge без IApiMovementOwnershipBridge збережено колишній сумісний механізм.
- Для маршруту до вказаної точки, який уже має кроки й ще не досяг цілі, клієнт відстежує час готовності до відправлення кроку. Якщо протягом 2 секунд такої готовності жоден крок не потрапить до вихідної черги, клієнт перебудує маршрут від поточної позиції до тієї самої цілі. Відлік іде, коли темп руху дозволяє крок і немає паузи, повторної синхронізації, пошуку шляху, непідтверджених запитів руху чи анімації кроку. Клієнт зараховує підтвердження й відмови від сервера лише після отримання відповідних відповідей. Заданий `timeout`, ліміт `maxSteps` або ручна зупинка можуть завершити команду раніше.
- Загальний Pathfinder зберігає до 8 тимчасових заборон спрямованості X/Y/Z на 2000 мс, лише якщо відхилений рух відповідного активного запиту. Ротація, невідома послідовність, повторна синхронізація та старий/чужий запит не створюють такої заборони. Новий зовнішній запит і втрата контексту карти/програвача очищає їх. Пошук завантаженої геометрії намагається обійти перехід; це не знання всіх перешкод на сервері. Без зміни X/Y/Z гравця дозволено внутрішні перерахунки до 8 з паузою щонайменше 40 мс. Немає повного шляху або цей бюджет вичерпано – маршрут закінчується. Потім завдання координат завершується після обробки поданих кроків; mobile-Follow може повторити спробу через затримку.

<a name="uo-movexyz-самостійні-c-скрипти"></a>
## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-movexyz-простий-приклад"></a>
### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-сусідна-клітка-на-тій-самій-висоті--прямий-скрипт"></a>
### 1. Сусідна клітка на тій самій висоті — прямий скрипт.

**Параметри та порядок виконання:**

- x/y/z - цільова точка. accuracyXY=0 та accuracyZ=0 вимагають точної позиції.
- running = false - ходьба. Якщо сусідня поверхня має іншу висоту, результат може бути 0.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-підійти-до-точки-на-потрібній-висоті-та-перевірити-результат--функція-сценарію"></a>
### 2. Підійти до точки на потрібній висоті та перевірити результат – функція сценарію

**Параметри та порядок виконання:**

- Підготовка: персонаж має бути у грі, а точка має існувати на поточній карті. 1279/540/20 — навчальні координати: замініть їх своєю доступною точкою, включаючи реальну висоту поверхні.
- 1. destinationX=1279 - перший аргумент, світова координата X мети.
- 2. destinationY=540 - другий аргумент, світова координата Y мети.
- 3. destinationZ=20 - третій аргумент, висота. Команда має знайти прохід чи сходи; значення 20 саме собою не переносить поверх.
- 4. accuracyXY=1 дозволяє закінчити в межах однієї клітини за кожною горизонтальною координатою. Діагонально сусідня клітка теж підходить.
- 5. accuracyZ=2 дозволяє висоту від 18 до 22 включно. Збіг X/Y на іншому поверсі недостатньо для успіху.
- 6. running=true просить біг. Для ходьби замініть true на false.
- 7. timeout=8000 обмежує очікування після старту маршруту вісьмома секундами. Після цього часу, поки рух ще йде, команда зупиняє його і повертає 0.
- 8. maxSteps=100 обмежує кількість помічених змін позиції. Це не точна кількість пройдених клітин: між опитуваннями може виконатися кілька кроків.
- 9. avoidMobiles=true забороняє прохід крізь персонажів, що враховуються при розрахунку маршруту.
- 10. openDoors=true дозволяє спробувати відчиняти двері по дорозі. Замкнені двері або обмеження сервера цей прапор не оминає.
- reached отримує int 1 або 0 після завершення дзвінка. if reached == 1 виконує гілку успіху; else обробляє недосягнення мети без нескінченного повторення команди.
- Останній рядок виводить поточні X/Y/Z для перевірки. Під час аварійної зупинки процедури подальші рядки, включаючи цей висновок, не виконуються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-біг-із-лімітами-та-забороною-відчиняти-двері--клас-сценарію"></a>
### 3. Біг із лімітами та забороною відчиняти двері — клас сценарію

**Параметри та порядок виконання:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- timeout=5000, maxSteps=60 спостережуваних переміщень, avoidMobiles=true та openDoors=false.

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-готова-функція-з-коментарями-всередині-скрипта--прямий-скрипт"></a>
### 4. Готова функція з коментарями всередині скрипта – прямий скрипт

**Параметри та порядок виконання:**

- Рядки з # — коментарі C#: вони зберігаються під час копіювання та не виконуються. Приклад містить обидві необхідні частини: функцію GoToPoint і процедуру Main, що запускається.
- Усі шість параметрів GoToPoint передаються у MoveXYZ без зміни. Чотири додаткові параметри задані всередині функції: 8000 мс, 100 спостережуваних змін позиції, обхід персонажів та відчинення дверей.
- Для цілі 1279/540/20 з допусками 1/2 підходять X =1278..1280, Y=539..541, Z=18..22. Крапка на іншій висоті за межами 18..22 не вважається досягнутою.
- Це обгортка над справжньою командою, а не друга реалізація пошуку шляху на скрипті. Вона не викликає зайвого GetPathArray і не запускає нескінченні повторні спроби. При недосягненні процедура, що викликає, отримує 0 і сама вибирає подальшу дію.

<a name="uo-movexyz-стандартна-швидкість-руху"></a>
## Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-реалізація-команди"></a>
## Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
