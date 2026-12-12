# UO.Follow

[Код і призначення внутрішніх функцій](Runtime-Movement-Internals#follow-request)

Follow застосовує UO.LimitMove, moveCheckStamina, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost, moveExitOnDisconnect, moveBetweenTwoCorners і знімок SetBadLocation/SetBadObject. Дистанція підходу 0 дозволена також для персонажа; це не межа дальності UO.LimitMove.

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-c-сигнатури"></a>
## C#-сигнатури

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

Включає фонове слідування за завантаженим персонажем/NPC або рух до точки X, Y, Z. Під час руху клієнт перевіряє передані умови зупинки; скрипт продовжує виконання одразу після виклику.

<a name="uo-follow-параметри"></a>
## Параметри

- `target` - Serial персонажа/NPC: int, hex/десятковий рядок, lasttarget або ім'я, раніше збережене через AddObject. Це не graphic/type і не координати. Не можна слідувати за собою чи предметом. 0 зупиняє слідування. Без аргументів Follow() також зупиняє його; приціл не з'являється.
- `distance` — Допуск X/Y у клітинах: максимум |dx| та |dy|. Для персонажа int 0..18, за замовчуванням 1; різницю Z задає [UO.FollowAccuracyZ](API-UO-FollowAccuracyZ), початкове значення 16. Для точки int 0..18, аргумент обов'язковий: 0 вимагає точного X/Y, 2 допускає зупинку в межах двох клітин; Z повинен збігтися точно. Неприпустиме значення не замінює попередній режим.
- `running` — bool-сумісне значення: true/1 — біг, false/0 — ходьба; за промовчанням true. Серверні обмеження швидкості, витривалість, параліч та перешкоди зберігаються. Прапор не прискорює серверні кроки.
- `stopConditions` - Необов'язковий масив умов зупинки: четвертий аргумент для персонажа, шостий для координат. Кожен елемент - масив рівно із трьох значень [field, comparison, threshold]. field і comparison - рядки, threshold - int/double; для прапорів підходять true/false (1/0). Спрацювання будь-якої умови припиняє Follow (OR). Порожній масив не додає умов. Кількість елементів не обмежена фіксованими 3/5/10 пунктами, але обмежена пам'яттю; великі списки перевіряються порціями. Дозволені поля та одиниці перераховані нижче; невідоме поле, оператор або неправильна форма масиву викликають помилку до заміни колишнього Follow.
- `x` — Тільки форми з 5/6 аргументами: цілі світові координати на поточній карті, 0..65535 і всередині завантажених меж карти. Це не координати вікна/gump та не serial. Перехід на іншу картку не виконується.
- `y` — Тільки форми з 5/6 аргументами: цілі світові координати на поточній карті, 0..65535 і всередині завантажених меж карти. Це не координати вікна/gump та не serial. Перехід на іншу картку не виконується.
- `z` — У позиції `z` можна передати рядок `"all"`. Pathfinder перевіряє прохідність кожного кроку та приймає будь-яку досяжну висоту в заданому радіусі від X/Y. Числове Z вимагає конкретної висоти. Умову `height` можна використати тільки з числовим Z.

<a name="uo-follow-повернене-значення"></a>
## Повернене значення

int 1 (true) - режим прямування прийнятий клієнтом, або виконано запит зупинки; int 0 (false) — немає відповідного завантаженого персонажа, гравець недоступний/мертвий, мета поза оглядом, неправильна дистанція або клієнт не підтримує команду. Це не результат прибуття, не serial і не число кроків. У C# використовуйте if (result != 0) або if (result == 1); result має тип int, а не bool. Помилки типів/невідомого імені об'єкта можуть спричинити помилку скрипту. Для координат 0 також означає неприпустимі X/Y/Z або допуск. 1 означає лише прийняття фонового завдання; прибуття та майбутня прохідність ще не підтверджені.

<a name="uo-follow-поведінка"></a>
## Поведінка

- Рівно один режим Follow на клієнта: персонаж чи координати. Повторний успішний виклик замінює ціль та параметри. Невдалий виклик не скасовує колишню мету. Для слідування за персонажем він повинен перебувати в завантаженому списку Mobiles в межах ClientViewRange; координатна точка може бути далі огляду.
- При досягненні distance біля персонажа ходьба припиняється, але режим залишається увімкненим і відновлює рух, коли ціль відходить. Біля координатної точки завдання повністю завершується за дотриманням допуску X/Y та точного Z. Команда не повідомляє про гарантовану досяжність маршруту при запуску.
- Один виклик `UO.Follow()` або `UO.Follow(0)` зупиняє поточне завдання. Знімок перешкод готується під час запуску маршруту. Кроки, уже надіслані серверу, можуть завершитися після зупинки.
- Follow(), Follow(0), MoverStop(), ручне переміщення мишею/стрілками, новий скриптовий маршрут або стандартне проходження клієнта припиняють цей режим. TerminateAll/Terminate("all") також його зупиняють. Скасування скрипта-власника, що ще виконується, зупиняє його Follow.
- Зміна карти чи персонажа та смерть гравця завершують обидва режими. Під час розриву з’єднання скриптовий `Follow` призупиняється. Він може відновитися на тій самій карті за того самого живого персонажа, якщо скрипт-власник ще працює та рух досі належить цьому завданню. Після входу клієнт шукає відсутню ціль за ID приблизно кожні 250 мс до 5 секунд. Після завантаження ціль має бути в межах огляду. Якщо ціль зникла під час активного з’єднання, потрібен новий виклик `Follow`.
- Звичайне завершення або скасування скрипту-власника зупиняє його `Follow`. Рух може тривати після закриття IDE або під час паузи скрипту. Якщо потрібно зупинити рух перед паузою, викличте `UO.Follow(0)`.
- Pathfinder розраховує шлях порціями на ігровому потоці; незавершений пошук не перезапускається. Для mobile звичайне оновлення маршруту обмежено 500 мс. Після відмови або закінчення маршруту без наближення перші три затримки повторної спроби дорівнюють 1000 мс, потім 2000, 4000 і максимум 5000 мс. Лічильник відмов скидається при зміні X/Y/Z гравця або мети; зміна мети може скоротити очікування до 500 мс. Загальної межі числа повторів для доступної mobile-мети немає: режим може залишатися активним без руху, тому задайте elapsed або явно зупиніть його. Координатна задача при остаточному відмові шляху завершується.
- Поля відстані/часу: distance - поточна дистанція до мети в клітинах max(abs(dx),abs(dy)); height - абсолютна різниця Z в одиницях світу; elapsed - мілісекунди з прийняття цього Follow. distance > 12 зупиняє при видаленні далі 12 клітин, elapsed >= 30000 — після ?30? секунд. Повторний успішний Follow починає відлік заново.
- Стан свого персонажа: self.hp/self.mana/self.stam - поточні значення; self.hppercent / self.manapercent / self.stampercent - відсотки 0..100 від відповідного максимуму. Невідомий максимум (<= 0) означає невідоме значення: умова за цією характеристикою не спрацьовує, а не отримує вигаданий 0.
- Логічні поля свого персонажа: self.poisoned (отруєний), self.paralyzed (паралізований), self.hidden (прихований). Значення 1/0. У масиві умов Follow правило для поля self.paralyzed з оператором "=" і значенням true припиняє слідування при паралічі. Це рядкове ім'я поля правила, а не C#-змінна self.
- Поля мети: target.dead – мертвий mobile, target.hidden – прихований, target.visible – бачимо клієнту (не CheckLOS), target.hp/target.hppercent – ​​завантажені HP/відсотки. Якщо HP max невідомий, умова HP не спрацьовує. Сервер може надіслати відносну шкалу HP чужого персонажа, тому для неї зручніше hppercent.
- Додаткові поля мети: target.notoriety - статус 0..7 (0 невідомий, 1 Innocent, 2 Ally, 3 Gray, 4 Criminal, 5 Enemy, 6 Murderer, 7 Invulnerable); target.body - Чисельний graphic тіла. Це не type одягу. Наприклад target.notoriety != 2 припиняє супровід у разі втрати статусу Ally.
- Копія умов фіксується під час виклику, включаючи числові пороги. Зміна вихідного масиву/змінної не оновлює режим; повторіть Follow із новим масивом. Скасований режим сам не відновлюється, коли умова перестане виконуватись.
- Умови перевіряються і під час руху, і коли персонаж стоїть біля мети. Звичайний список до 64 елементів перевіряється за один ігровий кадр, наступна перевірка не раніше ніж через 250 мс. Більший список - по 64 елемента за кадр, потім пауза 250 мс. Поле elapsed може зупинити пізніше порога під час перевірки/кадру: це не точний таймер.
- До закінчення першої перевірки всього списку новий маршрут не розпочинається. Якщо умова вже виконана, Follow поверне 1 за прийнятий запит, а потім зупиниться на оновленні без першого кроку. Пакети кроків від колишнього руху вже могли бути надіслані.
- Нові умови не відключають обов'язкові причини зупинки: втрата мети/гравця/карти, смерть гравця, скасування власника, Terminate all та ручний/інший рух. Скриптовий код не виконується на ігровому потоці; перевіряються лише перелічені локальні значення.
- Координатні форми: Follow(x,y,z,distance,running) і Follow(x,y,z,distance,running, stopConditions). Перші п'ять аргументів є обов'язковими. Follow(x,y,z) не є коротким записом координат: три аргументи, як і раніше, означають target,distance,running.
- У координатному режимі distance в умові означає відстань, що залишилася по X/Y до точки, height - абсолютну різницю з її Z; elapsed та всі self.* працюють як завжди. Поля target.* неприпустимі: точка не має HP, тіла або статусу. Спроба передати їх викликає помилку скрипта до заміни попереднього режиму.
- Умови перевіряються до першого маршруту, під час його розрахунку і поки що персонаж рухається. Спрацювання будь-якої умови знімає завдання і скасовує належний їй шлях. Частота та обробка великих списків такі ж, як при прямуванні за персонажем; вже надіслані серверу кроки можуть завершитися.
- Координатна задача завершується при досягненні точки або відмові/закінченні пошуку та руху без досягнення. Нескінченні повтори до недоступної точки не запускаються. Звичайні внутрішні перерахунки Pathfinder зберігаються при перешкодах. Після завершення відхід з місця не поновлює завдання.
- Якщо Pathfinder вже відправив останні кроки і закінчив шлях, але ці кроки ще виконуються/очікують на підтвердження, завдання продовжує перевіряти умови. Сама черга відправлених кроків не стирається: її має опрацювати звичайний механізм руху та підтверджень сервера.
- Список можна зібрати через List.Add в DO … кінець циклу або FOR, а потім один раз передати checks.ToArray() останнім аргументом відповідної форми. Не потрібно викликати Follow знову на кожній ітерації: це замінює режим і скидає elapsed. Кількість рядків не обмежена невеликим числом, але набір field, що підтримуються, обмежений переліченими вище полями.
- Після 2000 мс без зміни X/Y/Z гравця mobile-Follow може знову запросити шлях до нерухомої мети. Перевірка виконується тільки при наступі чергового терміну, поза пошуком, після звільнення Player.Steps та черги Walker і коли дозволено наступний крок. Повільний темп руху та очікування підтверджень не обходяться; відправлені кроки не стираються. Координатний Follow не запускає такий зовнішній нескінченний повторення: відновленням його шляху займається обмежений Pathfinder.
- Для маршруту до персонажа або точки X/Y/Z, який уже має кроки й ще не досяг цілі, клієнт відстежує час готовності до відправлення кроку. Якщо протягом 2 секунд такої готовності жоден крок не потрапить до вихідної черги, клієнт перебудує маршрут від поточної позиції до тієї самої цілі. Відлік іде, коли темп руху дозволяє крок і немає паузи, повторної синхронізації, пошуку шляху, непідтверджених запитів руху чи анімації кроку. Відмову сервера прийняти крок обробляє окремий механізм.
- Загальний Pathfinder зберігає до 8 тимчасових заборон спрямованості X/Y/Z на 2000 мс, лише якщо відхилений рух відповідного активного запиту. Ротація, невідома послідовність, повторна синхронізація та старий/чужий запит не створюють такої заборони. Новий зовнішній запит і втрата контексту карти/програвача очищає їх. Пошук завантаженої геометрії намагається обійти перехід; це не знання всіх перешкод на сервері. Без зміни X/Y/Z гравця дозволено внутрішні перерахунки до 8 з паузою щонайменше 40 мс. Немає повного шляху або цей бюджет вичерпано – маршрут закінчується. Потім завдання координат завершується після обробки поданих кроків; mobile-Follow може повторити спробу через затримку.
- Контролер порівнює номер власного запиту руху, а чи не факт AutoWalking: природне закінчення шляху не вважається чужою командою. StopOwnedPath передає збережений номер у StopAutoWalkIfRequestGeneration. Новий зовнішній запит припиняє старий Follow; його зупинка не скасовує новий чужий маршрут.

### Автоматичний вибір висоти (V60.3.0)

У позиції `z` можна передати рядок `"all"`. Pathfinder перевіряє прохідність кожного кроку та приймає будь-яку досяжну висоту в заданому радіусі від X/Y. Числове Z вимагає конкретної висоти. Умову `height` можна використати тільки з числовим Z.

```csharp
var accepted = UO.Follow(1430, 1660, "all", 0, true);
```

<a name="uo-follow-самостійні-c-скрипти"></a>
## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-follow-простий-приклад"></a>
### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-бігти-за-останньою-метою--прямий-скрипт"></a>
### 1. Бігти за останньою метою – прямий скрипт

**Параметри та порядок виконання:**

- leader - serial останньої мети. Одиниця підтверджує ухвалення режиму, а не прибуття. Після закінчення методу режим продовжує працювати до зупинки/втрати мети.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-йти-пішки-на-відстані-трьох-клітинок-потім-зупинитись--функція-сценарію"></a>
### 2. Йти пішки на відстані трьох клітинок, потім зупинитись — функція сценарію

**Параметри та порядок виконання:**

- UO.Wait вимірюється в мілісекундах. Follow(0) вимикає загальний режим слідування; подальші переміщення цілі більше не спричиняють рух.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-обмежити-час-і-гарантовано-вимкнути-його--клас-сценарію"></a>
### 3. Обмежити час і гарантовано вимкнути його — клас сценарію

**Параметри та порядок виконання:**

- distance=2, running=true; максимум 20 очікувань по 500 мс. Exists перевіряє наявність об'єкта, чи не досяжність шляху. `finally` зупиняє режим при звичайному виході/помилці; аварійне скасування власника додатково обробляється клієнтом.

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
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-зупинитись-по-відстані-своїм-hp-або-часу--прямий-скрипт"></a>
### 4. Зупинитись по відстані, своїм HP або часу — прямий скрипт

**Параметри та порядок виконання:**

- Зупинка за будь-якою умовою: мета далі 12 клітин АБО наші HP не більше 40% АБО пройшло 30 секунд. Це не AND. StopWhen наведена повністю, її можна винести в Include. Одиниця означає ухвалення, не прибуття.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-додавати-умови-через-список-без-попередньо-заданого-розміру--функція-сценарію"></a>
### 5. Додавати умови через список без попередньо заданого розміру — функція сценарію

**Параметри та порядок виконання:**

- Зупиняємося, якщо мета зникла/померла/перестала бути Ally, залишилося не більше 5 витривалості або перепад Z перевищив 16. false означає йти пішки. ToArray передає список рядків умов; розмір заздалегідь не задається. Якщо мета вже не Ally, рух не розпочнеться.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-слідувати-до-наближення-потім-повністю-вимкнути-режим--клас-сценарію"></a>
### 6. Слідувати до наближення, потім повністю вимкнути режим – клас сценарію

**Параметри та порядок виконання:**

- Підтримувана дистанція 1, умова зупинки <=3; перевірка кожні 250 мс може помітити досягнення із затримкою. Таймаут 15000 мс не дозволяє супроводжувати нескінченно. Повернення Follow все ще означає прийняття, не досягнення трьох клітин.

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
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-зібрати-умови-в-do--кінець-циклу-зупинитись-при-статусі-5-або-6--прямий-скрипт"></a>
### 7. Зібрати умови в DO … кінець циклу: зупинитись при статусі 5 або 6 — прямий скрипт

**Параметри та порядок виконання:**

- while збирає окрему умову для кожного елемента статусу. Зупинка при статусі 5 АБО 6, своїх HP <=40% АБО через 30000 мс. Порожній статус пропустить цикл, але дві наступні умови залишаться. Нові рядки додавайте до Follow; подальша зміна List не змінює вже встановлену копію. Для background-перевірок тіло циклу не потрібно виконувати повторно.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-свої-вирази-в-кінець-циклу-until-і-обовязкова-зупинка-finally--функція-сценарію"></a>
### 8. Свої вирази в кінець циклу UNTIL і обов'язкова зупинка Finally — функція сценарію

**Параметри та порядок виконання:**

- StopEscort(leader, startedAt) повертає bool-сумісні 1/0: мета далі 12 клітин АБО свої HP <=30 АБО минуло 30 секунд. Додайте || (ще_умова); для обов'язкового поєднання двох перевірок використовуйте (умову A && умову B). Невідомі HP можуть читатися як 0; приклад тоді відмовляється розпочинати. Поки скрипт виконується, він перевіряє вирази приблизно кожні 250 мс; пауза скрипта зупиняє ці перевірки. Finally відправляє зупинку за звичайного виходу/помилки; скасування власника додатково відстежує клієнт. Якщо ціль зникла і клієнт вже зупинив Follow, цей цикл завершиться за своїми умовами, пізніше перевірки таймууту. Для роботи після закінчення методу використовуйте четвертий аргумент, як у попередніх прикладах.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-бігти-до-точного-x-y-z--клас-сценарію"></a>
### 9. Бігти до точного X, Y, Z – клас сценарію

**Параметри та порядок виконання:**

- П'ять аргументів: X = 1445, Y = 1690, Z = 0, допуск X / Y = 0, біг. Повернення 1 означає ухвалення, а не вже виконане прибуття. На місці завдання повністю вимкнеться. Для дострокової ручної зупинки викличте UO.Follow(0).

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
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-до-точки-зі-зупинкою-за-своїми-hp-паралічем-або-часом--прямий-скрипт"></a>
### 10. До точки зі зупинкою за своїми HP, паралічем або часом — прямий скрипт

**Параметри та порядок виконання:**

- При HP <=40%, паралічі або після 30 секунд клієнт припиняє поточний шлях. Інакше завдання завершиться в межах двох клітин X/Y від (1445,1690), суворо на Z = 0. Перевірки тривають і під час пошуку шляху, й у русі; це не разова перевірка перед стартом. target.* тут не застосовується.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-йти-до-точки-але-закінчити-супровід-за-три-клітини-до-неї--функція-сценарію"></a>
### 11. Йти до точки, але закінчити супровід за три клітини до неї – функція сценарію

**Параметри та порядок виконання:**

- distance=0 у викликі задає точне прибуття, але умова distance<=3 припиняє завдання раніше, коли чергова перевірка помітить таку відстань. false означає ходьбу. Перепад Z>16 або 20000 мс теж зупиняють завдання. Напрямок не гарантує прохідності; замініть усунення на точку свого маршруту.

<a name="uo-follow-стандартна-швидкість-руху"></a>
## Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-реалізація-команди"></a>
## Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-follow-uofollow--uofollow"></a>
### `UO.Follow()` — `UO.Follow()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
### `UO.Follow(target)` — `UO.Follow(Any)`

**Параметри:** `target` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**Параметри:** `target` (Any), `distance` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**Параметри:** `target` (Any), `distance` (Any), `running` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**Параметри:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>
