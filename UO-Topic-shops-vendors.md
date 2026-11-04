[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Магазини та продавці

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Купівля й продаж, список товарів, ціни та налаштування власного продавця. У параметрах AllPrice та MassPriceMove тип предмета й ідентифікатор конкретного предмета не можна підміняти один одним.

## Купівля та продаж: порядок дій

[Відкрити повний каталог та приклади](Shop-Lists)

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Купівля | [UO.Buy](UO-Topic-shops-vendors#uobuy) |
| Продаж | [UO.Sell](UO-Topic-shops-vendors#uosell) |
| Автоматична купівля | [UO.AutoBuy](UO-Topic-shops-vendors#uoautobuy) |
| Автоматичний продаж | [UO.AutoSell](UO-Topic-shops-vendors#uoautosell) |
| Список товарів | [UO.GetShopList](UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](UO-Topic-shops-vendors#uoclearshoplist) · [UO.Shop](UO-Topic-shops-vendors#uoshop) |
| Ціни | [UO.GetPrice](UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](UO-Topic-shops-vendors#uomasspricemove-1) |
| Меню продавця | [UO.VendorMenu](UO-Topic-shops-vendors#uovendormenu) |
| Відповідь продавцю | [UO.SendShopReply](UO-Topic-shops-vendors#uosendshopreply) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Купівля та продаж

[UO.Buy](UO-Topic-shops-vendors#uobuy) · [UO.Sell](UO-Topic-shops-vendors#uosell) · [UO.AutoBuy](UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](UO-Topic-shops-vendors#uoautosell) · [UO.Shop](UO-Topic-shops-vendors#uoshop) · [UO.GetShopList](UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](UO-Topic-shops-vendors#uoclearshoplist) · [UO.VendorMenu](UO-Topic-shops-vendors#uovendormenu) · [UO.SendShopReply](UO-Topic-shops-vendors#uosendshopreply)

### Ціни

[UO.GetPrice](UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](UO-Topic-shops-vendors#uomasspricemove-1)

### Затримки

[UO.GetAutoBuyDelay](UO-Topic-shops-vendors#uogetautobuydelay) · [UO.GetAutoSellDelay](UO-Topic-shops-vendors#uogetautoselldelay) · [UO.SetAutoBuyDelay](UO-Topic-shops-vendors#uosetautobuydelay) · [UO.SetAutoSellDelay](UO-Topic-shops-vendors#uosetautoselldelay)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.AllPrice

[Параметри, результат та всі сценарії](UO-Topic-shops-vendors#uoallprice-1)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Параметри, результат та всі сценарії](UO-Topic-shops-vendors#uomasspricemove-1)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## Повний опис команд

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uoallprice-1) · [Русский](RU-UO-Topic-shops-vendors#uoallprice-1) · [English](EN-UO-Topic-shops-vendors#uoallprice-1) · [Deutsch](DE-UO-Topic-shops-vendors#uoallprice-1) · [Français](FR-UO-Topic-shops-vendors#uoallprice-1) · [Italiano](IT-UO-Topic-shops-vendors#uoallprice-1) · [Español](ES-UO-Topic-shops-vendors#uoallprice-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoallprice-1) · [日本語](JA-UO-Topic-shops-vendors#uoallprice-1) · [한국어](KO-UO-Topic-shops-vendors#uoallprice-1)

<a name="uo-allprice-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Умикає автоматичне введення ціни після розміщення предмета в інвентарі власного торговця. Сама команда не переносить предмети. Спочатку ввімкніть режим, а потім перетягніть предмет. Ціна надсилається лише після відповідного запиту сервера. Другий параметр фільтрує TYPE предмета.

<a name="uo-allprice-параметри"></a>
### Параметри

- `price` — Перший параметр — ціла ціна за весь item/стек, що виставляється, від 0 до 2147483647. 125 означає ціну 125. 0 — явно нульова ціна (безкоштовно, якщо дозволено сервером), не вимкнення. Негативне значення вимикає режим; рекомендується UO.AllPrice() без аргументів.
- `type` — Другий необов'язковий параметр — TYPE/Graphic від 0 до 65535, число або hex-рядок, наприклад 0x0EED. 0 або відсутність - будь-які типи. Serial предмета та ім'я об'єкта не підходять. Колір не відфільтровується.

<a name="uo-allprice-повернене-значення"></a>
### Повернене значення

void: немає значення. Activate AllPrice повідомляє про включення. Рядок sent price повідомляє про відправлену відповідь, не про підтверджений сервером прийняття ціни.

<a name="uo-allprice-поведінка"></a>
### Поведінка

- Режим діє наступні переноси, доки його не вимкнуть. Запит ціни, який висів до включення/перенесення, автоматично не заповнюється. Не відповідає на запити на перейменування вендора/магазину.
- Потрібна відома клієнту приналежність контейнера до іншого персонажа/NPC. Право керувати вендором та допустимість ціни перевіряє сервер. Звичайний рюкзак персонажа, скриня на землі та земля не отримують автоматичної ціни.
- Для стандартного вендора розпізнається запит ціни cliloc 1043303 незалежно від мови клієнта. Також підтримані системні текстові запрошення, що починаються з Type in a price, Enter a price, Enter the price, Введіть ціну або Введіть ціну. Невідоме запрошення залишається для ручної відповіді.
- Підтримані ASCII та Unicode запити сервера. Якщо запрошення не надійшло за 10 секунд, відкладена відповідь скасовується. При масовому перенесенні також зупиняється черга. Вже надіслані відповіді не відгукуються.
- Предмет іншого TYPE не отримує ціни. Якщо включено MassMove, наступне відправлення чекає на обробку запиту ціни; невідомий чи невідповідний запит припиняє чергу, щоб не переплутати предмети.
- AllPrice() очищає відстрочені ціни та вимикає режим. TerminateAll(), вихід, смерть або зміна карти також скидають автоматичну ціну. Ця команда не змінює ціни вже виставлених товарів.

<a name="uo-allprice-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-allprice-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="uo-allprice-1-одна-ціна-для-наступних-предметів-будь-якого-типу--прямий-скрипт"></a>
#### 1. Одна ціна для наступних предметів будь-якого типу – прямий скрипт

**Параметри та порядок виконання:**

- price = 125 - ціна кожного item цілком. type відсутня: підходять будь-які типи.
- Після запуску вручну покладіть товар у інвентар свого вендора. На запит ціни клієнт відповість 125. Кожен наступний предмет отримує таку ціну до виключення.
- Print тільки нагадує дію; ця процедура сама нічого не переносить.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="uo-allprice-2-автоматична-ціна-тільки-для-заданого-типу--функція-сценарію"></a>
#### 2. Автоматична ціна тільки для заданого типу – функція сценарію

**Параметри та порядок виконання:**

- salePrice передається як price=250. itemType передається як type=0x0F7A, не serial окремого товару.
- Ціна 250 відноситься до цілої стопки, що виставляється. Команда не множить ціну на число одиниць усередині неї.
- Інші типи залишаються без автоматичної відповіді. Для них вкажіть ціну вручну або увімкніть AllPrice з іншим фільтром.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="uo-allprice-3-явно-виставляти-предмети-безкоштовно--клас-сценарію"></a>
#### 3. Явно виставляти предмети безкоштовно – клас сценарію

**Параметри та порядок виконання:**

- price=0 — надіслати серверу рядок 0 як ціну. Це не скасування діалогу та не виключення.
- type=0x0F7A обмежує безкоштовну ціну цим типом. Поведінка безкоштовного продажу залежить від правил сервера.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="uo-allprice-4-вимкнути-автоматичне-призначення-цін--прямий-скрипт"></a>
#### 4. Вимкнути автоматичне призначення цін – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає: вимикається режим і видаляються відповіді.
- Вже встановлена ​​сервером ціна не змінюється. Наступний запит ціни користувач заповнює сам.

<a name="uo-allprice-shop-lists--списки-купівлі-та-продажу"></a>
### Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-allprice-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**Параметри:** `price` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**Параметри:** `price` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuy"></a>
## UO.AutoBuy

[Українська](UO-Topic-shops-vendors#uoautobuy) · [English](EN-UO-Topic-shops-vendors#uoautobuy) · [Русский](RU-UO-Topic-shops-vendors#uoautobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuy) · [Français](FR-UO-Topic-shops-vendors#uoautobuy) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuy) · [Español](ES-UO-Topic-shops-vendors#uoautobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuy) · [日本語](JA-UO-Topic-shops-vendors#uoautobuy) · [한국어](KO-UO-Topic-shops-vendors#uoautobuy)

### C#-сигнатури

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

### Призначення

Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.

### Параметри

- `type` / `itemType` — Точний graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 або 65535 — будь-який колір; 0 — незабарвлений предмет; для точного hue використовуйте 0…65534.
- `quantity` — Додатна кількість одиниць в одній пропозиції, максимум 65535. 0 або від’ємне значення видаляє правило, на відміну від Amount=0 у типізованому DTO. Це не цільовий залишок у рюкзаку.

### Повернене значення

`void`. це не підтвердження результату на сервері.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Автоматизація скрипта працює, поки його виконання активне; завершення або Stop прибирає його контролер. У прикладі 5000 — час очікування у мілісекундах, протягом якого вручну відкрийте пропозицію потрібного NPC. Команда налаштування сама не відкриває магазин і не підтверджує угоду.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoBuy 0x0E21 -1 10
```

[Купівля та продаж: власники правил і пропозиція продавця](Shop-Lists)

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uoautobuyex) · [English](EN-UO-Topic-shops-vendors#uoautobuyex) · [Русский](RU-UO-Topic-shops-vendors#uoautobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuyex) · [Français](FR-UO-Topic-shops-vendors#uoautobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuyex) · [Español](ES-UO-Topic-shops-vendors#uoautobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuyex) · [日本語](JA-UO-Topic-shops-vendors#uoautobuyex) · [한국어](KO-UO-Topic-shops-vendors#uoautobuyex)

### C#-сигнатури

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

### Призначення

Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.

### Параметри

- `type` / `itemType` — Точний graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 або 65535 — будь-який колір; 0 — незабарвлений предмет; для точного hue використовуйте 0…65534.
- `quantity` — Додатна кількість одиниць в одній пропозиції, максимум 65535. 0 або від’ємне значення видаляє правило, на відміну від Amount=0 у типізованому DTO. Це не цільовий залишок у рюкзаку.
- `maxPrice` / `price` — Максимальна ціна одиниці у пропозиції продавця; 0 — без межі. Для здобичі не використовується.
- `name` — Необов’язковий фрагмент назви без урахування регістру; порожньо — будь-яка назва.

### Повернене значення

`void`. це не підтвердження результату на сервері.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Автоматизація скрипта працює, поки його виконання активне; завершення або Stop прибирає його контролер. У прикладі 5000 — час очікування у мілісекундах, протягом якого вручну відкрийте пропозицію потрібного NPC. Команда налаштування сама не відкриває магазин і не підтверджує угоду.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Купівля та продаж: власники правил і пропозиція продавця](Shop-Lists)

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uoautosell) · [English](EN-UO-Topic-shops-vendors#uoautosell) · [Русский](RU-UO-Topic-shops-vendors#uoautosell) · [Deutsch](DE-UO-Topic-shops-vendors#uoautosell) · [Français](FR-UO-Topic-shops-vendors#uoautosell) · [Italiano](IT-UO-Topic-shops-vendors#uoautosell) · [Español](ES-UO-Topic-shops-vendors#uoautosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautosell) · [日本語](JA-UO-Topic-shops-vendors#uoautosell) · [한국어](KO-UO-Topic-shops-vendors#uoautosell)

### C#-сигнатури

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

### Призначення

Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.

### Параметри

- `type` / `itemType` — Точний graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 або 65535 — будь-який колір; 0 — незабарвлений предмет; для точного hue використовуйте 0…65534.
- `quantity` — Додатна кількість одиниць в одній пропозиції, максимум 65535. 0 або від’ємне значення видаляє правило, на відміну від Amount=0 у типізованому DTO. Це не цільовий залишок у рюкзаку.

### Повернене значення

`void`. це не підтвердження результату на сервері.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Автоматизація скрипта працює, поки його виконання активне; завершення або Stop прибирає його контролер. У прикладі 5000 — час очікування у мілісекундах, протягом якого вручну відкрийте пропозицію потрібного NPC. Команда налаштування сама не відкриває магазин і не підтверджує угоду.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoSell 0x0F51 -1 3
```

[Купівля та продаж: власники правил і пропозиція продавця](Shop-Lists)

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uobuy) · [English](EN-UO-Topic-shops-vendors#uobuy) · [Русский](RU-UO-Topic-shops-vendors#uobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uobuy) · [Français](FR-UO-Topic-shops-vendors#uobuy) · [Italiano](IT-UO-Topic-shops-vendors#uobuy) · [Español](ES-UO-Topic-shops-vendors#uobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uobuy) · [日本語](JA-UO-Topic-shops-vendors#uobuy) · [한국어](KO-UO-Topic-shops-vendors#uobuy)

### C#-сигнатури

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

### Призначення

Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.

### Параметри

- `type` / `itemType` — Точний graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 або 65535 — будь-який колір; 0 — незабарвлений предмет; для точного hue використовуйте 0…65534.
- `quantity` — Додатна кількість одиниць в одній пропозиції, максимум 65535. 0 або від’ємне значення видаляє правило, на відміну від Amount=0 у типізованому DTO. Це не цільовий залишок у рюкзаку.
- `maxPrice` / `price` — Максимальна ціна одиниці у пропозиції продавця; 0 — без межі. Для здобичі не використовується.
- `name` — Необов’язковий фрагмент назви без урахування регістру; порожньо — будь-яка назва.

Початкове значення: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

### Повернене значення

`void`. це не підтвердження результату на сервері.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Автоматизація скрипта працює, поки його виконання активне; завершення або Stop прибирає його контролер. У прикладі 5000 — час очікування у мілісекундах, протягом якого вручну відкрийте пропозицію потрібного NPC. Команда налаштування сама не відкриває магазин і не підтверджує угоду.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Купівля та продаж: власники правил і пропозиція продавця](Shop-Lists)

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uoclearshoplist) · [English](EN-UO-Topic-shops-vendors#uoclearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uoclearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uoclearshoplist) · [Français](FR-UO-Topic-shops-vendors#uoclearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uoclearshoplist) · [Español](ES-UO-Topic-shops-vendors#uoclearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoclearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uoclearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uoclearshoplist)

### C#-сигнатури

```csharp
void UO.ClearShopList();
```

### Призначення

Очищає правила купівлі й продажу цього власника та вимикає обидві автоматизації. Визначення списків і правила здобичі не очищаються. Команда не скасовує запит, уже надісланий серверу.

### Параметри

Немає параметрів.

### Повернене значення

`void`. це не підтвердження результату на сервері.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Автоматизація скрипта працює, поки його виконання активне; завершення або Stop прибирає його контролер. У прикладі 5000 — час очікування у мілісекундах, протягом якого вручну відкрийте пропозицію потрібного NPC. Команда налаштування сама не відкриває магазин і не підтверджує угоду.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.BackNewbieAutoBuyEnabled());
UO.Print("Sell enabled: " + UO.BackNewbieAutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,ClearShopList
```

[Купівля та продаж: власники правил і пропозиція продавця](Shop-Lists)

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uogetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uogetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uogetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uogetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautobuydelay)

### C#-сигнатури

```csharp
dynamic UO.GetAutoBuyDelay();
```

### Призначення

затримка автоматичної купівлі.

### Параметри

Немає параметрів.

### Повернене значення

`dynamic` → CLR `int`.

Початкове значення: `3`.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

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

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,GetAutoBuyDelay
```

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uogetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uogetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uogetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uogetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautoselldelay)

### C#-сигнатури

```csharp
dynamic UO.GetAutoSellDelay();
```

### Призначення

затримка автоматичного продажу.

### Параметри

Немає параметрів.

### Повернене значення

`dynamic` → CLR `int`.

Початкове значення: `3`.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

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

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,GetAutoSellDelay
```

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uogetprice) · [Русский](RU-UO-Topic-shops-vendors#uogetprice) · [English](EN-UO-Topic-shops-vendors#uogetprice) · [Deutsch](DE-UO-Topic-shops-vendors#uogetprice) · [Français](FR-UO-Topic-shops-vendors#uogetprice) · [Italiano](IT-UO-Topic-shops-vendors#uogetprice) · [Español](ES-UO-Topic-shops-vendors#uogetprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetprice) · [日本語](JA-UO-Topic-shops-vendors#uogetprice) · [한국어](KO-UO-Topic-shops-vendors#uogetprice)

<a name="uo-getprice-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetPrice(object? objID);
```

Читає відому клієнту Item.Price для serial предмета.

<a name="uo-getprice-параметри"></a>
### Параметри

- `objID` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

<a name="uo-getprice-повернене-значення"></a>
### Повернене значення

int - unchecked-перетворення uint Item.Price в int. Відсутній предмет дає 0; ціни вище 2147483647 відображаються як негативний int.

<a name="uo-getprice-поведінка"></a>
### Поведінка

- Команда не просить пропозицію вендора. Значення залежить від раніше отриманих клієнтом даних. Нуль може означати невідому/нульову ціну чи відсутність предмета; Щоб перевірити об'єкт, використовуйте Exists.

<a name="uo-getprice-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getprice-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getprice-1-ціна-обраного-предмета--прямий-скрипт"></a>
#### 1. Ціна обраного предмета – прямий скрипт

**Параметри та порядок виконання:**

- Результат є кешованим Item.Price.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprice-2-нульовий-serial---функція-сценарію"></a>
#### 2. Нульовий serial - функція сценарію

**Параметри та порядок виконання:**

- Відсутній предмет дає 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="uo-getprice-3-знімок-ціни--клас-сценарію"></a>
#### 3. Знімок ціни – клас сценарію

**Параметри та порядок виконання:**

- Тільки новий виклик перечитує модель; пауза сама не просить ціни.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprice-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Параметри:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetprice): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uogetshoplist) · [Русский](RU-UO-Topic-shops-vendors#uogetshoplist) · [English](EN-UO-Topic-shops-vendors#uogetshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uogetshoplist) · [Français](FR-UO-Topic-shops-vendors#uogetshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uogetshoplist) · [Español](ES-UO-Topic-shops-vendors#uogetshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetshoplist) · [日本語](JA-UO-Topic-shops-vendors#uogetshoplist) · [한국어](KO-UO-Topic-shops-vendors#uogetshoplist)

<a name="uo-getshoplist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetShopList();
```

Читає товари останньої активної пропозиції NPC-продавця. Дозволяє перевірити тип, кількість та ціну перед купівлею або продажем.

<a name="uo-getshoplist-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getshoplist-повернене-значення"></a>
### Повернене значення

Array of string - масив рядків, індекси від 0. Кожен рядок: serial|graphic|hue|amount|price|name. Serial - ID конкретної позиції, graphic - тип, hue - колір; перші три поля записані у 0x-форматі. Amount - доступні одиниці за вирахуванням чернетки у вікні, price - ціна однієї одиниці, name - ім'я. Це не список serial та не bool. Якщо пропозиції немає, масив порожній. Ім'я може містити |: перші п'ять роздільників задають поля, решта є ім'ям.

<a name="uo-getshoplist-поведінка"></a>
### Поведінка

- Спочатку звичайним ігровим процесом відкрийте купівлю або продаж у потрібного NPC і дочекайтеся пропозиції сервера. Ці команди самі не шукають продавця, не відкривають торгівлю, не задають ціну особистому vendor і не переносять речі між скриньками. ID продавця параметром не передається: при кількох пропозиціях використовується останнє.
- У менеджері пропозиція зберігається у ігровому сеансі. Закриття графічного клієнта зберігає пропозицію та чернетку, відкриття відновлює вікно. Закриття самого магазину, відповідь, закриття сервером або розрив з'єднання забирають пропозицію. Автокупівля/автопродаж Bad Newbie може обробити його раніше за скрипт.
- Читання не надсилає запитів серверу. Це знімок вже одержаної пропозиції, не гарантія поточного запасу NPC. Поле кількості відображає одиниці, а чи не число рядків/стопок. ArrayLength(rows) вважає позиції. Ціни тут читає GetShopList; SendShopReply не приймає ціну.
- Явний список замінює чернетку, не додається до неї. Повторення одного serial підсумовує кількість; результат обмежений повною кількістю позиції у реченні. Невідомий serial, неправильна чи непозитивна кількість відхиляють всю відповідь до відправки, зберігаючи пропозицію. За відсутності пропозиції SendShopReply повідомляє про помилку. Рядок "0" не є командою скасування; використовуйте "".

<a name="uo-getshoplist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getshoplist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getshoplist-1-розібрати-першу-позицію--прямий-скрипт"></a>
#### 1. Розібрати першу позицію – прямий скрипт

**Параметри та порядок виконання:**

- "GetWord" використовує індекс від "0": "0" - serial, "1" - graphic, "2" - hue, "3" - кількість, "4" - ціна. Перед rows[0] перевіряється довжина масиву.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-getshoplist-2-купити-до-десяти-бинтів-за-обмеженою-ціною--функція-сценарію"></a>
#### 2. Купити до десяти бинтів за обмеженою ціною – функція сценарію

**Параметри та порядок виконання:**

- Тільки для заздалегідь відкритої пропозиції ПОКУПКИ. 0x0E21 - бинти, 5 - максимальна ціна одиниці, 10 - потрібна кількість. Береться перша відповідна позиція; точний serial читається з речення. Код не починає купівлю сам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-getshoplist-3-порахувати-доступний-запас-вибраного-типу--клас-сценарію"></a>
#### 3. Порахувати доступний запас вибраного типу – клас сценарію

**Параметри та порядок виконання:**

- Допоміжна функція наведена повністю: підсумовує поле amount всіх позицій зазначеного типу. При порожній пропозиції повертає 0; це кількість доступних одиниць, не кількість тварин чи предметів на персонажі.

<a name="uo-getshoplist-shop-lists--списки-купівлі-та-продажу"></a>
### Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getshoplist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuogetshoplist).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uomasspricemove-1) · [Русский](RU-UO-Topic-shops-vendors#uomasspricemove-1) · [English](EN-UO-Topic-shops-vendors#uomasspricemove-1) · [Deutsch](DE-UO-Topic-shops-vendors#uomasspricemove-1) · [Français](FR-UO-Topic-shops-vendors#uomasspricemove-1) · [Italiano](IT-UO-Topic-shops-vendors#uomasspricemove-1) · [Español](ES-UO-Topic-shops-vendors#uomasspricemove-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uomasspricemove-1) · [日本語](JA-UO-Topic-shops-vendors#uomasspricemove-1) · [한국어](KO-UO-Topic-shops-vendors#uomasspricemove-1)

<a name="uo-masspricemove-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

Включає масове перенесення предметів одного TYPE з автоматичним призначенням ціни в інвентарі свого вендора. Джерело визначається першим ручним перенесенням. Кожен стек переноситься повністю і вважається одним item; після його запиту ціни клієнт відповідає і лише потім продовжує чергу.

<a name="uo-masspricemove-параметри"></a>
### Параметри

- `delay` — Перший параметр — затримка між запитами перенесення в мілісекундах, ціле число від 0 до 2147483647. 350 означає 0,35 секунди. При 0 відправляється не більше одного чергового перенесення за ігровий кадр. Затримка не додається до GrabDelay. Негативне значення вимикає режим та очищає чергу; для вимкнення переважна ясна запис UO.MassPriceMove().
- `quantity` — Другий параметр — Загальна межа окремих предметів-об'єктів (items), включаючи перше ручне перенесення. Один стек/стопка вважається одним item незалежно від кількості усередині. 50 означає до ?50? цілих стосів або ?50? одиночних предметів. Стек за цим лімітом не поділяється. 0 - всі відповідні items. Негативні значення неприпустимі.
- `type` — Третій параметр — код типу предмета (Graphic/Type), ціле 0..65535, наприклад 0x0EED або рядок 0x0EED для золота. Це НЕ serial/ID і НЕ ім'я AddObject. 0 визначає тип першого ручного переносу. При явному типі перетягування іншого типу не активує чергу; режим продовжує чекати потрібний предмет.
- `price` — Четвертий обов'язковий параметр — ціла ціна 0..2147483647 за кожен повний item/стек, що виставляється. 0 означає безкоштовно, не вимкнення. Негативна ціна відхиляється.
- `destination` - П'ятий необов'язковий параметр - serial або збережене ім'я контейнера в інвентарі вашого вендора. За відсутності береться із ручного скидання. Звичайний рюкзак, скриня на землі та destination=0 тут відхиляються: землі ціну призначити неможливо.
- `x` — Шостий параметр — X усередині контейнера вендора: -1 або 65535 для автоматичного розміщення, інакше 0..65535. Вказується лише разом з Y та Z.
- `y` — Сьомий параметр — Y всередині контейнера вендора: -1/65535 для автоматичного розміщення, інакше 0..65535. Вказується лише разом з X та Z.
- `z` - Восьмий параметр - висота -128..127, всередині контейнера зазвичай 0. Без явних X/Y/Z при заданому destination використовуються -1,-1,0; при ручному призначенні береться місце скидання.

<a name="uo-masspricemove-повернене-значення"></a>
### Повернене значення

void: немає значення. Activate MassPriceMove включає очікування ручного зразка. Повідомлення про перенесення та ціну означають надіслані запити, а не гарантію прийняття сервером.

<a name="uo-masspricemove-поведінка"></a>
### Поведінка

- Форми з 0, 4, ?5? або ?8? Точний порядок: delay, quantity, type, price, destination, x, y, z. Неповні трійки координат не підтримуються.
- Спочатку викличте команду, потім візьміть і перетягніть відповідний предмет повністю. Тип 0 запам'ятовує його TYPE; явний тип пропускає ручні перенесення інших типів. Джерело завжди береться з першого відповідного предмета.
- Кількість включає перший ручний пункт. 50 означає 50 повних стосів з 100, а не 50 одиниць зі стоси. 0 — всі прямі предмети. Колір не фільтрується, вкладені контейнери не розкриваються.
- Застосовуються правила розпізнавання запиту ціни AllPrice, включаючи ASCII/Unicode та 10-секундне очікування. Пауза delay - мінімальний інтервал: повільний сервер збільшує його, щоб не переплутати ціни.
- Загальний режим AllPrice не потрібно вмикати. Ціна цієї операції має пріоритет над AllPrice. Змінювати ціну AllPrice або вручну перекладати додаткові товари під час черги не рекомендується: невідома відповідь або відмова сервера перериває чергу.
- MassPriceMove() вимикає поточну чергу перенесення та скасовує очікувану відповідь ціни; загальний AllPrice, якщо він включений окремо, зберігається. TerminateAll() вимикає обидва режими. Це одна спільна черга з MassMove: нова активація замінює стару.
- Якщо запит ціни не розпізнаний, команда залишає діалог для ручного введення та припиняє подальші перенесення. Серверна відмова, смерть, зміна карти та недоступний предмет/контейнер також припиняють роботу.
- Повторний коректний виклик цієї команди, поки режим ще чекає першого перенесення мишею, вимикає очікування: Deactivate MassMove/MassPriceMove з'являється прямо у ігровому вікні. Наступний дзвінок знову вмикає режим. Після першого перенесення для зупинки черги, що залишилася, використовуйте форму без аргументів. Вже надіслані запити не відкочуються.

<a name="uo-masspricemove-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-masspricemove-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="uo-masspricemove-1-перенести-50-стопок-з-ціною-визначаючи-тип-мишею---прямий-скрипт"></a>
#### 1. Перенести 50 стопок з ціною, визначаючи тип мишею - прямий скрипт

**Параметри та порядок виконання:**

- delay=350 мс; quantity=50 окремих items, включаючи перший ручний; type=0 запам'ятовує TYPE зразка; price=125 за кожен item цілком.
- destination і координати відсутні: перетягніть зразок у інвентар свого вендора.
- Якщо вихідних стосів 100, переносяться максимум 50 повних стосів. Кожна отримує ціну 125 після запиту сервера.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="uo-masspricemove-2-усі-предмети-відомого-типу-у-вибрану-сумку-вендора--функція-сценарію"></a>
#### 2. Усі предмети відомого типу у вибрану сумку вендора – функція сценарію

**Параметри та порядок виконання:**

- AddObject пропонує вибрати сумку вендора та зберігає її як vendor_bag. Це ID призначення; type залишається кодом 0x0F7A.
- затримка=500, кількість=0 без обмежень, type=0x0F7A, price=250, пункт призначення=vendor_bag.
- X/Y/Z відсутні: - 1, -1,0. Для запуску черги вручну перетягніть один предмет відповідного типу; з нього визначається вихідна сумка.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="uo-masspricemove-3-вказати-всі-вісім-параметрів-та-місце-всередині-сумки--клас-сценарію"></a>
#### 3. Вказати всі вісім параметрів та місце всередині сумки – клас сценарію

**Параметри та порядок виконання:**

- delay=350 мс; quantity=10 повних items; type=itemType=0x0EED; price=1000 за кожен повний стек.
- destination=vendorBag — реальний ID сумки вашого вендора, замініть приклад. Це п'ятий параметр, а чи не четвертий.
- x=60, y=70 — місце всередині цієї сумки, z=0. Це не координати персонажа на карті.
- Після виклику вручну перетягніть відповідний зразок із джерела. Якщо сервер відхиляє розміщення, подальші запити припиняються.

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="uo-masspricemove-4-скасування-черги-та-очікування-відповіді-на-ціну---прямий-сценарій"></a>
#### 4. Скасування черги та очікування відповіді на ціну - прямий сценарій

**Параметри та порядок виконання:**

- Без аргументів команда вимикає загальну чергу масового перенесення та очищує її відкладену відповідь ціни.
- Ціни та перенесення, вже прийняті сервером, не відкочуються. Для зупинки інших процедур та окремо включеного AllPrice використовуйте UO.TerminateAll().

<a name="uo-masspricemove-shop-lists--списки-купівлі-та-продажу"></a>
### Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-masspricemove-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**Параметри:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**Параметри:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sell"></a>
## UO.Sell

[Українська](UO-Topic-shops-vendors#uosell) · [English](EN-UO-Topic-shops-vendors#uosell) · [Русский](RU-UO-Topic-shops-vendors#uosell) · [Deutsch](DE-UO-Topic-shops-vendors#uosell) · [Français](FR-UO-Topic-shops-vendors#uosell) · [Italiano](IT-UO-Topic-shops-vendors#uosell) · [Español](ES-UO-Topic-shops-vendors#uosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosell) · [日本語](JA-UO-Topic-shops-vendors#uosell) · [한국어](KO-UO-Topic-shops-vendors#uosell)

### C#-сигнатури

```csharp
void UO.Sell(object? type);
void UO.Sell(object? type, object? color);
void UO.Sell(object? type, object? color, object? quantity);
```

### Призначення

Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.

### Параметри

- `type` / `itemType` — Точний graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 або 65535 — будь-який колір; 0 — незабарвлений предмет; для точного hue використовуйте 0…65534.
- `quantity` — Додатна кількість одиниць в одній пропозиції, максимум 65535. 0 або від’ємне значення видаляє правило, на відміну від Amount=0 у типізованому DTO. Це не цільовий залишок у рюкзаку.

Початкове значення: `color=-1`, `quantity=1`.

### Повернене значення

`void`. це не підтвердження результату на сервері.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Автоматизація скрипта працює, поки його виконання активне; завершення або Stop прибирає його контролер. У прикладі 5000 — час очікування у мілісекундах, протягом якого вручну відкрийте пропозицію потрібного NPC. Команда налаштування сама не відкриває магазин і не підтверджує угоду.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
UO.Sell(0x0F51);
UO.Wait(5000);
```

```csharp
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
UO.Sell(0x0F51, -1, 0);
```

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,Sell 0x0F51 -1 3
```

[Купівля та продаж: власники правил і пропозиція продавця](Shop-Lists)

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uosendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uosendshopreply) · [English](EN-UO-Topic-shops-vendors#uosendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uosendshopreply) · [Français](FR-UO-Topic-shops-vendors#uosendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uosendshopreply) · [Español](ES-UO-Topic-shops-vendors#uosendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uosendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uosendshopreply)

<a name="uo-sendshopreply-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SendShopReply(object? reply);
```

Відправляє вибір товарів останній активній пропозиції NPC-продавця. Напрямок угоди визначається пропозицією: купівля у NPC або продаж йому.

<a name="uo-sendshopreply-параметри"></a>
### Параметри

- `reply` - Рядок: "serial:quantity"; кілька позицій поділяються |, ; або комою. Замість: допустимо =. Serial - ID позиції з GetShopList, десятковий або 0x, не graphic і не ID продавця. Quantity - позитивне ціле число одиниць, не число стопок; без нього береться 1. "accept" без урахування регістру або "1" підтверджує чернетку вікна; порожній рядок скасовує угоду порожньою відповіддю.

<a name="uo-sendshopreply-повернене-значення"></a>
### Повернене значення

void — значення, що повертається немає: ні true/false, ні сума, ні підтвердження покупки. Сервер вирішує, чи допустима угода. Після надсилання перевірте оновлені предмети, золото або повідомлення сервера.

<a name="uo-sendshopreply-поведінка"></a>
### Поведінка

- Спочатку звичайним ігровим процесом відкрийте купівлю або продаж у потрібного NPC і дочекайтеся пропозиції сервера. Ці команди самі не шукають продавця, не відкривають торгівлю, не задають ціну особистому vendor і не переносять речі між скриньками. ID продавця параметром не передається: при кількох пропозиціях використовується останнє.
- У менеджері пропозиція зберігається у ігровому сеансі. Закриття графічного клієнта зберігає пропозицію та чернетку, відкриття відновлює вікно. Закриття самого магазину, відповідь, закриття сервером або розрив з'єднання забирають пропозицію. Автокупівля/автопродаж Bad Newbie може обробити його раніше за скрипт.
- Читання не надсилає запитів серверу. Це знімок вже одержаної пропозиції, не гарантія поточного запасу NPC. Поле кількості відображає одиниці, а чи не число рядків/стопок. ArrayLength(rows) вважає позиції. Ціни тут читає GetShopList; SendShopReply не приймає ціну.
- Явний список замінює чернетку, не додається до неї. Повторення одного serial підсумовує кількість; результат обмежений повною кількістю позиції у реченні. Невідомий serial, неправильна чи непозитивна кількість відхиляють всю відповідь до відправки, зберігаючи пропозицію. За відсутності пропозиції SendShopReply повідомляє про помилку. Рядок "0" не є командою скасування; використовуйте "".

<a name="uo-sendshopreply-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-sendshopreply-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="uo-sendshopreply-1-вибрати-до-трьох-одиниць-першої-позиції--прямий-скрипт"></a>
#### 1. Вибрати до трьох одиниць першої позиції – прямий скрипт

**Параметри та порядок виконання:**

- Вибираються до 3 одиниць першої позиції; serial не захардкожен. Для пропозиції покупки це покупка, для пропозиції продажу – продаж. Перевірте, яку пропозицію ви відкрили.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-sendshopreply-2-вибрати-по-одній-позиції-в-межах-бюджету--функція-сценарію"></a>
#### 2. Вибрати по одній позиції в межах бюджету – функція сценарію

**Параметри та порядок виконання:**

- Тільки для пропозиції ПОКУПКИ: бюджет 30, тип 0x0E21. З кожної відповідної позиції вибирається одна одиниця, якщо ціна позитивна і вкладається в бюджет, що залишився. Рядок об'єднується через |; один SendShopReply надсилає весь вибір.

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-sendshopreply-3-підтвердити-чернетку-вікна---клас-сценарію"></a>
#### 3. Підтвердити чернетку вікна - клас сценарію

**Параметри та порядок виконання:**

- Попередньо виберіть кількість у вікні магазину. "accept" відправляє саме ця чернетка; після закриття вікна він зберігається. Якщо нічого не вибрано, відправиться порожня відповідь. "1- синонім підтвердження, не serial предмета.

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="uo-sendshopreply-4-скасувати-пропозицію--прямий-скрипт"></a>
#### 4. Скасувати пропозицію – прямий скрипт

**Параметри та порядок виконання:**

- Порожній рядок надсилає порожню відповідь та закриває активну пропозицію. Перевірка GetShopList уникає виклику за відсутності товарів, але порожня пропозиція окремо від відсутності вона не розрізняє.

<a name="uo-sendshopreply-shop-lists--списки-купівлі-та-продажу"></a>
### Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendshopreply-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**Параметри:** `reply` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuosendshopreply).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgesendshopreply): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `reply.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uosetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uosetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uosetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uosetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautobuydelay)

### C#-сигнатури

```csharp
void UO.SetAutoBuyDelay(object? value);
```

### Призначення

затримка автоматичної купівлі.

### Параметри

`value` — затримка автоматичної купівлі. мілісекунди. `0…65535`.

### Повернене значення

`void`.

Початкове значення: `3`.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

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

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,SetAutoBuyDelay 0
```

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uosetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uosetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uosetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uosetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautoselldelay)

### C#-сигнатури

```csharp
void UO.SetAutoSellDelay(object? value);
```

### Призначення

затримка автоматичного продажу.

### Параметри

`value` — затримка автоматичного продажу. мілісекунди. `0…65535`.

### Повернене значення

`void`.

Початкове значення: `3`.

### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

### Реальна поведінка

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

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

### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,SetAutoSellDelay 0
```

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uoshop) · [Русский](RU-UO-Topic-shops-vendors#uoshop) · [English](EN-UO-Topic-shops-vendors#uoshop) · [Deutsch](DE-UO-Topic-shops-vendors#uoshop) · [Français](FR-UO-Topic-shops-vendors#uoshop) · [Italiano](IT-UO-Topic-shops-vendors#uoshop) · [Español](ES-UO-Topic-shops-vendors#uoshop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoshop) · [日本語](JA-UO-Topic-shops-vendors#uoshop) · [한국어](KO-UO-Topic-shops-vendors#uoshop)

<a name="uo-shop-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Shop();
```

Друкує локальний перелік торгових рядків.

<a name="uo-shop-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-shop-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-shop-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias читає bridge.GetShopList і з'єднує рядки через "|" для SystemMessage. Меню продавця не відкривається, купівля/продаж не виконується.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

<a name="uo-shop-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-shop-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="uo-shop-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Друкує локальний перелік торгових рядків.

```csharp
UO.Shop();
```

<a name="uo-shop-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias читає bridge.GetShopList і з'єднує рядки через "|" для SystemMessage. Меню продавця не відкривається, купівля/продаж не виконується.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="uo-shop-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shop-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uovendormenu) · [Русский](RU-UO-Topic-shops-vendors#uovendormenu) · [English](EN-UO-Topic-shops-vendors#uovendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uovendormenu) · [Français](FR-UO-Topic-shops-vendors#uovendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uovendormenu) · [Español](ES-UO-Topic-shops-vendors#uovendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uovendormenu) · [日本語](JA-UO-Topic-shops-vendors#uovendormenu) · [한국어](KO-UO-Topic-shops-vendors#uovendormenu)

<a name="uo-vendormenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

Використовує продавця або реєструє постійне menu hook.

<a name="uo-vendormenu-параметри"></a>
### Параметри

- `vendor` — Форма з одним аргументом: serial/аліас об'єкта продавця.
- `menu` — Форма з двома аргументами: заголовок та елемент menu, обидва як текст. Це інша операція; перший аргумент не serial.
- `choice` — Форма з двома аргументами: заголовок та елемент menu, обидва як текст. Це інша операція; перший аргумент не serial.

<a name="uo-vendormenu-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-vendormenu-поведінка"></a>
### Поведінка

- Один аргумент викликає bridge. UseObject. Два аргументи викликають bridge. AddMenuHook (menu, choice, true), де true означає повторюваний hook.
- Не здійснює купівлю або продаж автоматично. Відкриття та вибір меню визначаються сервером; зареєстрований hook діє на наступні відповідні меню до скасування.
- Для форм menu/choice менеджер вибирає перше меню, заголовок якого містить prompt без урахування регістру; SessionMenu вибирає перший пункт, ім'я якого містить choice так само без урахування регістру. Порожній текст підходить будь-кому; числовий текст - фрагмент імені, не індекс. Успішний вибір надсилає відповідь та закриває локальне меню. Одноразовий hook видаляється лише після успішного вибору, постійний залишається.

<a name="uo-vendormenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-vendormenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="uo-vendormenu-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Використовує продавця або реєструє постійне menu hook.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-vendormenu-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Один аргумент викликає bridge. UseObject. Два аргументи викликають bridge. AddMenuHook (menu, choice, true), де true означає повторюваний hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

<a name="uo-vendormenu-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не здійснює купівлю або продаж автоматично. Відкриття та вибір меню визначаються сервером; зареєстрований hook діє на наступні відповідні меню до скасування.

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
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-vendormenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**Параметри:** `vendor` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**Параметри:** `menu` (Any), `choice` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
