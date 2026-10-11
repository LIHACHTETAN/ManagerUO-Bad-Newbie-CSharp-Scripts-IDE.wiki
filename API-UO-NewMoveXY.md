[Українська](API-UO-NewMoveXY) · [Русский](RU-API-UO-NewMoveXY) · [English](EN-API-UO-NewMoveXY) · [Deutsch](DE-API-UO-NewMoveXY) · [Français](FR-API-UO-NewMoveXY) · [Italiano](IT-API-UO-NewMoveXY) · [Español](ES-API-UO-NewMoveXY) · [繁體中文](ZH-TW-API-UO-NewMoveXY) · [日本語](JA-API-UO-NewMoveXY) · [한국어](KO-API-UO-NewMoveXY)

# UO.NewMoveXY

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
```

Переміщає персонажа до X/Y, чекає закінчення та перевіряє досягнення мети; підтримує додаткові обмеження та callback.

## Параметри

- `Xdst` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `x` — Світова координата X призначення, 0..65535. Це не serial та не позиція всередині гампа.
- `Ydst` - Світова координата Y призначення, 0..65535.
- `y` - Світова координата Y призначення, 0..65535.
- `Optimized` - true - звичайний режим пошуку та перевірки шляху вперед; false — зменшена евристика та перевірка найближчого кроку. false не вимикає обхід перешкод.
- `Accuracy` — Допуск X і Y у клітинах: обидва відхилення повинні вкладатися в нього. Значення обмежується діапазоном 0..20; 0 вимагає точних X/Y.
- `Running` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.
- `timeout` — необов'язкова межа очікування в мілісекундах; відсутній аргумент, 0 та негативне значення означають відсутність цієї додаткової межі.
- `maxSteps` — Необов'язкова межа помічених змін позиції, не мережних пакетів. 0/негативне/відсутність — без цього ліміту. Між опитуваннями може пройти кілька кроків, тому це не точний лічильник клітин.
- `maxDistance` — Необов'язкова межа вихідної відстані max(abs(dx),abs(dy)) до мети. 0/відсутність відключають його. Це не дозволене відхилення при обході та не довжина знайденого шляху.
- `AccuracyZ` — Допуск висоти: abs(фактична Z - потрібна Z), обмежується 0..255. Нуль потребує точної висоти; 255 практично відключає обмеження Z. Для NewMoveXY цільовий Z дорівнює Z персонажа під час виклику; за промовчанням допуск 255.
- `avoidMobiles` — Необов'язковий прапор: true забороняє прохід крізь персонажів, що враховуються; false дозволяє спробу. Без аргументу використовується moveThroughNPC. Сервер може заборонити прохід.
- `openDoors` — Необов'язковий прапор відчинення дверей по дорозі. Без аргументу використовується moveOpenDoor; true не надає доступу до замкнених дверей.
- `stopOnStuck` — true завершує рух з 0, якщо після планування приблизно 1000 мс не змінювалися X/Y/Z. Активні порції пошуку та перерахунку скидають цей таймер; окремий timeout продовжує діяти. За замовчуванням false.

## Повернене значення

int 1 — наприкінці перевірки персонаж перебуває у заданому допуску X/Y/Z, зокрема коли був там до виклику. int 0 — неприпустимі координати, відмова запуску, недосягнута точка або умова зупинки, що спрацювала. Це не число кроків та не serial; при аварійному скасуванні процедура переривається замість звичайного повернення 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

## Поведінка

- Повний маршрут A* будується до першого кроку, короткими порціями між оновленнями клієнта. За Optimized=true перевіряються наступні 4 клітинки шляху; за false — найближчий крок. Це перевірка вже розрахованого шляху, не дальність усього маршруту й не повзунки обходу під час руху мишею.
- Відмова сервера DenyWalk або нова перешкода запитує перерахунок від поточної позиції після завершення черги кроків. Число повторів та частота перерахунку обмежені; відсутність шляху може завершити рух з 0.
- Маршрут належить процедурі, що запустила: її аварійна зупинка скасовує автоматичний шлях, що залишився. Якщо інший запуск або користувач замінив маршрут, скасування колишнього власника новий маршрут не торкається. Вже надіслані кроки не відгукуються.
- SetBadLocation та SetBadObject застосовуються як знімок заборон поточного runtime при запуску маршруту. Вони зберігаються за його внутрішньому перерахунку. Зміна чи очищення списків впливає на наступний маршрут, а не переписує той, що вже виконується.
- Після прийняття запиту, виклик чекає на потоці скрипта. Початковий пошук та перерахунок виконуються на ігровому потоці порціями: максимум 32 розкриття вузлів та м'який бюджет близько 1 мс за порцію. Одна складна перевірка клітки чи читання картки може перевищити цей бюджет. Між порціями клієнт продовжує оновлення; повний ліміт пошуку залишається 10000 вузлів.
- timeout відраховується після прийняття запиту та включає наступні порції пошуку та перерахунку. stopOnStuck не вважає працюючий пошук застряганням персонажа; після завершення планування відсутність змін позиції знову враховується. Підсумковий 1/0 перевіряє фактичні координати, а не лише готовність шляху.
- Результат враховує локальну позицію клієнта; наступна серверна корекція все ще можлива. Запуск конкуруючих команд руху із різних процедур змінює загальний маршрут персонажа.
- Налаштування moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost і moveBetweenTwoCorners впливають на виконання. Явні avoidMobiles/openDoors замінюють відповідні значення для цього дзвінка.
- Результат 0 не повідомляє точну причину. Перевіряйте координати, з'єднання, витривалість та журнал; не повторюйте рух нескінченно без UO.Wait та ліміту спроб.
- Основний bridge фіксує номер запиту, екземпляри гравця/Pathfinder/карти та індекс картки. Новий запит, зміна контексту або остаточна відмова дають 0; Перевірка повторюється після читання координат та останнього callback. Timeout, maxSteps та callback=0 зупиняють лише збережений запит, не новий чужий маршрут. Тимчасовий Blocked при ще активному відновленні не втрачає володіння: очікування продовжується. Для зовнішнього legacy-bridge без IApiMovementOwnershipBridge збережено колишній сумісний механізм.
- Загальний Pathfinder зберігає до 8 тимчасових заборон спрямованості X/Y/Z на 2000 мс, лише якщо відхилений рух відповідного активного запиту. Ротація, невідома послідовність, повторна синхронізація та старий/чужий запит не створюють такої заборони. Новий зовнішній запит і втрата контексту карти/програвача очищає їх. Пошук завантаженої геометрії намагається обійти перехід; це не знання всіх перешкод на сервері. Без зміни X/Y/Z гравця дозволено внутрішні перерахунки до 8 з паузою щонайменше 40 мс. Немає повного шляху або цей бюджет вичерпано – маршрут закінчується. Потім завдання координат завершується після обробки поданих кроків; mobile-Follow може повторити спробу через затримку.

Callback кроку у C# явно реєструється через RegisterStepCallback(name, Func<int,int,int,bool>) або Func<int,int,int,int>. Координати x/y/z передаються як int; false/0 зупиняє маршрут, true/ненульове число продовжує. Реєстрація діє у поточному виконанні та звільняється разом із ним.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Дійти до сусідньої точки та перевірити результат — прямий скрипт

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

### 2. Біг з межею часу та відстані – функція сценарію

**Параметри та порядок виконання:**

- 1445/1690 - приклад мети; Accuracy=1 дозволяє зупинку поряд. Running = true. StepCallback=0 відключає callback.
- timeout=5000 мс; maxSteps=100 спостережуваних переміщень; maxDistance=30 перевіряється від вихідної точки.
- AccuracyZ=255 не вимагає поверху; avoidMobiles=true, openDoors=true, stopOnStuck=true включають ці умови.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

### 3. Перевіряти витривалість у callback - клас сценарію

**Параметри та порядок виконання:**

- StepCallback="AfterStep" отримує три координати. Реєстрація RegisterStepCallback пов'язує ім'я з bool-делегатом. При Stamina <= 10 він повертає false і припиняє рух; true продовжує маршрут.
- timeout=5000 мс обмежує очікування. Callback викликається після поміченого зміни, а чи не гарантовано кожен мережевий крок; не виконуйте в ньому довге очікування або новий маршрут.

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

### 4. GoToPoint: повний код допоміжної функції та Main - прямий скрипт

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
