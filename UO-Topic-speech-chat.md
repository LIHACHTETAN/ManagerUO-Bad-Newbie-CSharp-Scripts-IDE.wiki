[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Розмова та чат

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Повідомлення персонажа в грі, жести, канали чату й фільтри. Для локального повідомлення, яке бачить лише користувач клієнта, відкрийте розділ «Інтерфейс клієнта».

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Повідомлення персонажа | [UO.Say](UO-Topic-speech-chat#uo-say) |
| Повідомлення Unicode | [UO.SayU](UO-Topic-speech-chat#uo-sayu) |
| Мовлення персонажа | [UO.UOSay](UO-Topic-speech-chat#uo-uosay) |
| Жести | [UO.EmoteAction](UO-Topic-speech-chat#uo-emoteaction) · [UO.Bow](UO-Topic-speech-chat#uo-bow) · [UO.Salute](UO-Topic-speech-chat#uo-salute) |
| Фільтри мовлення | [UO.FilterSpeech](UO-Topic-speech-chat#uo-filterspeech) |
| Загальний чат | [UO.GlobalChatSendMsg](UO-Topic-speech-chat#uo-globalchatsendmsg) · [UO.GlobalChatActiveChannel](UO-Topic-speech-chat#uo-globalchatactivechannel) |
| Канали | [UO.GlobalChatChannelsList](UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](UO-Topic-speech-chat#uo-globalchatleavechannel) |
| Ігнорування користувачів | [UO.AddChatUserIgnore](UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](UO-Topic-speech-chat#uo-clearchatuserignore) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Мовлення персонажа

[UO.Say](UO-Topic-speech-chat#uo-say) · [UO.SayU](UO-Topic-speech-chat#uo-sayu) · [UO.UOSay](UO-Topic-speech-chat#uo-uosay) · [UO.UOSayColor](UO-Topic-speech-chat#uo-uosaycolor) · [UO.Msg](UO-Topic-speech-chat#uo-msg) · [UO.UOAMessage](UO-Topic-speech-chat#uo-uoamessage) · [UO.FixTalk](UO-Topic-speech-chat#uo-fixtalk)

### Емоції

[UO.Bow](UO-Topic-speech-chat#uo-bow) · [UO.Salute](UO-Topic-speech-chat#uo-salute) · [UO.EmoteAction](UO-Topic-speech-chat#uo-emoteaction)

### Фільтри та канали

[UO.FilterSpeech](UO-Topic-speech-chat#uo-filterspeech) · [UO.AddChatUserIgnore](UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](UO-Topic-speech-chat#uo-clearchatuserignore) · [UO.GlobalChatActiveChannel](UO-Topic-speech-chat#uo-globalchatactivechannel) · [UO.GlobalChatChannelsList](UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](UO-Topic-speech-chat#uo-globalchatleavechannel) · [UO.GlobalChatSendMsg](UO-Topic-speech-chat#uo-globalchatsendmsg)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.Say

[Параметри, результат та всі сценарії](UO-Topic-speech-chat#uo-say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Параметри, результат та всі сценарії](UO-Topic-speech-chat#uo-globalchatsendmsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```

## Повний опис команд

---

<a name="uo-addchatuserignore"></a>
## UO.AddChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-addchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-addchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-addchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-addchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-addchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-addchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-addchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-addchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-addchatuserignore)

<a name="uo-addchatuserignore-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddChatUserIgnore(object? userName);
```

Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому клієнті і не надсилає запит на сервер.

<a name="uo-addchatuserignore-параметри"></a>
### Параметри

- `userName` - ім'я відправника журналу. Порожнє або пробілів, що складається, значення ігнорується; пробіли по краях віддаляються.

<a name="uo-addchatuserignore-повернене-значення"></a>
### Повернене значення

`void`. Команда не повертає ознаку успішного додавання.

<a name="uo-addchatuserignore-поведінка"></a>
### Поведінка

- Порівняння імені відправника виконується без урахування регістру. Повідомлення від імені, що збіглося, приховуються локальним фільтром журналу; це не блокування гравця на сервері. `UO.ClearChatUserIgnore()` очищає весь локальний список імен. Очищення фільтра не відновлює записи, які вже виключені з відображення.

<a name="uo-addchatuserignore-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-addchatuserignore-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-1-приховувати-нові-записи-журналу-від-імені-в-поточному-клієнті---прямий-скрипт"></a>
#### 1. Приховувати нові записи журналу від імені в поточному клієнті. - Прямий скрипт

**Параметри та порядок виконання:**

- Приховувати нові записи журналу від імені в поточному клієнті.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-2-надіслати-імя-через-рядкову-змінну---функція-сценарію"></a>
#### 2. Надіслати ім'я через рядкову змінну. - Функція сценарію

**Параметри та порядок виконання:**

- Надіслати ім'я через рядкову змінну.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

<a name="uo-addchatuserignore-3-додати-два-імені-у-локальний-фільтр-дзвінок-не-блокує-їх-на-сервері---клас-сценарію"></a>
#### 3. Додати два імені у локальний фільтр; дзвінок не блокує їх на сервері. - Клас сценарію

**Параметри та порядок виконання:**

- Додати два імені у локальний фільтр; дзвінок не блокує їх на сервері.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addchatuserignore-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
#### `UO.AddChatUserIgnore(userName)` — `UO.AddChatUserIgnore(Any)`

**Параметри:** `userName` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-09563d39850bb9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bow"></a>
## UO.Bow

[Українська](UO-Topic-speech-chat#uo-bow) · [Русский](RU-UO-Topic-speech-chat#uo-bow) · [English](EN-UO-Topic-speech-chat#uo-bow) · [Deutsch](DE-UO-Topic-speech-chat#uo-bow) · [Français](FR-UO-Topic-speech-chat#uo-bow) · [Italiano](IT-UO-Topic-speech-chat#uo-bow) · [Español](ES-UO-Topic-speech-chat#uo-bow) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-bow) · [日本語](JA-UO-Topic-speech-chat#uo-bow) · [한국어](KO-UO-Topic-speech-chat#uo-bow)

<a name="uo-bow-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Bow();
```

Відправляє дію персонажа bow через GameActions.EmoteAction.

<a name="uo-bow-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-bow-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-bow-поведінка"></a>
### Поведінка

- Це анімація/дія персонажа. Команда не повертає підтвердження сервера і не чекає на закінчення анімації.

<a name="uo-bow-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-bow-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="uo-bow-1-уклін---прямий-скрипт"></a>
#### 1. Уклін - прямий скрипт

**Параметри та порядок виконання:**

- Надіслати один уклін.

```csharp
UO.Bow();
```

<a name="uo-bow-2-лук-при-підключенні---функція-скрипта"></a>
#### 2. Лук при підключенні - функція скрипта

**Параметри та порядок виконання:**

- Перевірка з'єднання передує надсилання дії.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bow-3-процедура-привітання--клас-сценарію"></a>
#### 3. Процедура привітання – клас сценарію

**Параметри та порядок виконання:**

- Повністю оголошена процедура відправляє ту ж дію.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bow-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearchatuserignore"></a>
## UO.ClearChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-clearchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-clearchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-clearchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-clearchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-clearchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-clearchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-clearchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-clearchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-clearchatuserignore)

<a name="uo-clearchatuserignore-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ClearChatUserIgnore();
```

Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.

<a name="uo-clearchatuserignore-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-clearchatuserignore-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-clearchatuserignore-поведінка"></a>
### Поведінка

- Видалення фільтрів не видаляє записи історії та не скасовує текстові фільтри AddJournalIgnore.

<a name="uo-clearchatuserignore-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-clearchatuserignore-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-1-очистити-стан---прямий-скрипт"></a>
#### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Видаляє всі реєстронезалежні фільтри імен відправників JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-2-очистити-після-налаштування--функція-сценарію"></a>
#### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Знову дозволити відображення повідомлень від імені Vendor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="uo-clearchatuserignore-3-повторне-очищення--клас-сценарію"></a>
#### 3. Повторне очищення – клас сценарію

**Параметри та порядок виконання:**

- Очищення порожнього набору є прийнятним і не створює нового параметра.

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearchatuserignore-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-emoteaction"></a>
## UO.EmoteAction

[Українська](UO-Topic-speech-chat#uo-emoteaction) · [Русский](RU-UO-Topic-speech-chat#uo-emoteaction) · [English](EN-UO-Topic-speech-chat#uo-emoteaction) · [Deutsch](DE-UO-Topic-speech-chat#uo-emoteaction) · [Français](FR-UO-Topic-speech-chat#uo-emoteaction) · [Italiano](IT-UO-Topic-speech-chat#uo-emoteaction) · [Español](ES-UO-Topic-speech-chat#uo-emoteaction) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-emoteaction) · [日本語](JA-UO-Topic-speech-chat#uo-emoteaction) · [한국어](KO-UO-Topic-speech-chat#uo-emoteaction)

<a name="uo-emoteaction-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.EmoteAction(object? action);
```

Відправляє рядкове ім'я дії/анімації персонажа в GameActions.EmoteAction.

<a name="uo-emoteaction-параметри"></a>
### Параметри

- `action` - Ім'я дії, наприклад bow або salute; перетворюється на string. Розпізнавання дії виконує GameActions.

<a name="uo-emoteaction-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-emoteaction-поведінка"></a>
### Поведінка

- Це дія персонажа, не друкування фрази в журнал. Команда не повертає підтвердження сервера і не чекає на анімацію.

<a name="uo-emoteaction-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-emoteaction-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-1-уклін---прямий-скрипт"></a>
#### 1. Уклін - прямий скрипт

**Параметри та порядок виконання:**

- Передається ім'я дії bow.

```csharp
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-2-ласкаво-просимо--функція-скрипта"></a>
#### 2. Ласкаво просимо — функція скрипта

**Параметри та порядок виконання:**

- Передається ім'я дії salute.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="uo-emoteaction-3-імя-зі-змінної--клас-сценарію"></a>
#### 3. Ім'я зі змінної – клас сценарію

**Параметри та порядок виконання:**

- Рядок action передається без призначення об'єктної мети.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-emoteaction-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**Параметри:** `action` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-filterspeech"></a>
## UO.FilterSpeech

[Українська](UO-Topic-speech-chat#uo-filterspeech) · [Русский](RU-UO-Topic-speech-chat#uo-filterspeech) · [English](EN-UO-Topic-speech-chat#uo-filterspeech) · [Deutsch](DE-UO-Topic-speech-chat#uo-filterspeech) · [Français](FR-UO-Topic-speech-chat#uo-filterspeech) · [Italiano](IT-UO-Topic-speech-chat#uo-filterspeech) · [Español](ES-UO-Topic-speech-chat#uo-filterspeech) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-filterspeech) · [日本語](JA-UO-Topic-speech-chat#uo-filterspeech) · [한국어](KO-UO-Topic-speech-chat#uo-filterspeech)

<a name="uo-filterspeech-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

Вмикає або вимикає клієнтський мовний фільтр.

<a name="uo-filterspeech-параметри"></a>
### Параметри

- `enabled` — Необов'язкове значення: без аргументу фільтр вмикається; 0 вимикає, ненульове int включає.

<a name="uo-filterspeech-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-filterspeech-поведінка"></a>
### Поведінка

- Записує нормалізований прапор у runtime state та передає його менеджеру. Фільтр впливає обробку клієнтом; серверні події та інші налаштування журналу залишаються окремими.

<a name="uo-filterspeech-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-filterspeech-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="uo-filterspeech-1-включити-без-аргументу--прямий-скрипт"></a>
#### 1. Включити без аргументу – прямий скрипт

**Параметри та порядок виконання:**

- Нульова кількість аргументів означає включення, а чи не читання.

```csharp
UO.FilterSpeech();
```

<a name="uo-filterspeech-2-вимкнути--функція-сценарію"></a>
#### 2. Вимкнути – функція сценарію

**Параметри та порядок виконання:**

- Явний 0 вимикає клієнтський фільтр.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="uo-filterspeech-3-увімкнути-і-потім-вимкнути-клас-сценарію"></a>
#### 3. Увімкнути і потім вимкнути клас сценарію

**Параметри та порядок виконання:**

- Фільтр вмикається і явно повертається у вимкнений стан.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-filterspeech-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-filterspeech-uofilterspeech--uofilterspeech"></a>
#### `UO.FilterSpeech()` — `UO.FilterSpeech()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a name="uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
#### `UO.FilterSpeech(enabled)` — `UO.FilterSpeech(Any)`

**Параметри:** `enabled` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fixtalk"></a>
## UO.FixTalk

[Українська](UO-Topic-speech-chat#uo-fixtalk) · [Русский](RU-UO-Topic-speech-chat#uo-fixtalk) · [English](EN-UO-Topic-speech-chat#uo-fixtalk) · [Deutsch](DE-UO-Topic-speech-chat#uo-fixtalk) · [Français](FR-UO-Topic-speech-chat#uo-fixtalk) · [Italiano](IT-UO-Topic-speech-chat#uo-fixtalk) · [Español](ES-UO-Topic-speech-chat#uo-fixtalk) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-fixtalk) · [日本語](JA-UO-Topic-speech-chat#uo-fixtalk) · [한국어](KO-UO-Topic-speech-chat#uo-fixtalk)

<a name="uo-fixtalk-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.FixTalk();
```

Друкує повідомлення, що застарілий патч нативного клієнта FixTalk не потрібний ClassicUO.

<a name="uo-fixtalk-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-fixtalk-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-fixtalk-поведінка"></a>
### Поведінка

- Гілка ExecuteLegacyManualAlias тільки викликає SystemMessage. Вона не виправляє рух, мовлення, контейнери чи мережевий протокол.

<a name="uo-fixtalk-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-fixtalk-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.FixTalk");
UO.FixTalk();
```

<a name="uo-fixtalk-1-сповіщення-про-сумісність--прямий-скрипт"></a>
#### 1. Сповіщення про сумісність — прямий скрипт

**Параметри та порядок виконання:**

- Повідомлення описує відсутність потреби у старому патчі.

```csharp
UO.FixTalk();
```

<a name="uo-fixtalk-2-виклик-у-процедурі--функція-сценарію"></a>
#### 2. Виклик у процедурі – функція сценарію

**Параметри та порядок виконання:**

- Процедура сумісності не змінює світ ігор.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixTalk();
}
```

<a name="uo-fixtalk-3-продовження-скрипту--клас-сценарію"></a>
#### 3. Продовження скрипту – клас сценарію

**Параметри та порядок виконання:**

- Після діагностичного повідомлення виконання продовжується.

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
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fixtalk-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-fixtalk-uofixtalk--uofixtalk"></a>
#### `UO.FixTalk()` — `UO.FixTalk()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0801ea8753b9905a).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatactivechannel"></a>
## UO.GlobalChatActiveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatactivechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatactivechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatactivechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatactivechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatactivechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatactivechannel)

<a name="uo-globalchatactivechannel-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Читає ChatManager.CurrentChannelName.

<a name="uo-globalchatactivechannel-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-globalchatactivechannel-повернене-значення"></a>
### Повернене значення

string - CurrentChannelName або порожній рядок, якщо канал не обраний.

<a name="uo-globalchatactivechannel-поведінка"></a>
### Поведінка

- Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-globalchatactivechannel-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-globalchatactivechannel-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GlobalChatActiveChannel();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatactivechannel-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає ChatManager.CurrentChannelName.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

<a name="uo-globalchatactivechannel-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Читає ChatManager.CurrentChannelName. Порожній рядок - відсутність імені, не код помилки; вхід у канал сам не виконується.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatactivechannel-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatactivechannel-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-globalchatactivechannel-uoglobalchatactivechannel--uoglobalchatactivechannel"></a>
#### `UO.GlobalChatActiveChannel()` — `UO.GlobalChatActiveChannel()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f699f03db152709c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatchannelslist"></a>
## UO.GlobalChatChannelsList

[Українська](UO-Topic-speech-chat#uo-globalchatchannelslist) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatchannelslist) · [English](EN-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Français](FR-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Español](ES-UO-Topic-speech-chat#uo-globalchatchannelslist) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatchannelslist) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatchannelslist) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatchannelslist)

<a name="uo-globalchatchannelslist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).

<a name="uo-globalchatchannelslist-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-globalchatchannelslist-повернене-значення"></a>
### Повернене значення

Array рядків імен каналів, відсортований на ім'я. Порожня локальна таблиця дає порожній масив.

<a name="uo-globalchatchannelslist-поведінка"></a>
### Поведінка

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-globalchatchannelslist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-globalchatchannelslist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.GlobalChatChannelsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatchannelslist-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name).

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

<a name="uo-globalchatchannelslist-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge повертає ChatManager.Channels.Keys.OrderBy(name => name). Список відомий клієнту та може бути неповним до серверного оновлення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatchannelslist-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatchannelslist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-globalchatchannelslist-uoglobalchatchannelslist--uoglobalchatchannelslist"></a>
#### `UO.GlobalChatChannelsList()` — `UO.GlobalChatChannelsList()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-ab8887dbb9e34da5).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](Runtime-Helpers-1#helper-118ee599099eb245): `bridge.GlobalChatChannels()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatjoinchannel"></a>
## UO.GlobalChatJoinChannel

[Українська](UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatjoinchannel)

<a name="uo-globalchatjoinchannel-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GlobalChatJoinChannel(object? chName);
```

Запитує вхід до каналу глобального чату.

<a name="uo-globalchatjoinchannel-параметри"></a>
### Параметри

- `chName` — Текст через ToString; зберігається як переданий.

<a name="uo-globalchatjoinchannel-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-globalchatjoinchannel-поведінка"></a>
### Поведінка

- Відправляє Send_ChatJoinCommand із переданим ім'ям каналу. Наявність каналу та роздільна здатність входу визначає сервер. Ім'я локального активного каналу читається окремо.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-globalchatjoinchannel-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-globalchatjoinchannel-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GlobalChatJoinChannel");
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує вхід до каналу глобального чату.

```csharp
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Відправляє Send_ChatJoinCommand із переданим ім'ям каналу. Наявність каналу та роздільна здатність входу визначає сервер. Ім'я локального активного каналу читається окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatjoinchannel-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatjoinchannel-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-globalchatjoinchannel-uoglobalchatjoinchannelchname--uoglobalchatjoinchannelany"></a>
#### `UO.GlobalChatJoinChannel(chName)` — `UO.GlobalChatJoinChannel(Any)`

**Параметри:** `chName` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-22e59a9eced3b948).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatleavechannel"></a>
## UO.GlobalChatLeaveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatleavechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatleavechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatleavechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatleavechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatleavechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatleavechannel)

<a name="uo-globalchatleavechannel-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GlobalChatLeaveChannel();
```

Запитує вихід із каналу глобального чату.

<a name="uo-globalchatleavechannel-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-globalchatleavechannel-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-globalchatleavechannel-поведінка"></a>
### Поведінка

- GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-globalchatleavechannel-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-globalchatleavechannel-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GlobalChatLeaveChannel");
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує вихід із каналу глобального чату.

```csharp
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- GlobalChatLeave відправляє Send_ChatLeaveChannelCommand. Локальна назва каналу зміниться після обробки даних чату.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

<a name="uo-globalchatleavechannel-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatleavechannel-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-globalchatleavechannel-uoglobalchatleavechannel--uoglobalchatleavechannel"></a>
#### `UO.GlobalChatLeaveChannel()` — `UO.GlobalChatLeaveChannel()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f22f86662f5910e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[Українська](UO-Topic-speech-chat#uo-globalchatsendmsg) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatsendmsg) · [English](EN-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Français](FR-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Español](ES-UO-Topic-speech-chat#uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatsendmsg) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatsendmsg) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatsendmsg)

<a name="uo-globalchatsendmsg-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.GlobalChatSendMsg(object? msgText);
```

Надсилає повідомлення до глобального чату.

<a name="uo-globalchatsendmsg-параметри"></a>
### Параметри

- `msgText` — Текст через ToString; зберігається як переданий.

<a name="uo-globalchatsendmsg-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-globalchatsendmsg-поведінка"></a>
### Поведінка

- Надсилає Send_ChatMessageCommand з переданим текстом. Канал використовує стан чату клієнта/сервера; команда не вибирає канал сама.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-globalchatsendmsg-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-globalchatsendmsg-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Надсилає повідомлення до глобального чату.

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Надсилає Send_ChatMessageCommand з переданим текстом. Канал використовує стан чату клієнта/сервера; команда не вибирає канал сама.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatsendmsg-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatsendmsg-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-globalchatsendmsg-uoglobalchatsendmsgmsgtext--uoglobalchatsendmsgany"></a>
#### `UO.GlobalChatSendMsg(msgText)` — `UO.GlobalChatSendMsg(Any)`

**Параметри:** `msgText` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6a1f49a0b42e2c49).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-msg"></a>
## UO.Msg

[Українська](UO-Topic-speech-chat#uo-msg) · [Русский](RU-UO-Topic-speech-chat#uo-msg) · [English](EN-UO-Topic-speech-chat#uo-msg) · [Deutsch](DE-UO-Topic-speech-chat#uo-msg) · [Français](FR-UO-Topic-speech-chat#uo-msg) · [Italiano](IT-UO-Topic-speech-chat#uo-msg) · [Español](ES-UO-Topic-speech-chat#uo-msg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-msg) · [日本語](JA-UO-Topic-speech-chat#uo-msg) · [한국어](KO-UO-Topic-speech-chat#uo-msg)

<a name="uo-msg-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Msg(object? message);
```

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="uo-msg-параметри"></a>
### Параметри

<a name="uo-msg-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="uo-msg-поведінка"></a>
### Поведінка

- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- `UO.Print` додає новий запис до журналу ігрових повідомлень: спочатку прочитайте або збережіть потрібний рядок/результат пошуку, а потім запишіть діагностичне повідомлення. У швидкому циклі записуйте повідомлення за змін, а не на кожній ітерації.
- Без кольору використовується hue 0x03B2. UO.Print(text, color) приймає текст першим; UO.ColorPrint(color, text) - колір першим.
- Незважаючи на Server в імені або подібність до мережного повідомлення, команда тільки друкує локальний текст. Щоб говорити у світ, використовуйте UO.Say.
- [UO.Print](UO-Topic-client-ui#uo-print) · [UO.CharPrint](UO-Topic-client-ui#uo-charprint) · [UO.Say](UO-Topic-speech-chat#uo-say) · [UO.ConColor](UO-Topic-client-ui#uo-concolor)

<a name="uo-msg-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-msg-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком і не повертає значення (`void`). Текст повідомлення наведено безпосередньо у виклику.

```csharp
UO.Msg("Hello from C#");
```

<a name="uo-msg-1-короткий-звіт---прямий-скрипт"></a>
#### 1. Короткий звіт - прямий скрипт

**Параметри та порядок виконання:**

- processed = 12 - демонстраційне число вже оброблених предметів. Convert.ToString перетворює його на рядок. Цей приклад лише повідомляє число, що сам предмети не переносить.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-msg-2-попередження-про-перевантаження--функція-сценарію"></a>
#### 2. Попередження про перевантаження – функція сценарію

**Параметри та порядок виконання:**

- Читаються вага та максимум персонажа. Нульовий/невідомий максимум не вважається перевантаженням. При weight >= maximum друкується один рядок та Main завершується; предмети не викидаються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-msg-3-повідомляти-лише-про-зміну-ваги--клас-сценарію"></a>
#### 3. Повідомляти лише про зміну ваги – клас сценарію

**Параметри та порядок виконання:**

- Main запам'ятовує вагу, чекає 1000 мілісекунд і викликає повністю оголошений ReportWeight. Помічник друкує лише якщо вага змінилася і повертає нову вагу для наступної перевірки. Він не створює нескінченний цикл.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-msg-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**Параметри:** `message` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-salute"></a>
## UO.Salute

[Українська](UO-Topic-speech-chat#uo-salute) · [Русский](RU-UO-Topic-speech-chat#uo-salute) · [English](EN-UO-Topic-speech-chat#uo-salute) · [Deutsch](DE-UO-Topic-speech-chat#uo-salute) · [Français](FR-UO-Topic-speech-chat#uo-salute) · [Italiano](IT-UO-Topic-speech-chat#uo-salute) · [Español](ES-UO-Topic-speech-chat#uo-salute) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-salute) · [日本語](JA-UO-Topic-speech-chat#uo-salute) · [한국어](KO-UO-Topic-speech-chat#uo-salute)

<a name="uo-salute-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Salute();
```

Запитує анімацію привітання.

<a name="uo-salute-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-salute-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-salute-поведінка"></a>
### Поведінка

- Salute викликає GameActions.EmoteAction("salute") через Invoke. Це дія персонажа, не текст UO.Say.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-salute-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-salute-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Salute");
UO.Salute();
```

<a name="uo-salute-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує анімацію привітання.

```csharp
UO.Salute();
```

<a name="uo-salute-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Salute викликає GameActions.EmoteAction("salute") через Invoke. Це дія персонажа, не текст UO.Say.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Salute();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-salute-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.Salute();
        UO.Wait(1000);
        UO.Print("Salute requested");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-salute-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-salute-uosalute--uosalute"></a>
#### `UO.Salute()` — `UO.Salute()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b3399a6a704b1b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`](Runtime-Helpers-8#helper-8bbd2de8d27cc8d9): `bridge.Salute()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "salute": bridge.Salute(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-say"></a>
## UO.Say

[Українська](UO-Topic-speech-chat#uo-say) · [Русский](RU-UO-Topic-speech-chat#uo-say) · [English](EN-UO-Topic-speech-chat#uo-say) · [Deutsch](DE-UO-Topic-speech-chat#uo-say) · [Français](FR-UO-Topic-speech-chat#uo-say) · [Italiano](IT-UO-Topic-speech-chat#uo-say) · [Español](ES-UO-Topic-speech-chat#uo-say) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-say) · [日本語](JA-UO-Topic-speech-chat#uo-say) · [한국어](KO-UO-Topic-speech-chat#uo-say)

<a name="uo-say-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Say(object? message);
```

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.

<a name="uo-say-параметри"></a>
### Параметри

<a name="uo-say-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="uo-say-поведінка"></a>
### Поведінка

- Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для старішої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.
- [UO.Print](UO-Topic-client-ui#uo-print) · [UO.CharPrint](UO-Topic-client-ui#uo-charprint) · [UO.Say](UO-Topic-speech-chat#uo-say) · [UO.ConColor](UO-Topic-client-ui#uo-concolor)

<a name="uo-say-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-say-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Say");
UO.Say("bank");
```

<a name="uo-say-1-звернутися-до-банкіра---прямий-скрипт"></a>
#### 1. Звернутися до банкіра - прямий скрипт

**Параметри та порядок виконання:**

- Connected перевіряється до відправлення. bank - один рядок промови, а не ім'я API. Для відкриття банку зазвичай потрібен підходящий NPC поблизу; Якщо сервер використовує іншу фразу, замініть її.

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-2-команда-обраному-на-імя-вихованця---функція-сценарію"></a>
#### 2. Команда обраному на ім'я вихованця - функція сценарію

**Параметри та порядок виконання:**

- petName - ім'я вашого вихованця, тут Shadow. З нього складається один рядок Shadow follow me. Це наказ вихованцю слідувати за вами, а не UO.Follow, яка рухає вашого персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.Say(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-3-попросити-банк-лише-за-перевантаження--клас-сценарію"></a>
#### 3. Попросити банк лише за перевантаження — клас сценарію

**Параметри та порядок виконання:**

- RequestBankIfHeavy перевіряє підключення та достовірний позитивний максимум ваги. Тільки при перевантаженні відправляє bank та повертає 1 як ознаку відправленого запиту. 0 — запит не надіслано. Цей результат належить помічнику, а чи не команді промови.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.Say("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-say-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-say-uosaymessage--uosaystring"></a>
#### `UO.Say(message)` — `UO.Say(String)`

**Параметри:** `message` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](Runtime-Helpers-7#helper-768e8e197d391cd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](Runtime-Helpers-8#helper-8bd8b705484ddc52): `bridge.Say(message)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sayu"></a>
## UO.SayU

[Українська](UO-Topic-speech-chat#uo-sayu) · [Русский](RU-UO-Topic-speech-chat#uo-sayu) · [English](EN-UO-Topic-speech-chat#uo-sayu) · [Deutsch](DE-UO-Topic-speech-chat#uo-sayu) · [Français](FR-UO-Topic-speech-chat#uo-sayu) · [Italiano](IT-UO-Topic-speech-chat#uo-sayu) · [Español](ES-UO-Topic-speech-chat#uo-sayu) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-sayu) · [日本語](JA-UO-Topic-speech-chat#uo-sayu) · [한국어](KO-UO-Topic-speech-chat#uo-sayu)

<a name="uo-sayu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SayU(object? text);
```

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.

<a name="uo-sayu-параметри"></a>
### Параметри

<a name="uo-sayu-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="uo-sayu-поведінка"></a>
### Поведінка

- Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для старішої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.
- [UO.Print](UO-Topic-client-ui#uo-print) · [UO.CharPrint](UO-Topic-client-ui#uo-charprint) · [UO.Say](UO-Topic-speech-chat#uo-say) · [UO.ConColor](UO-Topic-client-ui#uo-concolor)

<a name="uo-sayu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-sayu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SayU");
UO.SayU("bank");
```

<a name="uo-sayu-1-звернутися-до-банкіра---прямий-скрипт"></a>
#### 1. Звернутися до банкіра - прямий скрипт

**Параметри та порядок виконання:**

- Connected перевіряється до відправлення. bank - один рядок промови, а не ім'я API. Для відкриття банку зазвичай потрібен підходящий NPC поблизу; Якщо сервер використовує іншу фразу, замініть її.

```csharp
if (Truth(UO.Connected()))
{
    UO.SayU("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-2-команда-обраному-на-імя-вихованця---функція-сценарію"></a>
#### 2. Команда обраному на ім'я вихованця - функція сценарію

**Параметри та порядок виконання:**

- petName - ім'я вашого вихованця, тут Shadow. З нього складається один рядок Shadow follow me. Це наказ вихованцю слідувати за вами, а не UO.Follow, яка рухає вашого персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.SayU(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-3-попросити-банк-лише-за-перевантаження--клас-сценарію"></a>
#### 3. Попросити банк лише за перевантаження — клас сценарію

**Параметри та порядок виконання:**

- RequestBankIfHeavy перевіряє підключення та достовірний позитивний максимум ваги. Тільки при перевантаженні відправляє bank та повертає 1 як ознаку відправленого запиту. 0 — запит не надіслано. Цей результат належить помічнику, а чи не команді промови.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.SayU("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sayu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-sayu-uosayutext--uosayuany"></a>
#### `UO.SayU(text)` — `UO.SayU(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-4#helper-42b888ecdbe82df7).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uoamessage"></a>
## UO.UOAMessage

[Українська](UO-Topic-speech-chat#uo-uoamessage) · [Русский](RU-UO-Topic-speech-chat#uo-uoamessage) · [English](EN-UO-Topic-speech-chat#uo-uoamessage) · [Deutsch](DE-UO-Topic-speech-chat#uo-uoamessage) · [Français](FR-UO-Topic-speech-chat#uo-uoamessage) · [Italiano](IT-UO-Topic-speech-chat#uo-uoamessage) · [Español](ES-UO-Topic-speech-chat#uo-uoamessage) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uoamessage) · [日本語](JA-UO-Topic-speech-chat#uo-uoamessage) · [한국어](KO-UO-Topic-speech-chat#uo-uoamessage)

<a name="uo-uoamessage-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UOAMessage(object? text);
```

Друкує локальне повідомлення ClassicUO з ​​hue, встановленим UO.FontColor. Підходить для повідомлень скрипту про запаси, стан маршруту або завершення етапу.

<a name="uo-uoamessage-параметри"></a>
### Параметри

<a name="uo-uoamessage-повернене-значення"></a>
### Повернене значення

void: не повертає текст, індекс журналу або true/false. Виклик здійснює локальний висновок; підтвердження відображення, що повертається, немає.

<a name="uo-uoamessage-поведінка"></a>
### Поведінка

- Використовує state.FontColor поточного runtime, спочатку 0x03B2. Запис проходить через нижню область повідомлень та журнал клієнта, а також виведення IDE.
- Не надсилає промову на сервер, не викликає спливаюче вікно, не надсилає повідомлення іншому гравцю. Звичайний UO.Print має власний колір.
- Для кольору одного повідомлення без зміни state.FontColor можна використовувати UO.Print(text,color).

<a name="uo-uoamessage-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-uoamessage-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком і не повертає значення (`void`). Текст повідомлення наведено безпосередньо у виклику.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="uo-uoamessage-1-виділити-попередження-про-запаси--прямий-скрипт"></a>
#### 1. Виділити попередження про запаси – прямий скрипт

**Параметри та порядок виконання:**

- 0x0021 - індекс hue; підсумковий відтінок залежить від файлів hues клієнта. Повідомлення видно локально; його не вимовляє персонаж.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uoamessage-2-загальна-процедура-кольорового-повідомлення--функція-сценарію"></a>
#### 2. Загальна процедура кольорового повідомлення – функція сценарію

**Параметри та порядок виконання:**

- Повна Notice приймає текст та hue. Останній встановлений hue залишається для наступного UOAMessage цього runtime. Вбудованого FontColor() для читання тут немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-uoamessage-3-повернутися-до-відомого-базового-кольору--клас-сценарію"></a>
#### 3. Повернутися до відомого базового кольору – клас сценарію

**Параметри та порядок виконання:**

- 0x03B2 - початкове значення FontColor нового runtime. Finally повертає саме обрану базу при звичайному завершенні/оброблюваної помилки; воно не відновлює невідоме колишнє значення.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uoamessage-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uosay"></a>
## UO.UOSay

[Українська](UO-Topic-speech-chat#uo-uosay) · [Русский](RU-UO-Topic-speech-chat#uo-uosay) · [English](EN-UO-Topic-speech-chat#uo-uosay) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosay) · [Français](FR-UO-Topic-speech-chat#uo-uosay) · [Italiano](IT-UO-Topic-speech-chat#uo-uosay) · [Español](ES-UO-Topic-speech-chat#uo-uosay) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosay) · [日本語](JA-UO-Topic-speech-chat#uo-uosay) · [한국어](KO-UO-Topic-speech-chat#uo-uosay)

<a name="uo-uosay-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UOSay(object? text);
```

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.

<a name="uo-uosay-параметри"></a>
### Параметри

<a name="uo-uosay-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="uo-uosay-поведінка"></a>
### Поведінка

- Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для старішої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.
- [UO.Print](UO-Topic-client-ui#uo-print) · [UO.CharPrint](UO-Topic-client-ui#uo-charprint) · [UO.Say](UO-Topic-speech-chat#uo-say) · [UO.ConColor](UO-Topic-client-ui#uo-concolor)

<a name="uo-uosay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-uosay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="uo-uosay-1-звернутися-до-банкіра---прямий-скрипт"></a>
#### 1. Звернутися до банкіра - прямий скрипт

**Параметри та порядок виконання:**

- Connected перевіряється до відправлення. bank - один рядок промови, а не ім'я API. Для відкриття банку зазвичай потрібен підходящий NPC поблизу; Якщо сервер використовує іншу фразу, замініть її.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-2-команда-обраному-на-імя-вихованця---функція-сценарію"></a>
#### 2. Команда обраному на ім'я вихованця - функція сценарію

**Параметри та порядок виконання:**

- petName - ім'я вашого вихованця, тут Shadow. З нього складається один рядок Shadow follow me. Це наказ вихованцю слідувати за вами, а не UO.Follow, яка рухає вашого персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-3-попросити-банк-лише-за-перевантаження--клас-сценарію"></a>
#### 3. Попросити банк лише за перевантаження — клас сценарію

**Параметри та порядок виконання:**

- RequestBankIfHeavy перевіряє підключення та достовірний позитивний максимум ваги. Тільки при перевантаженні відправляє bank та повертає 1 як ознаку відправленого запиту. 0 — запит не надіслано. Цей результат належить помічнику, а чи не команді промови.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uosay-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-uosay-uouosaytext--uouosayany"></a>
#### `UO.UOSay(text)` — `UO.UOSay(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-582011eed19aca09).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uosaycolor"></a>
## UO.UOSayColor

[Українська](UO-Topic-speech-chat#uo-uosaycolor) · [Русский](RU-UO-Topic-speech-chat#uo-uosaycolor) · [English](EN-UO-Topic-speech-chat#uo-uosaycolor) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosaycolor) · [Français](FR-UO-Topic-speech-chat#uo-uosaycolor) · [Italiano](IT-UO-Topic-speech-chat#uo-uosaycolor) · [Español](ES-UO-Topic-speech-chat#uo-uosaycolor) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosaycolor) · [日本語](JA-UO-Topic-speech-chat#uo-uosaycolor) · [한국어](KO-UO-Topic-speech-chat#uo-uosaycolor)

<a name="uo-uosaycolor-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UOSayColor(object? text, object? color);
```

Відправляє звичайну промову персонажа серверу: наприклад, звернення до банкіра або команду вихованцю.

<a name="uo-uosaycolor-параметри"></a>
### Параметри

- `color` — UO hue, не RGB. Число або hex-рядок; міст використовує молодші 16 біт. Чи не плутайте з graphic/type. 0x0044 у прикладі - вибраний hue. Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для більш старої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.

<a name="uo-uosaycolor-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="uo-uosaycolor-поведінка"></a>
### Поведінка

- Для версії протоколу 2.0.0 та новіше клієнт відправляє Unicode speech; для старішої - ASCII speech. Назва SayU не змушує старий протокол до Unicode. Без явного кольору береться SpeechHue профілю; 0xFFFF у UO.UOSayColor також вибирає цей колір. Текст на сервер надсилається, але скрипт не виконує його як код.
- [UO.Print](UO-Topic-client-ui#uo-print) · [UO.CharPrint](UO-Topic-client-ui#uo-charprint) · [UO.Say](UO-Topic-speech-chat#uo-say) · [UO.ConColor](UO-Topic-client-ui#uo-concolor)

<a name="uo-uosaycolor-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-uosaycolor-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="uo-uosaycolor-1-звернутися-до-банкіра---прямий-скрипт"></a>
#### 1. Звернутися до банкіра - прямий скрипт

**Параметри та порядок виконання:**

- Connected перевіряється до відправлення. bank - один рядок промови, а не ім'я API. Для відкриття банку зазвичай потрібен підходящий NPC поблизу; Якщо сервер використовує іншу фразу, замініть її.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-2-команда-обраному-на-імя-вихованця---функція-сценарію"></a>
#### 2. Команда обраному на ім'я вихованця - функція сценарію

**Параметри та порядок виконання:**

- petName - ім'я вашого вихованця, тут Shadow. З нього складається один рядок Shadow follow me. Це наказ вихованцю слідувати за вами, а не UO.Follow, яка рухає вашого персонажа.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-3-попросити-банк-лише-за-перевантаження--клас-сценарію"></a>
#### 3. Попросити банк лише за перевантаження — клас сценарію

**Параметри та порядок виконання:**

- RequestBankIfHeavy перевіряє підключення та достовірний позитивний максимум ваги. Тільки при перевантаженні відправляє bank та повертає 1 як ознаку відправленого запиту. 0 — запит не надіслано. Цей результат належить помічнику, а чи не команді промови.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uosaycolor-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-uosaycolor-uouosaycolortext-color--uouosaycoloranyany"></a>
#### `UO.UOSayColor(text, color)` — `UO.UOSayColor(Any,Any)`

**Параметри:** `text` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b6f1a0b6298c4afc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
