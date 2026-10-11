[Українська](UO-Topic-party) · [Русский](RU-UO-Topic-party) · [English](EN-UO-Topic-party) · [Deutsch](DE-UO-Topic-party) · [Français](FR-UO-Topic-party) · [Italiano](IT-UO-Topic-party) · [Español](ES-UO-Topic-party) · [繁體中文](ZH-TW-UO-Topic-party) · [日本語](JA-UO-Topic-party) · [한국어](KO-UO-Topic-party)

# Группа

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Приглашения в группу, участники, выход и сообщения. Эти операции отличаются от общей речи и торгового обмена.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| InParty | [UO.InParty](RU-UO-Topic-party#uo-inparty) |
| Invite | [UO.InviteToParty](RU-UO-Topic-party#uo-invitetoparty) |
| Accept | [UO.PartyAcceptInvite](RU-UO-Topic-party#uo-partyacceptinvite) |
| Decline | [UO.PartyDeclineInvite](RU-UO-Topic-party#uo-partydeclineinvite) |
| Leave | [UO.PartyLeave](RU-UO-Topic-party#uo-partyleave) |
| Remove Member | [UO.RemoveFromParty](RU-UO-Topic-party#uo-removefromparty) |
| Members List | [UO.PartyMembersList](RU-UO-Topic-party#uo-partymemberslist) |
| PartySay | [UO.PartySay](RU-UO-Topic-party#uo-partysay) |
| Частное сообщение участника | [UO.PartyPrivateMessageTo](RU-UO-Topic-party#uo-partyprivatemessageto) |

<a id="все-команды-темы"></a>
## Все команды темы

### Вечеринка

[UO.InParty](RU-UO-Topic-party#uo-inparty) · [UO.InviteToParty](RU-UO-Topic-party#uo-invitetoparty) · [UO.PartyAcceptInvite](RU-UO-Topic-party#uo-partyacceptinvite) · [UO.PartyDeclineInvite](RU-UO-Topic-party#uo-partydeclineinvite) · [UO.PartyLeave](RU-UO-Topic-party#uo-partyleave) · [UO.RemoveFromParty](RU-UO-Topic-party#uo-removefromparty) · [UO.PartyMembersList](RU-UO-Topic-party#uo-partymemberslist) · [UO.PartyCanLootMe](RU-UO-Topic-party#uo-partycanlootme) · [UO.PartySay](RU-UO-Topic-party#uo-partysay) · [UO.PartyPrivateMessageTo](RU-UO-Topic-party#uo-partyprivatemessageto)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.PartyMembersList

[Параметры, результат и все сценарии](RU-UO-Topic-party#uo-partymemberslist)

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

### UO.PartySay

[Параметры, результат и все сценарии](RU-UO-Topic-party#uo-partysay)

```csharp
UO.PartySay("Ready");
```

## Полное описание команд

---

<a name="uo-inparty"></a>
## UO.InParty

[Українська](UO-Topic-party#uo-inparty) · [Русский](RU-UO-Topic-party#uo-inparty) · [English](EN-UO-Topic-party#uo-inparty) · [Deutsch](DE-UO-Topic-party#uo-inparty) · [Français](FR-UO-Topic-party#uo-inparty) · [Italiano](IT-UO-Topic-party#uo-inparty) · [Español](ES-UO-Topic-party#uo-inparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-inparty) · [日本語](JA-UO-Topic-party#uo-inparty) · [한국어](KO-UO-Topic-party#uo-inparty)

<a name="uo-inparty-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.InParty();
```

Проверяет наличие текущей группы по состоянию Party клиента.

<a name="uo-inparty-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-inparty-возвращает"></a>
### Возвращает

int 1 — в Party известен ненулевой serial лидера. int 0 — лидера нет. Это не число участников и не индекс собственного персонажа в списке.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-inparty-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- В этом клиенте проверяется Party.Leader, а не просто число непустых строк списка. При принятом приглашении состояние изменится после серверного обновления.

<a name="uo-inparty-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-inparty-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.InParty();
UO.Print("InParty: " + Convert.ToString(result));
```

<a name="uo-inparty-1-разветвить-скрипт-по-наличию-группы--прямой-скрипт"></a>
#### 1. Разветвить скрипт по наличию группы — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. Проверяется группа текущего персонажа.
- Команда не создаёт группу и не принимает приглашение.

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

<a name="uo-inparty-2-сохранить-состояние-один-раз--функция-сценария"></a>
#### 2. Сохранить состояние один раз — функция сценария

**Параметры и ход выполнения:**

- inParty — числовой bool, не число участников.
- Повторное использование переменной не перечитывает изменившуюся группу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

<a name="uo-inparty-3-подождать-обновления-не-больше-нескольких-проверок--класс-сценария"></a>
#### 3. Подождать обновления не больше нескольких проверок — класс сценария

**Параметры и ход выполнения:**

- Не больше 10 пауз по 200 мс; цикл ограничен примерно двумя секундами плюс выполнение команд.
- Ожидание не отправляет приглашений и не гарантирует вступление в группу.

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

---

<a name="uo-invitetoparty"></a>
## UO.InviteToParty

[Українська](UO-Topic-party#uo-invitetoparty) · [Русский](RU-UO-Topic-party#uo-invitetoparty) · [English](EN-UO-Topic-party#uo-invitetoparty) · [Deutsch](DE-UO-Topic-party#uo-invitetoparty) · [Français](FR-UO-Topic-party#uo-invitetoparty) · [Italiano](IT-UO-Topic-party#uo-invitetoparty) · [Español](ES-UO-Topic-party#uo-invitetoparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-invitetoparty) · [日本語](JA-UO-Topic-party#uo-invitetoparty) · [한국어](KO-UO-Topic-party#uo-invitetoparty)

<a name="uo-invitetoparty-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.InviteToParty(object? arg0);
```

Запрашивает приглашение персонажа в группу.

<a name="uo-invitetoparty-параметры"></a>
### Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

<a name="uo-invitetoparty-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-invitetoparty-поведение"></a>
### Поведение

- PartyInvite ставит serial через _manager.QueueTarget, затем вызывает RequestPartyInviteByTarget. Сначала готовится очередь цели, затем отправляется запрос приглашения.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

<a name="uo-invitetoparty-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-invitetoparty-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.InviteToParty");
UO.InviteToParty(UO.GetSerial("lasttarget"));
```

<a name="uo-invitetoparty-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает приглашение персонажа в группу.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.InviteToParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-invitetoparty-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PartyInvite ставит serial через _manager.QueueTarget, затем вызывает RequestPartyInviteByTarget. Сначала готовится очередь цели, затем отправляется запрос приглашения.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-invitetoparty-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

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

---

<a name="uo-partyacceptinvite"></a>
## UO.PartyAcceptInvite

[Українська](UO-Topic-party#uo-partyacceptinvite) · [Русский](RU-UO-Topic-party#uo-partyacceptinvite) · [English](EN-UO-Topic-party#uo-partyacceptinvite) · [Deutsch](DE-UO-Topic-party#uo-partyacceptinvite) · [Français](FR-UO-Topic-party#uo-partyacceptinvite) · [Italiano](IT-UO-Topic-party#uo-partyacceptinvite) · [Español](ES-UO-Topic-party#uo-partyacceptinvite) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyacceptinvite) · [日本語](JA-UO-Topic-party#uo-partyacceptinvite) · [한국어](KO-UO-Topic-party#uo-partyacceptinvite)

<a name="uo-partyacceptinvite-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.PartyAcceptInvite();
```

Принимает сохранённое приглашение в группу.

<a name="uo-partyacceptinvite-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-partyacceptinvite-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-partyacceptinvite-поведение"></a>
### Поведение

- PartyAcceptInvite при ненулевом Party.Inviter посылает RequestPartyAccept, локально присваивает Leader=Inviter и очищает Inviter. Без приглашения действия нет.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

<a name="uo-partyacceptinvite-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-partyacceptinvite-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.PartyAcceptInvite");
UO.PartyAcceptInvite();
```

<a name="uo-partyacceptinvite-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Принимает сохранённое приглашение в группу.

```csharp
UO.PartyAcceptInvite();
```

<a name="uo-partyacceptinvite-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PartyAcceptInvite при ненулевом Party.Inviter посылает RequestPartyAccept, локально присваивает Leader=Inviter и очищает Inviter. Без приглашения действия нет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="uo-partyacceptinvite-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

---

<a name="uo-partycanlootme"></a>
## UO.PartyCanLootMe

[Українська](UO-Topic-party#uo-partycanlootme) · [Русский](RU-UO-Topic-party#uo-partycanlootme) · [English](EN-UO-Topic-party#uo-partycanlootme) · [Deutsch](DE-UO-Topic-party#uo-partycanlootme) · [Français](FR-UO-Topic-party#uo-partycanlootme) · [Italiano](IT-UO-Topic-party#uo-partycanlootme) · [Español](ES-UO-Topic-party#uo-partycanlootme) · [繁體中文](ZH-TW-UO-Topic-party#uo-partycanlootme) · [日本語](JA-UO-Topic-party#uo-partycanlootme) · [한국어](KO-UO-Topic-party#uo-partycanlootme)

<a name="uo-partycanlootme-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.PartyCanLootMe(object? arg0);
```

Меняет разрешение участникам группы снимать вещи с трупа.

<a name="uo-partycanlootme-параметры"></a>
### Параметры

- `Value` — 0 выключает; любое ненулевое целое включает.

<a name="uo-partycanlootme-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-partycanlootme-поведение"></a>
### Поведение

- PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled). Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

<a name="uo-partycanlootme-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-partycanlootme-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.PartyCanLootMe");
UO.PartyCanLootMe(1);
```

<a name="uo-partycanlootme-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Меняет разрешение участникам группы снимать вещи с трупа.

```csharp
UO.PartyCanLootMe(1);
```

<a name="uo-partycanlootme-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled). Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

<a name="uo-partycanlootme-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```

---

<a name="uo-partydeclineinvite"></a>
## UO.PartyDeclineInvite

[Українська](UO-Topic-party#uo-partydeclineinvite) · [Русский](RU-UO-Topic-party#uo-partydeclineinvite) · [English](EN-UO-Topic-party#uo-partydeclineinvite) · [Deutsch](DE-UO-Topic-party#uo-partydeclineinvite) · [Français](FR-UO-Topic-party#uo-partydeclineinvite) · [Italiano](IT-UO-Topic-party#uo-partydeclineinvite) · [Español](ES-UO-Topic-party#uo-partydeclineinvite) · [繁體中文](ZH-TW-UO-Topic-party#uo-partydeclineinvite) · [日本語](JA-UO-Topic-party#uo-partydeclineinvite) · [한국어](KO-UO-Topic-party#uo-partydeclineinvite)

<a name="uo-partydeclineinvite-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.PartyDeclineInvite();
```

Отклоняет сохранённое приглашение в группу.

<a name="uo-partydeclineinvite-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-partydeclineinvite-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-partydeclineinvite-поведение"></a>
### Поведение

- PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

<a name="uo-partydeclineinvite-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-partydeclineinvite-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.PartyDeclineInvite");
UO.PartyDeclineInvite();
```

<a name="uo-partydeclineinvite-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Отклоняет сохранённое приглашение в группу.

```csharp
UO.PartyDeclineInvite();
```

<a name="uo-partydeclineinvite-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

<a name="uo-partydeclineinvite-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```

---

<a name="uo-partyleave"></a>
## UO.PartyLeave

[Українська](UO-Topic-party#uo-partyleave) · [Русский](RU-UO-Topic-party#uo-partyleave) · [English](EN-UO-Topic-party#uo-partyleave) · [Deutsch](DE-UO-Topic-party#uo-partyleave) · [Français](FR-UO-Topic-party#uo-partyleave) · [Italiano](IT-UO-Topic-party#uo-partyleave) · [Español](ES-UO-Topic-party#uo-partyleave) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyleave) · [日本語](JA-UO-Topic-party#uo-partyleave) · [한국어](KO-UO-Topic-party#uo-partyleave)

<a name="uo-partyleave-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.PartyLeave();
```

Запрашивает выход текущего персонажа из группы.

<a name="uo-partyleave-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-partyleave-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-partyleave-поведение"></a>
### Поведение

- PartyLeave при наличии Player вызывает GameActions.RequestPartyQuit(_world.Player); без Player ничего не посылает.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

<a name="uo-partyleave-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-partyleave-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.PartyLeave");
UO.PartyLeave();
```

<a name="uo-partyleave-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает выход текущего персонажа из группы.

```csharp
UO.PartyLeave();
```

<a name="uo-partyleave-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PartyLeave при наличии Player вызывает GameActions.RequestPartyQuit(_world.Player); без Player ничего не посылает.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-partyleave-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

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
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```

---

<a name="uo-partymemberslist"></a>
## UO.PartyMembersList

[Українська](UO-Topic-party#uo-partymemberslist) · [Русский](RU-UO-Topic-party#uo-partymemberslist) · [English](EN-UO-Topic-party#uo-partymemberslist) · [Deutsch](DE-UO-Topic-party#uo-partymemberslist) · [Français](FR-UO-Topic-party#uo-partymemberslist) · [Italiano](IT-UO-Topic-party#uo-partymemberslist) · [Español](ES-UO-Topic-party#uo-partymemberslist) · [繁體中文](ZH-TW-UO-Topic-party#uo-partymemberslist) · [日本語](JA-UO-Topic-party#uo-partymemberslist) · [한국어](KO-UO-Topic-party#uo-partymemberslist)

<a name="uo-partymemberslist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.PartyMembersList();
```

Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.

<a name="uo-partymemberslist-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-partymemberslist-возвращает"></a>
### Возвращает

Array int serial участников из локального Party.Members. Пустые записи/Serial=0 исключаются. Массив может быть пустым.

<a name="uo-partymemberslist-поведение"></a>
### Поведение

- Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов не обновляет группу с сервера и не приглашает участников.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

<a name="uo-partymemberslist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-partymemberslist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.PartyMembersList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-partymemberslist-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.

```csharp
var members = UO.PartyMembersList();
UO.Print(UO.GetArrayLength(members));
```

<a name="uo-partymemberslist-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов не обновляет группу с сервера и не приглашает участников.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-partymemberslist-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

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
        var before = UO.PartyMembersList();
        UO.Wait(500);
        var after = UO.PartyMembersList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-partyprivatemessageto"></a>
## UO.PartyPrivateMessageTo

[Українська](UO-Topic-party#uo-partyprivatemessageto) · [Русский](RU-UO-Topic-party#uo-partyprivatemessageto) · [English](EN-UO-Topic-party#uo-partyprivatemessageto) · [Deutsch](DE-UO-Topic-party#uo-partyprivatemessageto) · [Français](FR-UO-Topic-party#uo-partyprivatemessageto) · [Italiano](IT-UO-Topic-party#uo-partyprivatemessageto) · [Español](ES-UO-Topic-party#uo-partyprivatemessageto) · [繁體中文](ZH-TW-UO-Topic-party#uo-partyprivatemessageto) · [日本語](JA-UO-Topic-party#uo-partyprivatemessageto) · [한국어](KO-UO-Topic-party#uo-partyprivatemessageto)

<a name="uo-partyprivatemessageto-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.PartyPrivateMessageTo(object? arg0, object? arg1);
```

Отправляет приватное сообщение участнику группы.

<a name="uo-partyprivatemessageto-параметры"></a>
### Параметры

- `ObjID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `Msg` — Текст через ToString; сохраняется как передан.

<a name="uo-partyprivatemessageto-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-partyprivatemessageto-поведение"></a>
### Поведение

- PartySay получает Text(1) и Arg(0); GameActions.SayParty(text, serial) адресует сообщение переданному serial. Порядок — сначала ObjID, затем Msg.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

<a name="uo-partyprivatemessageto-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-partyprivatemessageto-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.PartyPrivateMessageTo");
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="uo-partyprivatemessageto-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Отправляет приватное сообщение участнику группы.

```csharp
UO.PartyPrivateMessageTo("lasttarget", "Ready");
```

<a name="uo-partyprivatemessageto-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PartySay получает Text(1) и Arg(0); GameActions.SayParty(text, serial) адресует сообщение переданному serial. Порядок — сначала ObjID, затем Msg.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-partyprivatemessageto-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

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

---

<a name="uo-partysay"></a>
## UO.PartySay

[Українська](UO-Topic-party#uo-partysay) · [Русский](RU-UO-Topic-party#uo-partysay) · [English](EN-UO-Topic-party#uo-partysay) · [Deutsch](DE-UO-Topic-party#uo-partysay) · [Français](FR-UO-Topic-party#uo-partysay) · [Italiano](IT-UO-Topic-party#uo-partysay) · [Español](ES-UO-Topic-party#uo-partysay) · [繁體中文](ZH-TW-UO-Topic-party#uo-partysay) · [日本語](JA-UO-Topic-party#uo-partysay) · [한국어](KO-UO-Topic-party#uo-partysay)

<a name="uo-partysay-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.PartySay(object? arg0);
```

Отправляет сообщение всей группе.

<a name="uo-partysay-параметры"></a>
### Параметры

- `Msg` — Текст через ToString; сохраняется как передан.

<a name="uo-partysay-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-partysay-поведение"></a>
### Поведение

- Вызывает GameActions.SayParty(text, 0). Нулевой serial означает групповое сообщение; состав группы и доставка определяются сервером.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

<a name="uo-partysay-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-partysay-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.PartySay");
UO.PartySay("Ready");
```

<a name="uo-partysay-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Отправляет сообщение всей группе.

```csharp
UO.PartySay("Ready");
```

<a name="uo-partysay-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Вызывает GameActions.SayParty(text, 0). Нулевой serial означает групповое сообщение; состав группы и доставка определяются сервером.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-partysay-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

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

---

<a name="uo-removefromparty"></a>
## UO.RemoveFromParty

[Українська](UO-Topic-party#uo-removefromparty) · [Русский](RU-UO-Topic-party#uo-removefromparty) · [English](EN-UO-Topic-party#uo-removefromparty) · [Deutsch](DE-UO-Topic-party#uo-removefromparty) · [Français](FR-UO-Topic-party#uo-removefromparty) · [Italiano](IT-UO-Topic-party#uo-removefromparty) · [Español](ES-UO-Topic-party#uo-removefromparty) · [繁體中文](ZH-TW-UO-Topic-party#uo-removefromparty) · [日本語](JA-UO-Topic-party#uo-removefromparty) · [한국어](KO-UO-Topic-party#uo-removefromparty)

<a name="uo-removefromparty-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.RemoveFromParty(object? arg0);
```

Запрашивает удаление участника группы по serial.

<a name="uo-removefromparty-параметры"></a>
### Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

<a name="uo-removefromparty-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-removefromparty-поведение"></a>
### Поведение

- PartyRemove вызывает RequestPartyRemoveMember. Разрешение зависит от роли текущего персонажа и сервера; список участников не изменяется этой командой синхронно.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

<a name="uo-removefromparty-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-removefromparty-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.RemoveFromParty");
UO.RemoveFromParty(UO.GetSerial("lasttarget"));
```

<a name="uo-removefromparty-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает удаление участника группы по serial.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RemoveFromParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefromparty-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PartyRemove вызывает RequestPartyRemoveMember. Разрешение зависит от роли текущего персонажа и сервера; список участников не изменяется этой командой синхронно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-removefromparty-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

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
