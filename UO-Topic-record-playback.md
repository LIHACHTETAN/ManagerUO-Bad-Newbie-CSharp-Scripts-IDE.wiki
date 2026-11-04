[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# Запис і повторення дій

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Запис підтримуваних дій та їх повторення. Які саме дії зберігаються й відтворюються, зазначено в описі відповідної команди.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Початок запису | [UO.SetRec](UO-Topic-record-playback#uosetrec-1) |
| Відтворення запису | [UO.UseRec](UO-Topic-record-playback#uouserec-1) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Запис

[UO.SetRec](UO-Topic-record-playback#uosetrec-1) · [UO.UseRec](UO-Topic-record-playback#uouserec-1)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.SetRec

[Параметри, результат та всі сценарії](UO-Topic-record-playback#uosetrec-1)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[Параметри, результат та всі сценарії](UO-Topic-record-playback#uouserec-1)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

## Повний опис команд

---

<a name="uo-setrec"></a>
## UO.SetRec

[Українська](UO-Topic-record-playback#uosetrec-1) · [Русский](RU-UO-Topic-record-playback#uosetrec-1) · [English](EN-UO-Topic-record-playback#uosetrec-1) · [Deutsch](DE-UO-Topic-record-playback#uosetrec-1) · [Français](FR-UO-Topic-record-playback#uosetrec-1) · [Italiano](IT-UO-Topic-record-playback#uosetrec-1) · [Español](ES-UO-Topic-record-playback#uosetrec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uosetrec-1) · [日本語](JA-UO-Topic-record-playback#uosetrec-1) · [한국어](KO-UO-Topic-record-playback#uosetrec-1)

<a name="uo-setrec-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetRec();
```

Готує запис наступної legacy-команди UO.

<a name="uo-setrec-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-setrec-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-setrec-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true. Наступний виклик того ж legacy-dispatcher, окрім SetRec/UseRec, серіалізує ім'я та аргументи до виконання команди, потім знімає прапор.
- Це не запис усіх дій мишею, будь-яких UO getters або серверних подій. Повторює лише одну команду підтримуваного legacy-dispatcher. Старе збереження стирається відразу.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.
- Запис зберігає види аргументів int, double, string, рекурсивний Array та void. Інші Object записуються як текст ToString; живий об'єкт/handle при повторі не відновлюється.
- RecordedAction — загальний стан профілю, а recordNextLegacyAction/replayingLegacyAction — private-поля цього InjectionApiUO. Тільки цей екземпляр записує свій наступний legacy-дзвінок. Інший скрипт може очистити або повторити загальний запис, але не витрачає прапор очікування на запис цього екземпляра.
- Зареєстровано лише SetRec() суворо без аргументів. Вона відразу очищає RecordedAction, тому remain() повертає 0 до запису наступної legacy-дії цим екземпляром; включення очікування запису не створює збережене дію. remain() тільки читає та не витрачає прапор очікування.

<a name="uo-setrec-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setrec-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="uo-setrec-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Готує запис наступної legacy-команди UO.

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="uo-setrec-2-явний-варіант--функція-сценарію"></a>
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

<a name="uo-setrec-3-повна-допоміжна-функція--клас-сценарію"></a>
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
<a name="uo-setrec-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userec"></a>
## UO.UseRec

[Українська](UO-Topic-record-playback#uouserec-1) · [Русский](RU-UO-Topic-record-playback#uouserec-1) · [English](EN-UO-Topic-record-playback#uouserec-1) · [Deutsch](DE-UO-Topic-record-playback#uouserec-1) · [Français](FR-UO-Topic-record-playback#uouserec-1) · [Italiano](IT-UO-Topic-record-playback#uouserec-1) · [Español](ES-UO-Topic-record-playback#uouserec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uouserec-1) · [日本語](JA-UO-Topic-record-playback#uouserec-1) · [한국어](KO-UO-Topic-record-playback#uouserec-1)

<a name="uo-userec-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UseRec();
```

Повторює збережену legacy-команду UO.

<a name="uo-userec-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-userec-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-userec-поведінка"></a>
### Поведінка

- TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірний запис – локальне повідомлення, дії немає. Допустимий запис викликає ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.
- Прапор replayingLegacyAction захищає повтор від запису самого себе і скидається `finally`, навіть при помилці. Запис не видаляється після повтору: UseRec можна викликати знову. Імена/serial дозволяються відповідно до збережених типів та поточного світу.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.
- Запис зберігає види аргументів int, double, string, рекурсивний Array та void. Інші Object записуються як текст ToString; живий об'єкт/handle при повторі не відновлюється.
- RecordedAction — загальний стан профілю, а recordNextLegacyAction/replayingLegacyAction — private-поля цього InjectionApiUO. Тільки цей екземпляр записує свій наступний legacy-дзвінок. Інший скрипт може очистити або повторити загальний запис, але не витрачає прапор очікування на запис цього екземпляра.

<a name="uo-userec-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-userec-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="uo-userec-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Повторює збережену legacy-команду UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="uo-userec-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірний запис – локальне повідомлення, дії немає. Допустимий запис викликає ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="uo-userec-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Прапор replayingLegacyAction захищає повтор від запису самого себе і скидається `finally`, навіть при помилці. Запис не видаляється після повтору: UseRec можна викликати знову. Імена/serial дозволяються відповідно до збережених типів та поточного світу.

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
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userec-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](Runtime-Helpers-7#injectionscriptruntimeinjectionapiuotrydeserializerecordedlegacyaction): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
