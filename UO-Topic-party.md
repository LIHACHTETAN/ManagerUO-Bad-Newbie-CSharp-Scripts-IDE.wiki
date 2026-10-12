[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Група гравців

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Запрошення до групи, прийняття й відхилення запрошень, список учасників, вихід і повідомлення групі.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Участь у групі | [UO.InParty](UO-Topic-party#uo-inparty) |
| Запрошення | [UO.InviteToParty](UO-Topic-party#uo-invitetoparty) |
| Прийняття запрошення | [UO.PartyAcceptInvite](UO-Topic-party#uo-partyacceptinvite) |
| Відхилення запрошення | [UO.PartyDeclineInvite](UO-Topic-party#uo-partydeclineinvite) |
| Вихід із групи | [UO.PartyLeave](UO-Topic-party#uo-partyleave) |
| Виключення учасника | [UO.RemoveFromParty](UO-Topic-party#uo-removefromparty) |
| Список учасників | [UO.PartyMembersList](UO-Topic-party#uo-partymemberslist) |
| Повідомлення групі | [UO.PartySay](UO-Topic-party#uo-partysay) |
| Приватне повідомлення | [UO.PartyPrivateMessageTo](UO-Topic-party#uo-partyprivatemessageto) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Група гравців

[UO.InParty](UO-Topic-party#uo-inparty) · [UO.InviteToParty](UO-Topic-party#uo-invitetoparty) · [UO.PartyAcceptInvite](UO-Topic-party#uo-partyacceptinvite) · [UO.PartyDeclineInvite](UO-Topic-party#uo-partydeclineinvite) · [UO.PartyLeave](UO-Topic-party#uo-partyleave) · [UO.RemoveFromParty](UO-Topic-party#uo-removefromparty) · [UO.PartyMembersList](UO-Topic-party#uo-partymemberslist) · [UO.PartyCanLootMe](UO-Topic-party#uo-partycanlootme) · [UO.PartySay](UO-Topic-party#uo-partysay) · [UO.PartyPrivateMessageTo](UO-Topic-party#uo-partyprivatemessageto)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.PartyMembersList

[Параметри, результат та всі сценарії](UO-Topic-party#uo-partymemberslist)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Параметри, результат та всі сценарії](UO-Topic-party#uo-partysay)

```csharp
UO.PartySay("Ready");
```

## Повний опис команд

---

<a name="uo-inparty"></a>
## UO.InParty

[Українська](UO-Topic-party#uo-inparty) · [Русский](RU-UO-Topic-party#uo-inparty) · [English](EN-UO-Topic-party#uo-inparty) · [Deutsch](DE-UO-Topic-party#uo-inparty) · [Français](FR-UO-Topic-party#uo-inparty) · [Italiano](IT-UO-Topic-party#uo-inparty) · [Español](ES-UO-Topic-party#uo-inparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-inparty) · [日本語](JA-UO-Topic-party#uo-inparty) · [한국어](KO-UO-Topic-party#uo-inparty)

<a name="uo-inparty-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.InParty();
```

Перевіряє наявність поточної групи за станом клієнта.

<a name="uo-inparty-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-inparty-повернене-значення"></a>
### Повернене значення

int 1 - у Party відомий ненульовий serial лідера. int 0 - лідера немає. Це не число учасників та не індекс власного персонажа у списку.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="uo-inparty-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- У цьому клієнті перевіряється Party.Leader, а не просто кількість непустих рядків списку. При прийнятому запрошенні стан зміниться після оновлення сервера.

<a name="uo-inparty-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-inparty-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.InParty();
UO.Print("InParty: " + Convert.ToString(result));
```

<a name="uo-inparty-1-розгалужити-скрипт-за-наявності-групи---прямий-скрипт"></a>
#### 1. Розгалужити скрипт за наявності групи - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає. Перевіряється група поточного персонажа.
- Команда не створює групу та не приймає запрошення.

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-inparty-2-зберегти-стан-один-раз--функція-сценарію"></a>
#### 2. Зберегти стан один раз – функція сценарію

**Параметри та порядок виконання:**

- inParty - числовий bool, не число учасників.
- Повторне використання змінної не перечитує групу, що змінилася.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

<a name="uo-inparty-3-зачекати-на-оновлення-не-більше-кількох-перевірок--клас-сценарію"></a>
#### 3. Зачекати на оновлення не більше кількох перевірок — клас сценарію

**Параметри та порядок виконання:**

- Не більше 10 пауз по 200 мс; цикл обмежений приблизно двома секундами плюс виконання команд.
- Очікування не надсилає запрошень і не гарантує вступу до групи.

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-inparty-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-inparty-uoinparty--uoinparty"></a>
#### `UO.InParty()` — `UO.InParty()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-39f3a6828881564b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-invitetoparty"></a>
## UO.InviteToParty

[Українська](UO-Topic-party#uo-invitetoparty) · [Русский](RU-UO-Topic-party#uo-invitetoparty) · [English](EN-UO-Topic-party#uo-invitetoparty) · [Deutsch](DE-UO-Topic-party#uo-invitetoparty) · [Français](FR-UO-Topic-party#uo-invitetoparty) · [Italiano](IT-UO-Topic-party#uo-invitetoparty) · [Español](ES-UO-Topic-party#uo-invitetoparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-invitetoparty) · [日本語](JA-UO-Topic-party#uo-invitetoparty) · [한국어](KO-UO-Topic-party#uo-invitetoparty)

<a name="uo-invitetoparty-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.InviteToParty(object? objID);
```

Запрошує запрошення персонажа до групи.

<a name="uo-invitetoparty-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="uo-invitetoparty-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-invitetoparty-поведінка"></a>
### Поведінка

- PartyInvite ставить serial через _manager.QueueTarget, потім викликає RequestPartyInviteByTarget. Спочатку готується черга мети, потім надсилається запит запрошення.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-invitetoparty-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-invitetoparty-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.InviteToParty");
UO.InviteToParty(UO.GetSerial("lasttarget"));
```

<a name="uo-invitetoparty-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запрошує запрошення персонажа до групи.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.InviteToParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-invitetoparty-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyInvite ставить serial через _manager.QueueTarget, потім викликає RequestPartyInviteByTarget. Спочатку готується черга мети, потім надсилається запит запрошення.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.InviteToParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-invitetoparty-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.InviteToParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-invitetoparty-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-invitetoparty-uoinvitetopartyobjid--uoinvitetopartyany"></a>
#### `UO.InviteToParty(objID)` — `UO.InviteToParty(Any)`

**Параметри:** `objID` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-5f7c0c873d001ef9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`](Runtime-Helpers-E#helper-e1e5a090ee2ceb80): `bridge.PartyInvite(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "invitetoparty": bridge.PartyInvite(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partyacceptinvite"></a>
## UO.PartyAcceptInvite

[Українська](UO-Topic-party#uo-partyacceptinvite) · [Русский](RU-UO-Topic-party#uo-partyacceptinvite) · [English](EN-UO-Topic-party#uo-partyacceptinvite) · [Deutsch](DE-UO-Topic-party#uo-partyacceptinvite) · [Français](FR-UO-Topic-party#uo-partyacceptinvite) · [Italiano](IT-UO-Topic-party#uo-partyacceptinvite) · [Español](ES-UO-Topic-party#uo-partyacceptinvite) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyacceptinvite) · [日本語](JA-UO-Topic-party#uo-partyacceptinvite) · [한국어](KO-UO-Topic-party#uo-partyacceptinvite)

<a name="uo-partyacceptinvite-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyAcceptInvite();
```

Приймає збережене запрошення до групи.

<a name="uo-partyacceptinvite-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-partyacceptinvite-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-partyacceptinvite-поведінка"></a>
### Поведінка

- PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter та очищає Inviter. Без запрошення немає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-partyacceptinvite-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-partyacceptinvite-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyAcceptInvite");
UO.PartyAcceptInvite();
```

<a name="uo-partyacceptinvite-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Приймає збережене запрошення до групи.

```csharp
UO.PartyAcceptInvite();
```

<a name="uo-partyacceptinvite-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter та очищає Inviter. Без запрошення немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="uo-partyacceptinvite-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partyacceptinvite-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-partyacceptinvite-uopartyacceptinvite--uopartyacceptinvite"></a>
#### `UO.PartyAcceptInvite()` — `UO.PartyAcceptInvite()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7e84cbf9516be394).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partycanlootme"></a>
## UO.PartyCanLootMe

[Українська](UO-Topic-party#uo-partycanlootme) · [Русский](RU-UO-Topic-party#uo-partycanlootme) · [English](EN-UO-Topic-party#uo-partycanlootme) · [Deutsch](DE-UO-Topic-party#uo-partycanlootme) · [Français](FR-UO-Topic-party#uo-partycanlootme) · [Italiano](IT-UO-Topic-party#uo-partycanlootme) · [Español](ES-UO-Topic-party#uo-partycanlootme) · [繁體中文](ZH-TW-UO-Topic-party#uo-partycanlootme) · [日本語](JA-UO-Topic-party#uo-partycanlootme) · [한국어](KO-UO-Topic-party#uo-partycanlootme)

<a name="uo-partycanlootme-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyCanLootMe(object? value);
```

Змінює дозвіл учасникам групи знімати речі з трупа.

<a name="uo-partycanlootme-параметри"></a>
### Параметри

- `value` — 0 вимикає; будь-яке ненульове ціле включає.

<a name="uo-partycanlootme-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-partycanlootme-поведінка"></a>
### Поведінка

- PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-partycanlootme-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-partycanlootme-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyCanLootMe");
UO.PartyCanLootMe(1);
```

<a name="uo-partycanlootme-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює дозвіл учасникам групи знімати речі з трупа.

```csharp
UO.PartyCanLootMe(1);
```

<a name="uo-partycanlootme-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

<a name="uo-partycanlootme-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partycanlootme-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-partycanlootme-uopartycanlootmevalue--uopartycanlootmeany"></a>
#### `UO.PartyCanLootMe(value)` — `UO.PartyCanLootMe(Any)`

**Параметри:** `value` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8e3b20d44576e177).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`](Runtime-Helpers-1#helper-1f2ec060ab360d7d): `bridge.PartyCanLoot(Arg(0) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partycanlootme": bridge.PartyCanLoot(Arg(0) != 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partydeclineinvite"></a>
## UO.PartyDeclineInvite

[Українська](UO-Topic-party#uo-partydeclineinvite) · [Русский](RU-UO-Topic-party#uo-partydeclineinvite) · [English](EN-UO-Topic-party#uo-partydeclineinvite) · [Deutsch](DE-UO-Topic-party#uo-partydeclineinvite) · [Français](FR-UO-Topic-party#uo-partydeclineinvite) · [Italiano](IT-UO-Topic-party#uo-partydeclineinvite) · [Español](ES-UO-Topic-party#uo-partydeclineinvite) · [繁體中文](ZH-TW-UO-Topic-party#uo-partydeclineinvite) · [日本語](JA-UO-Topic-party#uo-partydeclineinvite) · [한국어](KO-UO-Topic-party#uo-partydeclineinvite)

<a name="uo-partydeclineinvite-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyDeclineInvite();
```

Відхиляє збережене запрошення до групи.

<a name="uo-partydeclineinvite-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-partydeclineinvite-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-partydeclineinvite-поведінка"></a>
### Поведінка

- PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення немає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-partydeclineinvite-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-partydeclineinvite-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyDeclineInvite");
UO.PartyDeclineInvite();
```

<a name="uo-partydeclineinvite-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відхиляє збережене запрошення до групи.

```csharp
UO.PartyDeclineInvite();
```

<a name="uo-partydeclineinvite-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="uo-partydeclineinvite-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partydeclineinvite-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-partydeclineinvite-uopartydeclineinvite--uopartydeclineinvite"></a>
#### `UO.PartyDeclineInvite()` — `UO.PartyDeclineInvite()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7ce7397bff30c9c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partyleave"></a>
## UO.PartyLeave

[Українська](UO-Topic-party#uo-partyleave) · [Русский](RU-UO-Topic-party#uo-partyleave) · [English](EN-UO-Topic-party#uo-partyleave) · [Deutsch](DE-UO-Topic-party#uo-partyleave) · [Français](FR-UO-Topic-party#uo-partyleave) · [Italiano](IT-UO-Topic-party#uo-partyleave) · [Español](ES-UO-Topic-party#uo-partyleave) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyleave) · [日本語](JA-UO-Topic-party#uo-partyleave) · [한국어](KO-UO-Topic-party#uo-partyleave)

<a name="uo-partyleave-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyLeave();
```

Запитує вихід поточного персонажа із групи.

<a name="uo-partyleave-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-partyleave-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-partyleave-поведінка"></a>
### Поведінка

- PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не посилає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="uo-partyleave-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-partyleave-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyLeave");
UO.PartyLeave();
```

<a name="uo-partyleave-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує вихід поточного персонажа із групи.

```csharp
UO.PartyLeave();
```

<a name="uo-partyleave-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не посилає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partyleave-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partyleave-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-partyleave-uopartyleave--uopartyleave"></a>
#### `UO.PartyLeave()` — `UO.PartyLeave()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7753cf59007b65e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partymemberslist"></a>
## UO.PartyMembersList

[Українська](UO-Topic-party#uo-partymemberslist) · [Русский](RU-UO-Topic-party#uo-partymemberslist) · [English](EN-UO-Topic-party#uo-partymemberslist) · [Deutsch](DE-UO-Topic-party#uo-partymemberslist) · [Français](FR-UO-Topic-party#uo-partymemberslist) · [Italiano](IT-UO-Topic-party#uo-partymemberslist) · [Español](ES-UO-Topic-party#uo-partymemberslist) · [繁體中文](ZH-TW-UO-Topic-party#uo-partymemberslist) · [日本語](JA-UO-Topic-party#uo-partymemberslist) · [한국어](KO-UO-Topic-party#uo-partymemberslist)

<a name="uo-partymemberslist-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.PartyMembersList();
```

Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

<a name="uo-partymemberslist-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-partymemberslist-повернене-значення"></a>
### Повернене значення

Array int serial учасників із локального Party.Members. Порожні записи/Serial=0 виключаються. Масив може бути порожнім.

<a name="uo-partymemberslist-поведінка"></a>
### Поведінка

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

<a name="uo-partymemberslist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-partymemberslist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.PartyMembersList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-partymemberslist-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

<a name="uo-partymemberslist-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge фільтрує непусті записи Party.Members і зберігає їх serial у порядку списку. Виклик не оновлює групу з сервера та не запрошує учасників.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var members = UO.PartyMembersList();
    if (Truth(UO.GetArrayLength(members) > 0))
    {
        UO.Print(Hex(members[0]));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partymemberslist-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partymemberslist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-partymemberslist-uopartymemberslist--uopartymemberslist"></a>
#### `UO.PartyMembersList()` — `UO.PartyMembersList()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f57d4a0c8a2f4e9d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partyprivatemessageto"></a>
## UO.PartyPrivateMessageTo

[Українська](UO-Topic-party#uo-partyprivatemessageto) · [Русский](RU-UO-Topic-party#uo-partyprivatemessageto) · [English](EN-UO-Topic-party#uo-partyprivatemessageto) · [Deutsch](DE-UO-Topic-party#uo-partyprivatemessageto) · [Français](FR-UO-Topic-party#uo-partyprivatemessageto) · [Italiano](IT-UO-Topic-party#uo-partyprivatemessageto) · [Español](ES-UO-Topic-party#uo-partyprivatemessageto) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyprivatemessageto) · [日本語](JA-UO-Topic-party#uo-partyprivatemessageto) · [한국어](KO-UO-Topic-party#uo-partyprivatemessageto)

<a name="uo-partyprivatemessageto-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartyPrivateMessageTo(object? objID, object? msg);
```

Надсилає приватне повідомлення учаснику групи.

<a name="uo-partyprivatemessageto-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `msg` — Текст через ToString; зберігається як переданий.

<a name="uo-partyprivatemessageto-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-partyprivatemessageto-поведінка"></a>
### Поведінка

- PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-partyprivatemessageto-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-partyprivatemessageto-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartyPrivateMessageTo");
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="uo-partyprivatemessageto-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Надсилає приватне повідомлення учаснику групи.

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="uo-partyprivatemessageto-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        UO.PartyPrivateMessageTo(id, "Ready");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partyprivatemessageto-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        SendPartyMessage(UO.GetSerial("lasttarget"), "Ready");
        return null;
    }

    void SendPartyMessage(dynamic id, dynamic message)
    {
        if (Truth(id != "0x00000000") && Truth(Len(message) > 0))
        {
            UO.PartyPrivateMessageTo(id, message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partyprivatemessageto-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-partyprivatemessageto-uopartyprivatemessagetoobjid-msg--uopartyprivatemessagetoanyany"></a>
#### `UO.PartyPrivateMessageTo(objID, msg)` — `UO.PartyPrivateMessageTo(Any,Any)`

**Параметри:** `objID` (Any), `msg` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8773db800170fd7c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(1), Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partyprivatemessageto": bridge.PartySay(Text(1), Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-partysay"></a>
## UO.PartySay

[Українська](UO-Topic-party#uo-partysay) · [Русский](RU-UO-Topic-party#uo-partysay) · [English](EN-UO-Topic-party#uo-partysay) · [Deutsch](DE-UO-Topic-party#uo-partysay) · [Français](FR-UO-Topic-party#uo-partysay) · [Italiano](IT-UO-Topic-party#uo-partysay) · [Español](ES-UO-Topic-party#uo-partysay) · [繁體中文](ZH-TW-UO-Topic-party#uo-partysay) · [日本語](JA-UO-Topic-party#uo-partysay) · [한국어](KO-UO-Topic-party#uo-partysay)

<a name="uo-partysay-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.PartySay(object? msg);
```

Надсилає повідомлення всій групі.

<a name="uo-partysay-параметри"></a>
### Параметри

- `msg` — Текст через ToString; зберігається як переданий.

<a name="uo-partysay-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-partysay-поведінка"></a>
### Поведінка

- Викликає GameActions.SayParty(text, 0). Нульовий serial означає групове повідомлення; склад групи та доставка визначаються сервером.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-partysay-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-partysay-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.PartySay");
UO.PartySay("Ready");
```

<a name="uo-partysay-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Надсилає повідомлення всій групі.

```csharp
UO.PartySay("Ready");
```

<a name="uo-partysay-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Викликає GameActions.SayParty(text, 0). Нульовий serial означає групове повідомлення; склад групи та доставка визначаються сервером.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Ready";
    if (Truth(UO.IsOnline()))
    {
        UO.PartySay(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partysay-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        SendText("Ready");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.PartySay(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-partysay-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-partysay-uopartysaymsg--uopartysayany"></a>
#### `UO.PartySay(msg)` — `UO.PartySay(Any)`

**Параметри:** `msg` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1e4971317e7327c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removefromparty"></a>
## UO.RemoveFromParty

[Українська](UO-Topic-party#uo-removefromparty) · [Русский](RU-UO-Topic-party#uo-removefromparty) · [English](EN-UO-Topic-party#uo-removefromparty) · [Deutsch](DE-UO-Topic-party#uo-removefromparty) · [Français](FR-UO-Topic-party#uo-removefromparty) · [Italiano](IT-UO-Topic-party#uo-removefromparty) · [Español](ES-UO-Topic-party#uo-removefromparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-removefromparty) · [日本語](JA-UO-Topic-party#uo-removefromparty) · [한국어](KO-UO-Topic-party#uo-removefromparty)

<a name="uo-removefromparty-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RemoveFromParty(object? objID);
```

Запитує видалення учасника групи по serial.

<a name="uo-removefromparty-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="uo-removefromparty-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-removefromparty-поведінка"></a>
### Поведінка

- PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="uo-removefromparty-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-removefromparty-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RemoveFromParty");
UO.RemoveFromParty(UO.GetSerial("lasttarget"));
```

<a name="uo-removefromparty-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує видалення учасника групи по serial.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RemoveFromParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefromparty-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RemoveFromParty(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefromparty-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RemoveFromParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removefromparty-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-removefromparty-uoremovefrompartyobjid--uoremovefrompartyany"></a>
#### `UO.RemoveFromParty(objID)` — `UO.RemoveFromParty(Any)`

**Параметри:** `objID` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-5135f5c72290f1f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyRemove`](Runtime-Helpers-5#helper-567c42d9e71b0547): `bridge.PartyRemove(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removefromparty": bridge.PartyRemove(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
