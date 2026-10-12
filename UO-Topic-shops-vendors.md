[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Магазини та продавці

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Купівля й продаж, список товарів, ціни та налаштування власного продавця. У параметрах AllPrice та MassPriceMove тип предмета й ідентифікатор конкретного предмета не можна підміняти один одним.

## Купівля та продаж: порядок дій

[Відкрити повний каталог та приклади](Shop-Lists)

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Купівля | [UO.Buy](UO-Topic-shops-vendors#uo-buy) |
| Продаж | [UO.Sell](UO-Topic-shops-vendors#uo-sell) |
| Автоматична купівля | [UO.AutoBuy](UO-Topic-shops-vendors#uo-autobuy) |
| Автоматичний продаж | [UO.AutoSell](UO-Topic-shops-vendors#uo-autosell) |
| Список товарів | [UO.GetShopList](UO-Topic-shops-vendors#uo-getshoplist) · [UO.ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist) · [UO.Shop](UO-Topic-shops-vendors#uo-shop) |
| Ціни | [UO.GetPrice](UO-Topic-shops-vendors#uo-getprice) · [UO.AllPrice](UO-Topic-shops-vendors#uo-allprice) · [UO.MassPriceMove](UO-Topic-shops-vendors#uo-masspricemove) |
| Меню продавця | [UO.VendorMenu](UO-Topic-shops-vendors#uo-vendormenu) |
| Відповідь продавцю | [UO.SendShopReply](UO-Topic-shops-vendors#uo-sendshopreply) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Купівля та продаж

[UO.Buy](UO-Topic-shops-vendors#uo-buy) · [UO.Sell](UO-Topic-shops-vendors#uo-sell) · [UO.AutoBuy](UO-Topic-shops-vendors#uo-autobuy) · [UO.AutoBuyEx](UO-Topic-shops-vendors#uo-autobuyex) · [UO.AutoSell](UO-Topic-shops-vendors#uo-autosell) · [UO.Shop](UO-Topic-shops-vendors#uo-shop) · [UO.GetShopList](UO-Topic-shops-vendors#uo-getshoplist) · [UO.ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist) · [UO.VendorMenu](UO-Topic-shops-vendors#uo-vendormenu) · [UO.SendShopReply](UO-Topic-shops-vendors#uo-sendshopreply)

### Ціни

[UO.GetPrice](UO-Topic-shops-vendors#uo-getprice) · [UO.AllPrice](UO-Topic-shops-vendors#uo-allprice) · [UO.MassPriceMove](UO-Topic-shops-vendors#uo-masspricemove)

### Затримки

[UO.GetAutoBuyDelay](UO-Topic-shops-vendors#uo-getautobuydelay) · [UO.GetAutoSellDelay](UO-Topic-shops-vendors#uo-getautoselldelay) · [UO.SetAutoBuyDelay](UO-Topic-shops-vendors#uo-setautobuydelay) · [UO.SetAutoSellDelay](UO-Topic-shops-vendors#uo-setautoselldelay)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.AllPrice

[Параметри, результат та всі сценарії](UO-Topic-shops-vendors#uo-allprice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Параметри, результат та всі сценарії](UO-Topic-shops-vendors#uo-masspricemove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## Повний опис команд

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uo-allprice) · [Русский](RU-UO-Topic-shops-vendors#uo-allprice) · [English](EN-UO-Topic-shops-vendors#uo-allprice) · [Deutsch](DE-UO-Topic-shops-vendors#uo-allprice) · [Français](FR-UO-Topic-shops-vendors#uo-allprice) · [Italiano](IT-UO-Topic-shops-vendors#uo-allprice) · [Español](ES-UO-Topic-shops-vendors#uo-allprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-allprice) · [日本語](JA-UO-Topic-shops-vendors#uo-allprice) · [한국어](KO-UO-Topic-shops-vendors#uo-allprice)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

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

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

<a name="uo-autobuy-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

Створює, оновлює або видаляє правило автоматичної покупки в основному списку Default поточного профілю Bad Newbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).

<a name="uo-autobuy-параметри"></a>
### Параметри

- `itemType` — Graphic товару 0..65535: наприклад 0x0F7A — Black Pearl, 0x0F51 — кинжал. Це не serial продавця/предмету та не body персонажа. Негативне чи більше число 65535 відкидається. Тут 0xFFFF - конкретний graphic, не маска всіх товарів.
- `itemColor` - Hue товару: негативне число або 0xFFFF - будь-який; 0 — лише незабарвлені предмети. Для точного hue використовуйте 0..65534. Кольори поза цим діапазоном не використовуйте: позитивне значення перетворюється на ushort. Обов'язковий.
- `quantity` — кількість ОДИНИЦЬ товару на одну отриману пропозицію магазину, не кількість стосів і не бажаний залишок у рюкзаку. Додатне значення обмежується 65535. 0/від’ємне значення видаляє відповідне правило type+color з Default; це не «вся кількість». Обов’язковий параметр.

<a name="uo-autobuy-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком без var result = і без if. Закінчення дзвінка означає закінчення налаштування, а не успішну угоду. За відсутності профілю або неприпустимого graphic правило не створюється; числового результату помилки немає. Фактичну угоду перевіряйте за вмістом рюкзака, золота та відповіді сервера.

<a name="uo-autobuy-поведінка"></a>
### Поведінка

- Усі 3 аргументів є обов'язковими. Це налаштування правила, не функція очікування.
- Ключ правила — graphic і маска hue в Default. Повторний виклик замінює кількість та інші поля цього правила; він не додає ще один ліміт поверх попереднього. Без ціни/імені попередні обмеження цих полів знімаються.
- Нове/оновлене правило Enabled=true. Загальний перемикач купівлі/продажу встановлюється за наявності правил, що профіль зберігається. Сам вимкнений Default-список автоматично не включається: у налаштуваннях мають бути включені і загальний режим, і список. Інші іменовані списки не змінюються.
- Обробка починається на час вступу списку товарів. Ліміт витрачається сумарно за рядками, зіставленими одному правилу. Для кожної позиції використовується перше відповідне включене правило. Повторне відкриття магазину дає нову пропозицію та новий ліміт, доки правило активно.
- Працює у Full з Bad Newbie; в Classic ця автоматизація вимкнена. Не підставляйте ім'я NPC або назву збереженого списку. [AutoBuyEx](UO-Topic-shops-vendors#uo-autobuyex) додає фільтри ціни/імені при купівлі; [ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist) скидає обидві автоматизації повністю.

<a name="uo-autobuy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-autobuy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AutoBuy");
UO.AutoBuy(0x0F7A, -1, 1);
```

<a name="uo-autobuy-1-підготувати-покупку-однієї-одиниці-реагенту---прямий-скрипт"></a>
#### 1. Підготувати покупку однієї одиниці реагенту - прямий скрипт

**Параметри та порядок виконання:**

- 0x0F7A — graphic реагенту, не ID NPC. Кількість - 1; колір - будь-який. У цій формі стеля ціни не задано. Сам скрипт нічого не вимовляє та не відкриває магазин. Правило продовжує діяти за наступних пропозицій, поки ви його не зміните/відключіть.

```csharp
UO.AutoBuy(0x0F7A, -1, 1);
```

<a name="uo-autobuy-2-налаштувати-запас-реагенту-на-одну-пропозицію-магазину--функція-сценарію"></a>
#### 2. Налаштувати запас реагенту на одну пропозицію магазину – функція сценарію

**Параметри та порядок виконання:**

- 20 — максимум в одній відповіді магазину, а не «довести кількість до 20». У AutoBuy немає аргументів ціни та імені. Якщо вони потрібні, використовуйте AutoBuyEx; його повний приклад доступний за посиланням нижче. Відсутність товару, гроші та правила сервера визначають підсумок.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuy(0x0F7A, 0, 20);
    return null;
}
```

<a name="uo-autobuy-3-видалити-вибрані-правила-без-скидання-інших-списків--клас-сценарію"></a>
#### 3. Видалити вибрані правила без скидання інших списків – клас сценарію

**Параметри та порядок виконання:**

- Помічник приймає graphic. Видаляються лише правила Default з AnyHue; окремі правила hue=0 зберігаються. Це не скасовує угоду, яка вже відправлена ​​серверу. Для видалення точного кольору передайте той самий hue, з яким створювалося правило.

<a name="uo-autobuy-shop-lists--списки-купівлі-та-продажу"></a>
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
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuy(itemType, -1, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autobuy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-autobuy-uoautobuyitemtype-itemcolor-quantity--uoautobuyanyanyany"></a>
#### `UO.AutoBuy(itemType, itemColor, quantity)` — `UO.AutoBuy(Any,Any,Any)`

**Параметри:** `itemType` (Any), `itemColor` (Any), `quantity` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-93e8a14e717f019c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "autobuy":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

<a name="uo-autobuyex-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

Створює, оновлює або видаляє правило автоматичної покупки в основному списку Default поточного профілю Bad Newbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).

<a name="uo-autobuyex-параметри"></a>
### Параметри

- `itemType` — Graphic товару 0..65535: наприклад 0x0F7A — Black Pearl, 0x0F51 — кинжал. Це не serial продавця/предмету та не body персонажа. Негативне чи більше число 65535 відкидається. Тут 0xFFFF - конкретний graphic, не маска всіх товарів.
- `itemColor` - Hue товару: негативне число або 0xFFFF - будь-який; 0 — лише незабарвлені предмети. Для точного hue використовуйте 0..65534. Кольори поза цим діапазоном не використовуйте: позитивне значення перетворюється на ushort. Обов'язковий.
- `quantity` — кількість ОДИНИЦЬ товару на одну отриману пропозицію магазину, не кількість стосів і не бажаний залишок у рюкзаку. Додатне значення обмежується 65535. 0/від’ємне значення видаляє відповідне правило type+color з Default; це не «вся кількість». Обов’язковий параметр.
- `price` — Максимальна ціна ОДНІЙ одиниці, не всієї угоди. 0/негативне - без стелі ціни. Товар дорожчий за позитивний ліміт пропускається. Ціна не торгується та не змінюється на сервері. Обов'язковий.
- `name` — Підстрока імені ТОВАРУ без урахування регістру; пробіли по краях видаляються, порожній рядок без фільтра. Це не ім'я продавця і назва списку. Наприклад, "Black Pearl" перевіряє текст позиції магазину, якщо сервер надіслав саме таке ім'я. Обов'язковий.

<a name="uo-autobuyex-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком без var result = і без if. Закінчення дзвінка означає закінчення налаштування, а не успішну угоду. За відсутності профілю або неприпустимого graphic правило не створюється; числового результату помилки немає. Фактичну угоду перевіряйте за вмістом рюкзака, золота та відповіді сервера.

<a name="uo-autobuyex-поведінка"></a>
### Поведінка

- Усі 5 аргументів є обов'язковими. Це налаштування правила, не функція очікування.
- Ключ правила — graphic і маска hue в Default. Повторний виклик замінює кількість та інші поля цього правила; він не додає ще один ліміт поверх попереднього. Без ціни/імені попередні обмеження цих полів знімаються.
- Нове/оновлене правило Enabled=true. Загальний перемикач купівлі/продажу встановлюється за наявності правил, що профіль зберігається. Сам вимкнений Default-список автоматично не включається: у налаштуваннях мають бути включені і загальний режим, і список. Інші іменовані списки не змінюються.
- Обробка починається на час вступу списку товарів. Ліміт витрачається сумарно за рядками, зіставленими одному правилу. Для кожної позиції використовується перше відповідне включене правило. Повторне відкриття магазину дає нову пропозицію та новий ліміт, доки правило активно.
- Працює у Full з Bad Newbie; в Classic ця автоматизація вимкнена. Не підставляйте ім'я NPC або назву збереженого списку. [AutoBuyEx](UO-Topic-shops-vendors#uo-autobuyex) додає фільтри ціни/імені при купівлі; [ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist) скидає обидві автоматизації повністю.

<a name="uo-autobuyex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-autobuyex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AutoBuyEx");
UO.AutoBuyEx(0x0F7A, -1, 1, 5, "");
```

<a name="uo-autobuyex-1-підготувати-покупку-однієї-одиниці-реагенту---прямий-скрипт"></a>
#### 1. Підготувати покупку однієї одиниці реагенту - прямий скрипт

**Параметри та порядок виконання:**

- 0x0F7A — graphic реагенту, не ID NPC. Кількість - 1; колір - будь-який. Стеля ціни 5 за одиницю. Сам скрипт нічого не вимовляє та не відкриває магазин. Правило продовжує діяти за наступних пропозицій, поки ви його не зміните/відключіть.

```csharp
UO.AutoBuyEx(0x0F7A, -1, 1, 5, "");
```

<a name="uo-autobuyex-2-налаштувати-запас-реагенту-на-одну-пропозицію-магазину--функція-сценарію"></a>
#### 2. Налаштувати запас реагенту на одну пропозицію магазину – функція сценарію

**Параметри та порядок виконання:**

- 20 — максимум в одній відповіді магазину, а не «довести кількість до 20». 5 - ціна за одиницю, "Black Pearl" - підрядок імені товару. Якщо сервер називає реагент інакше, змініть фільтр або передайте "". Відсутність товару, гроші та правила сервера визначають підсумок.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuyEx(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

<a name="uo-autobuyex-3-видалити-вибрані-правила-без-скидання-інших-списків--клас-сценарію"></a>
#### 3. Видалити вибрані правила без скидання інших списків – клас сценарію

**Параметри та порядок виконання:**

- Помічник приймає graphic. Видаляються лише правила Default з AnyHue; окремі правила hue=0 зберігаються. Це не скасовує угоду, яка вже відправлена ​​серверу. Для видалення точного кольору передайте той самий hue, з яким створювалося правило.

<a name="uo-autobuyex-shop-lists--списки-купівлі-та-продажу"></a>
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
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuyEx(itemType, -1, 0, 0, "");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autobuyex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-autobuyex-uoautobuyexitemtype-itemcolor-quantity-price-name--uoautobuyexanyanyanyanyany"></a>
#### `UO.AutoBuyEx(itemType, itemColor, quantity, price, name)` — `UO.AutoBuyEx(Any,Any,Any,Any,Any)`

**Параметри:** `itemType` (Any), `itemColor` (Any), `quantity` (Any), `price` (Any), `name` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-66e07c7a9ac06227).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(4)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "autobuyex":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

<a name="uo-autosell-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

Створює, оновлює або видаляє правило автоматичного продажу переважно списку Default поточного профілю Bad Newbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).

<a name="uo-autosell-параметри"></a>
### Параметри

- `itemType` — Graphic товару 0..65535: наприклад 0x0F7A — Black Pearl, 0x0F51 — кинжал. Це не serial продавця/предмету та не body персонажа. Негативне чи більше число 65535 відкидається. Тут 0xFFFF - конкретний graphic, не маска всіх товарів.
- `itemColor` - Hue товару: негативне число або 0xFFFF - будь-який; 0 — лише незабарвлені предмети. Для точного hue використовуйте 0..65534. Кольори поза цим діапазоном не використовуйте: позитивне значення перетворюється на ushort. Обов'язковий.
- `quantity` — кількість ОДИНИЦЬ товару на одну отриману пропозицію магазину, не кількість стосів і не бажаний залишок у рюкзаку. Додатне значення обмежується 65535. 0/від’ємне значення видаляє відповідне правило type+color з Default; це не «вся кількість». Обов’язковий параметр.

<a name="uo-autosell-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком без var result = і без if. Закінчення дзвінка означає закінчення налаштування, а не успішну угоду. За відсутності профілю або неприпустимого graphic правило не створюється; числового результату помилки немає. Фактичну угоду перевіряйте за вмістом рюкзака, золота та відповіді сервера.

<a name="uo-autosell-поведінка"></a>
### Поведінка

- Усі 3 аргументів є обов'язковими. Це налаштування правила, не функція очікування.
- Ключ правила — graphic і маска hue в Default. Повторний виклик замінює кількість та інші поля цього правила; він не додає ще один ліміт поверх попереднього. Без ціни/імені попередні обмеження цих полів знімаються.
- Нове/оновлене правило Enabled=true. Загальний перемикач купівлі/продажу встановлюється за наявності правил, що профіль зберігається. Сам вимкнений Default-список автоматично не включається: у налаштуваннях мають бути включені і загальний режим, і список. Інші іменовані списки не змінюються.
- Обробка починається на час вступу списку товарів. Ліміт витрачається сумарно за рядками, зіставленими одному правилу. Для кожної позиції використовується перше відповідне включене правило. Повторне відкриття магазину дає нову пропозицію та новий ліміт, доки правило активно.
- Працює у Full з Bad Newbie; в Classic ця автоматизація вимкнена. Не підставляйте ім'я NPC або назву збереженого списку. [AutoBuyEx](UO-Topic-shops-vendors#uo-autobuyex) додає фільтри ціни/імені при купівлі; [ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist) скидає обидві автоматизації повністю.

<a name="uo-autosell-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-autosell-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AutoSell");
UO.AutoSell(0x0F51, -1, 1);
```

<a name="uo-autosell-1-дозволити-продаж-одного-кинджала--прямий-скрипт"></a>
#### 1. Дозволити продаж одного кинджала – прямий скрипт

**Параметри та порядок виконання:**

- 0x0F51 - graphic кинджала, будь-який hue, 1 - одиниця за одну пропозицію. Команда не вибирає конкретний serial та не перевіряє корисність/цінність речі. Виберіть точний type/color свого товару.

```csharp
UO.AutoSell(0x0F51, -1, 1);
```

<a name="uo-autosell-2-продавати-лише-робу-певного-забарвлення--функція-сценарію"></a>
#### 2. Продавати лише робу певного забарвлення – функція сценарію

**Параметри та порядок виконання:**

- 0x1F03 - приклад стандартного graphic роби, 0x0044 - приклад hue. Замініть обидва на свій товар. 5 - одиниці, не ціна; параметри мінімальної ціни та імені Sell/AutoSell не приймають. Сервер повинен включити річ у пропозицію продажу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoSell(0x1F03, 0x0044, 5);
    return null;
}
```

<a name="uo-autosell-3-вимкнути-продаж-двох-типів-перед-походом-до-npc--клас-сценарію"></a>
#### 3. Вимкнути продаж двох типів перед походом до NPC — клас сценарію

**Параметри та порядок виконання:**

- Ім'я процедури довільне; itemType та hue - її параметри. Інші правила, покупка та іменовані списки користувачів зберігаються. Якщо інший включений список також продає ці предмети, вимкніть відповідне правило у ньому через налаштування.

<a name="uo-autosell-shop-lists--списки-купівлі-та-продажу"></a>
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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.AutoSell(itemType, hue, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autosell-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-autosell-uoautosellitemtype-itemcolor-quantity--uoautosellanyanyany"></a>
#### `UO.AutoSell(itemType, itemColor, quantity)` — `UO.AutoSell(Any,Any,Any)`

**Параметри:** `itemType` (Any), `itemColor` (Any), `quantity` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-fc46178a6c1a60e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "autosell":

                    bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="uo-buy-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Buy(object? @type);
void UO.Buy(object? @type, object? color);
void UO.Buy(object? @type, object? color, object? quantity);
void UO.Buy(object? @type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? @type, object? color, object? quantity, object? maxPrice, object? name);
```

Створює, оновлює або видаляє правило автоматичної покупки в основному списку Default поточного профілю Bad Newbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).

<a name="uo-buy-параметри"></a>
### Параметри

- `type` — Graphic товару 0..65535: наприклад 0x0F7A — Black Pearl, 0x0F51 — кинжал. Це не serial продавця/предмету та не body персонажа. Негативне чи більше число 65535 відкидається. Тут 0xFFFF - конкретний graphic, не маска всіх товарів.
- `color` - Hue товару: негативне число або 0xFFFF - будь-який; 0 — лише незабарвлені предмети. Для точного hue використовуйте 0..65534. Кольори поза цим діапазоном не використовуйте: позитивне значення перетворюється на ushort. За замовчуванням - 1.
- `quantity` — кількість ОДИНИЦЬ товару на одну отриману пропозицію магазину, не кількість стосів і не бажаний залишок у рюкзаку. Додатне значення обмежується 65535. 0/від’ємне значення видаляє відповідне правило type+color з Default; це не «вся кількість». За замовчуванням 1.
- `maxPrice` — Максимальна ціна ОДНІЙ одиниці, не всієї угоди. 0/негативне - без стелі ціни. Товар дорожчий за позитивний ліміт пропускається. Ціна не торгується та не змінюється на сервері. За замовчуванням 0.
- `name` — Підстрока імені ТОВАРУ без урахування регістру; пробіли по краях видаляються, порожній рядок без фільтра. Це не ім'я продавця і назва списку. Наприклад, "Black Pearl" перевіряє текст позиції магазину, якщо сервер надіслав саме таке ім'я. За промовчанням порожній рядок.

<a name="uo-buy-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком без var result = і без if. Закінчення дзвінка означає закінчення налаштування, а не успішну угоду. За відсутності профілю або неприпустимого graphic правило не створюється; числового результату помилки немає. Фактичну угоду перевіряйте за вмістом рюкзака, золота та відповіді сервера.

<a name="uo-buy-поведінка"></a>
### Поведінка

- Buy приймає від 1 до 5 аргументів; пропущені праворуч color=-1, quantity=1, maxPrice=0, name="".
- Ключ правила — graphic і маска hue в Default. Повторний виклик замінює кількість та інші поля цього правила; він не додає ще один ліміт поверх попереднього. Без ціни/імені попередні обмеження цих полів знімаються.
- Нове/оновлене правило Enabled=true. Загальний перемикач купівлі/продажу встановлюється за наявності правил, що профіль зберігається. Сам вимкнений Default-список автоматично не включається: у налаштуваннях мають бути включені і загальний режим, і список. Інші іменовані списки не змінюються.
- Обробка починається на час вступу списку товарів. Ліміт витрачається сумарно за рядками, зіставленими одному правилу. Для кожної позиції використовується перше відповідне включене правило. Повторне відкриття магазину дає нову пропозицію та новий ліміт, доки правило активно.
- Працює у Full з Bad Newbie; в Classic ця автоматизація вимкнена. Не підставляйте ім'я NPC або назву збереженого списку. [AutoBuyEx](UO-Topic-shops-vendors#uo-autobuyex) додає фільтри ціни/імені при купівлі; [ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist) скидає обидві автоматизації повністю.

<a name="uo-buy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-buy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Buy");
UO.Buy(0x0F7A);
```

<a name="uo-buy-1-підготувати-покупку-однієї-одиниці-реагенту---прямий-скрипт"></a>
#### 1. Підготувати покупку однієї одиниці реагенту - прямий скрипт

**Параметри та порядок виконання:**

- 0x0F7A — graphic реагенту, не ID NPC. Кількість - 1; колір - будь-який. У цій формі стеля ціни не задано. Сам скрипт нічого не вимовляє та не відкриває магазин. Правило продовжує діяти за наступних пропозицій, поки ви його не зміните/відключіть.

```csharp
UO.Buy(0x0F7A);
```

<a name="uo-buy-2-налаштувати-запас-реагенту-на-одну-пропозицію-магазину--функція-сценарію"></a>
#### 2. Налаштувати запас реагенту на одну пропозицію магазину – функція сценарію

**Параметри та порядок виконання:**

- 20 — максимум в одній відповіді магазину, а не «довести кількість до 20». 5 - ціна за одиницю, "Black Pearl" - підрядок імені товару. Якщо сервер називає реагент інакше, змініть фільтр або передайте "". Відсутність товару, гроші та правила сервера визначають підсумок.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

<a name="uo-buy-3-видалити-вибрані-правила-без-скидання-інших-списків--клас-сценарію"></a>
#### 3. Видалити вибрані правила без скидання інших списків – клас сценарію

**Параметри та порядок виконання:**

- Помічник приймає graphic. Видаляються лише правила Default з AnyHue; окремі правила hue=0 зберігаються. Це не скасовує угоду, яка вже відправлена ​​серверу. Для видалення точного кольору передайте той самий hue, з яким створювалося правило.

<a name="uo-buy-shop-lists--списки-купівлі-та-продажу"></a>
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
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.Buy(itemType, -1, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-buy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-buy-uobuytype--uobuyany"></a>
#### `UO.Buy(type)` — `UO.Buy(Any)`

**Параметри:** `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color--uobuyanyany"></a>
#### `UO.Buy(type, color)` — `UO.Buy(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity--uobuyanyanyany"></a>
#### `UO.Buy(type, color, quantity)` — `UO.Buy(Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `quantity` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity-maxprice--uobuyanyanyanyany"></a>
#### `UO.Buy(type, color, quantity, maxPrice)` — `UO.Buy(Any,Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `quantity` (Any), `maxPrice` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity-maxprice-name--uobuyanyanyanyanyany"></a>
#### `UO.Buy(type, color, quantity, maxPrice, name)` — `UO.Buy(Any,Any,Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `quantity` (Any), `maxPrice` (Any), `name` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uo-clearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-clearshoplist) · [English](EN-UO-Topic-shops-vendors#uo-clearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-clearshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-clearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-clearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-clearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-clearshoplist)

<a name="uo-clearshoplist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClearShopList();
```

Видаляє правила автоматичної купівлі та продажу активного профілю.

<a name="uo-clearshoplist-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clearshoplist-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-clearshoplist-поведінка"></a>
### Поведінка

- Очищає BackNewbieAutoBuyRules та BackNewbieAutoSellRules, вимикає загальні AutoBuy/AutoSell, оновлює OptionsGump та зберігає профіль. Список місяця не змінюється; відсутність профілю дає пусту дію.

<a name="uo-clearshoplist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clearshoplist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClearShopList");
UO.ClearShopList();
```

<a name="uo-clearshoplist-1-очистити-стан---прямий-скрипт"></a>
#### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Видаляє правила автоматичної купівлі та продажу активного профілю.

```csharp
UO.ClearShopList();
```

<a name="uo-clearshoplist-2-очистити-після-налаштування--функція-сценарію"></a>
#### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Видалити правило купівлі бинтів разом із іншими правилами торгівлі.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuy(0x0E21, -1, 10);
    UO.ClearShopList();
    return null;
}
```

<a name="uo-clearshoplist-3-повторне-очищення--клас-сценарію"></a>
#### 3. Повторне очищення – клас сценарію

**Параметри та порядок виконання:**

- Очищення порожнього набору є прийнятним і не створює нового параметра.

<a name="uo-clearshoplist-shop-lists--списки-купівлі-та-продажу"></a>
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
        UO.ClearShopList();
        UO.ClearShopList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearshoplist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-clearshoplist-uoclearshoplist--uoclearshoplist"></a>
#### `UO.ClearShopList()` — `UO.ClearShopList()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-87168b9cbcf46ef5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`](Runtime-Helpers-C#helper-c1920a4db418e1d5): `bridge.ClearAutoShopRules()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearshoplist":

                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uo-getautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-getautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

<a name="uo-getautobuydelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetAutoBuyDelay();
```

Читає поточну затримку автоматичного придбання з профілю клієнта.

<a name="uo-getautobuydelay-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getautobuydelay-повернене-значення"></a>
### Повернене значення

int — поточна затримка у мілісекундах. Значення записані setter обмежені 0…65535. 0 означає відсутність додаткової затримки; це помилка. За відсутності завантаженого профілю повертається 3. Читання не повертає кількість товарів та не підтверджує угоду.

<a name="uo-getautobuydelay-поведінка"></a>
### Поведінка

- Настройка загальна для поточного профілю: зміни в іншому скрипті або UI помітні при наступному читанні. Нуль — настройка, що діє, не ознака відсутності даних і не привід повертати старий кеш скрипта.
- Значення за умовчанням - 3 мс. Після надсилання автоматичної операції менеджер задає час наступної дозволеної операції. Списки вендора, що прийшли раніше, не обробляються цим проходом; getter не запускає очікування і сам не надсилає купівлю/продаж.
- Це не затримка MassMove, Drag/Drop чи ручної торгівлі. Нове значення застосовується під час планування наступної затримки; вже призначений момент не перераховується.

<a name="uo-getautobuydelay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getautobuydelay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetAutoBuyDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getautobuydelay-1-вивести-діючу-затримку---прямий-скрипт"></a>
#### 1. Вивести діючу затримку - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає. delay - час у мілісекундах.
- Значення відображає профіль на момент дзвінка. Збережена var пізніше сама не оновиться.

```csharp
var delay = UO.GetAutoBuyDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

<a name="uo-getautobuydelay-2-змінити-налаштування-та-прочитати-обмежене-значення--функція-сценарію"></a>
#### 2. Змінити налаштування та прочитати обмежене значення – функція сценарію

**Параметри та порядок виконання:**

- setter отримує 70000 мс; допустимий максимум - 65535. Приклад змінює налаштування профілю.
- actual повинен містити 65535 при завантаженому профілі. Getter повертає фактичне обмежене значення, а чи не вихідний аргумент 70000.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoBuyDelay(70000);
    var actual = UO.GetAutoBuyDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

<a name="uo-getautobuydelay-3-розрізнити-нульову-та-ненульову-затримку--клас-сценарію"></a>
#### 3. Розрізнити нульову та ненульову затримку – клас сценарію

**Параметри та порядок виконання:**

- Нуль перевіряється явно. Цей приклад не змінює профіль.
- Нульова затримка не означає, що операцію було виконано. Для результату операції перевіряйте ігрові об'єкти.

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
        var current = UO.GetAutoBuyDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getautobuydelay-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getautobuydelay-uogetautobuydelay--uogetautobuydelay"></a>
#### `UO.GetAutoBuyDelay()` — `UO.GetAutoBuyDelay()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e39f6889d8a752f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`](Runtime-Helpers-2#helper-2218d689dd4a99fb): `bridge.GetAutoBuyDelay()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getautobuydelay":

                    return new InjectionValue(bridge.GetAutoBuyDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uo-getautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-getautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

<a name="uo-getautoselldelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GetAutoSellDelay();
```

Читає поточну затримку автоматичного продажу із профілю клієнта.

<a name="uo-getautoselldelay-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-getautoselldelay-повернене-значення"></a>
### Повернене значення

int — поточна затримка у мілісекундах. Значення записані setter обмежені 0…65535. 0 означає відсутність додаткової затримки; це помилка. За відсутності завантаженого профілю повертається 3. Читання не повертає кількість товарів та не підтверджує угоду.

<a name="uo-getautoselldelay-поведінка"></a>
### Поведінка

- Настройка загальна для поточного профілю: зміни в іншому скрипті або UI помітні при наступному читанні. Нуль — настройка, що діє, не ознака відсутності даних і не привід повертати старий кеш скрипта.
- Значення за умовчанням - 3 мс. Після надсилання автоматичної операції менеджер задає час наступної дозволеної операції. Списки вендора, що прийшли раніше, не обробляються цим проходом; getter не запускає очікування і сам не надсилає купівлю/продаж.
- Це не затримка MassMove, Drag/Drop чи ручної торгівлі. Нове значення застосовується під час планування наступної затримки; вже призначений момент не перераховується.

<a name="uo-getautoselldelay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-getautoselldelay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GetAutoSellDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getautoselldelay-1-вивести-діючу-затримку---прямий-скрипт"></a>
#### 1. Вивести діючу затримку - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає. delay - час у мілісекундах.
- Значення відображає профіль на момент дзвінка. Збережена var пізніше сама не оновиться.

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

<a name="uo-getautoselldelay-2-змінити-налаштування-та-прочитати-обмежене-значення--функція-сценарію"></a>
#### 2. Змінити налаштування та прочитати обмежене значення – функція сценарію

**Параметри та порядок виконання:**

- setter отримує 70000 мс; допустимий максимум - 65535. Приклад змінює налаштування профілю.
- actual повинен містити 65535 при завантаженому профілі. Getter повертає фактичне обмежене значення, а чи не вихідний аргумент 70000.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

<a name="uo-getautoselldelay-3-розрізнити-нульову-та-ненульову-затримку--клас-сценарію"></a>
#### 3. Розрізнити нульову та ненульову затримку – клас сценарію

**Параметри та порядок виконання:**

- Нуль перевіряється явно. Цей приклад не змінює профіль.
- Нульова затримка не означає, що операцію було виконано. Для результату операції перевіряйте ігрові об'єкти.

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
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getautoselldelay-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-getautoselldelay-uogetautoselldelay--uogetautoselldelay"></a>
#### `UO.GetAutoSellDelay()` — `UO.GetAutoSellDelay()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2098720bb3eed1b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`](Runtime-Helpers-3#helper-317a2f2f2d849370): `bridge.GetAutoSellDelay()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getautoselldelay":

                    return new InjectionValue(bridge.GetAutoSellDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uo-getprice) · [Русский](RU-UO-Topic-shops-vendors#uo-getprice) · [English](EN-UO-Topic-shops-vendors#uo-getprice) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getprice) · [Français](FR-UO-Topic-shops-vendors#uo-getprice) · [Italiano](IT-UO-Topic-shops-vendors#uo-getprice) · [Español](ES-UO-Topic-shops-vendors#uo-getprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getprice) · [日本語](JA-UO-Topic-shops-vendors#uo-getprice) · [한국어](KO-UO-Topic-shops-vendors#uo-getprice)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e2ce8e4784b7520d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uo-getshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-getshoplist) · [English](EN-UO-Topic-shops-vendors#uo-getshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-getshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-getshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-getshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-getshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-getshoplist)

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
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](Runtime-Helpers-3#helper-379443e621178acc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uo-masspricemove) · [Русский](RU-UO-Topic-shops-vendors#uo-masspricemove) · [English](EN-UO-Topic-shops-vendors#uo-masspricemove) · [Deutsch](DE-UO-Topic-shops-vendors#uo-masspricemove) · [Français](FR-UO-Topic-shops-vendors#uo-masspricemove) · [Italiano](IT-UO-Topic-shops-vendors#uo-masspricemove) · [Español](ES-UO-Topic-shops-vendors#uo-masspricemove) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-masspricemove) · [日本語](JA-UO-Topic-shops-vendors#uo-masspricemove) · [한국어](KO-UO-Topic-shops-vendors#uo-masspricemove)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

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

[Українська](UO-Topic-shops-vendors#uo-sell) · [Русский](RU-UO-Topic-shops-vendors#uo-sell) · [English](EN-UO-Topic-shops-vendors#uo-sell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sell) · [Français](FR-UO-Topic-shops-vendors#uo-sell) · [Italiano](IT-UO-Topic-shops-vendors#uo-sell) · [Español](ES-UO-Topic-shops-vendors#uo-sell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sell) · [日本語](JA-UO-Topic-shops-vendors#uo-sell) · [한국어](KO-UO-Topic-shops-vendors#uo-sell)

<a name="uo-sell-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Sell(object? @type);
void UO.Sell(object? @type, object? color);
void UO.Sell(object? @type, object? color, object? quantity);
```

Створює, оновлює або видаляє правило автоматичного продажу переважно списку Default поточного профілю Bad Newbie. Команда налаштовує майбутню обробку пропозиції NPC-продавця; сама не вимовляє buy/sell, не відкриває магазин та не підтверджує угоду. Повний порядок дій: [списки магазину](Shop-Lists).

<a name="uo-sell-параметри"></a>
### Параметри

- `type` — Graphic товару 0..65535: наприклад 0x0F7A — Black Pearl, 0x0F51 — кинжал. Це не serial продавця/предмету та не body персонажа. Негативне чи більше число 65535 відкидається. Тут 0xFFFF - конкретний graphic, не маска всіх товарів.
- `color` - Hue товару: негативне число або 0xFFFF - будь-який; 0 — лише незабарвлені предмети. Для точного hue використовуйте 0..65534. Кольори поза цим діапазоном не використовуйте: позитивне значення перетворюється на ushort. За замовчуванням - 1.
- `quantity` — кількість ОДИНИЦЬ товару на одну отриману пропозицію магазину, не кількість стосів і не бажаний залишок у рюкзаку. Додатне значення обмежується 65535. 0/від’ємне значення видаляє відповідне правило type+color з Default; це не «вся кількість». За замовчуванням 1.

<a name="uo-sell-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком без var result = і без if. Закінчення дзвінка означає закінчення налаштування, а не успішну угоду. За відсутності профілю або неприпустимого graphic правило не створюється; числового результату помилки немає. Фактичну угоду перевіряйте за вмістом рюкзака, золота та відповіді сервера.

<a name="uo-sell-поведінка"></a>
### Поведінка

- Sell ​​приймає від 1 до 3 аргументів; пропущені праворуч color=-1, quantity=1.
- Ключ правила — graphic і маска hue в Default. Повторний виклик замінює кількість та інші поля цього правила; він не додає ще один ліміт поверх попереднього. Без ціни/імені попередні обмеження цих полів знімаються.
- Нове/оновлене правило Enabled=true. Загальний перемикач купівлі/продажу встановлюється за наявності правил, що профіль зберігається. Сам вимкнений Default-список автоматично не включається: у налаштуваннях мають бути включені і загальний режим, і список. Інші іменовані списки не змінюються.
- Обробка починається на час вступу списку товарів. Ліміт витрачається сумарно за рядками, зіставленими одному правилу. Для кожної позиції використовується перше відповідне включене правило. Повторне відкриття магазину дає нову пропозицію та новий ліміт, доки правило активно.
- Працює у Full з Bad Newbie; в Classic ця автоматизація вимкнена. Не підставляйте ім'я NPC або назву збереженого списку. [AutoBuyEx](UO-Topic-shops-vendors#uo-autobuyex) додає фільтри ціни/імені при купівлі; [ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist) скидає обидві автоматизації повністю.

<a name="uo-sell-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-sell-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Sell");
UO.Sell(0x0F51);
```

<a name="uo-sell-1-дозволити-продаж-одного-кинджала--прямий-скрипт"></a>
#### 1. Дозволити продаж одного кинджала – прямий скрипт

**Параметри та порядок виконання:**

- 0x0F51 - graphic кинджала, будь-який hue, 1 - одиниця за одну пропозицію. Команда не вибирає конкретний serial та не перевіряє корисність/цінність речі. Виберіть точний type/color свого товару.

```csharp
UO.Sell(0x0F51);
```

<a name="uo-sell-2-продавати-лише-робу-певного-забарвлення--функція-сценарію"></a>
#### 2. Продавати лише робу певного забарвлення – функція сценарію

**Параметри та порядок виконання:**

- 0x1F03 - приклад стандартного graphic роби, 0x0044 - приклад hue. Замініть обидва на свій товар. 5 - одиниці, не ціна; параметри мінімальної ціни та імені Sell/AutoSell не приймають. Сервер повинен включити річ у пропозицію продажу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Sell(0x1F03, 0x0044, 5);
    return null;
}
```

<a name="uo-sell-3-вимкнути-продаж-двох-типів-перед-походом-до-npc--клас-сценарію"></a>
#### 3. Вимкнути продаж двох типів перед походом до NPC — клас сценарію

**Параметри та порядок виконання:**

- Ім'я процедури довільне; itemType та hue - її параметри. Інші правила, покупка та іменовані списки користувачів зберігаються. Якщо інший включений список також продає ці предмети, вимкніть відповідне правило у ньому через налаштування.

<a name="uo-sell-shop-lists--списки-купівлі-та-продажу"></a>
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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.Sell(itemType, hue, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sell-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-sell-uoselltype--uosellany"></a>
#### `UO.Sell(type)` — `UO.Sell(Any)`

**Параметри:** `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<a name="uo-sell-uoselltype-color--uosellanyany"></a>
#### `UO.Sell(type, color)` — `UO.Sell(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<a name="uo-sell-uoselltype-color-quantity--uosellanyanyany"></a>
#### `UO.Sell(type, color, quantity)` — `UO.Sell(Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `quantity` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uo-sendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uo-sendshopreply) · [English](EN-UO-Topic-shops-vendors#uo-sendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sendshopreply) · [Français](FR-UO-Topic-shops-vendors#uo-sendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uo-sendshopreply) · [Español](ES-UO-Topic-shops-vendors#uo-sendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uo-sendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uo-sendshopreply)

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
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](Runtime-Helpers-A#helper-ac096816286b3ce8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](Runtime-Helpers-F#helper-f2ddd7d7cdb30875): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `reply.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uo-setautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-setautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

<a name="uo-setautobuydelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetAutoBuyDelay(object? value);
```

Встановлює затримку автоматичного придбання та зберігає поточний профіль.

<a name="uo-setautobuydelay-параметри"></a>
### Параметри

- `value` — Обов'язкова кількість мілісекунд. Негативне значення обмежується ?0?, значення більше ?65535? — числом ?65535?. 0 відключає додаткову затримку, але не відключає саму автоматичну торгівлю.

<a name="uo-setautobuydelay-повернене-значення"></a>
### Повернене значення

void - немає значення, що повертається. Викликайте окремим рядком, потім використовуйте GetAutoBuyDelay() для читання чинного налаштування. За відсутності профілю setter нічого не зберігає; getter у цьому стані дає стандартні 3 мс.

<a name="uo-setautobuydelay-поведінка"></a>
### Поведінка

- Настройка загальна для поточного профілю: зміни в іншому скрипті або UI помітні при наступному читанні. Нуль — настройка, що діє, не ознака відсутності даних і не привід повертати старий кеш скрипта.
- Значення за умовчанням - 3 мс. Після надсилання автоматичної операції менеджер задає час наступної дозволеної операції. Списки вендора, що прийшли раніше, не обробляються цим проходом; getter не запускає очікування і сам не надсилає купівлю/продаж.
- Це не затримка MassMove, Drag/Drop чи ручної торгівлі. Нове значення застосовується під час планування наступної затримки; вже призначений момент не перераховується.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-setautobuydelay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setautobuydelay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetAutoBuyDelay");
UO.SetAutoBuyDelay(350);
```

<a name="uo-setautobuydelay-1-встановити-інтервал-350-мс---прямий-скрипт"></a>
#### 1. Встановити інтервал 350 мс - прямий скрипт

**Параметри та порядок виконання:**

- Value=350 — мілісекунди між дозволеними автоматичними операціями.
- Налаштування зберігається у поточному профілі та видно іншим скриптам.

```csharp
UO.SetAutoBuyDelay(350);
UO.Print(Convert.ToString(UO.GetAutoBuyDelay()));
```

<a name="uo-setautobuydelay-2-прибрати-додаткову-затримку--функція-сценарію"></a>
#### 2. Прибрати додаткову затримку – функція сценарію

**Параметри та порядок виконання:**

- Value=0 має самостійний зміст; не підміняється попереднім ненульовим значенням.
- Змінюється лише затримка. Правила, списки та загальний вимикач автоматичної торгівлі задаються окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoBuyDelay(0);
    var actual = UO.GetAutoBuyDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setautobuydelay-3-застосувати-розраховане-значення--клас-сценарію"></a>
#### 3. Застосувати розраховане значення – клас сценарію

**Параметри та порядок виконання:**

- requested=70000 перевищує максимум. applied читає профіль після обмеження setter.
- При завантаженому профілі вийде 65535. Для повернення до стандартної затримки явно викличте setter з 3.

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
        var requested = 70000;
        UO.SetAutoBuyDelay(requested);
        var applied = UO.GetAutoBuyDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setautobuydelay-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setautobuydelay-uosetautobuydelayvalue--uosetautobuydelayany"></a>
#### `UO.SetAutoBuyDelay(value)` — `UO.SetAutoBuyDelay(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f164857b005353fc).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay`](Runtime-Helpers-9#helper-96e0e556261c7083): `bridge.SetAutoBuyDelay(state.AutoBuyDelay)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setautobuydelay":

                    state.AutoBuyDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uo-setautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-setautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

<a name="uo-setautoselldelay-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetAutoSellDelay(object? value);
```

Встановлює затримку автоматичного продажу та зберігає поточний профіль.

<a name="uo-setautoselldelay-параметри"></a>
### Параметри

- `value` — Обов'язкова кількість мілісекунд. Негативне значення обмежується ?0?, значення більше ?65535? — числом ?65535?. 0 відключає додаткову затримку, але не відключає саму автоматичну торгівлю.

<a name="uo-setautoselldelay-повернене-значення"></a>
### Повернене значення

void - немає значення, що повертається. Викликайте окремим рядком, потім використовуйте GetAutoSellDelay() для читання чинного налаштування. За відсутності профілю setter нічого не зберігає; getter у цьому стані дає стандартні 3 мс.

<a name="uo-setautoselldelay-поведінка"></a>
### Поведінка

- Настройка загальна для поточного профілю: зміни в іншому скрипті або UI помітні при наступному читанні. Нуль — настройка, що діє, не ознака відсутності даних і не привід повертати старий кеш скрипта.
- Значення за умовчанням - 3 мс. Після надсилання автоматичної операції менеджер задає час наступної дозволеної операції. Списки вендора, що прийшли раніше, не обробляються цим проходом; getter не запускає очікування і сам не надсилає купівлю/продаж.
- Це не затримка MassMove, Drag/Drop чи ручної торгівлі. Нове значення застосовується під час планування наступної затримки; вже призначений момент не перераховується.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-setautoselldelay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setautoselldelay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetAutoSellDelay");
UO.SetAutoSellDelay(350);
```

<a name="uo-setautoselldelay-1-встановити-інтервал-350-мс---прямий-скрипт"></a>
#### 1. Встановити інтервал 350 мс - прямий скрипт

**Параметри та порядок виконання:**

- Value=350 — мілісекунди між дозволеними автоматичними операціями.
- Налаштування зберігається у поточному профілі та видно іншим скриптам.

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

<a name="uo-setautoselldelay-2-прибрати-додаткову-затримку--функція-сценарію"></a>
#### 2. Прибрати додаткову затримку – функція сценарію

**Параметри та порядок виконання:**

- Value=0 має самостійний зміст; не підміняється попереднім ненульовим значенням.
- Змінюється лише затримка. Правила, списки та загальний вимикач автоматичної торгівлі задаються окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setautoselldelay-3-застосувати-розраховане-значення--клас-сценарію"></a>
#### 3. Застосувати розраховане значення – клас сценарію

**Параметри та порядок виконання:**

- requested=70000 перевищує максимум. applied читає профіль після обмеження setter.
- При завантаженому профілі вийде 65535. Для повернення до стандартної затримки явно викличте setter з 3.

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
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setautoselldelay-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setautoselldelay-uosetautoselldelayvalue--uosetautoselldelayany"></a>
#### `UO.SetAutoSellDelay(value)` — `UO.SetAutoSellDelay(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e262adfdf2cca49b).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`](Runtime-Helpers-3#helper-37b931df20630f69): `bridge.SetAutoSellDelay(state.AutoSellDelay)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setautoselldelay":

                    state.AutoSellDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoSellDelay(state.AutoSellDelay);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uo-shop) · [Русский](RU-UO-Topic-shops-vendors#uo-shop) · [English](EN-UO-Topic-shops-vendors#uo-shop) · [Deutsch](DE-UO-Topic-shops-vendors#uo-shop) · [Français](FR-UO-Topic-shops-vendors#uo-shop) · [Italiano](IT-UO-Topic-shops-vendors#uo-shop) · [Español](ES-UO-Topic-shops-vendors#uo-shop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-shop) · [日本語](JA-UO-Topic-shops-vendors#uo-shop) · [한국어](KO-UO-Topic-shops-vendors#uo-shop)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-4#helper-4d33b58c3cd2975f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uo-vendormenu) · [Русский](RU-UO-Topic-shops-vendors#uo-vendormenu) · [English](EN-UO-Topic-shops-vendors#uo-vendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uo-vendormenu) · [Français](FR-UO-Topic-shops-vendors#uo-vendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uo-vendormenu) · [Español](ES-UO-Topic-shops-vendors#uo-vendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-vendormenu) · [日本語](JA-UO-Topic-shops-vendors#uo-vendormenu) · [한국어](KO-UO-Topic-shops-vendors#uo-vendormenu)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
