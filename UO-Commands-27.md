# Команди UO 27

<a name="entry-api-uo-setautobuydelay"></a>

<a name="entry-api-uo-setautobuydelay-uo-setautobuydelay"></a>
<a name="entry-api-uo-setautobuydelay-uosetautobuydelay"></a>
## UO.SetAutoBuyDelay

[Код точки входу](Runtime-Entry-Points#entry-uo-setautobuydelay)

[Українська](UO-Topic-shops-vendors#uo-setautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-setautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

<a name="entry-api-uo-setautobuydelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetAutoBuyDelay(object? value);
```

<a name="entry-api-uo-setautobuydelay-призначення"></a>
### Призначення

затримка автоматичної купівлі.

<a name="entry-api-uo-setautobuydelay-параметри"></a>
### Параметри

`value` — затримка автоматичної купівлі. мілісекунди. `0…65535`.

<a name="entry-api-uo-setautobuydelay-повернене-значення"></a>
### Повернене значення

`void`.

Початкове значення: `3`.

<a name="entry-api-uo-setautobuydelay-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setautobuydelay-реальна-поведінка"></a>
### Реальна поведінка

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-setautobuydelay-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-setautobuydelay-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,SetAutoBuyDelay 0
```


<a name="entry-api-uo-setautoselldelay"></a>

<a name="entry-api-uo-setautoselldelay-uo-setautoselldelay"></a>
<a name="entry-api-uo-setautoselldelay-uosetautoselldelay"></a>
## UO.SetAutoSellDelay

[Код точки входу](Runtime-Entry-Points#entry-uo-setautoselldelay)

[Українська](UO-Topic-shops-vendors#uo-setautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-setautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

<a name="entry-api-uo-setautoselldelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetAutoSellDelay(object? value);
```

<a name="entry-api-uo-setautoselldelay-призначення"></a>
### Призначення

затримка автоматичного продажу.

<a name="entry-api-uo-setautoselldelay-параметри"></a>
### Параметри

`value` — затримка автоматичного продажу. мілісекунди. `0…65535`.

<a name="entry-api-uo-setautoselldelay-повернене-значення"></a>
### Повернене значення

`void`.

Початкове значення: `3`.

<a name="entry-api-uo-setautoselldelay-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setautoselldelay-реальна-поведінка"></a>
### Реальна поведінка

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-setautoselldelay-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-setautoselldelay-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,SetAutoSellDelay 0
```


<a name="entry-api-uo-setbadlocation"></a>

[Українська](UO-Commands-27#entry-api-uo-setbadlocation) · [Русский](RU-UO-Commands-27#entry-api-uo-setbadlocation) · [English](EN-UO-Commands-21#entry-api-uo-setbadlocation) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setbadlocation) · [Français](FR-UO-Commands-23#entry-api-uo-setbadlocation) · [Italiano](IT-UO-Commands-22#entry-api-uo-setbadlocation) · [Español](ES-UO-Commands-22#entry-api-uo-setbadlocation) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setbadlocation) · [日本語](JA-UO-Commands-24#entry-api-uo-setbadlocation) · [한국어](KO-UO-Commands-23#entry-api-uo-setbadlocation)

<a name="entry-api-uo-setbadlocation-uosetbadlocation"></a>
## UO.SetBadLocation

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setbadlocation-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetBadLocation(object? x, object? y);
```

Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, MoveXYZ та запитів GetPathArray/GetPathArray3D.

<a name="entry-api-uo-setbadlocation-параметри"></a>
### Параметри

- `x` — Світовий X клітини, що виключається.
- `y` — Світовий Y клітини, що виключається.

<a name="entry-api-uo-setbadlocation-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="entry-api-uo-setbadlocation-поведінка"></a>
### Поведінка

- Ключ складається з X/Y, без карти та Z. Координати мають бути цілими в межах 0..65535; Вихід за діапазон викликає помилку скрипта.
- Заборони відносяться до runtime скрипта. Новий маршрут або запит отримує їхній знімок. Вже маршрут, що йде, зберігає свій знімок, включаючи внутрішній перерахунок. Після зміни списку запустіть новий маршрут.
- Це не зміна карти: звичайний ручний рух та маршрути іншого runtime не отримують цю заборону. Вихідну клітину можна залишити, навіть якщо вона відзначена забороненою.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setbadlocation-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setbadlocation-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="entry-api-uo-setbadlocation-1-виключити-сусідню-клітинку-з-розрахунку--прямий-скрипт"></a>
#### 1. Виключити сусідню клітинку з розрахунку – прямий скрипт

**Параметри та порядок виконання:**

- X/Y — клітина на схід від персонажа.
- Якщо можливий обхід, повертається інший шлях; персонаж не рухається.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-setbadlocation-2-додати-дві-клітинки--функція-сценарію"></a>
#### 2. Додати дві клітинки – функція сценарію

**Параметри та порядок виконання:**

- Кожен дзвінок додає одну пару X/Y.
- Повторення пари не створює другої окремої заборони; Z не є параметром.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="entry-api-uo-setbadlocation-3-задати-відому-перешкоду-в-сусідній-клітині--клас-сценарію"></a>
#### 3. Задати відому перешкоду в сусідній клітині – клас сценарію

**Параметри та порядок виконання:**

- Координати замініть реально непрохідною клітиною. Команда налаштовує локальні дані маршруту та не створює об'єкт у світі.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setbadlocation-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setbadlocation-uosetbadlocationx-y--uosetbadlocationanyany"></a>
#### `UO.SetBadLocation(x, y)` — `UO.SetBadLocation(Any,Any)`

**Параметри:** `x` (Any), `y` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1f983c64867d67ed).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setbadobject"></a>

[Українська](UO-Commands-27#entry-api-uo-setbadobject) · [Русский](RU-UO-Commands-27#entry-api-uo-setbadobject) · [English](EN-UO-Commands-21#entry-api-uo-setbadobject) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setbadobject) · [Français](FR-UO-Commands-23#entry-api-uo-setbadobject) · [Italiano](IT-UO-Commands-22#entry-api-uo-setbadobject) · [Español](ES-UO-Commands-22#entry-api-uo-setbadobject) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setbadobject) · [日本語](JA-UO-Commands-24#entry-api-uo-setbadobject) · [한국어](KO-UO-Commands-23#entry-api-uo-setbadobject)

<a name="entry-api-uo-setbadobject-uosetbadobject"></a>
## UO.SetBadObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setbadobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetBadObject(object? objType, object? color, object? radius);
```

Виключає з наступних маршрутів та запитів шляху клітини навколо завантажених предметів світу, вибраних graphic та hue.

<a name="entry-api-uo-setbadobject-параметри"></a>
### Параметри

- `objType` — Graphic/type предмета, 0..65535. 0xFFFF або -1 дозволяє будь-який тип. Це не serial конкретного екземпляра.
- `color` — Hue предмета, 0..65535. 0xFFFF або -1 дозволяє будь-який колір; 0 означає саме hue 0.
- `radius` — Радіус у клітинах, 0..255 включно. 0 виключає клітину предмета. R виключає квадрат max(abs(dx),abs(dy)) <= R навколо нього, включаючи діагональні клітини.

<a name="entry-api-uo-setbadobject-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="entry-api-uo-setbadobject-поведінка"></a>
### Поведінка

- Параметри є обов'язковими. Невідповідний діапазон викликає помилку скрипта, а не мовчазне усічення числа.
- Правила накопичуються у поточному runtime. Збіглися правила об'єднуються: для одного предмета застосовується найбільший радіус. ClearBadObjectList видаляє всі ці правила.
- Враховуються завантажені динамічні предмети з Container=0, включаючи доступні для клієнта двері. Предмети всередині контейнерів, NPC та статика картки цим фільтром не вибираються. Для персонажів використовуйте avoidMobiles, для окремих клітин - SetBadLocation.
- На початку MoveXY/MoveXYZ або GetPathArray/GetPathArray3D створюється знімок правил та положень предметів. Подальші зміни світу та списку не змінюють цей знімок; новий запуск отримує нові дані.
- Фільтр не надсилає нічого серверу, не змушує закритий контейнер завантажити вміст та не змінює ручний рух. Правила X/Y не мають окремого обмеження Z.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setbadobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setbadobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="entry-api-uo-setbadobject-2-перевірити-шлях-з-точним-кольором-без-руху--функція-сценарію"></a>
#### 2. Перевірити шлях з точним кольором без руху – функція сценарію

**Параметри та порядок виконання:**

- Color = 0x0044 вибирає тільки цей hue, а Radius = 0 виключає тільки зайняту предметом клітину. ClearBadObjectList видаляє колишні правила типу та кольору.
- GetPathArray повертає записи [x,y,z], включаючи вихідну точку. Порожній масив означає відсутність повного шляху за поточних обмежень. Персонаж залишається дома.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-setbadobject-3-тимчасово-виключити-клітини-будь-яких-предметів-світу--клас-сценарію"></a>
#### 3. Тимчасово виключити клітини будь-яких предметів світу – клас сценарію

**Параметри та порядок виконання:**

- ObjType=-1 і Color=-1 — обидва wildcard. Radius=0 виключає клітинки всіх завантажених предметів світу, але не NPC і не вміст сумок.
- Очищення діє на майбутні запити. Вже отриманий path зберігається; це масив координат, а чи не активний маршрут.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setbadobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setbadobject-uosetbadobjectobjtype-color-radius--uosetbadobjectanyanyany"></a>
#### `UO.SetBadObject(objType, color, radius)` — `UO.SetBadObject(Any,Any,Any)`

**Параметри:** `objType` (Any), `color` (Any), `radius` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-c95131d0d6e60f0d).
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setbadobject":

                {

                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);

                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");

                    state.BadObjects.Add(type + "," + hue + "," + radius);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setcatchbag"></a>

[Українська](UO-Commands-27#entry-api-uo-setcatchbag) · [Русский](RU-UO-Commands-27#entry-api-uo-setcatchbag) · [English](EN-UO-Commands-21#entry-api-uo-setcatchbag) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setcatchbag) · [Français](FR-UO-Commands-23#entry-api-uo-setcatchbag) · [Italiano](IT-UO-Commands-22#entry-api-uo-setcatchbag) · [Español](ES-UO-Commands-22#entry-api-uo-setcatchbag) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setcatchbag) · [日本語](JA-UO-Commands-24#entry-api-uo-setcatchbag) · [한국어](KO-UO-Commands-23#entry-api-uo-setcatchbag)

<a name="entry-api-uo-setcatchbag-uosetcatchbag"></a>
## UO.SetCatchBag

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setcatchbag-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetCatchBag();
void UO.SetCatchBag(object? container);
```

<a name="entry-api-uo-setcatchbag-параметри"></a>
### Параметри

- `container` - Serial контейнера, його збережене ім'я, "backpack" або "my". 0 знімає призначення. Без аргументів використовується lastobject — останній застосований об'єкт, а чи не скидання. Якщо ім'я не дозволилося у позитивний serial, призначення знімається. Сама установка не перевіряє серверну доступність та придатність об'єкта для перенесення.

<a name="entry-api-uo-setcatchbag-повернене-значення"></a>
### Повернене значення

void: значення, що повертається, немає. Не можна використовувати var result = UO.SetCatchBag(...), if UO.SetCatchBag(...) або очікувати число 1 як підтвердження. Реальне переміщення виконує окрема команда, наприклад Grab.

<a name="entry-api-uo-setcatchbag-поведінка"></a>
### Поведінка

- UO.SetCatchBag() та UO.SetReceivingContainer() мають різні значення форми без аргументів: перша бере lastobject, друга скидає контейнер.
- Явний скидання: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() або UO.SetCatchBag(0). Після скидання Grab без окремого призначення використовує рюкзак.
- Установлений serial не означає, що сервер дозволить покласти туди предмет. Відстань, існування та доступність перевіряються під час фактичного перенесення.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setcatchbag-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setcatchbag-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetCatchBag");
UO.SetCatchBag();
```

<a name="entry-api-uo-setcatchbag-1-явно-призначити-свій-рюкзак---прямий-скрипт"></a>
#### 1. Явно призначити свій рюкзак - прямий скрипт

**Параметри та порядок виконання:**

- Єдиний параметр container отримує рядок "backpack". Runtime дозволяє її в serial свого рюкзака.
- Виклик записано окремим рядком без var result, тому що повертає Unit. Повідомлення Print описує налаштування, а не підтверджує перенесення предмета.

```csharp
var destination = "backpack";
UO.SetCatchBag(destination);
UO.Print("Receiving container: own backpack");
```

<a name="entry-api-uo-setcatchbag-2-вибрати-останній-використаний-контейнер--функція-сценарію"></a>
#### 2. Вибрати останній використаний контейнер – функція сценарію

**Параметри та порядок виконання:**

- Це навантаження параметрів немає: всередині використовується ім'я lastobject.
- Порожні дужки не означають скидання. Попередньо оберіть відповідний контейнер звичайним подвійним кліком. Доступність сумки для перенесення залежить від поточного стану гри.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag();
    UO.Print("Destination taken from lastobject");
    return null;
}
```

<a name="entry-api-uo-setcatchbag-3-задати-конкретний-serial-і-потім-повернути-стандартне-призначення--клас-сценарію"></a>
#### 3. Задати конкретний serial і потім повернути стандартне призначення – клас сценарію

**Параметри та порядок виконання:**

- У першому викликі container=bag містить hex-рядок serial. 0x40001234 - приклад, його потрібно замінити своїм значенням.
- У другому дзвінку container=0 знімає призначення. Наступні Grab без явного контейнера використовують рюкзак.
- Скидання знаходиться після передбачуваного блоку переносів. Встановлення та скидання не повертають результат і не переміщують предмети власними силами.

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
        var bag = "0x40001234";
        UO.SetCatchBag(bag);
        UO.Print("Configured destination: " + bag);
        UO.SetCatchBag(0);
        UO.Print("Destination reset to the normal backpack fallback");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setcatchbag-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setcatchbag-uosetcatchbag--uosetcatchbag"></a>
#### `UO.SetCatchBag()` — `UO.SetCatchBag()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-5#helper-500e871f74be673c).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<a name="entry-api-uo-setcatchbag-uosetcatchbagcontainer--uosetcatchbagany"></a>
#### `UO.SetCatchBag(container)` — `UO.SetCatchBag(Any)`

**Параметри:** `container` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-5#helper-500e871f74be673c).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setcatchbag":

                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setclassmask"></a>

[Українська](UO-Commands-27#entry-api-uo-setclassmask) · [Русский](RU-UO-Commands-27#entry-api-uo-setclassmask) · [English](EN-UO-Commands-21#entry-api-uo-setclassmask) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setclassmask) · [Français](FR-UO-Commands-23#entry-api-uo-setclassmask) · [Italiano](IT-UO-Commands-22#entry-api-uo-setclassmask) · [Español](ES-UO-Commands-22#entry-api-uo-setclassmask) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setclassmask) · [日本語](JA-UO-Commands-24#entry-api-uo-setclassmask) · [한국어](KO-UO-Commands-23#entry-api-uo-setclassmask)

<a name="entry-api-uo-setclassmask-uosetclassmask"></a>
## UO.SetClassMask

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setclassmask-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.SetClassMask(object? name, object? required);
int UO.SetClassMask(object? name, object? required, object? forbidden);
```

Створює або замінює власний клас екіпірування для classMask в UO.AttackNearest. Ви вибираєте ім'я та graphic/type речей; вбудовані назви професій не потрібні.

<a name="entry-api-uo-setclassmask-параметри"></a>
### Параметри

- `name` — Непустий рядок з вашою назвою, наприклад "DTMH", "моя_група", "арчер_з_щитом". Регістр не важливий, прогалини по краях забираються. | , ; заборонено: це роздільники пріоритетів. any/all/-1 зарезервовані для відключення фільтра.
- `required` — Один type, плоский масив альтернатив або масив обов'язкових груп. Кожна група - type або плоский масив. Потрібна хоча б одна річ із кожної групи; порожні обов'язкові групи неприпустимі. Кожен type — int/числовий/hex-рядок 1..65534. Вкладеність глибше за масив груп не приймається. Це graphic речей, не serial і не body персонажа.
- `forbidden` — необов'язковий type або плоский масив заборонених типів. За замовчуванням заборонених речей немає; порожній масив також дозволено. Якщо будь-яка така річ одягнена, правило не збігається. Ті самі межі 1..65534; -1/any тут не приймаються. Цілком забороняти всі альтернативи обов'язкової групи не можна.

<a name="entry-api-uo-setclassmask-повернене-значення"></a>
### Повернене значення

int 1 — правило перевірено та записано. Помилковий тип/ім'я/порожня обов'язкова група/суперечність викликає помилку скрипта, яку можна перехопити try/CATCH; колишнє правило зберігається. Чи не повертає serial або знайдених персонажів, не починає атаку.

<a name="entry-api-uo-setclassmask-поведінка"></a>
### Поведінка

- Ім'я — мітка користувача, а не серверна професія. Можна назвати правило DTMH, мою групу або будь-яким іншим словом. Двигун не визначає навички/клас на сервері на ім'я персонажа.
- Required один type або плоский масив означає хоча б одну річ зі списку. Масив груп означає: потрібна хоча б одна річ із КОЖНОЇ групи. Наприклад [шкіра, палиці] вимагає шкіру І палицю. Це набір альтернатив, а не вимога одягнути весь перерахований гардероб.
- Будь-яка одягнена річ з forbidden виключає персонажа з цього правила, навіть у виконаних required. Шкіра плюс заборонений chain не проходить правило шкіри. Інші правила продовжують перевірятись.
- Враховуються лише завантажені речі, одягнені на шарах 1..24 крім рюкзака 21. Вміст рюкзака/скрині, маунт 25, магазин 26..28 та банк 29 не вважаються одягом. Порівнюється graphic/type; serial, ім'я та hue речі тут не використовуються.
- Список без завантаженого відповідного екіпірування не збігається. Відсутність забороненої речі в локальних даних не доводить її відсутність на сервері, якщо сервер ще не надіслав екіпірування. Клієнт не вгадує приховані дані.
- Правила належать одному runtime скрипту, включаючи його функції та Include; не передаються іншим самостійним запускам та не зберігаються у профіль. При новому запуску визначте їх знову, наприклад, загальною процедурою налаштування. Повторний SetClassMask замінює правило з тим самим ім'ям тільки після повної перевірки нових даних.
- Масиви копіюються під час реєстрації. Зміна вихідного масиву не змінює правило: повторіть SetClassMask. Кілька правил, що збіглися, дозволяються порядком імен в classMask. Жодних стандартних таблиць одягу сервера немає.

<a name="entry-api-uo-setclassmask-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setclassmask-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.SetClassMask("simple_sword", 0x0F5E);
UO.Print("SetClassMask: " + Convert.ToString(result));
```

<a name="entry-api-uo-setclassmask-1-dtmh-своя-шкіра-без-chain---прямий-скрипт"></a>
#### 1. DTMH: своя шкіра без chain - прямий скрипт

**Параметри та порядок виконання:**

- DTMH — лише ваше ім'я. Значення в myLeather/forbiddenChain — приклади: замініть/доповніть реальними graphic вашого сервера. Плоский список означає OR, а не повний комплект.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setclassmask-2-свої-назви-свої-речі-та-порядок-атаки--функція-сценарію"></a>
#### 2. Свої назви, свої речі та порядок атаки – функція сценарію

**Параметри та порядок виконання:**

- Спочатку вибирається DTMH; тільки якщо підходящих DTMH немає - важкий, потім мисливець. DTMH на 10 клітинах має пріоритет над важким на 2 клітинах. Для зворотного порядку поміняйте рядок classMask. З двох DTMH вибирається найближчий.
- Gear — повністю наведена функція користувача C#, не окрема команда UO. Два масиву Gear(leather, staves) утворюють дві обов'язкові групи. Додавання типу у leather розширює альтернативи; не вимагає вдягати дві шкіряні речі.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var notoriety = "5|6";
    var distance = 12;
    var body = -1;
    var maxZ = 8;
    dynamic nearest = true;
    var color = -1;
    var classMask = "DTMH|тяжёлый|охотник";
    dynamic aliveOnly = true;
    dynamic visibleOnly = true;
    var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
    if (Truth(enemy == 0))
    {
        UO.Print("No matching enemy; no attack sent");
        return null;
    }

    UO.AddObject("selected_enemy", enemy);
    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setclassmask-3-повний-набір-обовязкових-типів-через-оголошення-змінної--клас-сценарію"></a>
#### 3. Повний набір обов'язкових типів через оголошення змінної – клас сценарію

**Параметри та порядок виконання:**

- оголошення змінної required[1] створює два елементи з індексами 0 та 1. Дві вкладені групи вимагають torso Та weapon; плоский [torsoType,weaponType] означав би torso АБО weapon.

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-setclassmask-4-змінити-одяг-у-правилі-перед-наступною-атакою--прямий-скрипт"></a>
#### 4. Змінити одяг у правилі перед наступною атакою – прямий скрипт

**Параметри та порядок виконання:**

- Повторна реєстрація замінює копію правила. Старе ім'я залишається тим самим, тому рядок пріоритетів переписувати не потрібно.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setclassmask-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setclassmask-uosetclassmaskname-required--uosetclassmaskanyany"></a>
#### `UO.SetClassMask(name, required)` — `UO.SetClassMask(Any,Any)`

**Параметри:** `name` (Any), `required` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](Runtime-Helpers-3#helper-301bc1ded0b9d173).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a name="entry-api-uo-setclassmask-uosetclassmaskname-required-forbidden--uosetclassmaskanyanyany"></a>
#### `UO.SetClassMask(name, required, forbidden)` — `UO.SetClassMask(Any,Any,Any)`

**Параметри:** `name` (Any), `required` (Any), `forbidden` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`](Runtime-Helpers-3#helper-301bc1ded0b9d173).
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setcontextmenuhook"></a>

[Українська](UO-Commands-27#entry-api-uo-setcontextmenuhook) · [Русский](RU-UO-Commands-27#entry-api-uo-setcontextmenuhook) · [English](EN-UO-Commands-21#entry-api-uo-setcontextmenuhook) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [Français](FR-UO-Commands-23#entry-api-uo-setcontextmenuhook) · [Italiano](IT-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [Español](ES-UO-Commands-22#entry-api-uo-setcontextmenuhook) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setcontextmenuhook) · [日本語](JA-UO-Commands-24#entry-api-uo-setcontextmenuhook) · [한국어](KO-UO-Commands-23#entry-api-uo-setcontextmenuhook)

<a name="entry-api-uo-setcontextmenuhook-uosetcontextmenuhook"></a>
## UO.SetContextMenuHook

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setcontextmenuhook-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetContextMenuHook(object? menuID, object? entryNumber);
```

Реєструє одноразовий вибір контекстного меню.

<a name="entry-api-uo-setcontextmenuhook-параметри"></a>
### Параметри

- `menuID` - Serial об'єкта меню, наводиться до uint; 0 підходить будь-якому serial. Це не server gump ID.
- `entryNumber` - Нульовий індекс пункту; негативне значення вимикає очікуваний context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

<a name="entry-api-uo-setcontextmenuhook-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-setcontextmenuhook-поведінка"></a>
### Поведінка

- Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.
- Якщо SelectBadNewbieItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

<a name="entry-api-uo-setcontextmenuhook-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setcontextmenuhook-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetContextMenuHook");
UO.SetContextMenuHook(0, 0);
```

<a name="entry-api-uo-setcontextmenuhook-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Реєструє одноразовий вибір контекстного меню.

```csharp
UO.SetContextMenuHook(0, 0);
```

<a name="entry-api-uo-setcontextmenuhook-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

<a name="entry-api-uo-setcontextmenuhook-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Якщо SelectBadNewbieItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setcontextmenuhook-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setcontextmenuhook-uosetcontextmenuhookmenuid-entrynumber--uosetcontextmenuhookanyany"></a>
#### `UO.SetContextMenuHook(menuID, entryNumber)` — `UO.SetContextMenuHook(Any,Any)`

**Параметри:** `menuID` (Any), `entryNumber` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-74c7c5f8331e76b1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdefault"></a>

[Українська](UO-Commands-27#entry-api-uo-setdefault) · [Русский](RU-UO-Commands-27#entry-api-uo-setdefault) · [English](EN-UO-Commands-21#entry-api-uo-setdefault) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdefault) · [Français](FR-UO-Commands-23#entry-api-uo-setdefault) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdefault) · [Español](ES-UO-Commands-22#entry-api-uo-setdefault) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdefault) · [日本語](JA-UO-Commands-24#entry-api-uo-setdefault) · [한국어](KO-UO-Commands-23#entry-api-uo-setdefault)

<a name="entry-api-uo-setdefault-uosetdefault"></a>
## UO.SetDefault

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setdefault-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetDefault(object? name, object? @object);
```

Зберігає іменований або serial в стані runtime.

<a name="entry-api-uo-setdefault-параметри"></a>
### Параметри

- `name` — Ім'я або як текст, регістр обробляє Objects-словник.
- `object` — Serial/аліас через Arg/GetObject. Назва та serial ідуть у цьому порядку.

<a name="entry-api-uo-setdefault-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-setdefault-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias викликає state.Objects.Set(Text(0),Arg(1)). Інтерактивного вибору немає; існування serial не перевіряється.
- Це запис імені об’єкта, не скидання профілю й не відновлення всіх налаштувань до defaults. Під час наступних викликів alias знову перетворюється на посилання на об’єкт.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setdefault-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setdefault-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="entry-api-uo-setdefault-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає іменований або serial в стані runtime.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="entry-api-uo-setdefault-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias викликає state.Objects.Set(Text(0),Arg(1)). Інтерактивного вибору немає; існування serial не перевіряється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="entry-api-uo-setdefault-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це запис імені об’єкта, не скидання профілю й не відновлення всіх налаштувань до defaults. Під час наступних викликів alias знову перетворюється на посилання на об’єкт.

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
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdefault-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**Параметри:** `name` (Any), `object` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-1#helper-1d212f3bf5c64e7c).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdress"></a>

[Українська](UO-Commands-27#entry-api-uo-setdress) · [Русский](RU-UO-Commands-27#entry-api-uo-setdress) · [English](EN-UO-Commands-21#entry-api-uo-setdress) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdress) · [Français](FR-UO-Commands-23#entry-api-uo-setdress) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdress) · [Español](ES-UO-Commands-22#entry-api-uo-setdress) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdress) · [日本語](JA-UO-Commands-24#entry-api-uo-setdress) · [한국어](KO-UO-Commands-23#entry-api-uo-setdress)

<a name="entry-api-uo-setdress-uosetdress"></a>
## UO.SetDress

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setdress-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetDress();
void UO.SetDress(object? name);
```

Запам'ятовує поточні одягнені одяг та зброю для подальшого відновлення.

<a name="entry-api-uo-setdress-параметри"></a>
### Параметри

- `name` - Строкове ім'я набору, наприклад "travel" або "battle". Імена нечутливі до регістру. Набори одягу та зброї зберігаються окремо: однакове ім'я допустиме в обох. Це не ID речі та не ім'я файлу. Тільки SetDress допускає відсутність імені: тоді записується окремий набір для DressSavedSet/EquipDressSet.

<a name="entry-api-uo-setdress-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; не привласнюйте результат і не порівнюйте його з true. Збереження та видалення змінюють запис, а не екіпірування.

<a name="entry-api-uo-setdress-поведінка"></a>
### Поведінка

- Одяг: шари 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Зброя: тільки 1 та 2. Волосся, борода, рюкзак, тварина та банк у ці набори не входять.
- Записуються конкретні serial вже завантажених речей у своїх шарах. Повторне збереження того самого імені замінює запис. Порожні шари теж мають сенс: при відновленні відповідний шар буде звільнений у власний рюкзак. Тому збережений повністю порожній набір знімає речі своїх прошарків.
- Набір зберігається в стані runtime. Сам виклик не створює файл і не гарантує перенесення набору в інший профіль або новий timer. Спочатку збережіть потрібний набір у стані. Завантаження/збереження загального стану клієнта – окремий механізм.
- [UO.SetDress](UO-Commands-27#entry-api-uo-setdress) · [UO.Dress](UO-Commands-06#entry-api-uo-dress) · [UO.DressSavedSet](UO-Commands-06#entry-api-uo-dresssavedset) · [UO.SetArm](UO-Commands-26#entry-api-uo-setarm) · [UO.Arm](UO-Commands-02#entry-api-uo-arm) · [UO.DressSpeed](UO-Commands-06#entry-api-uo-dressspeed)
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setdress-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setdress-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetDress");
UO.SetDress();
```

<a name="entry-api-uo-setdress-1-пряме-використання--прямий-скрипт"></a>
#### 1. Пряме використання – прямий скрипт

**Параметри та порядок виконання:**

- Знімок робиться зараз, коли потрібні речі вже одягнені. Виклик не надягає предметів з рюкзака.

```csharp
UO.SetDress("travel");
```

<a name="entry-api-uo-setdress-2-імена-та-режим-запиту--функція-сценарію"></a>
#### 2. Імена та режим запиту – функція сценарію

**Параметри та порядок виконання:**

- Однакове ім'я використовується у різних сховищах. SetDress() також окремо зберігає безіменний набір; це не вибір раніше записаного імені.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

<a name="entry-api-uo-setdress-3-повний-допоміжний-сценарій---клас-сценарію"></a>
#### 3. Повний допоміжний сценарій - клас сценарію

**Параметри та порядок виконання:**

- SaveIfReady перевіряє контрольний шар: 3 — взуття для одягу, 1 — права рука для зброї. Якщо вона порожня, знімок не перезаписується. Повертається 1/0 належить помічнику, а не SetDress/SetArm.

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdress-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setdress-uosetdress--uosetdress"></a>
#### `UO.SetDress()` — `UO.SetDress()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-14d3025f2415c2b5).
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](Runtime-Helpers-C#helper-c9f216be81e799dd): `SetDress("__stealth_saved_set__")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setdress": SetDress("__stealth_saved_set__"); return InjectionValue.Unit;
```

<a name="entry-api-uo-setdress-uosetdressname--uosetdressstring"></a>
#### `UO.SetDress(name)` — `UO.SetDress(String)`

**Параметри:** `name` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](Runtime-Helpers-C#helper-c9f216be81e799dd).
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, dressSets, dressLayers, "Clothing set.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetDress(string name)

            => SetEquip(name, dressSets, dressLayers, "Clothing set.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setdressspeed"></a>

[Українська](UO-Commands-27#entry-api-uo-setdressspeed) · [Русский](RU-UO-Commands-27#entry-api-uo-setdressspeed) · [English](EN-UO-Commands-21#entry-api-uo-setdressspeed) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setdressspeed) · [Français](FR-UO-Commands-23#entry-api-uo-setdressspeed) · [Italiano](IT-UO-Commands-22#entry-api-uo-setdressspeed) · [Español](ES-UO-Commands-22#entry-api-uo-setdressspeed) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setdressspeed) · [日本語](JA-UO-Commands-24#entry-api-uo-setdressspeed) · [한국어](KO-UO-Commands-23#entry-api-uo-setdressspeed)

<a name="entry-api-uo-setdressspeed-uosetdressspeed"></a>
## UO.SetDressSpeed

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setdressspeed-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetDressSpeed(object? delayms);
```

Задає паузу між запитами перевдягання.

<a name="entry-api-uo-setdressspeed-параметри"></a>
### Параметри

- `delayms` - int, мілісекунди. Значення обмежується до 10..10000 включно.

<a name="entry-api-uo-setdressspeed-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-setdressspeed-поведінка"></a>
### Поведінка

- SetDressSpeed зберігає state.DressSpeed = max (10, min(10000, delayms)). Цим користуються операції збережених комплектів; швидкість дозволених сервером дій не змінюється.
- Значення менше 10 стає 10, більше 10000 — 10000. Команда не вдягає та не знімає предмети.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setdressspeed-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setdressspeed-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetDressSpeed");
UO.SetDressSpeed(250);
```

<a name="entry-api-uo-setdressspeed-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Задає паузу між запитами перевдягання.

```csharp
UO.SetDressSpeed(250);
```

<a name="entry-api-uo-setdressspeed-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- SetDressSpeed зберігає state.DressSpeed = max (10, min(10000, delayms)). Цим користуються операції збережених комплектів; швидкість дозволених сервером дій не змінюється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

<a name="entry-api-uo-setdressspeed-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Значення менше 10 стає 10, більше 10000 — 10000. Команда не вдягає та не знімає предмети.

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setdressspeed-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setdressspeed-uosetdressspeeddelayms--uosetdressspeedinteger"></a>
#### `UO.SetDressSpeed(delayms)` — `UO.SetDressSpeed(Integer)`

**Параметри:** `delayms` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](Runtime-Helpers-C#helper-c1620738aec3f638).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetDressSpeed(int delayms) => state.DressSpeed = Math.Max(10, Math.Min(10_000, delayms));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-seteasyuo"></a>

[Українська](UO-Commands-27#entry-api-uo-seteasyuo) · [Русский](RU-UO-Commands-27#entry-api-uo-seteasyuo) · [English](EN-UO-Commands-21#entry-api-uo-seteasyuo) · [Deutsch](DE-UO-Commands-22#entry-api-uo-seteasyuo) · [Français](FR-UO-Commands-23#entry-api-uo-seteasyuo) · [Italiano](IT-UO-Commands-22#entry-api-uo-seteasyuo) · [Español](ES-UO-Commands-22#entry-api-uo-seteasyuo) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-seteasyuo) · [日本語](JA-UO-Commands-24#entry-api-uo-seteasyuo) · [한국어](KO-UO-Commands-23#entry-api-uo-seteasyuo)

<a name="entry-api-uo-seteasyuo-uoseteasyuo"></a>
## UO.SetEasyUO

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-seteasyuo-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetEasyUO(object? number, object? value);
```

Записує рядкове значення у Windows registry EasyUO.

<a name="entry-api-uo-seteasyuo-параметри"></a>
### Параметри

- `number` - int номер значення, форматується double без *-префіксу.
- `value` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-seteasyuo-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-seteasyuo-поведінка"></a>
### Поведінка

- На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.string). На інших ОС виводить повідомлення та не записує.
- Це зовнішній постійний запис в registry поточного користувача, не scoped global runtime і не ігровий serial. Помилки доступу до registra не приховуються цією функцією.

<a name="entry-api-uo-seteasyuo-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-seteasyuo-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="entry-api-uo-seteasyuo-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Записує рядкове значення у Windows registry EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="entry-api-uo-seteasyuo-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- На Windows відкриває/створює HKCU\Software\EasyUO з правом запису, SetValue(decimalNumber,value,RegistryValueKind.String). На інших ОС виводить повідомлення та не записує.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="entry-api-uo-seteasyuo-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це зовнішній постійний запис в registry поточного користувача, не scoped global runtime і не ігровий serial. Помилки доступу до registra не приховуються цією функцією.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-seteasyuo-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**Параметри:** `number` (Any), `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](Runtime-Helpers-A#helper-a3c6ad4e4efe6b33).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](Runtime-Helpers-5#helper-52a91cc86def7a37): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setevent"></a>

[Українська](UO-Commands-27#entry-api-uo-setevent) · [Русский](RU-UO-Commands-27#entry-api-uo-setevent) · [English](EN-UO-Commands-21#entry-api-uo-setevent) · [Deutsch](DE-UO-Commands-22#entry-api-uo-setevent) · [Français](FR-UO-Commands-23#entry-api-uo-setevent) · [Italiano](IT-UO-Commands-22#entry-api-uo-setevent) · [Español](ES-UO-Commands-22#entry-api-uo-setevent) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setevent) · [日本語](JA-UO-Commands-25#entry-api-uo-setevent) · [한국어](KO-UO-Commands-23#entry-api-uo-setevent)

<a name="entry-api-uo-setevent-uosetevent"></a>
## UO.SetEvent

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setevent-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetEvent(object? name, object? stateValue);
void UO.SetEvent(object? name, object? stateValue, object? repeatOrHandler);
void UO.SetEvent(object? nameValue, object? stateValue, object? repeatValue, object? subNameValue);
```

Включає або вимикає спостереження за змінами стану персонажа і дозволяє вибрати одноразову або реакцію, що повторюється. Наприклад, можна один раз скасувати target, що залишився, після смерті або отримувати попередження про низьку витривалість. Оброблювач задається окремо від умови; основний скрипт повинен продовжувати виконувати UO.Wait.

<a name="entry-api-uo-setevent-параметри"></a>
### Параметри

- `name` — Рядок з одним із п'яти імен: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Реєстр не важливий; допустимо префікс ev, наприклад evChangeMana. Прогалини по краях видаляються. Числового каталогу подій немає; довільне ім'я не створює нової події.
- `nameValue` - Те ж ім'я події, що name; це назва першого параметра у формі із чотирма аргументами, не додаткове значення.
- `stateValue` — true/1 включає спостереження, false/0 знімає передплату. Передавайте логічні значення без лапок. При числовому перетворенні будь-яке ненульове ціле включає спостереження. Відключення не чекає та не зупиняє вже запущений обробник.
- `repeatOrHandler` — Третій аргумент має два призначення. Нечисловий непустий рядок, наприклад "OnManaChanged", задає обробник з автоматичним повторенням. Число/bool задає лише повтор: false/0 — одне спрацьовування, true/1 — повторювати; обробник у цій формі не призначається. Рядок "1" теж числова і не є ім'ям процедури. Для одноразового обробника використовуйте чотири аргументи.
- `repeatValue` — У формі з чотирма аргументами: false/0 — видалити підписку після першого виявленого переходу, true/1 — залишити її для наступних змін. Одноразова передплата знімається і тоді, коли обробник не знайдено або менеджер відхилив його запуск; не плутайте виявлення події з успішним завершенням процедури.

<a name="entry-api-uo-setevent-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком, без var result = і без порівняння з true/1. Завершення реєстрації не підтверджує, що обробник знайдено, запущено або що сервер здійснив дію. Якщо ім'я процедури не знайдено у випадку, виклик не відбувається.

<a name="entry-api-uo-setevent-поведінка"></a>
### Поведінка

- Два аргументи: false відключає подію; true включає повторюване спостереження без обробника. Ніяка процедура з іменем, що збігається, автоматично не підставляється. Ця форма не повертає виявлений факт і не замінює перевірку HP/Mana/Dead.
- Чотири аргументи явно задають ім'я події, включення, повторення та обробник. Обидва логічні параметри пишуться без лапок. false/0 = one-shot: підписка знімається після першого виявленого переходу, а не після закінчення оброблювача.
- Повторна реєстрація однієї події замінює його попередні налаштування та запам'ятовує поточний стан як нову точку відліку. Підписки SetEvent та SetEventProc на одне нормалізоване ім'я всередині одного скрипта використовують один запис, який не накопичується.
- ChangeHitPoints порівнює поточне HP self з попереднім знімком; спрацьовує і за втрати, і за відновлення здоров'я. ChangeMana та ChangeStamina аналогічно реагують в обидві сторони. Це не тільки шкода, витрата мани чи втома.
- Death спрацьовує під час переходу живий → мертвий. Реєстрація вже мертвого персонажа не викликає обробник одразу; повторна смерть після воскресіння може спричинити його знову.
- SeeNewPlayer порівнює набір завантажених mobiles, виключаючи 0 та self. Назва не означає перевірку реального гравця: сюди входять NPC та істоти. Один або кілька нових serial за одну перевірку викликають одну спробу запуску. Повернення з завантаженого набору mobile також може вважатися новою появою. ID не передається обробнику - потрібні об'єкти треба знайти окремо.
- UO.Wait та WaitAsync ділять очікування на інтервали до 25 мс і після кожного перевіряє події; UO.Wait(0) також виконує перевірку. Це опитування доступного стану, а не перехоплення кожного мережного пакета: швидка зміна та повернення між перевірками може бути пропущено. У обчислювальному циклі без UO.Wait або після завершення основного скрипту постійного спостереження немає.
- Ім'я обробника заздалегідь зв'язується з C#-делегатом через RegisterRoutine. Callback виконується асинхронно у цій сесії; одне завдання не накладається сама на себе. Після закінчення основного скрипта її подальші дії заборонені.
- Підписка відноситься до екземпляра виконуваного скрипта. Знімайте її в Main, який її створив: однойменна команда всередині окремо запущеного оброблювача змінить власні підписки. Скасування реєстрації не зупиняє вже запущений обробник. Використовуйте try/`finally` для звичайного виходу або помилки, що обробляється; примусова зупинка також припиняє подальше опитування цього сценарію.
- Невідоме непусте ім'я події під час реєстрації відхиляється із системним повідомленням. Порожнє ім'я нічого не робить. Наявність оброблювача перевіряється лише при спрацьовуванні; помилку в його імені краще виявити заздалегідь через SubExists та перевірку скрипту в IDE.

У C# обробник потрібно явно зареєструвати: RegisterRoutine("Handler", Handler). Зміни HP, мани та витривалості надходять через чергу native-подій; Death та SeeNewPlayer перевіряються за знімками локального світу. Прямі підписки з аргументами доступні через SubscribeEvent("UO.JournalEntry", handler) та аналогічні native-імена. Усі підписки звільняються після завершення або скасування цього виконання.

<a name="entry-api-uo-setevent-завантажені-c-файли"></a>
### Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

<a name="entry-api-uo-setevent-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setevent-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
RegisterRoutine("HealthChanged", () => UO.Print("HP changed"));
UO.SetEvent("ChangeHitPoints", true, false, "HealthChanged");
await WaitAsync(5000);
```

<a name="entry-api-uo-setevent-1-один-раз-скасувати-незавершений-target-після-смерті--прямий-скрипт"></a>
#### 1. Один раз скасувати незавершений target після смерті – прямий скрипт

**Параметри та порядок виконання:**

- Спостереження триває вісім секунд. Death вже мертвого персонажа не викликає негайно обробник. Друга подія смерті після воскресіння у цьому прикладі вже не опрацьовується.
- Оброблювач перевіряє активний курсор мети в момент виконання і лише тоді викликає CancelTarget. Підготовлена ​​черга без активного курсору у цьому прикладі не скасовується. Скрипт не воскресає персонажа, не зупиняє всі скрипти та не завершує Main. Не запускайте приклад, якщо хочете зберегти активну мету.

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setevent-2-попередження-про-витривалість-коротка-форма--функція-сценарію"></a>
#### 2. Попередження про витривалість: коротка форма — функція сценарію

**Параметри та порядок виконання:**

- 24 × 250 мс - шість секунд. 10 — наш поріг в обробнику, не додатковий аргумент SetEvent. Зростання витривалості також викликає обробник, але при значенні від 10 повідомлення не виводиться.
- "true", "OnFatigue" відрізняється від "true", "true": останній варіант задає повторення без процедури. Скрипт не підвищує витривалість та не змінює швидкість сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setevent-3-переключити-обробник-мани-без-накопичення-передплат--клас-сценарію"></a>
#### 3. Переключити обробник мани без накопичення передплат — клас сценарію

**Параметри та порядок виконання:**

- Перші дві секунди кожна виявлена ​​зміна викликає OnManaLog. Наступні три секунди використовується OnLowMana. Реєстрація другого оброблювача сама собою його не запускає.
- Заміна не перериває вже запущену стару процедуру. Ці короткі обробники не використовують локальні змінні Main. При забороні накладання процедур менеджер може відхилити запуск - для такого режиму перевіряйте Mana прямо в Main.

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setevent-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setevent-uoseteventname-statevalue--uoseteventanyany"></a>
#### `UO.SetEvent(name, stateValue)` — `UO.SetEvent(Any,Any)`

**Параметри:** `name` (Any), `stateValue` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue)

            => SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty));
```

<a name="entry-api-uo-setevent-uoseteventname-statevalue-repeatorhandler--uoseteventanyanyany"></a>
#### `UO.SetEvent(name, stateValue, repeatOrHandler)` — `UO.SetEvent(Any,Any,Any)`

**Параметри:** `name` (Any), `stateValue` (Any), `repeatOrHandler` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-6#helper-6e981e93342a160d).
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `repeatOrHandler.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(raw, out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler)

        {

            string raw = repeatOrHandler.ToString() ?? string.Empty;

            if (!string.IsNullOrWhiteSpace(raw) && !NumberConversions.TryStr2Int(raw, out _))

                SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler);

            else

                SetEvent(name, stateValue, repeatOrHandler, new InjectionValue(string.Empty));

        }
```

<a name="entry-api-uo-setevent-uoseteventnamevalue-statevalue-repeatvalue-subnamevalue--uoseteventanyanyanyany"></a>
#### `UO.SetEvent(nameValue, stateValue, repeatValue, subNameValue)` — `UO.SetEvent(Any,Any,Any,Any)`

**Параметри:** `nameValue` (Any), `stateValue` (Any), `repeatValue` (Any), `subNameValue` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-9#helper-9b4351c0ffc4b828).
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-B#helper-bdda263848663aa6).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventName`](Runtime-Helpers-9#helper-9a7f589b32243acf): `NormalizeLegacyEventName(nameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.IsSupportedLegacyEventName`](Runtime-Helpers-F#helper-faeff96fcf78e8f0): `IsSupportedLegacyEventName(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.")`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`](Runtime-Helpers-3#helper-32a7e0e316faee7b): `NormalizeLegacyEventHandler(subNameValue.ToString())`.
- [`InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`](Runtime-Helpers-D#helper-ddfeb819996655c4): `CaptureLegacyEventSnapshot(subscription)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "SetEvent": SetStateEvent(arguments); return true;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue nameValue, InjectionValue stateValue, InjectionValue repeatValue, InjectionValue subNameValue)

        {

            string name = NormalizeLegacyEventName(nameValue.ToString());

            if (string.IsNullOrEmpty(name))

                return;



            bool enabled = NumberConversions.ToInt(stateValue) != 0;

            eventStates[name] = enabled ? 1 : 0;

            if (!enabled)

            {

                legacyEvents.Remove(name);

                return;

            }



            if (!IsSupportedLegacyEventName(name))

            {

                eventStates[name] = 0;

                legacyEvents.Remove(name);

                SystemMessage($"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina.");

                return;

            }



            var subscription = new LegacyEventSubscription

            {

                Name = name,

                Repeat = NumberConversions.ToInt(repeatValue) != 0,

                Handler = NormalizeLegacyEventHandler(subNameValue.ToString())

            };

            CaptureLegacyEventSnapshot(subscription);

            legacyEvents[name] = subscription;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-seteventproc"></a>

[Українська](UO-Commands-27#entry-api-uo-seteventproc) · [Русский](RU-UO-Commands-27#entry-api-uo-seteventproc) · [English](EN-UO-Commands-21#entry-api-uo-seteventproc) · [Deutsch](DE-UO-Commands-22#entry-api-uo-seteventproc) · [Français](FR-UO-Commands-23#entry-api-uo-seteventproc) · [Italiano](IT-UO-Commands-22#entry-api-uo-seteventproc) · [Español](ES-UO-Commands-22#entry-api-uo-seteventproc) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-seteventproc) · [日本語](JA-UO-Commands-25#entry-api-uo-seteventproc) · [한국어](KO-UO-Commands-23#entry-api-uo-seteventproc)

<a name="entry-api-uo-seteventproc-uoseteventproc"></a>
## UO.SetEventProc

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-seteventproc-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetEventProc(object? eventname, object? procname);
```

Призначає процедуру, яку клієнт запускатиме при зміні стану, що спостерігається: наприклад, при втраті здоров'я, зміні мани або появі нового mobile. Дозволяє відокремити реакцію від основного циклу. Реєстрація сама нічого не запускає: Основний скрипт має залишатися активним; C#-контрольні точки, WaitAsync та UO.Wait обробляють події.

<a name="entry-api-uo-seteventproc-параметри"></a>
### Параметри

- `eventname` — Рядок з одним із п'яти імен: ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer. Реєстр не важливий; допустимо префікс ev, наприклад evChangeMana. Прогалини по краях видаляються. Числового каталогу подій немає; довільне ім'я не створює нової події.

<a name="entry-api-uo-seteventproc-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком, без var result = і без порівняння з true/1. Завершення реєстрації не підтверджує, що обробник знайдено, запущено або що сервер здійснив дію. Якщо ім'я процедури не знайдено у випадку, виклик не відбувається.

<a name="entry-api-uo-seteventproc-поведінка"></a>
### Поведінка

- Обидва аргументи є обов'язковими. Підписка повторюється: нові виявлені зміни викликають нові спроби запуску. В одному скрипті, що виконується, на одне нормалізоване ім'я події призначається один обробник; повторна реєстрація замінює його та оновлює початковий знімок. SetEventProc(event, "") знімає передплату в цьому ж скрипті. Для одноразової реакції використовуйте SetEvent(event, true, false, "Handler").
- ChangeHitPoints порівнює поточне HP self з попереднім знімком; спрацьовує і за втрати, і за відновлення здоров'я. ChangeMana та ChangeStamina аналогічно реагують в обидві сторони. Це не тільки шкода, витрата мани чи втома.
- Death спрацьовує під час переходу живий → мертвий. Реєстрація вже мертвого персонажа не викликає обробник одразу; повторна смерть після воскресіння може спричинити його знову.
- SeeNewPlayer порівнює набір завантажених mobiles, виключаючи 0 та self. Назва не означає перевірку реального гравця: сюди входять NPC та істоти. Один або кілька нових serial за одну перевірку викликають одну спробу запуску. Повернення з завантаженого набору mobile також може вважатися новою появою. ID не передається обробнику - потрібні об'єкти треба знайти окремо.
- UO.Wait та WaitAsync ділять очікування на інтервали до 25 мс і після кожного перевіряє події; UO.Wait(0) також виконує перевірку. Це опитування доступного стану, а не перехоплення кожного мережного пакета: швидка зміна та повернення між перевірками може бути пропущено. У обчислювальному циклі без UO.Wait або після завершення основного скрипту постійного спостереження немає.
- Ім'я обробника заздалегідь зв'язується з C#-делегатом через RegisterRoutine. Callback виконується асинхронно у цій сесії; одне завдання не накладається сама на себе. Після закінчення основного скрипта її подальші дії заборонені.
- Підписка відноситься до екземпляра виконуваного скрипта. Знімайте її в Main, який її створив: однойменна команда всередині окремо запущеного оброблювача змінить власні підписки. Скасування реєстрації не зупиняє вже запущений обробник. Використовуйте try/`finally` для звичайного виходу або помилки, що обробляється; примусова зупинка також припиняє подальше опитування цього сценарію.
- Невідоме непусте ім'я події під час реєстрації відхиляється із системним повідомленням. Порожнє ім'я нічого не робить. Наявність оброблювача перевіряється лише при спрацьовуванні; помилку в його імені краще виявити заздалегідь через SubExists та перевірку скрипту в IDE.

У C# обробник потрібно явно зареєструвати: RegisterRoutine("Handler", Handler). Зміни HP, мани та витривалості надходять через чергу native-подій; Death та SeeNewPlayer перевіряються за знімками локального світу. Прямі підписки з аргументами доступні через SubscribeEvent("UO.JournalEntry", handler) та аналогічні native-імена. Усі підписки звільняються після завершення або скасування цього виконання.

<a name="entry-api-uo-seteventproc-завантажені-c-файли"></a>
### Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

<a name="entry-api-uo-seteventproc-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-seteventproc-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
RegisterRoutine("HealthChanged", () => UO.Print("HP changed"));
UO.SetEventProc("ChangeHitPoints", "HealthChanged");
await WaitAsync(5000);
```

<a name="entry-api-uo-seteventproc-1-слідкувати-за-змінами-здоровя-протягом-10-секунд--прямий-скрипт"></a>
#### 1. Слідкувати за змінами здоров'я протягом 10 секунд — прямий скрипт

**Параметри та порядок виконання:**

- ChangeHitPoints спостерігає HP свого персонажа. OnHealthChanged - ім'я метод нижче/вище Main у тому ж завантаженому файлі. UO.Wait обслуговує події; порожній другий аргумент відключає повторення.
- Обробник тільки попереджає та не вибирає лікування автоматично. При зміні HP 60 → 50 → 70 виконуються дві реакції; це не лічильник ударів.

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-seteventproc-2-стежити-за-маною-та-витривалістю-під-час-підготовки--функція-сценарію"></a>
#### 2. Стежити за маною та витривалістю під час підготовки – функція сценарію

**Параметри та порядок виконання:**

- evChangeMana та ChangeMana — одна подія. Тут дві незалежні підписки та два різні обробники, а не два обробники на одне ім'я. Пороги 20 та 10 можна змінити.
- Очікування триває 5 секунд. Відновлення ресурсів теж виявляється, але if не видає попередження, коли значення вже вище за поріг.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-seteventproc-3-помічати-нові-mobiles-потім-відключити-спостереження--клас-сценарію"></a>
#### 3. Помічати нові mobiles, потім відключити спостереження – клас сценарію

**Параметри та порядок виконання:**

- SeeNewPlayer виявляє появу serial у завантаженому наборі mobiles, включаючи NPC. Одночасне завантаження п'яти істот не гарантує п'ять дзвінків.
- GetMobiles() — окреме читання актуального набору, не ID з події. Щоб вибрати ворога, потрібні очевидні умови; приклад навмисно нікого не атакує.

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-seteventproc-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-seteventproc-uoseteventproceventname-procname--uoseteventprocanyany"></a>
#### `UO.SetEventProc(eventname, procname)` — `UO.SetEventProc(Any,Any)`

**Параметри:** `eventname` (Any), `procname` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-2#helper-224030bee2c1a030).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-4467855f6896290e).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "SetEventProc":
                SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]]);
                return true;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "seteventproc":

                {

                    if (string.IsNullOrWhiteSpace(Text(1)))

                        SetEvent(arguments[0], InjectionValue.False);

                    else

                        SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setgump"></a>

[Українська](UO-Commands-27#entry-api-uo-setgump) · [Русский](RU-UO-Commands-27#entry-api-uo-setgump) · [English](EN-UO-Commands-21#entry-api-uo-setgump) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setgump) · [Français](FR-UO-Commands-23#entry-api-uo-setgump) · [Italiano](IT-UO-Commands-22#entry-api-uo-setgump) · [Español](ES-UO-Commands-22#entry-api-uo-setgump) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setgump) · [日本語](JA-UO-Commands-25#entry-api-uo-setgump) · [한국어](KO-UO-Commands-23#entry-api-uo-setgump)

<a name="entry-api-uo-setgump-uosetgump"></a>
## UO.SetGump

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setgump-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetGump(object? identifier, object? key, object? stateValue);
void UO.SetGump(object? gumpId, object? identifier, object? key, object? stateValue);
```

Змінює поле серверного gump.

<a name="entry-api-uo-setgump-параметри"></a>
### Параметри

- `gumpId` - Тільки форма з чотирма аргументами: serial/id або нульовий індекс gump. Форма із трьома використовує -1 — вибраний/останній gump.
- `identifier` - Рядок "checkbox", "radio" або "textentry", регістр не важливий. Ім'я, що не підтримується, не змінює поле.
- `key` - int: спочатку LocalSerial/ID елемент, потім нульовий індекс серед елементів зазначеного виду. Немає елемента – повідомлення про помилку.
- `stateValue` — Для checkbox/radio: "checked", "true" без урахування регістру або ненульовий розпізнаний int включає; інше вимикає. Для textentry весь текст через ToString.

<a name="entry-api-uo-setgump-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-setgump-поведінка"></a>
### Поведінка

- SetGumpValue викликає TrySetGumpValue; при 0 виводить повідомлення. Змінює локальне поле вже існуючого gump та не реєструє hook очікування нового вікна.
- Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді вибирайте кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.

<a name="entry-api-uo-setgump-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setgump-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="entry-api-uo-setgump-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює поле серверного gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setgump-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- SetGumpValue викликає TrySetGumpValue; при 0 виводить повідомлення. Змінює локальне поле вже існуючого gump та не реєструє hook очікування нового вікна.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setgump-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді вибирайте кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setgump-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setgump-uosetgumpidentifier-key-statevalue--uosetgumpanyanyany"></a>
#### `UO.SetGump(identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any)`

**Параметри:** `identifier` (Any), `key` (Any), `stateValue` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](Runtime-Helpers-F#helper-f593fce9237202cf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(key)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<a name="entry-api-uo-setgump-uosetgumpgumpid-identifier-key-statevalue--uosetgumpanyanyanyany"></a>
#### `UO.SetGump(gumpId, identifier, key, stateValue)` — `UO.SetGump(Any,Any,Any,Any)`

**Параметри:** `gumpId` (Any), `identifier` (Any), `key` (Any), `stateValue` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetGump`](Runtime-Helpers-A#helper-ac989b0985111711).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setjournalline"></a>

[Українська](UO-Commands-27#entry-api-uo-setjournalline) · [Русский](RU-UO-Commands-27#entry-api-uo-setjournalline) · [English](EN-UO-Commands-21#entry-api-uo-setjournalline) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setjournalline) · [Français](FR-UO-Commands-23#entry-api-uo-setjournalline) · [Italiano](IT-UO-Commands-22#entry-api-uo-setjournalline) · [Español](ES-UO-Commands-22#entry-api-uo-setjournalline) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setjournalline) · [日本語](JA-UO-Commands-25#entry-api-uo-setjournalline) · [한국어](KO-UO-Commands-23#entry-api-uo-setjournalline)

<a name="entry-api-uo-setjournalline-uosetjournalline"></a>
## UO.SetJournalLine

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setjournalline-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetJournalLine(object? index);
void UO.SetJournalLine(object? stringIndex, object? text);
```

Змінює текст рядка; окрема одноаргументна форма задає нижню межу пошуку.

<a name="entry-api-uo-setjournalline-параметри"></a>
### Параметри

- `index` — Для форми (index,text): поточний індекс від 0, де 0 — новий рядок. Для форми (index): кількість старих рядків, що пропускаються від початку внутрішнього буфера, не індекс Journal; 0 знімає обмеження. Негативна одноаргументна межа обмежується 0.
- `stringIndex` — Ім'я index у сумісній двоаргументній реєстрації: поточний індекс Journal від 0.
- `text` — Новий текст існуючого рядка, включаючи пустий рядок. Обов'язковий у вигляді заміни тексту.

<a name="entry-api-uo-setjournalline-повернене-значення"></a>
### Повернене значення

void - немає значення, що повертається. За неправильного індексу двоаргументна форма нічого не змінює. Одноаргументна форма не змінює тексту.

<a name="entry-api-uo-setjournalline-поведінка"></a>
### Поведінка

- Заміна локальна, сервер нічого не відправляється. Поля автора/часу зберігаються. Вже вибраний знімок тексту залишається незмінним до повторного Journal або пошуку.
- Одноаргументна межа - застаріле розширення: кількість старих рядків у поточному буфері; при витісненні/видаленні записів його зміст зсувається. Для надійного кордону між діями використовуйте InJournalBetweenTimes з Now().

<a name="entry-api-uo-setjournalline-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setjournalline-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetJournalLine");
UO.SetJournalLine(0);
```

<a name="entry-api-uo-setjournalline-1-позначити-останній-рядок--прямий-скрипт"></a>
#### 1. Позначити останній рядок — прямий скрипт

**Параметри та порядок виконання:**

- 0 - новий рядок; другий аргумент - її новий повний текст.
- Це змінює локальний буфер. Між читанням та записом можуть надходити нові повідомлення; індекс не є постійним ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-setjournalline-2-замінити-текст-порожнім-рядком--функція-сценарію"></a>
#### 2. Замінити текст порожнім рядком – функція сценарію

**Параметри та порядок виконання:**

- Порожній рядок замінює текст, але не видаляє запис та його автора.
- Неправильний індекс пропускається. exists може бути true навіть за text="".

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

<a name="entry-api-uo-setjournalline-3-зняти-обмеження-пошуку--клас-сценарію"></a>
#### 3. Зняти обмеження пошуку – клас сценарію

**Параметри та порядок виконання:**

- Один аргумент 0 означає не пропускати старі рядки; це інша форма команди.
- Пошук без обмеження та без урахування регістру. Жодний текст цією формою не замінюється.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setjournalline-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setjournalline-uosetjournallineindex--uosetjournallineinteger"></a>
#### `UO.SetJournalLine(index)` — `UO.SetJournalLine(Integer)`

**Параметри:** `index` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetJournalLine`](Runtime-Helpers-6#helper-6699aaed56b144e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(index)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

<a name="entry-api-uo-setjournalline-uosetjournallinestringindex-text--uosetjournallineanyany"></a>
#### `UO.SetJournalLine(stringIndex, text)` — `UO.SetJournalLine(Any,Any)`

**Параметри:** `stringIndex` (Any/Integer), `text` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e42d8462f81b4443).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(Arg(0))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setjournalline":

                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));

                    else bridge.SetJournalLine(Arg(0));

                    return InjectionValue.Unit;
```

<a name="entry-api-uo-setjournalline-uosetjournallinestringindex-text--uosetjournallineintegerstring"></a>
#### `UO.SetJournalLine(stringIndex, text)` — `UO.SetJournalLine(Integer,String)`

**Параметри:** `stringIndex` (Any/Integer), `text` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetJournalLine`](Runtime-Helpers-E#helper-e68190c3f3ad0b29).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(index, text)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setmulpath"></a>

[Українська](UO-Commands-27#entry-api-uo-setmulpath) · [Русский](RU-UO-Commands-27#entry-api-uo-setmulpath) · [English](EN-UO-Commands-21#entry-api-uo-setmulpath) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setmulpath) · [Français](FR-UO-Commands-23#entry-api-uo-setmulpath) · [Italiano](IT-UO-Commands-22#entry-api-uo-setmulpath) · [Español](ES-UO-Commands-22#entry-api-uo-setmulpath) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setmulpath) · [日本語](JA-UO-Commands-25#entry-api-uo-setmulpath) · [한국어](KO-UO-Commands-23#entry-api-uo-setmulpath)

<a name="entry-api-uo-setmulpath-uosetmulpath"></a>
## UO.SetMulPath

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setmulpath-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetMulPath(object? pathValue);
```

Зберігає рядок шляху mulPath у runtime.

<a name="entry-api-uo-setmulpath-параметри"></a>
### Параметри

- `pathValue` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-setmulpath-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-setmulpath-поведінка"></a>
### Поведінка

- Надає mulPath = ToString або порожній рядок. Файл не відкривається, дані картки не перезавантажуються та доступність шляху не перевіряється цією функцією.
- Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

<a name="entry-api-uo-setmulpath-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setmulpath-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="entry-api-uo-setmulpath-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає рядок шляху mulPath у runtime.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="entry-api-uo-setmulpath-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Надає mulPath = ToString або порожній рядок. Файл не відкривається, дані картки не перезавантажуються та доступність шляху не перевіряється цією функцією.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="entry-api-uo-setmulpath-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це compatibility-сховище поточного runtime. У проекті немає споживачів private mulPath/showZ; зміна не перезавантажує assets і не змінює відображення висоти.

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setmulpath-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**Параметри:** `pathValue` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](Runtime-Helpers-4#helper-4dc7a96757270342).
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setpausescriptondisconnectstatus"></a>

[Українська](UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) · [Русский](RU-UO-Commands-27#entry-api-uo-setpausescriptondisconnectstatus) · [English](EN-UO-Commands-21#entry-api-uo-setpausescriptondisconnectstatus) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) · [Français](FR-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) · [Italiano](IT-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) · [Español](ES-UO-Commands-22#entry-api-uo-setpausescriptondisconnectstatus) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setpausescriptondisconnectstatus) · [日本語](JA-UO-Commands-25#entry-api-uo-setpausescriptondisconnectstatus) · [한국어](KO-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus)

<a name="entry-api-uo-setpausescriptondisconnectstatus-uosetpausescriptondisconnectstatus"></a>
## UO.SetPauseScriptOnDisconnectStatus

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setpausescriptondisconnectstatus-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? value);
```

Змінює політику паузи поточного C# власника при втраті з'єднання.

<a name="entry-api-uo-setpausescriptondisconnectstatus-параметри"></a>
### Параметри

- `value` — 0 вимикає; будь-яке ненульове ціле включає.

<a name="entry-api-uo-setpausescriptondisconnectstatus-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-setpausescriptondisconnectstatus-поведінка"></a>
### Поведінка


- Числовий сумісний псевдонім UO.PauseScriptsOnDisconnect: 0 вимикає політику, ненульове ціле вмикає її для поточного виконання. GUI, типові налаштування інших запусків та інші власники не змінюються.
- Це політика при розриві з'єднання, а не команда ручної паузи чи відновлення. Стан з'єднання та поточну паузу перевіряйте окремо.

<a name="entry-api-uo-setpausescriptondisconnectstatus-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setpausescriptondisconnectstatus-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetPauseScriptOnDisconnectStatus");
UO.SetPauseScriptOnDisconnectStatus(1);
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює політику паузи поточного C# власника при втраті з'єднання.

```csharp
UO.SetPauseScriptOnDisconnectStatus(1);
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Числовий сумісний псевдонім UO.PauseScriptsOnDisconnect: 0 вимикає політику, ненульове ціле вмикає її для поточного виконання. GUI, типові налаштування інших запусків та інші власники не змінюються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetPauseScriptOnDisconnectStatus(0);
    return null;
}
```

<a name="entry-api-uo-setpausescriptondisconnectstatus-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це політика при розриві з'єднання, а не команда ручної паузи чи відновлення. Стан з'єднання та поточну паузу перевіряйте окремо.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetPauseScriptOnDisconnectStatus(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setpausescriptondisconnectstatus-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setpausescriptondisconnectstatus-uosetpausescriptondisconnectstatusvalue--uosetpausescriptondisconnectstatusany"></a>
#### `UO.SetPauseScriptOnDisconnectStatus(value)` — `UO.SetPauseScriptOnDisconnectStatus(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-5934c6f6cf0a52f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`](Runtime-Helpers-7#helper-7a9010838e65ce91): `bridge.SetPauseScriptOnDisconnectStatus(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setpausescriptondisconnectstatus": bridge.SetPauseScriptOnDisconnectStatus(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setrec"></a>

[Українська](UO-Commands-27#entry-api-uo-setrec) · [Русский](RU-UO-Commands-27#entry-api-uo-setrec) · [English](EN-UO-Commands-21#entry-api-uo-setrec) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setrec) · [Français](FR-UO-Commands-23#entry-api-uo-setrec) · [Italiano](IT-UO-Commands-22#entry-api-uo-setrec) · [Español](ES-UO-Commands-23#entry-api-uo-setrec) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setrec) · [日本語](JA-UO-Commands-25#entry-api-uo-setrec) · [한국어](KO-UO-Commands-23#entry-api-uo-setrec)

<a name="entry-api-uo-setrec-uosetrec"></a>
## UO.SetRec

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setrec-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetRec();
```

Готує запис наступної legacy-команди UO.

<a name="entry-api-uo-setrec-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-setrec-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-setrec-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true. Наступний виклик того ж legacy-dispatcher, окрім SetRec/UseRec, серіалізує ім'я та аргументи до виконання команди, потім знімає прапор.
- Це не запис усіх дій мишею, будь-яких UO getters або серверних подій. Повторює лише одну команду підтримуваного legacy-dispatcher. Старе збереження стирається відразу.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.
- Запис зберігає види аргументів int, double, string, рекурсивний Array та void. Інші Object записуються як текст ToString; живий об'єкт/handle при повторі не відновлюється.
- RecordedAction — загальний стан профілю, а recordNextLegacyAction/replayingLegacyAction — private-поля цього InjectionApiUO. Тільки цей екземпляр записує свій наступний legacy-дзвінок. Інший скрипт може очистити або повторити загальний запис, але не витрачає прапор очікування на запис цього екземпляра.
- Зареєстровано лише SetRec() суворо без аргументів. Вона відразу очищає RecordedAction, тому remain() повертає 0 до запису наступної legacy-дії цим екземпляром; включення очікування запису не створює збережене дію. remain() тільки читає та не витрачає прапор очікування.

<a name="entry-api-uo-setrec-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setrec-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="entry-api-uo-setrec-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Готує запис наступної legacy-команди UO.

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="entry-api-uo-setrec-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true. Наступний виклик того ж legacy-dispatcher, окрім SetRec/UseRec, серіалізує ім'я та аргументи до виконання команди, потім знімає прапор.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

<a name="entry-api-uo-setrec-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це не запис усіх дій мишею, будь-яких UO getters або серверних подій. Повторює лише одну команду підтримуваного legacy-dispatcher. Старе збереження стирається відразу.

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setrec-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-3#helper-3990a714d447d5bb).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setreceivingcontainer"></a>

[Українська](UO-Commands-27#entry-api-uo-setreceivingcontainer) · [Русский](RU-UO-Commands-28#entry-api-uo-setreceivingcontainer) · [English](EN-UO-Commands-21#entry-api-uo-setreceivingcontainer) · [Deutsch](DE-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [Français](FR-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [Italiano](IT-UO-Commands-22#entry-api-uo-setreceivingcontainer) · [Español](ES-UO-Commands-23#entry-api-uo-setreceivingcontainer) · [繁體中文](ZH-TW-UO-Commands-20#entry-api-uo-setreceivingcontainer) · [日本語](JA-UO-Commands-25#entry-api-uo-setreceivingcontainer) · [한국어](KO-UO-Commands-23#entry-api-uo-setreceivingcontainer)

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainer"></a>
## UO.SetReceivingContainer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-setreceivingcontainer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? id);
```

Задає контейнер для майбутнього Grab.

<a name="entry-api-uo-setreceivingcontainer-параметри"></a>
### Параметри

- `id` - Необов'язковий serial/аліас. "my"/"backpack" - поточний рюкзак. Позитивний ID зберігається без перевірки існування; 0/негативний/немає аргументу очищує налаштування.

<a name="entry-api-uo-setreceivingcontainer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-setreceivingcontainer-поведінка"></a>
### Поведінка

- Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer присвоює State.ReceivingContainer. Перенесення предмета цим викликом не виконується.
- Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setreceivingcontainer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setreceivingcontainer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetReceivingContainer");
UO.SetReceivingContainer();
```

<a name="entry-api-uo-setreceivingcontainer-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Задає контейнер для майбутнього Grab.

```csharp
UO.SetReceivingContainer("backpack");
```

<a name="entry-api-uo-setreceivingcontainer-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Рядок дозволяється GetObject, крім спеціальних my/backpack. Bridge.SetReceivingContainer присвоює State.ReceivingContainer. Перенесення предмета цим викликом не виконується.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer();
    return null;
}
```

<a name="entry-api-uo-setreceivingcontainer-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Після чищення Grab без явного призначення використовує рюкзак. Позитивний ID сам не підтверджує, що контейнер завантажений або доступний серверу.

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-setreceivingcontainer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainer--uosetreceivingcontainer"></a>
#### `UO.SetReceivingContainer()` — `UO.SetReceivingContainer()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-8#helper-89796c5f99edc758).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer() => UnsetReceivingContainer();
```

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerinteger"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(Integer)`

**Параметри:** `id` (Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-3#helper-3d8a5f52e74cacb2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`](Runtime-Helpers-D#helper-dea455047ce3c896): `bridge.SetReceivingContainer(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```

<a name="entry-api-uo-setreceivingcontainer-uosetreceivingcontainerid--uosetreceivingcontainerstring"></a>
#### `UO.SetReceivingContainer(id)` — `UO.SetReceivingContainer(String)`

**Параметри:** `id` (Integer/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-9#helper-9e425a6d23b4daea).
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](Runtime-Helpers-3#helper-3d8a5f52e74cacb2): `SetReceivingContainer(bridge.Backpack)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(string id)

        {

            string name = (id ?? string.Empty).Trim();

            if (name.Equals("my", StringComparison.OrdinalIgnoreCase)

                || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

            {

                SetReceivingContainer(bridge.Backpack);

                return;

            }

            SetReceivingContainer(GetObject(id));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-setrunmounttimer"></a>

<a name="entry-api-uo-setrunmounttimer-uosetrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-c-сигнатури"></a>
<a name="entry-api-uo-setrunmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetRunMountTimer(object? value);
```

Задає інтервал кроку бігу верхи. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-параметри"></a>
<a name="entry-api-uo-setrunmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 100..2000; менші значення, включаючи 0 і негативні, піднімаються до 100, великі зменшуються до 2000.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-повернене-значення"></a>
<a name="entry-api-uo-setrunmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetRunMountTimer(). Не підтвердження кроку сервером.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-поведінка"></a>
<a name="entry-api-uo-setrunmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу верхи. Стандартне та мінімально дозволене значення - 100 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-самостійні-c-скрипти"></a>
<a name="entry-api-uo-setrunmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-простий-приклад"></a>
<a name="entry-api-uo-setrunmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
<a name="entry-api-uo-setrunmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 100 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetRunMountTimer(100);
```

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
<a name="entry-api-uo-setrunmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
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

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
<a name="entry-api-uo-setrunmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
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
<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-реалізація-команди"></a>
<a name="entry-api-uo-setrunmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setrunmounttimer-uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
<a name="entry-api-uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-9c3305da89b5f235).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setrunmounttimer-uo-setrununmounttimer"></a>


<a name="entry-api-uo-setrununmounttimer"></a>

<a name="entry-api-uo-setrununmounttimer-uosetrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-c-сигнатури"></a>
<a name="entry-api-uo-setrununmounttimer-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetRunUnmountTimer(object? value);
```

Задає інтервал кроку бігу пішки. Використовуйте для сповільнення або повернення до стандартної швидкості. Прискорити рух понад стандартний темп цієї команди не можна.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-параметри"></a>
<a name="entry-api-uo-setrununmounttimer-параметри"></a>
### Параметри

- `value` — Обов'язкове ціле число мілісекунд. Діапазон 200..2000; менші значення, включаючи 0 і негативні, піднімаються до 200, великі зменшуються до 2000.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-повернене-значення"></a>
<a name="entry-api-uo-setrununmounttimer-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком. Щоб прочитати застосований інтервал, використовуйте UO.GetRunUnmountTimer(). Не підтвердження кроку сервером.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-поведінка"></a>
<a name="entry-api-uo-setrununmounttimer-поведінка"></a>
### Поведінка

- Налаштування відноситься до режиму бігу пішки. Стандартне та мінімально дозволене значення - 200 мс; верхня межа - 2000 мс. Інші три режими мають окремі налаштування.
- Це локальний інтервал руху персонажа, а не ping, FPS, тайм-аут пошуку шляху або виміряна тривалість серверного кроку. Збільшення числа уповільнює рух; Зменшення нижче стандартного інтервалу не прискорює надсилання пакетів.
- Команда сама не починає рух, не сідає на їздову тварину і не змінює режим ходьби/бігу. Режим вибирається під час руху; заданий сервером режим швидкості та політ також враховуються клієнтом.
- Налаштування є загальним для руху цього клієнта: його можуть використовувати ручне керування, маршрут карти та інші скрипти. Тимчасово змінюючи її, збережіть колишнє значення та відновіть після операції; не змінюйте один режим одночасно з кількох процедур.
- Поворот та відхилений крок відрізняються від звичайного переміщення. Серверне підтвердження, затримки зв'язку та перешкоди можуть збільшити фактичний час. Клієнт не відправляє серію прискорених кроків, щоб наздогнати пропущені кадри.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-самостійні-c-скрипти"></a>
<a name="entry-api-uo-setrununmounttimer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-простий-приклад"></a>
<a name="entry-api-uo-setrununmounttimer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
<a name="entry-api-uo-setrununmounttimer-1-відновити-стандартний-темп--прямий-скрипт"></a>
#### 1. Відновити стандартний темп – прямий скрипт

**Параметри та порядок виконання:**

- Value = 200 - мілісекунди. Виклик налаштовує рух, але не починає маршрут.

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
<a name="entry-api-uo-setrununmounttimer-2-тимчасово-уповільнити-один-запит-руху--функція-сценарію"></a>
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

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
<a name="entry-api-uo-setrununmounttimer-3-перевірити-захист-від-малого-значення---клас-сценарію"></a>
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
<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-реалізація-команди"></a>
<a name="entry-api-uo-setrununmounttimer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-setrununmounttimer-uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
<a name="entry-api-uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f7bbd8d82fe16e41).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-setrununmounttimer-uo-setwalkmounttimer"></a>


