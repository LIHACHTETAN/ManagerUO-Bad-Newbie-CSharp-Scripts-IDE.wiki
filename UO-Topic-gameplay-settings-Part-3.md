[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# Стан виконання та ігрові налаштування — 3

[Home](Home) · [A–Z](Runtime-API-Alphabetical-Index) · [Стан виконання та ігрові налаштування](Script-Gameplay-Settings)

[1](UO-Topic-gameplay-settings) · [2](UO-Topic-gameplay-settings-Part-2) · [3](UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](#uoautoloadfile) — вибір стартового файлу.
- [UO.KeepGumpOpen](#uokeepgumpopen) — утримання ігрового вікна відкритим.- [UO.CommandPrefix](#uocommandprefix) — префікс команд чату.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### C#-сигнатури

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — вибір стартового файлу.

<a name="uo-autoloadfile-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `path` | `string` | Назва наявного підтримуваного файлу в каталозі Autoload поточної сесії; перевірка та збереження виконуються існуючим селектором менеджера. Вибір нічого не запускає і не перезапускає. |

Немає параметрів. → getter.

<a name="uo-autoloadfile-returns"></a>
### Повернене значення

`string` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### Область дії

Це спільне налаштування host для поточного персонажа/сесії. Воно є явним винятком із локальних налаштувань виконання; setter скрипта та команда чату змінюють ту саму перевірену конфігурацію host.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-autoloadfile-behavior"></a>
### Реальна поведінка

Дозволені наявні файли `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` у просторі Autoload менеджера. Вибір зберігає стартову конфігурацію; поточні виконання не перезапускаються. Відсутній файл спричиняє помилку.

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings) · [UO.AutoloadFile](UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### C#-сигнатури

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### Призначення

утримання ігрового вікна відкритим.

<a name="uo-keepgumpopen-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `selector` | `object` | `"last"` — останній серверний гамп, або останній логічний контейнер, якщо гампа немає; `"all"` — усі відповідні вікна; ненульове число — ID гампа або serial контейнера. Невідоме вікно спричиняє помилку. |
| `enabled` | `bool` | `true` вимикає лише клієнтське автоматичне закриття за відстанню; `false` повертає його. Без цього аргументу використовується `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### Повернене значення

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### Область дії

Політика належить ігровій сесії та конкретним серверним вікнам, а не графічному Profile. Вона зберігається після завершення скрипта і від’єднання UI; вимикається відповідною командою, закриттям вікна або очищенням світу.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-keepgumpopen-behavior"></a>
### Реальна поведінка

Використовується логічна політика вікон сесії та реальні клієнтські перевірки закриття за відстанню. `all` діє також на наступні відповідні вікна; false для одного вікна може бути винятком з all.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Серверне закриття, видалення об’єкта та явне закриття користувачем залишаються чинними. Збережене вікно не дає доступу до серверних дій або свіжого вмісту поза правилами сервера.

<a name="uo-keepgumpopen-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)

---

<a name="uo-commandprefix"></a>
## UO.CommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uocommandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uocommandprefix)

<a name="uo-commandprefix-signatures"></a>
### C#-сигнатури

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="uo-commandprefix-purpose"></a>
### Призначення

Без параметрів читає; один параметр змінює — префікс команд чату.

<a name="uo-commandprefix-parameters"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `string` | 1–8 символів, не лише пробіли, без CR/LF/TAB. Новий префікс застосовується до наступного введення в чат. |

Немає параметрів. → getter.

<a name="uo-commandprefix-returns"></a>
### Повернене значення

`string` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `","`.

<a name="uo-commandprefix-ownership"></a>
### Область дії

Це спільне налаштування host для поточного персонажа/сесії. Воно є явним винятком із локальних налаштувань виконання; setter скрипта та команда чату змінюють ту саму перевірену конфігурацію host.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="uo-commandprefix-behavior"></a>
### Реальна поведінка

Префікс вибирає існуючий розбір команд чату. Зміна не надсилає текст на ігровий сервер і не перетворює звичайний текст на C#-код.

`Profile.CommandPrefix → YokoInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-commandprefix-examples"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="uo-commandprefix-chat"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="uo-commandprefix-related"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)
