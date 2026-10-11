[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Магия

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Заклинания, способности и перемещение магией. Для направленного действия заранее настройте цель и проверьте условия применения.

## Заклинания: все названия и номера

[Открыть полный каталог и примеры](RU-Spell-Catalog)

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Cast | [UO.Cast](RU-UO-Topic-magic#uo-cast) |
| CastToObject | [UO.CastToObject](RU-UO-Topic-magic#uo-casttoobject) |
| CastAbility | [UO.CastAbility](RU-UO-Topic-magic#uo-castability) |
| Active Spell Ability | [UO.IsActiveSpellAbility](RU-UO-Topic-magic#uo-isactivespellability) |
| Spell Timers | [UO.TicksSpell](RU-UO-Topic-magic#uo-ticksspell) |

<a id="все-команды-темы"></a>
## Все команды темы

### Кастинг

[UO.Cast](RU-UO-Topic-magic#uo-cast) · [UO.CastToObject](RU-UO-Topic-magic#uo-casttoobject) · [UO.CastAbility](RU-UO-Topic-magic#uo-castability) · [UO.IsActiveSpellAbility](RU-UO-Topic-magic#uo-isactivespellability) · [UO.TicksSpell](RU-UO-Topic-magic#uo-ticksspell)

### Путешествовать

[UO.AddRecall](RU-UO-Topic-magic#uo-addrecall) · [UO.AddGate](RU-UO-Topic-magic#uo-addgate)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Cast

[Параметры, результат и все сценарии](RU-UO-Topic-magic#uo-cast)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[Параметры, результат и все сценарии](RU-UO-Topic-magic#uo-casttoobject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

## Полное описание команд

---

<a name="uo-addgate"></a>
## UO.AddGate

[Українська](UO-Topic-magic#uo-addgate) · [Русский](RU-UO-Topic-magic#uo-addgate) · [English](EN-UO-Topic-magic#uo-addgate) · [Deutsch](DE-UO-Topic-magic#uo-addgate) · [Français](FR-UO-Topic-magic#uo-addgate) · [Italiano](IT-UO-Topic-magic#uo-addgate) · [Español](ES-UO-Topic-magic#uo-addgate) · [繁體中文](ZH-TW-UO-Topic-magic#uo-addgate) · [日本語](JA-UO-Topic-magic#uo-addgate) · [한국어](KO-UO-Topic-magic#uo-addgate)

<a name="uo-addgate-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.AddGate(object? arg0);
```

<a name="uo-addgate-параметры"></a>
### Параметры

- `bookSerial` — значение-идентификатор, которое совместимый скрипт сохраняет как запись legacy-списка. В текущем runtime значение сериализуется в строку; команда не проверяет наличие объекта в мире.

<a name="uo-addgate-возвращает"></a>
### Возвращает

`void`. Команда не подтверждает наличие книги или создание игрового портала.

<a name="uo-addgate-поведение"></a>
### Поведение

- Значение добавляется в список `AddGate` текущего состояния runtime. В ClassicUO этот compatibility-list не вызывает игровое действие и не имеет документированного публичного getter для чтения.

<a name="uo-addgate-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-addgate-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.AddGate");
UO.AddGate("0x40012345");
```

<a name="uo-addgate-1-сохранить-идентификатор-как-legacy-данные-не-открывая-ворота--прямой-скрипт"></a>
#### 1. Сохранить идентификатор как legacy-данные, не открывая ворота. — прямой скрипт

**Параметры и ход выполнения:**

- Сохранить идентификатор как legacy-данные, не открывая ворота.

```csharp
UO.AddGate("0x40012345");
```

<a name="uo-addgate-2-использовать-значение-из-строки-переданное-совместимому-скрипту--функция-сценария"></a>
#### 2. Использовать значение из строки, переданное совместимому скрипту. — функция сценария

**Параметры и ход выполнения:**

- Использовать значение из строки, переданное совместимому скрипту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

<a name="uo-addgate-3-записать-значение-в-runtime-список-addgate--класс-сценария"></a>
#### 3. Записать значение в runtime-список AddGate. — класс сценария

**Параметры и ход выполнения:**

- Записать значение в runtime-список AddGate.
- Вызов хранит compatibility-данные; он не использует книгу в мире.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```

---

<a name="uo-addrecall"></a>
## UO.AddRecall

[Українська](UO-Topic-magic#uo-addrecall) · [Русский](RU-UO-Topic-magic#uo-addrecall) · [English](EN-UO-Topic-magic#uo-addrecall) · [Deutsch](DE-UO-Topic-magic#uo-addrecall) · [Français](FR-UO-Topic-magic#uo-addrecall) · [Italiano](IT-UO-Topic-magic#uo-addrecall) · [Español](ES-UO-Topic-magic#uo-addrecall) · [繁體中文](ZH-TW-UO-Topic-magic#uo-addrecall) · [日本語](JA-UO-Topic-magic#uo-addrecall) · [한국어](KO-UO-Topic-magic#uo-addrecall)

<a name="uo-addrecall-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.AddRecall(object? arg0);
```

<a name="uo-addrecall-параметры"></a>
### Параметры

- `bookSerial` — значение-идентификатор, которое совместимый скрипт сохраняет как запись legacy-списка. Runtime сериализует переданное значение в строку.

<a name="uo-addrecall-возвращает"></a>
### Возвращает

`void`. Вызов не возвращает результат и не подтверждает наличие книги.

<a name="uo-addrecall-поведение"></a>
### Поведение

- Значение добавляется в список `AddRecall` текущего состояния runtime. В ClassicUO этот compatibility-list сам не отправляет игровые команды и не имеет документированного публичного getter для чтения.

<a name="uo-addrecall-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-addrecall-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.AddRecall");
UO.AddRecall("0x40012345");
```

<a name="uo-addrecall-1-сохранить-значение-как-compatibility-данные-не-запускать-recall--прямой-скрипт"></a>
#### 1. Сохранить значение как compatibility-данные, не запускать Recall. — прямой скрипт

**Параметры и ход выполнения:**

- Сохранить значение как compatibility-данные, не запускать Recall.

```csharp
UO.AddRecall("0x40012345");
```

<a name="uo-addrecall-2-передать-идентификатор-через-строковую-переменную--функция-сценария"></a>
#### 2. Передать идентификатор через строковую переменную. — функция сценария

**Параметры и ход выполнения:**

- Передать идентификатор через строковую переменную.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

<a name="uo-addrecall-3-каждый-вызов-добавляет-отдельную-запись-в-addrecall-текущего-runtime--класс-сценария"></a>
#### 3. Каждый вызов добавляет отдельную запись в AddRecall текущего runtime. — класс сценария

**Параметры и ход выполнения:**

- Каждый вызов добавляет отдельную запись в AddRecall текущего runtime.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```

---

<a name="uo-cast"></a>
## UO.Cast

[Українська](UO-Topic-magic#uo-cast) · [Русский](RU-UO-Topic-magic#uo-cast) · [English](EN-UO-Topic-magic#uo-cast) · [Deutsch](DE-UO-Topic-magic#uo-cast) · [Français](FR-UO-Topic-magic#uo-cast) · [Italiano](IT-UO-Topic-magic#uo-cast) · [Español](ES-UO-Topic-magic#uo-cast) · [繁體中文](ZH-TW-UO-Topic-magic#uo-cast) · [日本語](JA-UO-Topic-magic#uo-cast) · [한국어](KO-UO-Topic-magic#uo-cast)

<a name="uo-cast-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Cast(object? arg0);
```

Запрашивает применение заклинания по названию. Ровно один параметр: spellName, например UO.Cast("Heal"). Цель выбирается отдельно: мышкой появившимся прицелом либо через WaitTargetObject перед Cast. Принятие запроса не подтверждает успешный эффект.

<a name="uo-cast-параметры"></a>
### Параметры

- `spellName` — Обязательная строка — английское название заклинания в кавычках: "Heal", "Cure", "Greater Heal". Имена не переводятся вместе с интерфейсом. Словарь также распознаёт встроенные алиасы и слова заклинаний. Числовой ID, включая строку "29", target, расстояние, notoriety, maxZ и ожидание не являются параметрами Cast. [Все имена и школы](RU-Spell-Catalog).

<a name="uo-cast-возвращает"></a>
### Возвращает

int: 1/true — клиент принял запрос; 0/false — название не распознано либо запрос локально отклонён. Можно писать if UO.Cast("Heal") { ... } либо сравнивать с 1/true. Это не ID заклинания и не подтверждение лечения/урона. Отсутствующий или лишний аргумент вызывает ошибку. Прицел и завершение заклинания команда не ожидает.

<a name="uo-cast-поведение"></a>
### Поведение

- Единственная форма: UO.Cast(spellName). Второго и следующих аргументов нет. Поиск цели, подготовка ответа, ожидание и очистка выполняются отдельными командами.
- Для ручного выбора очистите свою прежнюю очередь CancelWaitTarget, вызовите Cast и щёлкните нужный объект прицелом. Сам Cast очередь не очищает: сценарий мог подготовить её заранее.
- Для автоматической цели сначала вызовите WaitTargetObject(serial/алиас), затем Cast(name). Такой порядок позволяет ответить на быстрый прицел сервера. Для заклинаний без прицела ответ не подготавливайте.
- Сервер определяет доступность заклинания, ресурсы, допустимую цель, дальность и эффект. Положительный результат подтверждает только локальное принятие запроса.
- Подготовленная очередь может остаться при отказе сервера без прицела. Удалите её CancelWaitTarget после ограниченного ожидания или локального отказа. Не запускайте параллельно другие сценарии с target.
- Принятый запрос обновляет TicksSpell. Cast не ждёт анимацию, лечение или изменение HP. Каталожный ID объясняет внутренний протокол, но не заменяет название в аргументе.

<a name="uo-cast-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-cast-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Cast("Cure");
UO.Print("Cast: " + Convert.ToString(result));
```

<a name="uo-cast-1-cure-выбрать-цель-мышкой--прямой-скрипт"></a>
#### 1. Cure: выбрать цель мышкой — прямой скрипт

**Параметры и ход выполнения:**

- Cure — единственный аргумент Cast. После запуска выберите персонажа игровым прицелом. Серверный отказ и результат проверяйте в игре.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cast-2-heal-отдельная-цель-на-себя--функция-сценария"></a>
#### 2. Heal: отдельная цель на себя — функция сценария

**Параметры и ход выполнения:**

- self — аргумент WaitTargetObject; Heal — единственный аргумент Cast. 3000 — три секунды для прицела в этом примере, не гарантия завершения лечения. Finally удаляет оставшийся ответ и при отказе.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cast-3-полная-функция-для-выбранного-союзника--класс-сценария"></a>
#### 3. Полная функция для выбранного союзника — класс сценария

**Параметры и ход выполнения:**

- spellName, target, cleanupDelayMs — параметры вашей функции CastAtObject, не перегрузка UO.Cast. Внутри Cast принимает только spellName. ASC переводит строковый ID в число; 4000 — задержка очистки очереди. true означает принятие запроса, не успех лечения.

<a name="uo-cast-spells--заклинания"></a>
### Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-castability"></a>
## UO.CastAbility

[Українська](UO-Topic-magic#uo-castability) · [Русский](RU-UO-Topic-magic#uo-castability) · [English](EN-UO-Topic-magic#uo-castability) · [Deutsch](DE-UO-Topic-magic#uo-castability) · [Français](FR-UO-Topic-magic#uo-castability) · [Italiano](IT-UO-Topic-magic#uo-castability) · [Español](ES-UO-Topic-magic#uo-castability) · [繁體中文](ZH-TW-UO-Topic-magic#uo-castability) · [日本語](JA-UO-Topic-magic#uo-castability) · [한국어](KO-UO-Topic-magic#uo-castability)

<a name="uo-castability-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.CastAbility(object? arg0);
```

Переключает выбранную способность текущего оружия через UseAbility: повторный вызов уже выбранной способности снимает выбор.

<a name="uo-castability-параметры"></a>
### Параметры

- `abilityName` — Название способности или числовая строка, разрешаемая ResolveClassicUOAbilityId; неизвестное значение даёт 0.
- `abilityId` — int от 1 до длины каталога AbilityData.Abilities; способность должна совпадать с primary или secondary текущего персонажа.

<a name="uo-castability-возвращает"></a>
### Возвращает

int 1 — клиент вызвал текущую primary/secondary способность; 0 — нет персонажа, неизвестный ID или способность не соответствует текущему оружию.

<a name="uo-castability-поведение"></a>
### Поведение

- 1 описывает принятие клиентского запроса, а не успешный удар или списание ресурсов сервером. ID, не являющийся текущей primary/secondary способностью, возвращает 0 даже если есть в каталоге.
- GameActions.UsePrimaryAbility/UseSecondaryAbility проверяют бит 0x80. При выключенном бите снимают другой выбор и отправляют выбранную способность; при уже включённом отправляют ID 0 для отключения. Затем переключают бит. Возврат 1 подтверждает вызов этой клиентской ветки, включая отключение.

<a name="uo-castability-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-castability-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CastAbility(UO.GetAbilityID("Armor Ignore"));
UO.Print("CastAbility: " + Convert.ToString(result));
```

<a name="uo-castability-1-разрешить-имя-способности--прямой-скрипт"></a>
#### 1. Разрешить имя способности — прямой скрипт

**Параметры и ход выполнения:**

- Наличие в каталоге отдельно от соответствия оружию.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-castability-2-вызов-по-имени--функция-сценария"></a>
#### 2. Вызов по имени — функция сценария

**Параметры и ход выполнения:**

- Имя разрешается в ID и проверяется против текущего оружия.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="uo-castability-3-неверный-id--класс-сценария"></a>
#### 3. Неверный ID — класс сценария

**Параметры и ход выполнения:**

- Ноль находится вне каталога и возвращает 0 без активации.

<a name="uo-castability-spells--заклинания"></a>
### Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```

---

<a name="uo-casttoobject"></a>
## UO.CastToObject

[Українська](UO-Topic-magic#uo-casttoobject) · [Русский](RU-UO-Topic-magic#uo-casttoobject) · [English](EN-UO-Topic-magic#uo-casttoobject) · [Deutsch](DE-UO-Topic-magic#uo-casttoobject) · [Français](FR-UO-Topic-magic#uo-casttoobject) · [Italiano](IT-UO-Topic-magic#uo-casttoobject) · [Español](ES-UO-Topic-magic#uo-casttoobject) · [繁體中文](ZH-TW-UO-Topic-magic#uo-casttoobject) · [日本語](JA-UO-Topic-magic#uo-casttoobject) · [한국어](KO-UO-Topic-magic#uo-casttoobject)

<a name="uo-casttoobject-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

Ставит ожидающую объектную цель и отправляет заклинание по имени или числовому ID.

<a name="uo-casttoobject-параметры"></a>
### Параметры

- `SpellName` — string с именем заклинания, в том числе underscore вместо пробела, либо числовой ID для bridge.Cast.
- `ObjID` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="uo-casttoobject-возвращает"></a>
### Возвращает

int/логический результат 1 — клиент принял запрос Cast; 0 — запрос отклонён. Успех заклинания сервером не подтверждается.

<a name="uo-casttoobject-поведение"></a>
### Поведение

- Строковая форма идёт через CastAtTarget; числовая форма ставит WaitTargetObject, затем bridge.Cast. При отказе Cast отменяется ожидающая цель. При принятии обновляется ticksSpell.
- Bridge отклоняет неположительный spellId, отсутствие соединения и мёртвого персонажа. Таймер отмечает отправку, а не окончание кастования; результат воздействия на объект зависит от сервера.

<a name="uo-casttoobject-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-casttoobject-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.CastToObject("Heal", "self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-casttoobject-1-лечить-себя--прямой-скрипт"></a>
#### 1. Лечить себя — прямой скрипт

**Параметры и ход выполнения:**

- Heal ставит self целью следующего серверного курсора.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

<a name="uo-casttoobject-2-числовой-id--функция-сценария"></a>
#### 2. Числовой ID — функция сценария

**Параметры и ход выполнения:**

- Числовая форма передаёт ID 4 клиенту; 1 означает отправку запроса.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="uo-casttoobject-3-проверить-выбранный-объект--класс-сценария"></a>
#### 3. Проверить выбранный объект — класс сценария

**Параметры и ход выполнения:**

- Локальная проверка существования помогает не использовать отсутствующий lasttarget.

<a name="uo-casttoobject-spells--заклинания"></a>
### Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isactivespellability"></a>
## UO.IsActiveSpellAbility

[Українська](UO-Topic-magic#uo-isactivespellability) · [Русский](RU-UO-Topic-magic#uo-isactivespellability) · [English](EN-UO-Topic-magic#uo-isactivespellability) · [Deutsch](DE-UO-Topic-magic#uo-isactivespellability) · [Français](FR-UO-Topic-magic#uo-isactivespellability) · [Italiano](IT-UO-Topic-magic#uo-isactivespellability) · [Español](ES-UO-Topic-magic#uo-isactivespellability) · [繁體中文](ZH-TW-UO-Topic-magic#uo-isactivespellability) · [日本語](JA-UO-Topic-magic#uo-isactivespellability) · [한국어](KO-UO-Topic-magic#uo-isactivespellability)

<a name="uo-isactivespellability-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

Проверяет, сообщил ли сервер об активном состоянии выбранной способности/заклинания. Полезна перед повторной активацией поддерживаемой способности. Сама ничего не включает, не кастует и не выбирает цель.

<a name="uo-isactivespellability-параметры"></a>
### Параметры

- `SpellName` — Единственный обязательный параметр: английское имя из каталога заклинаний или целый ID. Например, "Confidence" и 402 обозначают одно заклинание Bushido. Регистр не важен, подчёркивания в имени заменяются пробелами. Числовая строка тоже распознаётся. Не передавайте ID персонажа, type предмета или номер навыка.

<a name="uo-isactivespellability-возвращает"></a>
### Возвращает

int: 1 — сервер сообщил активное состояние этого ID; 0 — такого активного состояния сейчас нет. В C# проверяйте числовой результат: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Это логический признак, а не количество, время или результат последнего каста. Неизвестное имя, ID вне 1…65535 и отсутствие полученного состояния тоже дают 0.

<a name="uo-isactivespellability-поведение"></a>
### Поведение

- Список обновляет пакет сервера 0xBF/0x25: включение добавляет ID, выключение убирает. Работает без графического окна и без кнопки заклинания на экране. Закрытие окна сохраняет состояние; разрыв соединения очищает его. Ответ 0 не доказывает, что персонаж не способен использовать заклинание. Сервер должен присылать этот статус; это не универсальная проверка всех баффов. Для мгновенных Heal/Recall такой пример не подтверждает успешный каст. Длительность, оставшаяся мана, доступность и успех заклинания этой командой не определяются.

<a name="uo-isactivespellability-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-isactivespellability-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.IsActiveSpellAbility(402);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isactivespellability-1-проверка-состояния-по-id--прямой-скрипт"></a>
#### 1. Проверка состояния по ID — прямой скрипт

**Параметры и ход выполнения:**

- 402 — ID Confidence. Переменная active содержит 1 либо 0; true здесь эквивалентен 1. Сообщение описывает полученный статус, не результат попытки каста.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isactivespellability-2-не-повторять-активную-способность--функция-сценария"></a>
#### 2. Не повторять активную способность — функция сценария

**Параметры и ход выполнения:**

- "Confidence" — тот же ID 402. Cast принимает только название. Запрос отправляется один раз, если активного статуса нет; он не гарантирует успех на сервере. Не запускайте этот фрагмент в быстром цикле: ответ сервера может запаздывать.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isactivespellability-3-ожидание-подтверждения-с-пределом--класс-сценария"></a>
#### 3. Ожидание подтверждения с пределом — класс сценария

**Параметры и ход выполнения:**

- spell — название или ID; expected — true для включения, false для выключения; timeoutMs — предел ожидания в миллисекундах. Main ждёт до 500 мс с проверками каждые 25 мс и ничего не кастует. Функция возвращает true при совпадении, иначе false. Это ограниченное ожидание локального состояния, не доказательство причины его изменения; фактическое время может увеличиться при паузе скрипта или нагрузке.

<a name="uo-isactivespellability-spells--заклинания"></a>
### Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ticksspell"></a>
## UO.TicksSpell

[Українська](UO-Topic-magic#uo-ticksspell) · [Русский](RU-UO-Topic-magic#uo-ticksspell) · [English](EN-UO-Topic-magic#uo-ticksspell) · [Deutsch](DE-UO-Topic-magic#uo-ticksspell) · [Français](FR-UO-Topic-magic#uo-ticksspell) · [Italiano](IT-UO-Topic-magic#uo-ticksspell) · [Español](ES-UO-Topic-magic#uo-ticksspell) · [繁體中文](ZH-TW-UO-Topic-magic#uo-ticksspell) · [日本語](JA-UO-Topic-magic#uo-ticksspell) · [한국어](KO-UO-Topic-magic#uo-ticksspell)

<a name="uo-ticksspell-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.TicksSpell();
```

Читает сохранённую отметку TicksSpell.

<a name="uo-ticksspell-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-ticksspell-возвращает"></a>
### Возвращает

int — отметка UO.Timer в десятых долях секунды от старта runtime. 0 — отметка ещё не установлена либо событие было в первую десятую секунды; это не миллисекунды и не календарное время.

<a name="uo-ticksspell-поведение"></a>
### Поведение

- Возвращает поле ticksSpell. Его обновляет успешно принятый Cast/CastAtTarget; это не автоматическое наблюдение всех ручных/серверных действий. Сама команда отметку не меняет.
- UO.Timer() - отметка вычисляет возраст в десятых секунды. Между разными runtime отметки не сравниваются.

<a name="uo-ticksspell-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ticksspell-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.TicksSpell();
UO.Print("TicksSpell: " + Convert.ToString(result));
```

<a name="uo-ticksspell-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает сохранённую отметку TicksSpell.

```csharp
var stamp = UO.TicksSpell();
UO.Print(stamp);
```

<a name="uo-ticksspell-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Возвращает поле ticksSpell. Его обновляет успешно принятый Cast/CastAtTarget; это не автоматическое наблюдение всех ручных/серверных действий. Сама команда отметку не меняет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksSpell();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksspell-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- UO.Timer() - отметка вычисляет возраст в десятых секунды. Между разными runtime отметки не сравниваются.

<a name="uo-ticksspell-spells--заклинания"></a>
### Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        var before = UO.TicksSpell();
        UO.Wait(250);
        var after = UO.TicksSpell();
        UO.Print(before = after);
        return null;
    }
}
```
