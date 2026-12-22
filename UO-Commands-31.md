# Команди UO 31

<a name="entry-api-uo-userec"></a>

[Українська](UO-Commands-31#entry-api-uo-userec) · [Русский](RU-UO-Commands-31#entry-api-uo-userec) · [English](EN-UO-Commands-24#entry-api-uo-userec) · [Deutsch](DE-UO-Commands-25#entry-api-uo-userec) · [Français](FR-UO-Commands-26#entry-api-uo-userec) · [Italiano](IT-UO-Commands-25#entry-api-uo-userec) · [Español](ES-UO-Commands-25#entry-api-uo-userec) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userec) · [日本語](JA-UO-Commands-28#entry-api-uo-userec) · [한국어](KO-UO-Commands-26#entry-api-uo-userec)

<a name="entry-api-uo-userec-uouserec"></a>
## UO.UseRec

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-userec-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UseRec();
```

Повторює збережену legacy-команду UO.

<a name="entry-api-uo-userec-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-userec-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-userec-поведінка"></a>
### Поведінка

- TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірний запис – локальне повідомлення, дії немає. Допустимий запис викликає ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.
- Прапор replayingLegacyAction захищає повтор від запису самого себе і скидається `finally`, навіть при помилці. Запис не видаляється після повтору: UseRec можна викликати знову. Імена/serial дозволяються відповідно до збережених типів та поточного світу.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.
- Запис зберігає види аргументів int, double, string, рекурсивний Array та void. Інші Object записуються як текст ToString; живий об'єкт/handle при повторі не відновлюється.
- RecordedAction — загальний стан профілю, а recordNextLegacyAction/replayingLegacyAction — private-поля цього InjectionApiUO. Тільки цей екземпляр записує свій наступний legacy-дзвінок. Інший скрипт може очистити або повторити загальний запис, але не витрачає прапор очікування на запис цього екземпляра.

<a name="entry-api-uo-userec-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-userec-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="entry-api-uo-userec-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Повторює збережену legacy-команду UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="entry-api-uo-userec-2-явний-варіант--функція-сценарію"></a>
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

<a name="entry-api-uo-userec-3-повна-допоміжна-функція--клас-сценарію"></a>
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
<a name="entry-api-uo-userec-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-A#helper-a8f7074a0b563cc9).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](Runtime-Helpers-7#helper-7815ddb7b91c6fe1): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-E#helper-e61e45c2b595e6b9): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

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


<a name="entry-api-uo-usesecondaryability"></a>

[Українська](UO-Commands-31#entry-api-uo-usesecondaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-usesecondaryability) · [English](EN-UO-Commands-24#entry-api-uo-usesecondaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usesecondaryability) · [Français](FR-UO-Commands-26#entry-api-uo-usesecondaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-usesecondaryability) · [Español](ES-UO-Commands-25#entry-api-uo-usesecondaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usesecondaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-usesecondaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-usesecondaryability)

<a name="entry-api-uo-usesecondaryability-uousesecondaryability"></a>
## UO.UseSecondaryAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-usesecondaryability-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UseSecondaryAbility();
```

Викликає додаткову здатність до зброї.

<a name="entry-api-uo-usesecondaryability-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-usesecondaryability-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-usesecondaryability-поведінка"></a>
### Поведінка

- UseSecondaryAbility передає GameActions.UseSecondaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
- GameActions перемикає біт вибору здатності 0x80. Вже обрана здатність посилає ID 0 та знімає вибір; інакше очищаються обидва біти вибору, посилається обраний ID, потім локально ставиться його біт. Тому повторний дзвінок може вимкнути здатність. Локальна зміна не означає успішного удару або підтвердження сервера.

<a name="entry-api-uo-usesecondaryability-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-usesecondaryability-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UseSecondaryAbility");
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Викликає додаткову здатність до зброї.

```csharp
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- UseSecondaryAbility передає GameActions.UseSecondaryAbility(_world) через Invoke. Повертається ознаки прийняття немає; активна здатність перевіряється окремо.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

<a name="entry-api-uo-usesecondaryability-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usesecondaryability-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-usesecondaryability-uousesecondaryability--uousesecondaryability"></a>
#### `UO.UseSecondaryAbility()` — `UO.UseSecondaryAbility()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6861951d616d7bd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](Runtime-Helpers-4#helper-4686b5dd3eb62057): `bridge.UseSecondaryAbility()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useselfpaperdollscroll"></a>

[Українська](UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useselfpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useselfpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useselfpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useselfpaperdollscroll)

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useselfpaperdollscroll-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UseSelfPaperdollScroll();
```

Використовує поточний персонаж, зазвичай відкриваючи paperdoll.

<a name="entry-api-uo-useselfpaperdollscroll-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-useselfpaperdollscroll-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-useselfpaperdollscroll-поведінка"></a>
### Поведінка

- ExecuteClientApiCompatibility викликає bridge.UseObject(bridge.Self). Немає окремого читання чи натискання елемента paperdoll; це звичайний запит UseObject для self.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-useselfpaperdollscroll-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useselfpaperdollscroll-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UseSelfPaperdollScroll");
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Використовує поточний персонаж, зазвичай відкриваючи paperdoll.

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteClientApiCompatibility викликає bridge.UseObject(bridge.Self). Немає окремого читання чи натискання елемента paperdoll; це звичайний запит UseObject для self.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useselfpaperdollscroll-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useselfpaperdollscroll-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll--uouseselfpaperdollscroll"></a>
#### `UO.UseSelfPaperdollScroll()` — `UO.UseSelfPaperdollScroll()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2ac8d003e9261d3a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useskill"></a>

[Українська](UO-Commands-31#entry-api-uo-useskill) · [Русский](RU-UO-Commands-31#entry-api-uo-useskill) · [English](EN-UO-Commands-24#entry-api-uo-useskill) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useskill) · [Français](FR-UO-Commands-26#entry-api-uo-useskill) · [Italiano](IT-UO-Commands-25#entry-api-uo-useskill) · [Español](ES-UO-Commands-25#entry-api-uo-useskill) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useskill) · [日本語](JA-UO-Commands-28#entry-api-uo-useskill) · [한국어](KO-UO-Commands-26#entry-api-uo-useskill)

<a name="entry-api-uo-useskill-uouseskill"></a>
## UO.UseSkill

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useskill-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.UseSkill(object? skillName);
```

Просить сервер застосувати навичку за назвою. Рівно один параметр: skillName. UO.UseSkill("Hiding") намагається приховати власного персонажа. Якщо потрібна мета, виберіть її ігровим прицілом або заздалегідь окремою командою WaitTargetObject.

<a name="entry-api-uo-useskill-параметри"></a>
### Параметри

- `skillName` - Обов'язковий рядок - точне англійське ім'я навички, наприклад "Hiding", "Anatomy" або "Meditation". Реєстр не важливий; пробіли та підкреслення автоматично не виправляються. Номер навички, serial, self, відстань, notoriety, maxZ та очікування сюди не передаються. [Всі імена](Skill-Catalog).

<a name="entry-api-uo-useskill-повернене-значення"></a>
### Повернене значення

int: 1/true — клієнт прийняв запит; 0/false - невідоме ім'я або локальна відмова. Це не успішний результат навички, зростання навички чи ознака скритності. Для скритності читайте Hidden(). Можна писати if UO.UseSkill("Hiding") { ... } або порівнювати з 1/true. Відсутній чи зайвий аргумент – помилка виклику.

<a name="entry-api-uo-useskill-поведінка"></a>
### Поведінка

- Єдина форма: UO.UseSkill(skillName). Другого та наступних параметрів немає. Пошук, ціль та очікування виконуються іншими командами.
- Hiding та Meditation не вимагають вибору іншого об'єкта. Не готуйте для них WaitTargetObject: черга, що залишилася, може відповісти наступному сторонньому прицілу.
- Анатомія використовує приціл. Викличте UseSkill("Anatomy") та виберіть персонажа мишкою. Для автоматичної відповіді спочатку виконайте WaitTargetObject, потім UseSkill: так не пропустіть швидку відповідь сервера.
- UseSkill не створює і не очищає чергу target. Якщо ви підготували відповідь, очистіть її CancelWaitTarget при відмові/тайм-ауті. Інші сценарії з прицілом не запускайте одночасно.
- Poisoning, Provocation та інші багатокрокові навички потребують окремої обробки додаткових цілей/інструментів. Один заздалегідь вибраний об'єкт не завершує будь-яку навичку.
- Назва у словнику не гарантує застосування без інструменту. Для видобутку потрібний інструмент; заклинання викликаються Cast. Правила та успішність визначає сервер.
- Прийнятий запит оновлює TicksSkill. Команда не чекає скритності, ефекту, підвищення навички або витрачання черги.

<a name="entry-api-uo-useskill-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useskill-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="entry-api-uo-useskill-1-сховатись-через-hiding--прямий-скрипт"></a>
#### 1. Сховатись через Hiding — прямий скрипт

**Параметри та порядок виконання:**

- Hiding – єдиний аргумент. UO.Wait(1000) дає час для відповіді; Hidden читає отриманий прапор. Повернення 1 у UseSkill ще не означає, що ви зникли.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-2-anatomy-з-окремо-підготовленою-метою--функція-сценарію"></a>
#### 2. Anatomy з окремо підготовленою метою – функція сценарію

**Параметри та порядок виконання:**

- Anatomy - єдиний параметр UseSkill; mobile відноситься до WaitTargetObject. ASC переводить hex-рядок GetSerial у число для перевірки діапазону. 1500 — мілісекунди очікування на прикладі. Finally прибирає чергу, що залишилася; результат Anatomy дивіться у грі.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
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
```

<a name="entry-api-uo-useskill-3-meditation-та-спостереження-за-маною---клас-сценарію"></a>
#### 3. Meditation та спостереження за маною - клас сценарію

**Параметри та порядок виконання:**

- Meditation викликається без мети. before зберігає колишню ману, 2000 - період спостереження. Зростання мани може мати інші причини; це не доказ медитації та не обіцянка фіксованої швидкості відновлення.

<a name="entry-api-uo-useskill-skills--навички"></a>
### Skills / Навички

[Skills/Навички](Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useskill-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useskill-uouseskillskillname--uouseskillstring"></a>
#### `UO.UseSkill(skillName)` — `UO.UseSkill(String)`

**Параметри:** `skillName` (String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](Runtime-Helpers-3#helper-3ebd18055033b48c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usetype"></a>

[Українська](UO-Commands-31#entry-api-uo-usetype) · [Русский](RU-UO-Commands-31#entry-api-uo-usetype) · [English](EN-UO-Commands-24#entry-api-uo-usetype) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usetype) · [Français](FR-UO-Commands-26#entry-api-uo-usetype) · [Italiano](IT-UO-Commands-25#entry-api-uo-usetype) · [Español](ES-UO-Commands-25#entry-api-uo-usetype) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usetype) · [日本語](JA-UO-Commands-28#entry-api-uo-usetype) · [한국어](KO-UO-Commands-26#entry-api-uo-usetype)

<a name="entry-api-uo-usetype-uousetype"></a>
## UO.UseType

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-usetype-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.UseType(object? @type);
int UO.UseType(object? @type, object? color);
int UO.UseType(object? @type, object? color, object? container);
int UO.UseType(object? @type, object? color, object? container, object? distance);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest, object? maxZ);
```

Знаходить один предмет потрібного graphic/type та застосовує його. Наприклад, випити зілля з рюкзака, відкрити поряд рюкзак або використовувати річ з вибраного контейнера. Персонажу ця команда не шукає та не переміщає. Якщо предмет вимагає приціл, ціль потрібно підготувати окремо.

<a name="entry-api-uo-usetype-параметри"></a>
### Параметри

- `type` - Graphic предмета: число або hex-рядок; наприклад 0x0F0C - тип лікувального зілля, 0x0E75 - рюкзака. Це не serial і не body персонажа. Негативне число або 0xFFFF дозволяють будь-який type; для осмисленої дії краще точний graphic.
- `color` — Hue предмета, за замовчуванням -1 (будь-який). Будь-яке негативне число або 0xFFFF знімає фільтр; 0 вибирає саме незабарвлену річ. Чи не notoriety і не колір тексту.
- `container` — За замовчуванням -1: свій рюкзак та завантажені вкладені контейнери. "my" означає те саме. "backpack" або явний serial контейнера задають корінь рекурсивного обходу. ground/"ground"/UO.Ground(), числові 0/1 позначають лише предмети світу. Self не є синонімом backpack; Використовуйте явний рюкзак. Невідомий/нульовий об'єктний аліас може дозволитися як рюкзак: контейнер, що передається, попередньо перевіряйте через Exists.
- `distance` - Максимальна геометрична дальність X/Y, не довжина шляху. За замовчуванням або за негативного аргументу - FindDistance. 0 означає ту ж клітину. У речей у контейнері клієнт враховує відстань до власника.
- `nearest` — За замовчуванням true: вибрати найближчу річ, при рівності менший serial. false: перший знайдений при обході без сортування. Чи не кількість предметів і не режим бігу.
- `maxZ` - Максимальна абсолютна різниця світової висоти Z з персонажем. За замовчуванням або за негативного аргументу - FindVertical. 0 вимагає однакову Z. Для речі у сумці використовується висота зовнішнього контейнера землі або персонажа-власника; внутрішні координати гампа не вважають світовими. Це фільтр висоти, не перевірка прохідності чи лінії огляду.

<a name="entry-api-uo-usetype-повернене-значення"></a>
### Повернене значення

int — serial предмета, для якого викликаний UseObject; 0, якщо збігів немає. Навіть реєстрація з ReturnKind object? фактично повертає число. Це не true/false і не підтвердження застосування сервером: перевіряйте used != 0, а не used == true. Для успіху ефекту потрібна окрема перевірка стану, вмісту чи журналу.

<a name="entry-api-uo-usetype-поведінка"></a>
### Поведінка

- Від 1 до 6 аргументів. Щоб встановити дальність, вкажіть також color і container. Щоб встановити maxZ, заповніть усі шість позицій. Масив type, маска через | та додаткових цілей цією командою не приймаються.
- Звичайні форми з int/string та розширені форми використовують CompactUseType: тільки items, Ignore, відстань та висота; контейнери обходяться рекурсивно вже завантаженим вмістом. Контейнер для завантаження автоматично не відкривається. FindItem/FindCount/GetFoundItems цією гілкою не оновлюються.
- Висота спільних власників та контейнерів обчислюється один раз за виклик, щоб не повторювати обхід для кожної стопки. Циклічний або надмірно глибокий ланцюжок контейнерів (128 ланок без знайденого кореня) не використовується як збіг по висоті.
- Збережена загальна сумісна реєстрація двох object?: вона спрямовує виклик у bridge.UseType, який використовує FindType по рюкзаку, що оновлює Find* та вибирає перший результат. Для передбачуваної компактної форми використовуйте int/string, а не неявні перетворення невідповідних видів значень.
- UseObject відправляє дію застосування, але команда не чекає на target, зцілення, випивання, відкриття вікна або серверної відмови. Дальність пошуку не розширює допустиму сервером дальність використання.
- За відсутності збігу компактна форма друкує повідомлення та повертає 0. За відсутності персонажа/зв'язку результат слід вважати дозволом на дію. Для точного ID використовуйте [UO.UseObject](UO-Commands-30#entry-api-uo-useobject).

<a name="entry-api-uo-usetype-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-usetype-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.UseType(0x0F0C);
UO.Print("UseType: " + Convert.ToString(result));
```

<a name="entry-api-uo-usetype-1-застосувати-лікувальне-зілля-з-рюкзака--прямий-скрипт"></a>
#### 1. Застосувати лікувальне зілля з рюкзака – прямий скрипт

**Параметри та порядок виконання:**

- 0x0F0C - приклад стандартного типу лікувального зілля. Сервер може відхилити дію через стан персонажа, затримки чи власних правил. Колір та дальність окремо не задані: діють defaults.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-2-відкрити-найближчий-рюкзак-на-землі-в-межах-двох-клітин--функція-сценарію"></a>
#### 2. Відкрити найближчий рюкзак на землі в межах двох клітин – функція сценарію

**Параметри та порядок виконання:**

- 0x0E75 - type рюкзака, - 1 - будь-який hue, ground - предмети світу. 2 — клітини X/Y, true — найближчий, 4 — різниця Z. Повернення bag — ID. Доступ до вмісту визначає сервер; команда не вибирає рюкзак.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-3-використовувати-предмет-із-заздалегідь-вибраного-контейнера--клас-сценарію"></a>
#### 3. Використовувати предмет із заздалегідь вибраного контейнера – клас сценарію

**Параметри та порядок виконання:**

- itemType - graphic речі, source - окремий serial контейнера. Помічник повертає serial/0 так само, як UseType. Навіть знайдену річ сервер може забороняти використовувати із чужого чи віддаленого контейнера.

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usetype-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-usetype-uousetypetype--uousetypeinteger"></a>
#### `UO.UseType(type)` — `UO.UseType(Integer)`

**Параметри:** `type` (Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-D#helper-d554c24c718b2f64).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, -1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```

<a name="entry-api-uo-usetype-uousetypetype--uousetypestring"></a>
#### `UO.UseType(type)` — `UO.UseType(String)`

**Параметри:** `type` (Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-C#helper-cad298ba9bb0c0ae).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-D#helper-d554c24c718b2f64): `UseType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeanyany"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Any,Any)`

**Параметри:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Результат:** `int` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-810b98a09b752bc9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](Runtime-Helpers-4#helper-4cef1158a04f6ad1): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,Integer)`

**Параметри:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-6#helper-6a4068436c7d1372).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(new[] { new InjectionValue(type), new InjectionValue(color) })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,String)`

**Параметри:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-F#helper-f2568455b9f36ecf).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,Integer)`

**Параметри:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-4#helper-4664712bde2ea54b).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,String)`

**Параметри:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-8#helper-8a0726e6499cc3df).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color-container--uousetypeanyanyany"></a>
#### `UO.UseType(type, color, container)` — `UO.UseType(Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `container` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance--uousetypeanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance)` — `UO.UseType(Any,Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest--uousetypeanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest)` — `UO.UseType(Any,Any,Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest-maxz--uousetypeanyanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest, maxZ)` — `UO.UseType(Any,Any,Any,Any,Any,Any)`

**Параметри:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usevirtue"></a>

[Українська](UO-Commands-31#entry-api-uo-usevirtue) · [Русский](RU-UO-Commands-31#entry-api-uo-usevirtue) · [English](EN-UO-Commands-24#entry-api-uo-usevirtue) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usevirtue) · [Français](FR-UO-Commands-26#entry-api-uo-usevirtue) · [Italiano](IT-UO-Commands-25#entry-api-uo-usevirtue) · [Español](ES-UO-Commands-25#entry-api-uo-usevirtue) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usevirtue) · [日本語](JA-UO-Commands-28#entry-api-uo-usevirtue) · [한국어](KO-UO-Commands-26#entry-api-uo-usevirtue)

<a name="entry-api-uo-usevirtue-uousevirtue"></a>
## UO.UseVirtue

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-usevirtue-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.UseVirtue(object? virtueName);
```

Запитує застосування чесноти.

<a name="entry-api-uo-usevirtue-параметри"></a>
### Параметри

- `virtueName` — Ім'я honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality без урахування регістру, з видаленням крайніх прогалин, або double-текст ID 1..8.

<a name="entry-api-uo-usevirtue-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 — допустимий ID 1..8 відправлений через Send_InvokeVirtueRequest; 0 — невідоме ім'я/невірний ID. Це не є підтвердженням ефекту сервера.

<a name="entry-api-uo-usevirtue-поведінка"></a>
### Поведінка

- Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.
- Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це визначає сервер.

<a name="entry-api-uo-usevirtue-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-usevirtue-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.UseVirtue("Honor");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-usevirtue-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує застосування чесноти.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

<a name="entry-api-uo-usevirtue-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

<a name="entry-api-uo-usevirtue-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це визначає сервер.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usevirtue-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-usevirtue-uousevirtuevirtuename--uousevirtueany"></a>
#### `UO.UseVirtue(virtueName)` — `UO.UseVirtue(Any)`

**Параметри:** `virtueName` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-4b1bdd32ce5382e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useworldobject"></a>

[Українська](UO-Commands-31#entry-api-uo-useworldobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useworldobject) · [English](EN-UO-Commands-24#entry-api-uo-useworldobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-useworldobject) · [Français](FR-UO-Commands-26#entry-api-uo-useworldobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useworldobject) · [Español](ES-UO-Commands-25#entry-api-uo-useworldobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useworldobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useworldobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useworldobject)

<a name="entry-api-uo-useworldobject-uouseworldobject"></a>
## UO.UseWorldObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-useworldobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UseWorldObject(object? serialOrName);
```

Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.

<a name="entry-api-uo-useworldobject-параметри"></a>
### Параметри

- `serialOrName` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="entry-api-uo-useworldobject-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-useworldobject-поведінка"></a>
### Поведінка

- У metadata зареєстрована прямо на UserObject. Це звичайне використання serial, а не пошук у всьому серверному світі.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-useworldobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-useworldobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UseWorldObject");
UO.UseWorldObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useworldobject-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseWorldObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useworldobject-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- У metadata зареєстрована прямо на UserObject. Це звичайне використання serial, а не пошук у всьому серверному світі.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseWorldObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useworldobject-3-повна-допоміжна-функція--клас-сценарію"></a>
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
            UO.UseWorldObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useworldobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-useworldobject-uouseworldobjectserialorname--uouseworldobjectany"></a>
#### `UO.UseWorldObject(serialOrName)` — `UO.UseWorldObject(Any)`

**Параметри:** `serialOrName` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userobject"></a>

[Українська](UO-Commands-31#entry-api-uo-userobject) · [Русский](RU-UO-Commands-31#entry-api-uo-userobject) · [English](EN-UO-Commands-24#entry-api-uo-userobject) · [Deutsch](DE-UO-Commands-26#entry-api-uo-userobject) · [Français](FR-UO-Commands-26#entry-api-uo-userobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-userobject) · [Español](ES-UO-Commands-25#entry-api-uo-userobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userobject) · [日本語](JA-UO-Commands-28#entry-api-uo-userobject) · [한국어](KO-UO-Commands-26#entry-api-uo-userobject)

<a name="entry-api-uo-userobject-uouserobject"></a>
## UO.UserObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-userobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.UserObject(object? serialOrName);
```

Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.

<a name="entry-api-uo-userobject-параметри"></a>
### Параметри

- `serialOrName` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="entry-api-uo-userobject-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-userobject-поведінка"></a>
### Поведінка

- Той самий шлях використання, що UO.UseWorldObject. Команда не створює об'єкт користувача і не додає ім'я AddObject.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

<a name="entry-api-uo-userobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-userobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.UserObject");
UO.UserObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-userobject-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Дозволяє serialOrName через GetObject і викликає UseObject. Рядкове ім'я - аліас об'єкта, не ім'я graphic/type.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UserObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userobject-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Той самий шлях використання, що UO.UseWorldObject. Команда не створює об'єкт користувача і не додає ім'я AddObject.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UserObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userobject-3-повна-допоміжна-функція--клас-сценарію"></a>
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
            UO.UserObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-userobject-uouserobjectserialorname--uouserobjectany"></a>
#### `UO.UserObject(serialOrName)` — `UO.UserObject(Any)`

**Параметри:** `serialOrName` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UserObject`](Runtime-Helpers-5#helper-52925042db245568).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(serialOrName))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serialOrName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UserObject(InjectionValue serialOrName)

            => UseObject(GetObject(serialOrName));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userstaticexists"></a>

[Українська](UO-Commands-31#entry-api-uo-userstaticexists) · [Русский](RU-UO-Commands-31#entry-api-uo-userstaticexists) · [English](EN-UO-Commands-24#entry-api-uo-userstaticexists) · [Deutsch](DE-UO-Commands-26#entry-api-uo-userstaticexists) · [Français](FR-UO-Commands-26#entry-api-uo-userstaticexists) · [Italiano](IT-UO-Commands-25#entry-api-uo-userstaticexists) · [Español](ES-UO-Commands-25#entry-api-uo-userstaticexists) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userstaticexists) · [日本語](JA-UO-Commands-28#entry-api-uo-userstaticexists) · [한국어](KO-UO-Commands-26#entry-api-uo-userstaticexists)

<a name="entry-api-uo-userstaticexists-uouserstaticexists"></a>
## UO.UserStaticExists

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-userstaticexists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.UserStaticExists(object? id);
```

Перевіряє наявність ID у користувацьких static-записах.

<a name="entry-api-uo-userstaticexists-параметри"></a>
### Параметри

- `id` — int ID AddUserStatic; не graphic/type і не serial.

<a name="entry-api-uo-userstaticexists-повернене-значення"></a>
### Повернене значення

Числовий прапор "int": "1" - ключ є в state. "UserStatics", "0" - відсутній.

<a name="entry-api-uo-userstaticexists-поведінка"></a>
### Поведінка

- Перевіряється лише ContainsKey у runtime-словнику. Вигляд об'єкта на карті, успішне створення bridge-об'єкта та серверний світ не перевіряються.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.
- Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області. Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-userstaticexists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-userstaticexists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.UserStaticExists(1);
UO.Print("UserStaticExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-userstaticexists-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Перевіряє наявність ID у користувацьких static-записах.

```csharp
UO.Print(UO.UserStaticExists(1));
```

<a name="entry-api-uo-userstaticexists-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Перевіряється лише ContainsKey у runtime-словнику. Вигляд об'єкта на карті, успішне створення bridge-об'єкта та серверний світ не перевіряються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-userstaticexists-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userstaticexists-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-userstaticexists-uouserstaticexistsid--uouserstaticexistsany"></a>
#### `UO.UserStaticExists(id)` — `UO.UserStaticExists(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UserStaticExists`](Runtime-Helpers-E#helper-ea378349ef2393b3).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-vendormenu"></a>

[Українська](UO-Commands-31#entry-api-uo-vendormenu) · [Русский](RU-UO-Commands-31#entry-api-uo-vendormenu) · [English](EN-UO-Commands-24#entry-api-uo-vendormenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-vendormenu) · [Français](FR-UO-Commands-26#entry-api-uo-vendormenu) · [Italiano](IT-UO-Commands-25#entry-api-uo-vendormenu) · [Español](ES-UO-Commands-25#entry-api-uo-vendormenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-vendormenu) · [日本語](JA-UO-Commands-28#entry-api-uo-vendormenu) · [한국어](KO-UO-Commands-26#entry-api-uo-vendormenu)

<a name="entry-api-uo-vendormenu-uovendormenu"></a>
## UO.VendorMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-vendormenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

Використовує продавця або реєструє постійне menu hook.

<a name="entry-api-uo-vendormenu-параметри"></a>
### Параметри

- `vendor` — Форма з одним аргументом: serial/аліас об'єкта продавця.
- `menu` — Форма з двома аргументами: заголовок та елемент menu, обидва як текст. Це інша операція; перший аргумент не serial.
- `choice` — Форма з двома аргументами: заголовок та елемент menu, обидва як текст. Це інша операція; перший аргумент не serial.

<a name="entry-api-uo-vendormenu-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-vendormenu-поведінка"></a>
### Поведінка

- Один аргумент викликає bridge. UseObject. Два аргументи викликають bridge. AddMenuHook (menu, choice, true), де true означає повторюваний hook.
- Один аргумент використовує об’єкт продавця. Два аргументи лише реєструють повторювану автовідповідь до завершення власника або явного скасування; автоматичної купівлі чи продажу немає. Саме меню надсилає сервер.
- Вибирається перше відкрите меню та перший пункт, текст яких містить відповідні підрядки без урахування регістру. Порожній рядок підходить до будь-якого тексту; число як текст є підрядком, а не індексом. Успішний вибір надсилає відповідь і закриває меню. Одноразове правило витрачається після вибору, повторюване може спрацювати знову; обидва припиняють дію після завершення власника або явного скасування.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-vendormenu-час-життя-автовідповідей"></a>
### Час життя автовідповідей

Створене скриптом правило належить його запуску та поточній іменованій фоновій процедурі. Stop, нормальне завершення або необроблений виняток власника автоматично припиняють дію його правил.

`UO.WaitMenu` витрачає кожне правило після успішного вибору. `UO.AutoMenu` та `UO.VendorMenu` з двома аргументами можуть відповідати повторно лише доки власник активний. «Постійне» означає повторюване протягом цього часу життя.

Зупинка фонової процедури зберігає правила основної процедури, інших скриптів і ручні налаштування консолі. `UO.CancelMenu()` залишається явним очищенням усіх автовідповідей цього клієнта; не додавайте його у `finally` для очищення власника.

`UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`.

У прикладах із реєстрацією `UO.Wait(10000)` залишає власника активним на час очікування 10 секунд. Цей виклик не відкриває меню: протягом цього часу відкрийте потрібний ігровий об’єкт. Після завершення невикористане правило припиняє дію.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-vendormenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-vendormenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="entry-api-uo-vendormenu-1-прямий-виклик--прямий-скрипт"></a>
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

<a name="entry-api-uo-vendormenu-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Один аргумент викликає bridge. UseObject. Два аргументи викликають bridge. AddMenuHook (menu, choice, true), де true означає повторюваний hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    // Залишаємо власника активним під час очікування меню.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-vendormenu-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Форма з двома аргументами відповідає повторно лише доки її власник активний. Меню надсилає сервер; команда не виконує купівлю чи продаж.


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
        // Залишаємо власника активним під час очікування меню.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-vendormenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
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

<a name="entry-api-uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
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


<a name="entry-api-uo-version"></a>

[Українська](UO-Commands-31#entry-api-uo-version) · [Русский](RU-UO-Commands-31#entry-api-uo-version) · [English](EN-UO-Commands-24#entry-api-uo-version) · [Deutsch](DE-UO-Commands-26#entry-api-uo-version) · [Français](FR-UO-Commands-26#entry-api-uo-version) · [Italiano](IT-UO-Commands-25#entry-api-uo-version) · [Español](ES-UO-Commands-26#entry-api-uo-version) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-version) · [日本語](JA-UO-Commands-28#entry-api-uo-version) · [한국어](KO-UO-Commands-26#entry-api-uo-version)

<a name="entry-api-uo-version-uoversion"></a>
## UO.Version

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-version-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Version();
```

Друкує назву та версію runtime продукту.

<a name="entry-api-uo-version-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-version-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-version-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias виводить bridge.RuntimeProductName та bridge.RuntimeProductVersion через SystemMessage. Це рядок у журналі, який не повертається номер версії.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

<a name="entry-api-uo-version-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-version-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="entry-api-uo-version-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Друкує назву та версію runtime продукту.

```csharp
UO.Version();
```

<a name="entry-api-uo-version-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias виводить bridge.RuntimeProductName та bridge.RuntimeProductVersion через SystemMessage. Це рядок у журналі, який не повертається номер версії.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="entry-api-uo-version-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-version-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-version-uoversion--uoversion"></a>
#### `UO.Version()` — `UO.Version()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-00ae4218cfb47a48).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-viewrange"></a>

<a name="entry-api-uo-viewrange-uo-viewrange"></a>
<a name="entry-api-uo-viewrange-uoviewrange"></a>
## UO.ViewRange

[Код точки входу](Runtime-Entry-Points#entry-uo-viewrange)

[Українська](UO-Topic-gameplay-settings#uo-viewrange) · [English](EN-UO-Topic-gameplay-settings#uo-viewrange) · [Русский](RU-UO-Topic-gameplay-settings#uo-viewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-viewrange) · [Français](FR-UO-Topic-gameplay-settings#uo-viewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uo-viewrange) · [Español](ES-UO-Topic-gameplay-settings#uo-viewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-viewrange) · [日本語](JA-UO-Topic-gameplay-settings#uo-viewrange) · [한국어](KO-UO-Topic-gameplay-settings#uo-viewrange)

<a name="entry-api-uo-viewrange-uo-viewrange-signatures"></a>
<a name="entry-api-uo-viewrange-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="entry-api-uo-viewrange-uo-viewrange-purpose"></a>
<a name="entry-api-uo-viewrange-призначення"></a>
### Призначення

Без параметрів читає; один параметр змінює — запитана дальність видимості.

<a name="entry-api-uo-viewrange-uo-viewrange-parameters"></a>
<a name="entry-api-uo-viewrange-параметри"></a>
### Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `int` | запитана дальність видимості. клітини світу. Значення обмежується діапазоном 5…24. |

Немає параметрів. → getter.

<a name="entry-api-uo-viewrange-uo-viewrange-returns"></a>
<a name="entry-api-uo-viewrange-повернене-значення"></a>
### Повернене значення

`int` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `18`.

<a name="entry-api-uo-viewrange-uo-viewrange-ownership"></a>
<a name="entry-api-uo-viewrange-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-viewrange-uo-viewrange-behavior"></a>
<a name="entry-api-uo-viewrange-реальна-поведінка"></a>
### Реальна поведінка

Надсилається запит дальності `0xC8`: максимум GUI-дальності, активних скриптів та явно заданої дальності чату. Завершення власника звільняє його запит. Відповідь сервера обмежує збереження об’єктів, не переписуючи запити GUI/скрипта. `FindDistance` — окрема настройка.

`BadNewbieGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

У Rev 13 прозорість персонажів, наземних предметів і будівель плавно змінюється на межі огляду за проміжною позицією камери. `World.AttachEquipment` зберігає спорядження до появи власника. `WorldViewFade.Opacity` визначає прозорість під час малювання. Скрипти одразу отримують оброблені дані світу й використовують свій `FindDistance`.

<a name="entry-api-uo-viewrange-uo-viewrange-examples"></a>
<a name="entry-api-uo-viewrange-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="entry-api-uo-viewrange-uo-viewrange-chat"></a>
<a name="entry-api-uo-viewrange-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,ViewRange
,ViewRange 22
```

<a name="entry-api-uo-viewrange-uo-viewrange-related"></a>
<a name="entry-api-uo-viewrange-повязані-команди"></a>
### Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)


<a name="entry-api-uo-waitforclienttargetresponse"></a>

[Українська](UO-Commands-31#entry-api-uo-waitforclienttargetresponse) · [Русский](RU-UO-Commands-31#entry-api-uo-waitforclienttargetresponse) · [English](EN-UO-Commands-24#entry-api-uo-waitforclienttargetresponse) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [Français](FR-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [Italiano](IT-UO-Commands-25#entry-api-uo-waitforclienttargetresponse) · [Español](ES-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitforclienttargetresponse) · [日本語](JA-UO-Commands-28#entry-api-uo-waitforclienttargetresponse) · [한국어](KO-UO-Commands-26#entry-api-uo-waitforclienttargetresponse)

<a name="entry-api-uo-waitforclienttargetresponse-uowaitforclienttargetresponse"></a>
## UO.WaitForClientTargetResponse

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waitforclienttargetresponse-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.WaitForClientTargetResponse(object? maxWaitTimeMS);
```

Чекає на завершення локального вибору ClientRequestObjectTarget/ClientRequestTileTarget.

<a name="entry-api-uo-waitforclienttargetresponse-параметри"></a>
### Параметри

- `maxWaitTimeMS` — Максимальний час у мілісекундах. 0 та негативні значення дають одну перевірку, без нескінченного очікування.

<a name="entry-api-uo-waitforclienttargetresponse-повернене-значення"></a>
### Повернене значення

int 1 — відповідь вже отримана, у тому числі скасування; 0 - закінчився тайм-аут. При 1 все одно перевіряйте довжину ClientTargetResponse. При 0 сам курсор не закривається автоматично.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-waitforclienttargetresponse-поведінка"></a>
### Поведінка

- Штатний рушій продовжує очікування за сигналом зміни стану цілі. Зупинка скрипту перериває очікування.
- Без попереднього ClientRequest* новий вибір не розпочинається.

<a name="entry-api-uo-waitforclienttargetresponse-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waitforclienttargetresponse-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.WaitForClientTargetResponse(5000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitforclienttargetresponse-1-вибрати-предмет-чи-персонажа---прямий-скрипт"></a>
#### 1. Вибрати предмет чи персонажа - прямий скрипт

**Параметри та порядок виконання:**

- 5000 - тайм-аут очікування кліка в мілісекундах. Новий запит скидає попередній результат.
- Масив із п'яти полів означає обраний об'єкт. result[0] - serial, а не type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitforclienttargetresponse-2-прочитати-координати-вибраного-тайла--функція-сценарію"></a>
#### 2. Прочитати координати вибраного тайла – функція сценарію

**Параметри та порядок виконання:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. У тайла світу serial result[0] дорівнює 0.
- Тип, координати та serial - окремі поля. Індексу статичного шару у цьому масиві немає.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitforclienttargetresponse-3-відокремити-тайм-аут-від-повної-структури-відповіді--клас-сценарію"></a>
#### 3. Відокремити тайм-аут від повної структури відповіді – клас сценарію

**Параметри та порядок виконання:**

- Тайм-аут задається у мілісекундах. Успішне очікування означає відповідь, зміст якої треба перевірити окремо.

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
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitforclienttargetresponse-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waitforclienttargetresponse-uowaitforclienttargetresponsemaxwaittimems--uowaitforclienttargetresponseany"></a>
#### `UO.WaitForClientTargetResponse(maxWaitTimeMS)` — `UO.WaitForClientTargetResponse(Any)`

**Параметри:** `maxWaitTimeMS` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-20001757852bc73e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitgumpcheck"></a>

[Українська](UO-Commands-31#entry-api-uo-waitgumpcheck) · [Русский](RU-UO-Commands-31#entry-api-uo-waitgumpcheck) · [English](EN-UO-Commands-24#entry-api-uo-waitgumpcheck) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitgumpcheck) · [Français](FR-UO-Commands-26#entry-api-uo-waitgumpcheck) · [Italiano](IT-UO-Commands-25#entry-api-uo-waitgumpcheck) · [Español](ES-UO-Commands-26#entry-api-uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpcheck) · [日本語](JA-UO-Commands-28#entry-api-uo-waitgumpcheck) · [한국어](KO-UO-Commands-26#entry-api-uo-waitgumpcheck)

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheck"></a>
## UO.WaitGumpCheck

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waitgumpcheck-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitGumpCheck(object? index, object? state);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2);
void UO.WaitGumpCheck(object? index, object? state, object? index2, object? state2, object? index3, object? state3);
```

Змінює до трьох полів checkbox у поточного gump.

<a name="entry-api-uo-waitgumpcheck-параметри"></a>
### Параметри

- `index` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `index2` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `index3` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `state` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `state2` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `state3` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.

<a name="entry-api-uo-waitgumpcheck-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-waitgumpcheck-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias проходить аргументи по парах і для кожної викликає SetGumpValue(-1, "checkbox", selector, value). Усі зареєстровані форми — 2, 4 або 6 аргументів.
- Назва UO.Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

<a name="entry-api-uo-waitgumpcheck-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waitgumpcheck-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="entry-api-uo-waitgumpcheck-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює до трьох полів checkbox у поточного gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpcheck-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias проходить аргументи по парах і для кожної викликає SetGumpValue(-1, "checkbox", selector, value). Усі зареєстровані форми — 2, 4 або 6 аргументів.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpcheck-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Назва UO.Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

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
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitgumpcheck-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state--uowaitgumpcheckanyany"></a>
#### `UO.WaitGumpCheck(index, state)` — `UO.WaitGumpCheck(Any,Any)`

**Параметри:** `index` (Any), `state` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2--uowaitgumpcheckanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2)` — `UO.WaitGumpCheck(Any,Any,Any,Any)`

**Параметри:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpcheck-uowaitgumpcheckindex-state-index2-state2-index3-state3--uowaitgumpcheckanyanyanyanyanyany"></a>
#### `UO.WaitGumpCheck(index, state, index2, state2, index3, state3)` — `UO.WaitGumpCheck(Any,Any,Any,Any,Any,Any)`

**Параметри:** `index` (Any), `state` (Any), `index2` (Any), `state2` (Any), `index3` (Any), `state3` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#helper-b7ec0a930ff0afa7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitgumpcheck":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitgumpentry"></a>

[Українська](UO-Commands-31#entry-api-uo-waitgumpentry) · [Русский](RU-UO-Commands-31#entry-api-uo-waitgumpentry) · [English](EN-UO-Commands-24#entry-api-uo-waitgumpentry) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitgumpentry) · [Français](FR-UO-Commands-26#entry-api-uo-waitgumpentry) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitgumpentry) · [Español](ES-UO-Commands-26#entry-api-uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitgumpentry) · [日本語](JA-UO-Commands-28#entry-api-uo-waitgumpentry) · [한국어](KO-UO-Commands-27#entry-api-uo-waitgumpentry)

<a name="entry-api-uo-waitgumpentry-uowaitgumpentry"></a>
## UO.WaitGumpEntry

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waitgumpentry-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitGumpEntry(object? index, object? text);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2);
void UO.WaitGumpEntry(object? index, object? text, object? index2, object? text2, object? index3, object? text3);
```

Змінює до трьох полів текстовогоцентру у поточного gump.

<a name="entry-api-uo-waitgumpentry-параметри"></a>
### Параметри

- `index` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `index2` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `index3` - int ID елемента або нульовий індекс, як у SetGump. Аргументи йдуть парами: selector, value.
- `text` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `text2` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `text3` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.

<a name="entry-api-uo-waitgumpentry-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-waitgumpentry-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias проходить аргументи по парах і для кожної викликає SetGumpValue(-1, "textentry", selector, value). Усі зареєстровані форми — 2, 4 або 6 аргументів.
- Назва UO.Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

<a name="entry-api-uo-waitgumpentry-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waitgumpentry-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="entry-api-uo-waitgumpentry-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює до трьох полів текстовогоцентру у поточного gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpentry-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias проходить аргументи по парах і для кожної викликає SetGumpValue(-1, "textentry", selector, value). Усі зареєстровані форми — 2, 4 або 6 аргументів.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitgumpentry-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Назва UO.Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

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
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitgumpentry-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text--uowaitgumpentryanyany"></a>
#### `UO.WaitGumpEntry(index, text)` — `UO.WaitGumpEntry(Any,Any)`

**Параметри:** `index` (Any), `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2--uowaitgumpentryanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2)` — `UO.WaitGumpEntry(Any,Any,Any,Any)`

**Параметри:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a name="entry-api-uo-waitgumpentry-uowaitgumpentryindex-text-index2-text2-index3-text3--uowaitgumpentryanyanyanyanyanyany"></a>
#### `UO.WaitGumpEntry(index, text, index2, text2, index3, text3)` — `UO.WaitGumpEntry(Any,Any,Any,Any,Any,Any)`

**Параметри:** `index` (Any), `text` (Any), `index2` (Any), `text2` (Any), `index3` (Any), `text3` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-1#helper-13f003c9fc271734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitjournalline"></a>

[Українська](UO-Commands-31#entry-api-uo-waitjournalline) · [Русский](RU-UO-Commands-31#entry-api-uo-waitjournalline) · [English](EN-UO-Commands-24#entry-api-uo-waitjournalline) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitjournalline) · [Français](FR-UO-Commands-26#entry-api-uo-waitjournalline) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitjournalline) · [Español](ES-UO-Commands-26#entry-api-uo-waitjournalline) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitjournalline) · [日本語](JA-UO-Commands-28#entry-api-uo-waitjournalline) · [한국어](KO-UO-Commands-27#entry-api-uo-waitjournalline)

<a name="entry-api-uo-waitjournalline-uowaitjournalline"></a>
## UO.WaitJournalLine

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waitjournalline-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.WaitJournalLine(object? startTime, object? str, object? maxWaitTimeMS);
```

Очікує відповідне повідомлення у локальному журналі.

<a name="entry-api-uo-waitjournalline-параметри"></a>
### Параметри

- `startTime` — Обов'язкова початкова мітка: int Now() у мілісекундах, 0 — початок виконання. Також приймається double OLE date з LineTime (сучасні дати 20000…100000 днів). Цілі 20000…100000 завжди мілісекунди, не дата. Не передавайте вік запису.
- `str` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон. Пошук без урахування регістру.
- `maxWaitTimeMS` — Обов'язковий int тайм-аут у мілісекундах; позитивне значення обмежує очікування, 0 означає чекати без обмеження. Негативні значення обмежуються 0. Зупинка скрипта перериває очікування.

<a name="entry-api-uo-waitjournalline-повернене-значення"></a>
### Повернене значення

bool — true при знайденому тексті, false при позитивному тайм-ауті без збігу. Це не індекс та не кількість. У скрипті логічні значення також можуть відображатися як 1/0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-waitjournalline-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Очікує текст у звичайному або системному журналі. Початкову межу пошуку визначає відмітка `startTime`. Тайм-аут вимірюється за минулим часом і не залежить від змін системного годинника. Клієнт прокидається після зміни журналу, а резервне опитування чекає до 25 мс і враховує залишок тайм-ауту.
- Для фільтру лише системних рядків використовуйте WaitJournalLineSystem.

<a name="entry-api-uo-waitjournalline-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waitjournalline-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.WaitJournalLine(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitjournalline-1-очікування-після-збереженої-мітки--прямий-скрипт"></a>
#### 1. Очікування після збереженої мітки – прямий скрипт

**Параметри та порядок виконання:**

- started – кордон до очікування. 3000 - максимум очікування в мілісекундах. Шаблон містить два результати.
- false - текст не знайдено за цей термін; сервер міг використовувати інше формулювання.

```csharp
var started = Now();
var found = UO.WaitJournalLine(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournalline-2-коротка-перевірка-з-початку-виконання--функція-сценарію"></a>
#### 2. Коротка перевірка з початку виконання – функція сценарію

**Параметри та порядок виконання:**

- 0 - початок runtime, а не відключення тайм-ауту. 100 - тайм-аут.
- Знайдений рядок може перебувати в журналі до виклику.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLine(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournalline-3-календарна-межа-вибраного-рядка--клас-сценарію"></a>
#### 3. Календарна межа вибраного рядка – клас сценарію

**Параметри та порядок виконання:**

- stamp зберігає double LineTime без Convert.ToInt32/Convert.ToString: це календарна дата, не Now(). 1500 - мілісекунди очікування.
- Кордон вмикається. Вибраний рядок сам може підійти, якщо містить відповідь.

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLine(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-waitjournalline-uo-waitjournalline-execution"></a>
<a name="entry-api-uo-waitjournalline-виконання-в-рушії"></a>
### Виконання в рушії

- [`WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd). Очікує текст у звичайному або системному журналі. Початкову межу пошуку визначає відмітка `startTime`. Тайм-аут вимірюється за минулим часом і не залежить від змін системного годинника. Клієнт прокидається після зміни журналу, а резервне опитування чекає до 25 мс і враховує залишок тайм-ауту.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitjournalline-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waitjournalline-uowaitjournallinestarttime-str-maxwaittimems--uowaitjournallineanyanyany"></a>
#### `UO.WaitJournalLine(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLine(Any,Any,Any)`

**Параметри:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-911c15a87399e5ef).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, false)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitjournalline": return WaitJournalLine(arguments, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitjournallinesystem"></a>

[Українська](UO-Commands-31#entry-api-uo-waitjournallinesystem) · [Русский](RU-UO-Commands-31#entry-api-uo-waitjournallinesystem) · [English](EN-UO-Commands-24#entry-api-uo-waitjournallinesystem) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Français](FR-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [Español](ES-UO-Commands-26#entry-api-uo-waitjournallinesystem) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitjournallinesystem) · [日本語](JA-UO-Commands-28#entry-api-uo-waitjournallinesystem) · [한국어](KO-UO-Commands-27#entry-api-uo-waitjournallinesystem)

<a name="entry-api-uo-waitjournallinesystem-uowaitjournallinesystem"></a>
## UO.WaitJournalLineSystem

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waitjournallinesystem-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.WaitJournalLineSystem(object? startTime, object? str, object? maxWaitTimeMS);
```

Очікує відповідне повідомлення з ім'ям автора System.

<a name="entry-api-uo-waitjournallinesystem-параметри"></a>
### Параметри

- `startTime` — Обов'язкова початкова мітка: int Now() у мілісекундах, 0 — початок виконання. Також приймається double OLE date з LineTime (сучасні дати 20000…100000 днів). Цілі 20000…100000 завжди мілісекунди, не дата. Не передавайте вік запису.
- `str` - Шуканий підрядок або кілька альтернатив через |, наприклад success | failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон. Пошук без урахування регістру.
- `maxWaitTimeMS` — Обов'язковий int тайм-аут у мілісекундах; позитивне значення обмежує очікування, 0 означає чекати без обмеження. Негативні значення обмежуються 0. Зупинка скрипта перериває очікування.

<a name="entry-api-uo-waitjournallinesystem-повернене-значення"></a>
### Повернене значення

bool — true при знайденому тексті, false при позитивному тайм-ауті без збігу. Це не індекс та не кількість. У скрипті логічні значення також можуть відображатися як 1/0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-waitjournallinesystem-поведінка"></a>
### Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- Очікує текст у звичайному або системному журналі. Початкову межу пошуку визначає відмітка `startTime`. Тайм-аут вимірюється за минулим часом і не залежить від змін системного годинника. Клієнт прокидається після зміни журналу, а резервне опитування чекає до 25 мс і враховує залишок тайм-ауту.
- У цій адаптації System визначається ім'ям автора без урахування регістру; команда працює із загальним журналом ClassicUO.

<a name="entry-api-uo-waitjournallinesystem-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waitjournallinesystem-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.WaitJournalLineSystem(Now(), "success|failed", 3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-waitjournallinesystem-1-очікування-після-збереженої-мітки--прямий-скрипт"></a>
#### 1. Очікування після збереженої мітки – прямий скрипт

**Параметри та порядок виконання:**

- started – кордон до очікування. 3000 - максимум очікування в мілісекундах. Шаблон містить два результати.
- false - текст не знайдено за цей термін; сервер міг використовувати інше формулювання.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournallinesystem-2-коротка-перевірка-з-початку-виконання--функція-сценарію"></a>
#### 2. Коротка перевірка з початку виконання – функція сценарію

**Параметри та порядок виконання:**

- 0 - початок runtime, а не відключення тайм-ауту. 100 - тайм-аут.
- Знайдений рядок може перебувати в журналі до виклику.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waitjournallinesystem-3-календарна-межа-вибраного-рядка--клас-сценарію"></a>
#### 3. Календарна межа вибраного рядка – клас сценарію

**Параметри та порядок виконання:**

- stamp зберігає double LineTime без Convert.ToInt32/Convert.ToString: це календарна дата, не Now(). 1500 - мілісекунди очікування.
- Кордон вмикається. Вибраний рядок сам може підійти, якщо містить відповідь.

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-waitjournallinesystem-uo-waitjournallinesystem-execution"></a>
<a name="entry-api-uo-waitjournallinesystem-виконання-в-рушії"></a>
### Виконання в рушії

- [`WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd). Очікує текст у звичайному або системному журналі. Початкову межу пошуку визначає відмітка `startTime`. Тайм-аут вимірюється за минулим часом і не залежить від змін системного годинника. Клієнт прокидається після зміни журналу, а резервне опитування чекає до 25 мс і враховує залишок тайм-ауту.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitjournallinesystem-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waitjournallinesystem-uowaitjournallinesystemstarttime-str-maxwaittimems--uowaitjournallinesystemanyanyany"></a>
#### `UO.WaitJournalLineSystem(startTime, str, maxWaitTimeMS)` — `UO.WaitJournalLineSystem(Any,Any,Any)`

**Параметри:** `startTime` (Any), `str` (Any), `maxWaitTimeMS` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e4dd831d14b438d2).
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waitmenu"></a>

[Українська](UO-Commands-31#entry-api-uo-waitmenu) · [Русский](RU-UO-Commands-32#entry-api-uo-waitmenu) · [English](EN-UO-Commands-24#entry-api-uo-waitmenu) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waitmenu) · [Français](FR-UO-Commands-27#entry-api-uo-waitmenu) · [Italiano](IT-UO-Commands-26#entry-api-uo-waitmenu) · [Español](ES-UO-Commands-26#entry-api-uo-waitmenu) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waitmenu) · [日本語](JA-UO-Commands-28#entry-api-uo-waitmenu) · [한국어](KO-UO-Commands-27#entry-api-uo-waitmenu)

<a name="entry-api-uo-waitmenu-uowaitmenu"></a>
## UO.WaitMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waitmenu-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitMenu(object? menuCaption, object? elementCaption);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2);
void UO.WaitMenu(object? prompt1, object? choice1, object? prompt2, object? choice2, object? prompt3, object? choice3);
```

Кожна пара заголовок/пункт додає одне одноразове правило; форми з 2/4/6 аргументами створюють відповідно 1/2/3 правила.

<a name="entry-api-uo-waitmenu-параметри"></a>
### Параметри

- `menuCaption / prompt1 / prompt2 / prompt3` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `menuCaption` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt1` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt2` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `prompt3` — Рядок шаблону заголовка server menu. Пари передаються як заголовок, елемент.
- `elementCaption / choice1 / choice2 / choice3` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `elementCaption` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice1` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice2` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.
- `choice3` — Рядок вибору елемента для відповідного заголовка. Чи не ID кнопки звичайного gump.

<a name="entry-api-uo-waitmenu-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-waitmenu-поведінка"></a>
### Поведінка

- Кожна пара передається _manager. AddMenuHook (prompt, choice, false). Зареєстровані форми - 2/4/6 аргументів. false означає одноразовий hook; AutoMenu/двохаргументний VendorMenu використовують постійний hook.
- Не закриває скрипт до появи меню. Hook витрачається менеджером у відповідному меню; результат виконання сервером не повертається. Для наявності меню використовуйте WaitingMenu, для hooks - MenuHookPresent.
- Вибирається перше відкрите меню та перший пункт, текст яких містить відповідні підрядки без урахування регістру. Порожній рядок підходить до будь-якого тексту; число як текст є підрядком, а не індексом. Успішний вибір надсилає відповідь і закриває меню. Одноразове правило витрачається після вибору, повторюване може спрацювати знову; обидва припиняють дію після завершення власника або явного скасування.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-waitmenu-час-життя-автовідповідей"></a>
### Час життя автовідповідей

Створене скриптом правило належить його запуску та поточній іменованій фоновій процедурі. Stop, нормальне завершення або необроблений виняток власника автоматично припиняють дію його правил.

`UO.WaitMenu` витрачає кожне правило після успішного вибору. `UO.AutoMenu` та `UO.VendorMenu` з двома аргументами можуть відповідати повторно лише доки власник активний. «Постійне» означає повторюване протягом цього часу життя.

Зупинка фонової процедури зберігає правила основної процедури, інших скриптів і ручні налаштування консолі. `UO.CancelMenu()` залишається явним очищенням усіх автовідповідей цього клієнта; не додавайте його у `finally` для очищення власника.

`UO.MenuHookPresent()` видаляє прострочені реєстрації та повертає `1`, якщо в клієнті є хоча б одне чинне правило будь-якого власника, інакше `0`.

У прикладах із реєстрацією `UO.Wait(10000)` залишає власника активним на час очікування 10 секунд. Цей виклик не відкриває меню: протягом цього часу відкрийте потрібний ігровий об’єкт. Після завершення невикористане правило припиняє дію.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-waitmenu-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waitmenu-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitMenu");
UO.WaitMenu("Craft", "Tools");
// Залишаємо власника активним під час очікування меню.
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Кожна пара заголовок/пункт додає одне одноразове правило; форми з 2/4/6 аргументами створюють відповідно 1/2/3 правила.

```csharp
UO.WaitMenu("Craft", "Tools");
// Залишаємо власника активним під час очікування меню.
UO.Wait(10000);
```

<a name="entry-api-uo-waitmenu-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Кожна пара передається _manager. AddMenuHook (prompt, choice, false). Зареєстровані форми - 2/4/6 аргументів. false означає одноразовий hook; AutoMenu/двохаргументний VendorMenu використовують постійний hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    // Залишаємо власника активним під час очікування меню.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-waitmenu-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не закриває скрипт до появи меню. Hook витрачається менеджером у відповідному меню; результат виконання сервером не повертається. Для наявності меню використовуйте WaitingMenu, для hooks - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        // Залишаємо власника активним під час очікування меню.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waitmenu-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenuanyany"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(Any,Any)`

**Параметри:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-ca2bf5c629352996).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](Runtime-Helpers-4#helper-4f492f6405e8fa07): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a name="entry-api-uo-waitmenu-uowaitmenumenucaption-elementcaption--uowaitmenustringstring"></a>
#### `UO.WaitMenu(menuCaption, elementCaption)` — `UO.WaitMenu(String,String)`

**Параметри:** `menuCaption` (Any/String), `elementCaption` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](Runtime-Helpers-1#helper-1dd638591e5553ef).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2--uowaitmenustringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2)` — `UO.WaitMenu(String,String,String,String)`

**Параметри:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](Runtime-Helpers-2#helper-20cd9b71fe8a3996).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a name="entry-api-uo-waitmenu-uowaitmenuprompt1-choice1-prompt2-choice2-prompt3-choice3--uowaitmenustringstringstringstringstringstring"></a>
#### `UO.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3)` — `UO.WaitMenu(String,String,String,String,String,String)`

**Параметри:** `prompt1` (String), `choice1` (String), `prompt2` (String), `choice2` (String), `prompt3` (String), `choice3` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitMenu`](Runtime-Helpers-5#helper-54212fbd911f8ed9).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2, string prompt3, string choice3)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2, prompt3, choice3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittarget"></a>

[Українська](UO-Commands-31#entry-api-uo-waittarget) · [Русский](RU-UO-Commands-32#entry-api-uo-waittarget) · [English](EN-UO-Commands-24#entry-api-uo-waittarget) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittarget) · [Français](FR-UO-Commands-27#entry-api-uo-waittarget) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittarget) · [Español](ES-UO-Commands-26#entry-api-uo-waittarget) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittarget) · [日本語](JA-UO-Commands-29#entry-api-uo-waittarget) · [한국어](KO-UO-Commands-27#entry-api-uo-waittarget)

<a name="entry-api-uo-waittarget-uowaittarget"></a>
## UO.WaitTarget

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waittarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTarget(object? target);
void UO.WaitTarget(object? target, object? @type);
void UO.WaitTarget(object? target, object? @type, object? color);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest);
void UO.WaitTarget(object? target, object? @type, object? color, object? distance, object? notoriety, object? nearest, object? maxZ);
```

Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.

<a name="entry-api-uo-waittarget-параметри"></a>
### Параметри

- `target` — Позитивний дозволений serial/аліас ставиться безпосередньо, інші параметри ігноруються. 0 або -1 включає пошук; інший числовий sentinel скасовує наступну мету.
- `type` - Необов'язковий graphic/type або маска типів; -1 без обмеження. Іменовані типи дозволяє ResolveType/ParseTypeMask.
- `color` — Необов'язковий hue: -1 або 0xFFFF без обмеження.
- `distance` — необов'язковий максимум відстані у клітинах; за замовчуванням GetFindDistance. Розбір ResolveCompactDistance допускає спеціальні значення згідно з налаштуваннями пошуку.
- `notoriety` — Необов'язковий номер/маска notoriety. Непорожня маска обмежує кандидатів Mobile; без неї розглядаються mobiles та world items.
- `nearest` — Необов'язковий bool, за замовчуванням true: сортує на відстані, потім serial.
- `maxZ` — Необов'язковий максимум abs(Z-selfZ), за замовчуванням GetFindVertical.

<a name="entry-api-uo-waittarget-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-waittarget-поведінка"></a>
### Поведінка

- Під час пошуку виключає self, serial=0, звичайний ignore list та вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.
- Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel – повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

<a name="entry-api-uo-waittarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waittarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Ставить serial у чергу наступного target-запиту, або вибирає мету по фільтрам.

```csharp
UO.WaitTarget("self");
```

<a name="entry-api-uo-waittarget-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Під час пошуку виключає self, serial=0, звичайний ignore list та вибрані іменовані type-фільтри; дублікати видаляються. Прямий позитивний serial ці фільтри не проходить.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="entry-api-uo-waittarget-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Пошук читає лише завантажені об'єкти. Немає збігів/невірний sentinel – повідомлення та CancelNextTarget. Успішний вибір викликає WaitTargetObject та оновлює TicksTarget. Сам WaitTarget не використовує предмет, не відкриває target і не чекає на обробку сервера.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waittarget-uowaittargettarget--uowaittargetany"></a>
#### `UO.WaitTarget(target)` — `UO.WaitTarget(Any)`

**Параметри:** `target` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type--uowaittargetanyany"></a>
#### `UO.WaitTarget(target, type)` — `UO.WaitTarget(Any,Any)`

**Параметри:** `target` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color--uowaittargetanyanyany"></a>
#### `UO.WaitTarget(target, type, color)` — `UO.WaitTarget(Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance--uowaittargetanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance)` — `UO.WaitTarget(Any,Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety--uowaittargetanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety)` — `UO.WaitTarget(Any,Any,Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest--uowaittargetanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a name="entry-api-uo-waittarget-uowaittargettarget-type-color-distance-notoriety-nearest-maxz--uowaittargetanyanyanyanyanyanyany"></a>
#### `UO.WaitTarget(target, type, color, distance, notoriety, nearest, maxZ)` — `UO.WaitTarget(Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `target` (Any), `type` (Any), `color` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`](Runtime-Helpers-F#helper-fa7cd2e63ae3843c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetground"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetground) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetground) · [English](EN-UO-Commands-24#entry-api-uo-waittargetground) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetground) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetground) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetground) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetground) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetground) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetground)

<a name="entry-api-uo-waittargetground-uowaittargetground"></a>
## UO.WaitTargetGround

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waittargetground-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetGround(object? @type);
void UO.WaitTargetGround(object? @type, object? color);
```

Шукає річ graphic/hue та ставить його у чергу наступної мети.

<a name="entry-api-uo-waittargetground-параметри"></a>
### Параметри

- `type` - Graphic/type int, hex-рядок або встановлений іменований type. Це не serial предмет.
- `color` - Необов'язковий int hue; за замовчуванням -1 - будь-який колір.

<a name="entry-api-uo-waittargetground-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-waittargetground-поведінка"></a>
### Поведінка

- Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.
- Немає предмета - повідомлення і CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет і чекає cursor.

<a name="entry-api-uo-waittargetground-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waittargetground-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Шукає річ graphic/hue та ставить його у чергу наступної мети.

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="entry-api-uo-waittargetground-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="entry-api-uo-waittargetground-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Немає предмета - повідомлення і CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет і чекає cursor.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetground-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype--uowaittargetgroundany"></a>
#### `UO.WaitTargetGround(type)` — `UO.WaitTargetGround(Any)`

**Параметри:** `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](Runtime-Helpers-2#helper-2b069287c7aaf367).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-waittargetground-uowaittargetgroundtype-color--uowaittargetgroundanyany"></a>
#### `UO.WaitTargetGround(type, color)` — `UO.WaitTargetGround(Any,Any)`

**Параметри:** `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](Runtime-Helpers-C#helper-c58b187a00fd3fc5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type, InjectionValue color)

        {

            int item = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (item <= 0)

            {

                SystemMessage("No ground item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-waittargetlast"></a>

[Українська](UO-Commands-31#entry-api-uo-waittargetlast) · [Русский](RU-UO-Commands-32#entry-api-uo-waittargetlast) · [English](EN-UO-Commands-24#entry-api-uo-waittargetlast) · [Deutsch](DE-UO-Commands-26#entry-api-uo-waittargetlast) · [Français](FR-UO-Commands-27#entry-api-uo-waittargetlast) · [Italiano](IT-UO-Commands-26#entry-api-uo-waittargetlast) · [Español](ES-UO-Commands-26#entry-api-uo-waittargetlast) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-waittargetlast) · [日本語](JA-UO-Commands-29#entry-api-uo-waittargetlast) · [한국어](KO-UO-Commands-27#entry-api-uo-waittargetlast)

<a name="entry-api-uo-waittargetlast-uowaittargetlast"></a>
## UO.WaitTargetLast

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-waittargetlast-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.WaitTargetLast();
```

Готує відповідь на наступний серверний приціл через аліас lasttarget.

<a name="entry-api-uo-waittargetlast-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-waittargetlast-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="entry-api-uo-waittargetlast-поведінка"></a>
### Поведінка

- Команда тільки готує відповідь: сама не застосовує предмет, навик чи заклинання. Наступний серверний приціл отримує підготовлену мету під час обробки кадру клієнта.
- Послідовні виклики утворюють загальну чергу клієнта. Об'єкти та координатні цілі обробляються по одному прицілу; локальні вікна вибору ClientRequest*/Info/контейнера її не споживають.
- CancelWaitTarget очищає чергу. TerminateAll очищає її повністю; зупинка процедури, що ще працює, також робить недійсними її власні відкладені відповіді. Звичайне завершення короткої процедури не скасовує підготовлену мету.
- Надсилання відповіді не гарантує дію на сервері: той перевіряє дальність, доступність об'єкта, видимість та правила дії. Для контролю використовуйте ігровий результат та журнал.

<a name="entry-api-uo-waittargetlast-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-waittargetlast-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-1-підготувати-мету---прямий-скрипт"></a>
#### 1. Підготувати мету - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; використовується lasttarget.
- Команда не відкриває приціл і сама не виконує дію.

```csharp
UO.WaitTargetLast();
```

<a name="entry-api-uo-waittargetlast-2-перевірити-наявність-вибраного-обєкта--функція-сценарію"></a>
#### 2. Перевірити наявність вибраного об'єкта – функція сценарію

**Параметри та порядок виконання:**

- lasttarget повинен вирішуватися в завантаженого персонажа для цього навички.
- Перевірка Exists відсіює невідомий об'єкт; вибір типу об'єкта та допустимість навички залишаються умовами скрипту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-waittargetlast-3-скасувати-підготовлену-мету---клас-сценарію"></a>
#### 3. Скасувати підготовлену мету - клас сценарію

**Параметри та порядок виконання:**

- IsWaitTargetActive перевіряє чергу відповідей.
- CancelWaitTarget знімає підготовку, не закриваючи вже відкритий приціл користувача.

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-waittargetlast-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-waittargetlast-uowaittargetlast--uowaittargetlast"></a>
#### `UO.WaitTargetLast()` — `UO.WaitTargetLast()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetLast`](Runtime-Helpers-9#helper-9343a34c9dfd2c69).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("lasttarget")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetLast() => WaitTargetObject("lasttarget");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


