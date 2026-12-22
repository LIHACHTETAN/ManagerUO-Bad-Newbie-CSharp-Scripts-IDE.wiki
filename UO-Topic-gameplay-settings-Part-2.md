[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# Стан виконання та ігрові налаштування — 2

[Home](Home) · [A–Z](Runtime-API-Alphabetical-Index) · [Стан виконання та ігрові налаштування](Script-Gameplay-Settings)

[1](UO-Topic-gameplay-settings) · [2](UO-Topic-gameplay-settings-Part-2) · [3](UO-Topic-gameplay-settings-Part-3)

- [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — затримка автоматичної купівлі.
- [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — автоматична купівля.
- [UO.AutoBuyLists](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — списки правил купівлі.
- [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — правила купівлі.
- [UO.AutoLootBagSerial](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — сумка для здобичі.
- [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — затримка збирання здобичі.
- [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — автоматичне збирання здобичі.
- [UO.AutoLootFromGround](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — збирання з землі.
- [UO.AutoLootLists](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — списки правил здобичі.
- [UO.AutoLootRange](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — радіус збирання здобичі.
- [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — правила здобичі.
- [UO.AutoSellDelay](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — затримка автоматичного продажу.
- [UO.AutoSellEnabled](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — автоматичний продаж.
- [UO.AutoSellLists](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — списки правил продажу.
- [UO.AutoSellRules](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — правила продажу.

---

<a name="uo-autobuydelay"></a>
## UO.AutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="uo-autobuydelay-signatures"></a>
### C#-сигнатури

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="uo-autobuydelay-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — затримка автоматичної купівлі.

<a name="uo-autobuydelay-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `int` | затримка автоматичної купівлі. мілісекунди. Значення обмежується діапазоном 0…65535. |

Немає параметрів. → getter.

<a name="uo-autobuydelay-returns"></a>
### Повернене значення

`int` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `3`.

<a name="uo-autobuydelay-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autobuydelay-behavior"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autobuydelay-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-autobuydelay-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="uo-autobuydelay-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuyenabled"></a>
## UO.AutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="uo-autobuyenabled-signatures"></a>
### C#-сигнатури

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="uo-autobuyenabled-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — автоматична купівля.

<a name="uo-autobuyenabled-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `bool` | `true` вмикає зазначену політику; `false` вимикає її. |

Немає параметрів. → getter.

<a name="uo-autobuyenabled-returns"></a>
### Повернене значення

`bool` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `false`.

<a name="uo-autobuyenabled-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autobuyenabled-behavior"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-autobuyenabled-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autobuyenabled-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="uo-autobuyenabled-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuylists"></a>
## UO.AutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="uo-autobuylists-signatures"></a>
### C#-сигнатури

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autobuylists-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — списки правил купівлі.

<a name="uo-autobuylists-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case. |

Немає параметрів. → getter.

<a name="uo-autobuylists-returns"></a>
### Повернене значення

`GameplayRuleList[]` — C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case.

Початкове значення: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autobuylists-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autobuylists-behavior"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

<a name="uo-autobuylists-fields"></a>
### Поля елемента

| C# / JSON | Тип | Значення |
| --- | --- | --- |
| `Id` / `id` | `string` | ID списку; початково default. |
| `Name` / `name` | `string` | Підпис правила; це не фільтр назви. |
| `Enabled` / `enabled` | `bool` | `true` вмикає зазначену політику; `false` вимикає її. |


<a name="uo-autobuylists-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="uo-autobuylists-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autobuylists-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autobuyrules"></a>
## UO.AutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="uo-autobuyrules-signatures"></a>
### C#-сигнатури

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autobuyrules-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — правила купівлі.

<a name="uo-autobuyrules-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case. |

Немає параметрів. → getter.

<a name="uo-autobuyrules-returns"></a>
### Повернене значення

`GameplayItemRule[]` — C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case.

Початкове значення: `[]`.

<a name="uo-autobuyrules-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autobuyrules-behavior"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

<a name="uo-autobuyrules-fields"></a>
### Поля елемента

| C# / JSON | Тип | Значення |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID списку; початково default. |
| `Name` / `name` | `string` | Підпис правила; це не фільтр назви. |
| `Graphic` / `graphic` | `ushort` | Точний graphic/type предмета 0…65535, не serial. |
| `Hue` / `hue` | `ushort` | Точний колір 0…65535, якщо AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true приймає будь-який колір. |
| `Amount` / `amount` | `ushort` | 0 — увесь доступний стос; інакше межа кількості. Для продавця межа спільна для всіх позицій цього правила в одній пропозиції. |
| `MaxPrice` / `max_price` | `uint` | Максимальна ціна одиниці у пропозиції продавця; 0 — без межі. Для здобичі не використовується. |
| `MatchName` / `match_name` | `string` | Необов’язковий фрагмент назви без урахування регістру; порожньо — будь-яка назва. |
| `Enabled` / `enabled` | `bool` | Правило діє лише коли true і відповідний список також Enabled=true. |


<a name="uo-autobuyrules-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="uo-autobuyrules-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-autobuyrules-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autolootbagserial"></a>
## UO.AutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="uo-autolootbagserial-signatures"></a>
### C#-сигнатури

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="uo-autolootbagserial-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — сумка для здобичі.

<a name="uo-autolootbagserial-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `uint` | Завантажений serial контейнера; `0` означає поточний рюкзак. Невідома або непридатна сумка не стає доступною через setter. |

Немає параметрів. → getter.

<a name="uo-autolootbagserial-returns"></a>
### Повернене значення

`uint` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `0`.

<a name="uo-autolootbagserial-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autolootbagserial-behavior"></a>
### Реальна поведінка

Окремий контролер на тактах сесії перевіряє вже завантажені предмети та ввімкнені правила. Потрібні доступний контейнер/труп або дозволене збирання з землі та придатний рюкзак. Getter не завантажує прихований вміст; сервер підтверджує перенесення. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-autolootbagserial-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-autolootbagserial-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="uo-autolootbagserial-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootdelay"></a>
## UO.AutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="uo-autolootdelay-signatures"></a>
### C#-сигнатури

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="uo-autolootdelay-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — затримка збирання здобичі.

<a name="uo-autolootdelay-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `int` | затримка збирання здобичі. мілісекунди. Значення обмежується діапазоном 0…10000. |

Немає параметрів. → getter.

<a name="uo-autolootdelay-returns"></a>
### Повернене значення

`int` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `600`.

<a name="uo-autolootdelay-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autolootdelay-behavior"></a>
### Реальна поведінка

Окремий контролер на тактах сесії перевіряє вже завантажені предмети та ввімкнені правила. Потрібні доступний контейнер/труп або дозволене збирання з землі та придатний рюкзак. Getter не завантажує прихований вміст; сервер підтверджує перенесення. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autolootdelay-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="uo-autolootdelay-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="uo-autolootdelay-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootenabled"></a>
## UO.AutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="uo-autolootenabled-signatures"></a>
### C#-сигнатури

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="uo-autolootenabled-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — автоматичне збирання здобичі.

<a name="uo-autolootenabled-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `bool` | `true` вмикає зазначену політику; `false` вимикає її. |

Немає параметрів. → getter.

<a name="uo-autolootenabled-returns"></a>
### Повернене значення

`bool` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `false`.

<a name="uo-autolootenabled-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autolootenabled-behavior"></a>
### Реальна поведінка

Окремий контролер на тактах сесії перевіряє вже завантажені предмети та ввімкнені правила. Потрібні доступний контейнер/труп або дозволене збирання з землі та придатний рюкзак. Getter не завантажує прихований вміст; сервер підтверджує перенесення. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-autolootenabled-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autolootenabled-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="uo-autolootenabled-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootfromground"></a>
## UO.AutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="uo-autolootfromground-signatures"></a>
### C#-сигнатури

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="uo-autolootfromground-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — збирання з землі.

<a name="uo-autolootfromground-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `bool` | `true` вмикає зазначену політику; `false` вимикає її. |

Немає параметрів. → getter.

<a name="uo-autolootfromground-returns"></a>
### Повернене значення

`bool` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `false`.

<a name="uo-autolootfromground-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autolootfromground-behavior"></a>
### Реальна поведінка

Окремий контролер на тактах сесії перевіряє вже завантажені предмети та ввімкнені правила. Потрібні доступний контейнер/труп або дозволене збирання з землі та придатний рюкзак. Getter не завантажує прихований вміст; сервер підтверджує перенесення. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootfromground-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="uo-autolootfromground-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="uo-autolootfromground-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootlists"></a>
## UO.AutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="uo-autolootlists-signatures"></a>
### C#-сигнатури

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autolootlists-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — списки правил здобичі.

<a name="uo-autolootlists-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case. |

Немає параметрів. → getter.

<a name="uo-autolootlists-returns"></a>
### Повернене значення

`GameplayRuleList[]` — C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case.

Початкове значення: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autolootlists-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autolootlists-behavior"></a>
### Реальна поведінка

Окремий контролер на тактах сесії перевіряє вже завантажені предмети та ввімкнені правила. Потрібні доступний контейнер/труп або дозволене збирання з землі та придатний рюкзак. Getter не завантажує прихований вміст; сервер підтверджує перенесення. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

<a name="uo-autolootlists-fields"></a>
### Поля елемента

| C# / JSON | Тип | Значення |
| --- | --- | --- |
| `Id` / `id` | `string` | ID списку; початково default. |
| `Name` / `name` | `string` | Підпис правила; це не фільтр назви. |
| `Enabled` / `enabled` | `bool` | `true` вмикає зазначену політику; `false` вимикає її. |


<a name="uo-autolootlists-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="uo-autolootlists-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autolootlists-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrange"></a>
## UO.AutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="uo-autolootrange-signatures"></a>
### C#-сигнатури

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="uo-autolootrange-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — радіус збирання здобичі.

<a name="uo-autolootrange-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `int` | радіус збирання здобичі. клітини світу. Значення обмежується діапазоном 0…30. |

Немає параметрів. → getter.

<a name="uo-autolootrange-returns"></a>
### Повернене значення

`int` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `2`.

<a name="uo-autolootrange-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autolootrange-behavior"></a>
### Реальна поведінка

Окремий контролер на тактах сесії перевіряє вже завантажені предмети та ввімкнені правила. Потрібні доступний контейнер/труп або дозволене збирання з землі та придатний рюкзак. Getter не завантажує прихований вміст; сервер підтверджує перенесення. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootrange-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="uo-autolootrange-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="uo-autolootrange-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrules"></a>
## UO.AutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="uo-autolootrules-signatures"></a>
### C#-сигнатури

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autolootrules-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — правила здобичі.

<a name="uo-autolootrules-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case. |

Немає параметрів. → getter.

<a name="uo-autolootrules-returns"></a>
### Повернене значення

`GameplayItemRule[]` — C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case.

Початкове значення: `[]`.

<a name="uo-autolootrules-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autolootrules-behavior"></a>
### Реальна поведінка

Окремий контролер на тактах сесії перевіряє вже завантажені предмети та ввімкнені правила. Потрібні доступний контейнер/труп або дозволене збирання з землі та придатний рюкзак. Getter не завантажує прихований вміст; сервер підтверджує перенесення. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

<a name="uo-autolootrules-fields"></a>
### Поля елемента

| C# / JSON | Тип | Значення |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID списку; початково default. |
| `Name` / `name` | `string` | Підпис правила; це не фільтр назви. |
| `Graphic` / `graphic` | `ushort` | Точний graphic/type предмета 0…65535, не serial. |
| `Hue` / `hue` | `ushort` | Точний колір 0…65535, якщо AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true приймає будь-який колір. |
| `Amount` / `amount` | `ushort` | 0 — увесь доступний стос; інакше межа кількості. Для продавця межа спільна для всіх позицій цього правила в одній пропозиції. |
| `MaxPrice` / `max_price` | `uint` | Максимальна ціна одиниці у пропозиції продавця; 0 — без межі. Для здобичі не використовується. |
| `MatchName` / `match_name` | `string` | Необов’язковий фрагмент назви без урахування регістру; порожньо — будь-яка назва. |
| `Enabled` / `enabled` | `bool` | Правило діє лише коли true і відповідний список також Enabled=true. |


<a name="uo-autolootrules-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="uo-autolootrules-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autolootrules-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoLootEnabled](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autoselldelay"></a>
## UO.AutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="uo-autoselldelay-signatures"></a>
### C#-сигнатури

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="uo-autoselldelay-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — затримка автоматичного продажу.

<a name="uo-autoselldelay-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `int` | затримка автоматичного продажу. мілісекунди. Значення обмежується діапазоном 0…65535. |

Немає параметрів. → getter.

<a name="uo-autoselldelay-returns"></a>
### Повернене значення

`int` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `3`.

<a name="uo-autoselldelay-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autoselldelay-behavior"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autoselldelay-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-autoselldelay-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="uo-autoselldelay-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellenabled"></a>
## UO.AutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="uo-autosellenabled-signatures"></a>
### C#-сигнатури

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="uo-autosellenabled-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — автоматичний продаж.

<a name="uo-autosellenabled-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `bool` | `true` вмикає зазначену політику; `false` вимикає її. |

Немає параметрів. → getter.

<a name="uo-autosellenabled-returns"></a>
### Повернене значення

`bool` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `false`.

<a name="uo-autosellenabled-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autosellenabled-behavior"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-autosellenabled-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autosellenabled-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="uo-autosellenabled-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autoselllists"></a>
## UO.AutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="uo-autoselllists-signatures"></a>
### C#-сигнатури

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autoselllists-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — списки правил продажу.

<a name="uo-autoselllists-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case. |

Немає параметрів. → getter.

<a name="uo-autoselllists-returns"></a>
### Повернене значення

`GameplayRuleList[]` — C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case.

Початкове значення: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autoselllists-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autoselllists-behavior"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

<a name="uo-autoselllists-fields"></a>
### Поля елемента

| C# / JSON | Тип | Значення |
| --- | --- | --- |
| `Id` / `id` | `string` | ID списку; початково default. |
| `Name` / `name` | `string` | Підпис правила; це не фільтр назви. |
| `Enabled` / `enabled` | `bool` | `true` вмикає зазначену політику; `false` вимикає її. |


<a name="uo-autoselllists-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="uo-autoselllists-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autoselllists-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellrules"></a>
## UO.AutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="uo-autosellrules-signatures"></a>
### C#-сигнатури

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autosellrules-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — правила продажу.

<a name="uo-autosellrules-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case. |

Немає параметрів. → getter.

<a name="uo-autosellrules-returns"></a>
### Повернене значення

`GameplayItemRule[]` — C# використовує типізований масив; getter повертає окрему копію, а setter замінює весь масив. Зміна повернутого об’єкта сама по собі не змінює автоматизацію. У чаті передається JSON з іменами полів у snake_case.

Початкове значення: `[]`.

<a name="uo-autosellrules-ownership"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autosellrules-behavior"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

<a name="uo-autosellrules-fields"></a>
### Поля елемента

| C# / JSON | Тип | Значення |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID списку; початково default. |
| `Name` / `name` | `string` | Підпис правила; це не фільтр назви. |
| `Graphic` / `graphic` | `ushort` | Точний graphic/type предмета 0…65535, не serial. |
| `Hue` / `hue` | `ushort` | Точний колір 0…65535, якщо AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true приймає будь-який колір. |
| `Amount` / `amount` | `ushort` | 0 — увесь доступний стос; інакше межа кількості. Для продавця межа спільна для всіх позицій цього правила в одній пропозиції. |
| `MaxPrice` / `max_price` | `uint` | Максимальна ціна одиниці у пропозиції продавця; 0 — без межі. Для здобичі не використовується. |
| `MatchName` / `match_name` | `string` | Необов’язковий фрагмент назви без урахування регістру; порожньо — будь-яка назва. |
| `Enabled` / `enabled` | `bool` | Правило діє лише коли true і відповідний список також Enabled=true. |


<a name="uo-autosellrules-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="uo-autosellrules-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autosellrules-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoBuyEnabled](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)
