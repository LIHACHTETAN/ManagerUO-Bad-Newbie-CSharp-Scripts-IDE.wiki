# Команди UO 29

<a name="entry-api-uo-stepq"></a>

<a name="entry-api-uo-stepq-uostepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="entry-api-uo-stepq-uo-stepq-c-сигнатури"></a>
<a name="entry-api-uo-stepq-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

Запитує один крок через чергу; додаткова форма може чекати на звільнення черги та підтвердження.

<a name="entry-api-uo-stepq-uo-stepq-параметри"></a>
<a name="entry-api-uo-stepq-параметри"></a>
### Параметри

- `direction` - Напрямок 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Реалізація застосовує побітове &7; використовуйте 0..7 для ясності.
- `run` — true/1 — запит бігу, false/0 — крок. Серверні затримки руху зберігаються; це не множник швидкості.
- `timeout` — Необов'язковий термін очікування черги в мс. 0/негативне не чекає звільнення; при waitForAck=true та timeout=0 підтвердження очікується до 10000 мс. При позитивному значенні очікування на підтвердження отримує окремий такий самий термін.
- `queue` — Необов'язковий прапор за промовчанням true. false передає forcePacket при запиті кроку; не скасовує серверні обмеження та не очищає накопичену чергу.
- `waitForAck` - false/відсутність - повернути результат постановки відразу. true — для відправленого кроку чекати на підтвердження/відмову.

<a name="entry-api-uo-stepq-uo-stepq-повернене-значення"></a>
<a name="entry-api-uo-stepq-повернене-значення"></a>
### Повернене значення

int без waitForAck: 0..255 — sequence надісланого запиту, включаючи допустимий 0; 256 - тільки поворот; -2 - перешкода на клієнті; -1 — загальна відмова/повна черга/відключення/витривалість. З waitForAck=true: 7 - підтвердження, 5 - відмова сервера, 4 - тайм-аут; -1/-2/256 зберігають попередній зміст. Число 7 у формі без очікування - sequence, а не підтвердження. Перевіряйте конкретні числові коди; if (result) для int у C# неприпустимо.

<a name="entry-api-uo-stepq-uo-stepq-поведінка"></a>
<a name="entry-api-uo-stepq-поведінка"></a>
### Поведінка

- Одна команда спочатку може повернути персонажа; це не обов'язково переміщення наступної клітини.
- Враховуються moveCheckStamina, moveExitOnDisconnect та moveOpenDoor. Серверна заборона та локальна перешкода різняться.
- Не повторюйте команду в циклі без аналізу результату та UO.Wait: черга руху та швидкість сервера обмежені.
- Без очікування команда не підтверджує зміни позиції. LastStepQUsedDoor показує спробу відкриття дверей, не результат кроку.
- QueueStep на ігровому потоці перевіряє гравця, з'єднання, напрямок, чергу, темп та локальну прохідність. Перед Player.Walk кожен виклик окремо фіксує покоління Confirm/Deny свого sequence та Walker; потім повертає Result разом із цим знімком. Step і чекаючий StepControlled перевіряють тільки цю збережену пару, а не загальні поля наступного запиту; заміна гравця/Walker припиняє очікування загальною відмовою. Підтвердження іншої чергової команди не підтверджує цього кроку. Поворот без переміщення залишається окремим випадком.

<a name="entry-api-uo-stepq-uo-stepq-самостійні-c-скрипти"></a>
<a name="entry-api-uo-stepq-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-stepq-uo-stepq-простий-приклад"></a>
<a name="entry-api-uo-stepq-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="entry-api-uo-stepq-uo-stepq-1-отримати-sequence-без-очікування---прямий-скрипт"></a>
<a name="entry-api-uo-stepq-1-отримати-sequence-без-очікування---прямий-скрипт"></a>
#### 1. Отримати sequence без очікування - прямий скрипт

**Параметри та порядок виконання:**

- direction = 2 - E, run = false. Два аргументи означають звичайну постановку без очікування на підтвердження.
- sequence=0 є допустимим успіхом постановки; sequence=256 означає поворот.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stepq-uo-stepq-2-дочекатися-підтвердження--функція-сценарію"></a>
<a name="entry-api-uo-stepq-2-дочекатися-підтвердження--функція-сценарію"></a>
#### 2. Дочекатися підтвердження – функція сценарію

**Параметри та порядок виконання:**

- direction=4 — S, run=true, timeout=1500 мс. queue=true, waitForAck=true.
- Очікування місця та підтвердження може зайняти до двох інтервалів по 1500 мс. 256 вимагає окремого обліку повороту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stepq-uo-stepq-3-окремо-обробити-локальну-стіну--клас-сценарію"></a>
<a name="entry-api-uo-stepq-3-окремо-обробити-локальну-стіну--клас-сценарію"></a>
#### 3. Окремо обробити локальну стіну – клас сценарію.

**Параметри та порядок виконання:**

- direction=6 - W, run=false; timeout=0 не чекає на чергу; queue=false запитує forcePacket, waitForAck=false.
- ForcePacket не дає права пройти через стіну. При -2 розраховуйте інший маршрут замість повторного відправлення до тієї ж клітки.

<a name="entry-api-uo-stepq-uo-stepq-стандартна-швидкість-руху"></a>
<a name="entry-api-uo-stepq-стандартна-швидкість-руху"></a>
### Стандартна швидкість руху

Мінімальний інтервал кроку: пішки — ходьба 400 мс, біг 200 мс; верхи - ходьба 200 мс, біг 100 мс.

Це стандартні межі клієнта, а не автоматично визначені налаштування вашого шарда. Серверні режими швидкості й політ враховуються окремо. Таймери скрипта можуть уповільнити рух, але не зменшити ці межі.

Кроки, маршрути, Follow, керування мишею/клавішами та карта використовують загальну чергу персонажа. Заміна маршруту, поворот або корекція позиції сервером не скасовують паузу, що залишилася після запиту кроку. Після затримки немає прискореної серії компенсації пропущених кадрів. Очікування підтвердження, перешкоди та поганий зв'язок можуть сповільнити рух.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stepq-uo-stepq-реалізація-команди"></a>
<a name="entry-api-uo-stepq-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run--uostepqanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**Параметри:** `direction` (Any), `run` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="entry-api-uo-stepq-uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
<a name="entry-api-uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**Параметри:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-stepq-uo-movebetweentwocorners"></a>


<a name="entry-api-uo-stopallscripts"></a>

[Українська](UO-Commands-29#entry-api-uo-stopallscripts) · [Русский](RU-UO-Commands-29#entry-api-uo-stopallscripts) · [English](EN-UO-Commands-22#entry-api-uo-stopallscripts) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopallscripts) · [Français](FR-UO-Commands-24#entry-api-uo-stopallscripts) · [Italiano](IT-UO-Commands-23#entry-api-uo-stopallscripts) · [Español](ES-UO-Commands-24#entry-api-uo-stopallscripts) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopallscripts) · [日本語](JA-UO-Commands-26#entry-api-uo-stopallscripts) · [한국어](KO-UO-Commands-24#entry-api-uo-stopallscripts)

<a name="entry-api-uo-stopallscripts-uostopallscripts"></a>
## UO.StopAllScripts

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-stopallscripts-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-stopallscripts-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Не порівнюйте дзвінок з true/1. Стан перевіряйте окремим читанням GetScriptState; результат такого читання - "0" (немає запуску), "1" (працює), "2" (пауза).

<a name="entry-api-uo-stopallscripts-поведінка"></a>
### Поведінка

- Працює лише із запусками поточного сеансу. Відкрита вкладка без виконання не є активним запуском. Зупинка не видаляє вихідний файл і не вимикає з'єднання з сервером.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.
- Аргументів немає. Скасуються виконувані та призупинені процедури, що очікують запуску запити та чергу повторних запусків. Скрипт, що викликає, теж отримує скасування: не поміщайте обов'язкове збереження/звіт після цієї команди. Інші профілі та процеси не торкаються.

<a name="entry-api-uo-stopallscripts-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-stopallscripts-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.StopAllScripts");
UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-1-безумовна-загальна-зупинка--прямий-скрипт"></a>
#### 1. Безумовна загальна зупинка – прямий скрипт

**Параметри та порядок виконання:**

- У команди порожні дужки. Здійсніть потрібне збереження до дзвінка. Сам контролер теж буде зупинено.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

```csharp
UO.StopAllScripts();
```

<a name="entry-api-uo-stopallscripts-2-зупинитись-при-смерті-персонажа---функція-сценарію"></a>
#### 2. Зупинитись при смерті персонажа - функція сценарію

**Параметри та порядок виконання:**

- Connected перевіряє вхід у світ, Dead – смерть. StopAllScripts викликається лише при виконанні обох умов; пример проверяет их один раз.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        if (Truth(UO.Dead()))
        {
            UO.StopAllScripts();
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopallscripts-3-загальна-зупинка-за-пять-секунд--клас-сценарію"></a>
#### 3. Загальна зупинка за п'ять секунд – клас сценарію.

**Параметри та порядок виконання:**

- 5000 — мілісекунди в UO.Wait, а не параметр StopAllScripts. Ручна чи автоматична пауза контролера може відкласти виконання; це незалежний таймер.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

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
        var delayMs = 5000;
        UO.Wait(delayMs);
        UO.StopAllScripts();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopallscripts-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-stopallscripts-uostopallscripts--uostopallscripts"></a>
#### `UO.StopAllScripts()` — `UO.StopAllScripts()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-80a311c6a670e078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`](Runtime-Helpers-2#helper-26c16927859ea765): `bridge.StopAllScripts()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "stopallscripts": bridge.StopAllScripts(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stopboat"></a>

[Українська](UO-Commands-29#entry-api-uo-stopboat) · [Русский](RU-UO-Commands-29#entry-api-uo-stopboat) · [English](EN-UO-Commands-22#entry-api-uo-stopboat) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopboat) · [Français](FR-UO-Commands-24#entry-api-uo-stopboat) · [Italiano](IT-UO-Commands-23#entry-api-uo-stopboat) · [Español](ES-UO-Commands-24#entry-api-uo-stopboat) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopboat) · [日本語](JA-UO-Commands-26#entry-api-uo-stopboat) · [한국어](KO-UO-Commands-24#entry-api-uo-stopboat)

<a name="entry-api-uo-stopboat-uostopboat"></a>
## UO.StopBoat

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-stopboat-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.StopBoat();
```

Запитує зупинку руху човна.

<a name="entry-api-uo-stopboat-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-stopboat-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-stopboat-поведінка"></a>
### Поведінка

- StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

<a name="entry-api-uo-stopboat-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-stopboat-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="entry-api-uo-stopboat-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує зупинку руху човна.

```csharp
UO.StopBoat();
```

<a name="entry-api-uo-stopboat-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopboat-3-повна-допоміжна-функція--клас-сценарію"></a>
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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopboat-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-stopscript"></a>

[Українська](UO-Commands-29#entry-api-uo-stopscript) · [Русский](RU-UO-Commands-29#entry-api-uo-stopscript) · [English](EN-UO-Commands-22#entry-api-uo-stopscript) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopscript) · [Français](FR-UO-Commands-24#entry-api-uo-stopscript) · [Italiano](IT-UO-Commands-24#entry-api-uo-stopscript) · [Español](ES-UO-Commands-24#entry-api-uo-stopscript) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopscript) · [日本語](JA-UO-Commands-26#entry-api-uo-stopscript) · [한국어](KO-UO-Commands-24#entry-api-uo-stopscript)

<a name="entry-api-uo-stopscript-uostopscript"></a>
## UO.StopScript

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-stopscript-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.StopScript(object? scriptIndex);
```

Запитує скасування одного активного запуску, у тому числі на паузі. Використовуйте, коли роботу цього запуску потрібно закінчити, а не продовжити пізніше.

<a name="entry-api-uo-stopscript-параметри"></a>
### Параметри

- `scriptIndex` — Обов'язковий ScriptIndex — поточний індекс запуску: 0 позначає перший, далі 1, 2… Отримуйте його через GetScriptsList; це не serial, ім'я файлу і не результат StartScript. Негативний/відсутній індекс нічого не змінює.

<a name="entry-api-uo-stopscript-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Не порівнюйте дзвінок з true/1. Стан перевіряйте окремим читанням GetScriptState; результат такого читання - "0" (немає запуску), "1" (працює), "2" (пауза).

<a name="entry-api-uo-stopscript-поведінка"></a>
### Поведінка

- Працює лише із запусками поточного сеансу. Відкрита вкладка без виконання не є активним запуском. Зупинка не видаляє вихідний файл і не вимикає з'єднання з сервером.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.
- Скасування кооперативне: будить очікування паузи і перевіряється двигуном; вже надіслані дії серверу не скасовуються. Скасований запуск відразу виключається з активного списку, хоча звільнення ресурсів може тривати. Не перевіряйте завершення за попереднім індексом: під ним може бути інший запуск.

<a name="entry-api-uo-stopscript-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-stopscript-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.StopScript(index); break; }
```

<a name="entry-api-uo-stopscript-1-зупинити-одну-процедуру--прямий-скрипт"></a>
#### 1. Зупинити одну процедуру – прямий скрипт

**Параметри та порядок виконання:**

- MineOre - ім'я запуску. -1 не передається в StopScript. Після зупинки збережений індекс більше не використовується.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.StopScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-2-зупинити-призупинений-запуск---функція-сценарію"></a>
#### 2. Зупинити призупинений запуск - функція сценарію

**Параметри та порядок виконання:**

- Код 2 вибирає зупинений запуск. StopScript завершує його, а не знімає паузу; інші завдання продовжуються.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            UO.StopScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-3-зупинити-запуск-із-певного-файлу--клас-сценарію"></a>
#### 3. Зупинити запуск із певного файлу – клас сценарію

**Параметри та порядок виконання:**

- Абсолютний шлях вибирає перший активний запуск файлу. Це не видалення файлу і не зупиняє всі процедури з цього файлу.
- Індекси динамічні: після завершення іншого запуску позиції можуть зрушити. Декілька API-дзвінків не є атомарною операцією. Приклади розраховані відсутність паралельного зміни списку; шукайте потрібний запуск заново перед дією та не зберігайте індекс через UO.Wait.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.StopScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopscript-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-stopscript-uostopscriptscriptindex--uostopscriptany"></a>
#### `UO.StopScript(scriptIndex)` — `UO.StopScript(Any)`

**Параметри:** `scriptIndex` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-dda0275558da7740).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-strength"></a>

[Українська](UO-Commands-29#entry-api-uo-strength) · [Русский](RU-UO-Commands-29#entry-api-uo-strength) · [English](EN-UO-Commands-22#entry-api-uo-strength) · [Deutsch](DE-UO-Commands-24#entry-api-uo-strength) · [Français](FR-UO-Commands-24#entry-api-uo-strength) · [Italiano](IT-UO-Commands-24#entry-api-uo-strength) · [Español](ES-UO-Commands-24#entry-api-uo-strength) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-strength) · [日本語](JA-UO-Commands-26#entry-api-uo-strength) · [한국어](KO-UO-Commands-24#entry-api-uo-strength)

<a name="entry-api-uo-strength-uostrength"></a>
## UO.Strength

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-strength-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Strength();
```

Читає поточну силу (Strength, Convert. ToString) персонажа.

<a name="entry-api-uo-strength-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-strength-повернене-значення"></a>
### Повернене значення

int — поточні окуляри характеристики, 0..65535 у моделі клієнта; не відсоток, ID, навичка, режим блокування або bool. 0 також означає відсутність/видалення персонажа або недоступний об'єкт. Порівнюйте з числовою вимогою, не == true. Це не межа характеристики та не гарантоване базове значення без модифікаторів.

<a name="entry-api-uo-strength-поведінка"></a>
### Поведінка

- Команда не сприймає аргументів. Використовуйте точні сигнатури вище.
- Читає Player.Strength, якщо Player існує й не знищений; інакше 0. Присутній мертвий персонаж не є видаленим об’єктом. Характеристика не обчислюється з HP, мани чи витривалості.
- GetStr/GetInt/GetDex приймають ObjID. Дані PlayerMobile доступні лише для self; для іншого serial - 0, навіть для завантаженого mobile. Чужа характеристика не підставляється і вгадується.
- Invoke читає на ігровому потоці з можливістю скасувати очікування на скрипт. Чи не запитує status, не відкриває target, не посилає пакет, не змінює характеристику і не додає затримку.
- Кожен дзвінок читає локальні дані заново. Змінна зберігає знімок; окремі читання можуть отримати різні оновлення сервера. Ненульовий результат не перевіряє підключення. Нуль може бути значенням чи відсутністю даних.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-strength-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-strength-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Strength();
UO.Print("Strength: " + Convert.ToString(result));
```

<a name="entry-api-uo-strength-1-прочитати-та-вивести-окуляри--прямий-скрипт"></a>
#### 1. Прочитати та вивести окуляри — прямий скрипт

**Параметри та порядок виконання:**

- value зберігає числовий результат; Convert.ToString лише форматує його для журналу. Аргументів та дії персонажа немає.

```csharp
var value = UO.Strength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-strength-2-порівняти-два-знімки--функція-сценарію"></a>
#### 2. Порівняти два знімки – функція сценарію

**Параметри та порядок виконання:**

- before та after поділяє 1000 мс; UO.Wait доданий у приклад. change=after-before буває позитивним, нульовим чи негативним. Сам собою він не розрізняє всі проміжні оновлення і вихід зі світу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Strength();
    await Delay(1000);
    var after = UO.Strength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-strength-3-повна-функція-перевірки-вимоги--клас-сценарію"></a>
#### 3. Повна функція перевірки вимоги – клас сценарію

**Параметри та порядок виконання:**

- minimum = 80 - приклад вимоги, не межа клієнта. AttributeAtLeast(minimum) відкидає відсутнього персонажа, один раз читає характеристику та повертає bool: true або false за умовою >= minimum. Логічне значення дає порівняння, не сама характеристика.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Strength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-strength-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-strength-uostrength--uostrength"></a>
#### `UO.Strength()` — `UO.Strength()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Strength]`](Runtime-Helpers-6#helper-6d2d251fa027ae36).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-subexists"></a>

[Українська](UO-Commands-29#entry-api-uo-subexists) · [Русский](RU-UO-Commands-29#entry-api-uo-subexists) · [English](EN-UO-Commands-22#entry-api-uo-subexists) · [Deutsch](DE-UO-Commands-24#entry-api-uo-subexists) · [Français](FR-UO-Commands-24#entry-api-uo-subexists) · [Italiano](IT-UO-Commands-24#entry-api-uo-subexists) · [Español](ES-UO-Commands-24#entry-api-uo-subexists) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-subexists) · [日本語](JA-UO-Commands-26#entry-api-uo-subexists) · [한국어](KO-UO-Commands-25#entry-api-uo-subexists)

<a name="entry-api-uo-subexists-uosubexists"></a>
## UO.SubExists

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-subexists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.SubExists(object? subrutineName);
```

Перевіряє, чи зареєстрований C#-делегат із зазначеним ім'ям у поточному виконанні. Це реєстр callback-функцій цієї сесії, без автоматичного пошуку довільних методів через reflection; явно завантажені файлові входи доступні за ключом.

<a name="entry-api-uo-subexists-параметри"></a>
### Параметри

- `subrutineName` — рядкове ім’я, задане RegisterRoutine. Пробіли по краях видаляються; пошук зареєстрованого імені не залежить від регістру.

<a name="entry-api-uo-subexists-повернене-значення"></a>
### Повернене значення

int: 1 — умова виконана, 0 — не виконано. Збережіть результат одного виклику, якщо він потрібний кількох перевірок.

<a name="entry-api-uo-subexists-поведінка"></a>
### Поведінка

- Реєстрація та завдання належать одному виконанню. Інший персонаж, профіль чи наступний запуск має власний реєстр.
- ?RegisterRoutine? приймає ?`Action`?, ?`Func<Task>`? або делегат з масивом рядкових аргументів для ?Exec?. Видалення реєстрації не запускає код і унеможливлює подальший пошук імені.
- Основний скрипт повинен залишатися активним, поки потрібні його помічники: після закінчення завдання скасовуються, а реєстрації та підписки звільняються.
- FunRunning не є індексом менеджера. GetScriptsList та GetScriptState описують самостійні запуски файлів; локальний callback окремого індексу не отримує.
- Помилка callback передається основному скрипту на наступній перевірці. WaitAsync, UO.Wait та інструментовані C#-цикли підтримують паузу, скасування та обробку черги подій.

<a name="entry-api-uo-subexists-завантажені-c-файли"></a>
### Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

<a name="entry-api-uo-subexists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-subexists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello"));
UO.Print("Registered flag: " + UO.SubExists("Hello"));
```

<a name="entry-api-uo-subexists-1-запустити-доступну-необовязкову-процедуру--прямий-скрипт"></a>
#### 1. Запустити доступну необов'язкову процедуру – прямий скрипт

**Параметри та порядок виконання:**

- Команда повертає int: у C# перевіряйте result != 0 або result == 1; пряме порівняння з true неприпустимо. Визначення WeightWatch наведено нижче та реєструється через RegisterRoutine перед викликом команди.
- Збережіть приклад як окремий файл, завантажте його в IDE/менеджер і запускайте Main, щоб інші процедури потрапили до каталогу. WeightWatch/ManaWatch — повністю визначені тут навчальні процедури: три виміри ваги/мани з інтервалом UO.Wait(1000), тобто 1000 мс, висновок лише при вході у світ. Це не постійний моніторинг; пауза може розтягнути час. Для прикладу із двома завданнями має бути дозволено одночасний запуск процедур.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
if (Truth(Truth(UO.SubExists("WeightWatch")) == true))
{
    UO.CallSub("WeightWatch");
}

while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-subexists-2-вибрати-запасний-обробник---функція-сценарію"></a>
#### 2. Вибрати запасний обробник - функція сценарію

**Параметри та порядок виконання:**

- WeightWatch може бути завантажений з іншого файлу. Якщо його немає, вибирається оголошений тут ManaWatch. Якщо основний знайдений, але не може запуститись, автоматичного переходу до запасного не буде.
- Збережіть приклад як окремий файл, завантажте його в IDE/менеджер і запускайте Main, щоб інші процедури потрапили до каталогу. WeightWatch/ManaWatch — повністю визначені тут навчальні процедури: три виміри ваги/мани з інтервалом UO.Wait(1000), тобто 1000 мс, висновок лише при вході у світ. Це не постійний моніторинг; пауза може розтягнути час. Для прикладу із двома завданнями має бути дозволено одночасний запуск процедур.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
    if (Truth(UO.SubExists("WeightWatch") == 1))
    {
        UO.CallSub("WeightWatch");
    }
    else if (Truth(UO.SubExists("ManaWatch")))
    {
        UO.CallSub("ManaWatch");
    }

    while (UO.FunRunning("ManaWatch") != 0)
        await WaitAsync(25);
    return null;
}

void ManaWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Mana: " + Convert.ToString(UO.Mana()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-subexists-3-перевірити-обидва-визначення-перед-запуском--клас-сценарію"></a>
#### 3. Перевірити обидва визначення перед запуском – клас сценарію

**Параметри та порядок виконання:**

- HaveMonitors перевіряє два імені через &&. За відсутності хоча б одного Main не викликає жодного завдання. Перевіряється набір визначень, а не гарантія успішного одночасного запуску.
- Збережіть приклад як окремий файл, завантажте його в IDE/менеджер і запускайте Main, щоб інші процедури потрапили до каталогу. WeightWatch/ManaWatch — повністю визначені тут навчальні процедури: три виміри ваги/мани з інтервалом UO.Wait(1000), тобто 1000 мс, висновок лише при вході у світ. Це не постійний моніторинг; пауза може розтягнути час. Для прикладу із двома завданнями має бути дозволено одночасний запуск процедур.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        if (Truth(HaveMonitors()))
        {
            UO.CallSub("WeightWatch");
            UO.CallSub("ManaWatch");
        }

        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    dynamic HaveMonitors()
    {
        return UO.SubExists("WeightWatch") != 0 && UO.SubExists("ManaWatch") != 0;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-subexists-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-subexists-uosubexistssubrutinename--uosubexistsstring"></a>
#### `UO.SubExists(subrutineName)` — `UO.SubExists(String)`

**Параметри:** `subrutineName` (String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-A#helper-ab1077c24570fa16).
- [`InjectionScript.Runtime.InjectionApiUO.SubExists`](Runtime-Helpers-9#helper-9b79b7dc9c0bb1f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`](Runtime-Helpers-2#helper-2b08de49206f3314): `bridge.SubExists(subrutineName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "SubExists":
                string requested = Convert.ToString(arguments[0]) ?? "";
                result = Exists(requested) || events is ICSharpScriptHost known && known.HasCSharpScript(requested) ? 1 : 0;
                return true;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int SubExists(string subrutineName) => bridge.SubExists(subrutineName) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-target"></a>

[Українська](UO-Commands-29#entry-api-uo-target) · [Русский](RU-UO-Commands-29#entry-api-uo-target) · [English](EN-UO-Commands-22#entry-api-uo-target) · [Deutsch](DE-UO-Commands-24#entry-api-uo-target) · [Français](FR-UO-Commands-24#entry-api-uo-target) · [Italiano](IT-UO-Commands-24#entry-api-uo-target) · [Español](ES-UO-Commands-24#entry-api-uo-target) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-target) · [日本語](JA-UO-Commands-26#entry-api-uo-target) · [한국어](KO-UO-Commands-25#entry-api-uo-target)

<a name="entry-api-uo-target-uotarget"></a>
## UO.Target

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-target-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Target();
void UO.Target(object? @object);
void UO.Target(object? targetKey, object? target);
void UO.Target(object? targetKey, object? target, object? targetType, object? @type, object? x, object? y, object? z);
```

Скасовує/ставить очікувану мету або відправляє явний target-пакет.

<a name="entry-api-uo-target-параметри"></a>
### Параметри

- `object` — Один аргумент: serial/аліас ставиться через WaitTargetObject. Без аргументів - CancelTarget.
- `targetKey` — У формах 2/7 аргументів int ID target-запиту, зазвичай UO.TargetID(). Він передається прямо в пакет, не є keypress.
- `target` - Форма 2: serial/аліас або "lasttile". Форма 7: serial об'єкта; "ground" залишає serial=0.
- `targetType` — Тільки форма 7: протокольний тип target, зазвичай 0 об'єкт, 1 tile. Наводиться до byte.
- `type` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `x` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `y` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.
- `z` — Тільки форма 7: graphic та світові координати для tile/невідомого об'єкта; graphic/X/Y приводяться до ushort, Z до sbyte. Для відомого entity bridge замінює їх на актуальні поля entity.

<a name="entry-api-uo-target-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-target-поведінка"></a>
### Поведінка

- Форми без аргументів/з одним йдуть по ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.
- У формі 2 "lasttile" бере graphic/X/Y/Z збереженої tile-мети; її відсутність виводить повідомлення. Невідомий аліас об'єкта також виводить повідомлення. Форма 7 при targetType=0 намагається дозволити serial; інші типи залишають serial = 0 ⟧.
- Bridge.Target не перевіряє активний cursor/збіг targetKey; передайте актуальний ID. Не використовуйте старий key від попереднього запиту. Виклик не чекає на прийняття сервером.
- Явні форми 2/7 аргументів відправляють пакет безпосередньо: негативний serial стає 0, targetKey наводиться до uint; ця гілка не очищає локальний cursor/черга і не оновлює TicksTarget. TargetToObject/TargetToTile для активного прицілу клієнта використовують інший шлях.

<a name="entry-api-uo-target-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-target-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Target");
UO.Target();
```

<a name="entry-api-uo-target-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Скасовує/ставить очікувану мету або відправляє явний target-пакет.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

<a name="entry-api-uo-target-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Форми без аргументів/з одним йдуть по ExecuteLegacyManualAlias і керують чергою. Форми 2/7 викликають Target безпосередньо і відправляють Send_TargetObject, не чергу наступної мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-target-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge.Target не перевіряє активний cursor/збіг targetKey; передайте актуальний ID. Не використовуйте старий key від попереднього запиту. Виклик не чекає на прийняття сервером.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-target-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-target-uotarget--uotarget"></a>
#### `UO.Target()` — `UO.Target()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="entry-api-uo-target-uotargetobject--uotargetany"></a>
#### `UO.Target(object)` — `UO.Target(Any)`

**Параметри:** `object` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="entry-api-uo-target-uotargettargetkey-target--uotargetanyany"></a>
#### `UO.Target(targetKey, target)` — `UO.Target(Any,Any)`

**Параметри:** `targetKey` (Any), `target` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](Runtime-Helpers-B#helper-b83d8e306a5bf074).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Target: lasttile is unavailable")`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out int serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Target(InjectionValue targetKey, InjectionValue target)

        {

            int key = NumberConversions.ToInt(targetKey);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;



            if (selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

            {

                int[] tile = bridge.LastTile() ?? Array.Empty<int>();

                if (tile.Length >= 4)

                    bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3]);

                else

                    SystemMessage("UO.Target: lasttile is unavailable");

                return;

            }



            if (TryGetObject(target, out int serial))

                bridge.Target(key, serial, 0, 0, 0, 0, 0);

            else

                SystemMessage($"UO.Target: invalid target '{selector}'");

        }
```

<a name="entry-api-uo-target-uotargettargetkey-target-targettype-type-x-y-z--uotargetanyanyanyanyanyanyany"></a>
#### `UO.Target(targetKey, target, targetType, type, x, y, z)` — `UO.Target(Any,Any,Any,Any,Any,Any,Any)`

**Параметри:** `targetKey` (Any), `target` (Any), `targetType` (Any), `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](Runtime-Helpers-0#helper-0b33b8a261f4e332).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetbyresource"></a>

[Українська](UO-Commands-29#entry-api-uo-targetbyresource) · [Русский](RU-UO-Commands-29#entry-api-uo-targetbyresource) · [English](EN-UO-Commands-22#entry-api-uo-targetbyresource) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetbyresource) · [Français](FR-UO-Commands-25#entry-api-uo-targetbyresource) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetbyresource) · [Español](ES-UO-Commands-24#entry-api-uo-targetbyresource) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetbyresource) · [日本語](JA-UO-Commands-26#entry-api-uo-targetbyresource) · [한국어](KO-UO-Commands-25#entry-api-uo-targetbyresource)

<a name="entry-api-uo-targetbyresource-uotargetbyresource"></a>
## UO.TargetByResource

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-targetbyresource-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TargetByResource(object? objID, object? resource);
```

Шукає предмет по graphic, готує задану мету та використовує знайдений предмет.

<a name="entry-api-uo-targetbyresource-параметри"></a>
### Параметри

- `objID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `resource` — Graphic/type предмета для пошуку, дозволяється ResolveType; це не номер поля resource із Pascal API.

<a name="entry-api-uo-targetbyresource-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-targetbyresource-поведінка"></a>
### Поведінка

- У цій реалізації FindType(ResolveType(Resource), -1, 0, -1, true) шукає предмет. Якщо found != 0, спочатку bridge.WaitTargetObject(ObjID), потім bridge.UseObject(found).
- Нічого не знайдено – нічого не ставиться та не використовується. Команда не надсилає окремий resource-target-пакет; scope=0 вибирає предмети з RootContainer=Player.Serial, включаючи вміст інвентарю/екіпірування; recursive=true передається bridge, але ця гілка scope0 сама використовує RootContainer.

<a name="entry-api-uo-targetbyresource-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-targetbyresource-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Шукає предмет по graphic, готує задану мету та використовує знайдений предмет.

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- У цій реалізації FindType(ResolveType(Resource), -1, 0, -1, true) шукає предмет. Якщо found != 0, спочатку bridge.WaitTargetObject(ObjID), потім bridge.UseObject(found).

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetbyresource-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Нічого не знайдено – нічого не ставиться та не використовується. Команда не надсилає окремий resource-target-пакет; scope=0 вибирає предмети з RootContainer=Player.Serial, включаючи вміст інвентарю/екіпірування; recursive=true передається bridge, але ця гілка scope0 сама використовує RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetbyresource-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-targetbyresource-uotargetbyresourceobjid-resource--uotargetbyresourceanyany"></a>
#### `UO.TargetByResource(objID, resource)` — `UO.TargetByResource(Any,Any)`

**Параметри:** `objID` (Any), `resource` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b581b36419b1652e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetid"></a>

[Українська](UO-Commands-29#entry-api-uo-targetid) · [Русский](RU-UO-Commands-29#entry-api-uo-targetid) · [English](EN-UO-Commands-22#entry-api-uo-targetid) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetid) · [Français](FR-UO-Commands-25#entry-api-uo-targetid) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetid) · [Español](ES-UO-Commands-24#entry-api-uo-targetid) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetid) · [日本語](JA-UO-Commands-26#entry-api-uo-targetid) · [한국어](KO-UO-Commands-25#entry-api-uo-targetid)

<a name="entry-api-uo-targetid-uotargetid"></a>
## UO.TargetID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-targetid-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.TargetID();
```

Читає ідентифікатор поточного курсору цілі.

<a name="entry-api-uo-targetid-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-targetid-повернене-значення"></a>
### Повернене значення

int - 32 біта ID курсора, а не serial останнього об'єкта. За відсутності курсору повертається 0. Якщо старший біт встановлено, int негативний; Int2Hex зберігає його біти. Реальний cursorID=0 та локальний приціл також можуть давати 0: перевіряйте TargetPresent для визначення активності. У цьому клієнті спеціальна ненульова підстановка для нульового ID не використовується.

<a name="entry-api-uo-targetid-поведінка"></a>
### Поведінка

- LastTarget/GetSerial("lasttarget") відносяться до вибраного об'єкта, TargetID - до запиту мети. Ці значення не можна замінювати одне одним.

<a name="entry-api-uo-targetid-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-targetid-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-targetid-1-вивести-id-активного-курсору---прямий-скрипт"></a>
#### 1. Вивести ID активного курсору - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Int2Hex дозволяє бачити всі біти ID, включаючи старший біт.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetid-2-розрізнити-два-види-id---функція-сценарію"></a>
#### 2. Розрізнити два види ID - функція сценарію

**Параметри та порядок виконання:**

- cursor - ID прицілу, object - serial об'єкта.
- У TargetToObject передають object, а не cursor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="entry-api-uo-targetid-3-перевірити-після-очікування--клас-сценарію"></a>
#### 3. Перевірити після очікування – клас сценарію

**Параметри та порядок виконання:**

- 1000 - тайм-аут очікування в мілісекундах.
- Ознакою появи є результат WaitForTarget; знак cursor для цього не перевіряється.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetid-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-targetid-uotargetid--uotargetid"></a>
#### `UO.TargetID()` — `UO.TargetID()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6111d2cfd43a168b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targettoxyz"></a>

[Українська](UO-Commands-29#entry-api-uo-targettoxyz) · [Русский](RU-UO-Commands-29#entry-api-uo-targettoxyz) · [English](EN-UO-Commands-23#entry-api-uo-targettoxyz) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targettoxyz) · [Français](FR-UO-Commands-25#entry-api-uo-targettoxyz) · [Italiano](IT-UO-Commands-24#entry-api-uo-targettoxyz) · [Español](ES-UO-Commands-24#entry-api-uo-targettoxyz) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targettoxyz) · [日本語](JA-UO-Commands-26#entry-api-uo-targettoxyz) · [한국어](KO-UO-Commands-25#entry-api-uo-targettoxyz)

<a name="entry-api-uo-targettoxyz-uotargettoxyz"></a>
## UO.TargetToXYZ

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-targettoxyz-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TargetToXYZ(object? x, object? y, object? z);
```

Негайно відповідає вже активний серверний приціл координатами тайла.

<a name="entry-api-uo-targettoxyz-параметри"></a>
### Параметри

- `x` — Світова координата X на поточній карті, 0..65535. Це не піксель екрана чи координата гампа.
- `y` — Світова координата Y на поточній карті, 0..65535.
- `z` — Висота ігрової точки, для мережного target використовуйте -128..127. Це не поверх і не шар екіпірування.

<a name="entry-api-uo-targettoxyz-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="entry-api-uo-targettoxyz-поведінка"></a>
### Поведінка

- Без активного серверного курсору нічого не робить і не створює відкладеної відповіді. Для попередньої підготовки використовуйте WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Локальні ClientRequest* та інші callback-приціли цією командою не обробляються.
- Ціль з graphic=0 вимагає координатного прицілу; предметний приціл не сприймає землю.

<a name="entry-api-uo-targettoxyz-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-targettoxyz-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-targettoxyz-1-відповісти-на-відкритий-приціл--прямий-скрипт"></a>
#### 1. Відповісти на відкритий приціл – прямий скрипт

**Параметри та порядок виконання:**

- Параметри задають приклад реальної точки: замініть координати та graphic потрібними значеннями.
- У чергу майбутніх прицілів нічого не додається.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-2-спочатку-дочекатися-прицілу--функція-сценарію"></a>
#### 2. Спочатку дочекатися прицілу – функція сценарію

**Параметри та порядок виконання:**

- 3000 - максимум очікування в мілісекундах; дію, що запросило приціл, має бути виконане раніше.
- Команда викликається лише після появи прицілу; ігрова дія може завершитися відмовою сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-3-перевірити-відсутність-відкладеної-відповіді--клас-сценарію"></a>
#### 3. Перевірити відсутність відкладеної відповіді – клас сценарію

**Параметри та порядок виконання:**

- CancelTarget закриває старий приціл та очищає чергу.
- За відсутності нового прицілу, виклик не створює очікування. Виведення черги залишається 0, якщо інший скрипт її не змінив.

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targettoxyz-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-targettoxyz-uotargettoxyzx-y-z--uotargettoxyzanyanyany"></a>
#### `UO.TargetToXYZ(x, y, z)` — `UO.TargetToXYZ(Any,Any,Any)`

**Параметри:** `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8c27fea0507cb4b8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targeting"></a>

[Українська](UO-Commands-29#entry-api-uo-targeting) · [Русский](RU-UO-Commands-29#entry-api-uo-targeting) · [English](EN-UO-Commands-23#entry-api-uo-targeting) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targeting) · [Français](FR-UO-Commands-25#entry-api-uo-targeting) · [Italiano](IT-UO-Commands-24#entry-api-uo-targeting) · [Español](ES-UO-Commands-24#entry-api-uo-targeting) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targeting) · [日本語](JA-UO-Commands-26#entry-api-uo-targeting) · [한국어](KO-UO-Commands-25#entry-api-uo-targeting)

<a name="entry-api-uo-targeting-uotargeting"></a>
## UO.Targeting

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-targeting-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Targeting();
```

Перевіряє наявність активного курсора вибору мети клієнта.

<a name="entry-api-uo-targeting-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-targeting-повернене-значення"></a>
### Повернене значення

int 1 — TargetManager.IsTargeting встановлений; 0 — активного курсору немає. Враховується і локальний callback-приціл. Це не serial і не стан черги WaitTarget.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-targeting-поведінка"></a>
### Поведінка

- Читає стан один раз; не чекає появи курсору.
- Для очікування серверного прицілу після ігрової дії використовуйте WaitForTarget. Для результату локального ClientRequest* - WaitForClientTargetResponse.

<a name="entry-api-uo-targeting-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-targeting-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="entry-api-uo-targeting-1-показати-стан---прямий-скрипт"></a>
#### 1. Показати стан - прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Виводиться 1 або 0.

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="entry-api-uo-targeting-2-скасувати-відкритий-курсор--функція-сценарію"></a>
#### 2. Скасувати відкритий курсор – функція сценарію

**Параметри та порядок виконання:**

- Умову перевіряє активний курсор.
- CancelTarget у цьому клієнті також очищає підготовлені відповіді.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targeting-3-після-запиту-ігрової-дії-клас-сценарію"></a>
#### 3. Після запиту ігрової дії клас сценарію

**Параметри та порядок виконання:**

- UseSkill запитує навичку, WaitForTarget чекає до 3000 мс.
- TargetToObject відповідає лише на активний серверний target; при тайм-ауті гілка не виконується.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targeting-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-targeting-uotargeting--uotargeting"></a>
#### `UO.Targeting()` — `UO.Targeting()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](Runtime-Helpers-9#helper-9b373f1db195c12b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminate"></a>

[Українська](UO-Commands-29#entry-api-uo-terminate) · [Русский](RU-UO-Commands-29#entry-api-uo-terminate) · [English](EN-UO-Commands-23#entry-api-uo-terminate) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminate) · [Français](FR-UO-Commands-25#entry-api-uo-terminate) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminate) · [Español](ES-UO-Commands-24#entry-api-uo-terminate) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminate) · [日本語](JA-UO-Commands-26#entry-api-uo-terminate) · [한국어](KO-UO-Commands-25#entry-api-uo-terminate)

<a name="entry-api-uo-terminate-uoterminate"></a>
## UO.Terminate

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-terminate-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Terminate();
void UO.Terminate(object? subrutineName);
```

<a name="entry-api-uo-terminate-параметри"></a>
### Параметри

- `subrutineName` — Необов’язковий рядок. Без аргументу або з порожнім рядком вибирається останній запущений файл; "all" запитує скасування всіх запусків. Для файлів C# використовуйте точний ключ із каталогу, наприклад `harvest.csx::Main`. Довільне ім’я локального callback, наприклад `Harvest`, працює лише після його явної реєстрації через `RegisterRoutine`. Сам файл має один вхід `Main`; окремі методи класу не стають автоматично окремими запускними процедурами.

<a name="entry-api-uo-terminate-повернене-значення"></a>
### Повернене значення

void: команда не повертає число та не очікує завершення робочого потоку. Вона негайно вимагає скасування. Виконання припиняється на найближчій перевірці скасування; паузи, точки зупинки та вбудовані очікування перериваються. Серверні дії, які вже відправлені до скасування, не відкочуються.

<a name="entry-api-uo-terminate-поведінка"></a>
### Поведінка

Значення `UO.FunRunning(name) == 0` також можливе одразу після запиту скасування. Воно не означає, що блок `finally` попереднього callback уже завершився. Повторний `CallSub` або `Exec` того самого локального імені пропускається, поки попередній обробник фактично не завершить роботу.

- UO.Terminate() вибирає процедуру по порядку запуску, а не по імені, рядку редактора, часу останньої дії або порядку відображення. Поставлена ​​на паузу процедура також вважається запущеною.
- Очищається локальний приціл, що належить цьому запуску, і скасовується автоматичний маршрут, що залишився. Скасування руху виконується на ігровому потоці; якщо маршрут вже замінено іншим запуском або користувачем, колишній власник його не зупиняє. Надіслані серверу кроки не відгукуються.
- Команда залишається доступною при увімкненому налаштуванні одного одночасного запуску. Скасована процедура звільняє місце лише після очищення свого робочого потоку; раніше новий запуск пропускається.
- При зупинці на ім'я також скасовуються відповідні відкладені запуски. Завершені процедури не змінюються. Про відсутність відповідного запуску клієнт повідомляє статус. Виклик стороннього нативного плагіна, який не підтримує скасування, не можна безпечно перервати примусовим знищенням потоку.

<a name="entry-api-uo-terminate-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

Для файлів C# використовуйте точний ключ із каталогу, наприклад `harvest.csx::Main`. Довільне ім’я локального callback, наприклад `Harvest`, працює лише після його явної реєстрації через `RegisterRoutine`. Сам файл має один вхід `Main`; окремі методи класу не стають автоматично окремими запускними процедурами.

<a name="entry-api-uo-terminate-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
UO.Terminate("harvest.csx::Main");
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-1-зупинити-харвест-на-імя-залишивши-решту-процедур--прямий-скрипт"></a>
#### 1. Зупинити харвест на ім'я, залишивши решту процедур — прямий скрипт

Приклад запитує скасування вже запущеного `harvest.csx::Main`. Повідомлення не підтверджує завершення його `finally` або відкат ігрових дій.

```csharp
var procedureName = "harvest.csx::Main";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-2-вибрати-main-тільки-з-певного-файлу--функція-сценарію"></a>
#### 2. Вибрати Main тільки з певного файлу – функція сценарію

Точний ключ `harvest.csx::Main` відрізняється від `heal.csx::Main`. Замініть демонстраційний ключ на ключ свого завантаженого файлу; довільні суфікси на кшталт `#2` не створюють другого входу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

<a name="entry-api-uo-terminate-3-сумісна-консольна-форма-через-exec--клас-сценарію"></a>
#### 3. Сумісна консольна форма через Exec – клас сценарію

Рядок `terminate harvest.csx::Main` передає той самий ключ через `UO.Exec`. Ключ із пробілами потрібно взяти в лапки всередині командного рядка.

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
        var command = "terminate harvest.csx::Main";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

<a name="entry-api-uo-terminate-4-зупинити-останній-запуск-за-низького-здоровя--прямий-скрипт"></a>
#### 4. Зупинити останній запуск за низького здоров'я — прямий скрипт

**Параметри та порядок виконання:**

- Форма без аргументів вибирає останній запущений скрипт, включаючи поставлений паузу. Це політика прикладу, а чи не обов'язкова реакція низьке здоров'я; повідомлення виводиться до запиту скасування.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminate-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-terminate-uoterminate--uoterminate"></a>
#### `UO.Terminate()` — `UO.Terminate()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](Runtime-Helpers-6#helper-66fb45b9e4b6fdd2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(string.Empty)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Terminate() => bridge.Terminate(string.Empty);
```

<a name="entry-api-uo-terminate-uoterminatesubrutinename--uoterminatestring"></a>
#### `UO.Terminate(subrutineName)` — `UO.Terminate(String)`

**Параметри:** `subrutineName` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-7#helper-7695f77f11e1d761).
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](Runtime-Helpers-6#helper-6205bb5821527188).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(subrutineName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminateall"></a>

[Українська](UO-Commands-29#entry-api-uo-terminateall) · [Русский](RU-UO-Commands-29#entry-api-uo-terminateall) · [English](EN-UO-Commands-23#entry-api-uo-terminateall) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminateall) · [Français](FR-UO-Commands-25#entry-api-uo-terminateall) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminateall) · [Español](ES-UO-Commands-24#entry-api-uo-terminateall) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminateall) · [日本語](JA-UO-Commands-26#entry-api-uo-terminateall) · [한국어](KO-UO-Commands-25#entry-api-uo-terminateall)

<a name="entry-api-uo-terminateall-uoterminateall"></a>
## UO.TerminateAll

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-terminateall-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-terminateall-повернене-значення"></a>
### Повернене значення

void: немає результату. Команда запитує скасування всіх поточних запусків і повертає управління коду, що викликає, якщо він сам не був скасований. Очищення робочих потоків здійснюється після спрацювання їх перевірок скасування.

<a name="entry-api-uo-terminateall-поведінка"></a>
### Поведінка

- Точний синтаксис - UO.TerminateAll(), без пробілу всередині імені та без аргументів. UO.Terminate("all") підтримується як сумісний альтернативний запис.
- Зупиняються працюючі процедури, процедури на ручній паузі та на точці зупинки, вбудовані очікування та зареєстровані відкладені запуски. Повторний дзвінок за відсутності роботи безпечний.
- Зняття локальних прицілів та автоматичних маршрутів враховує їх власників. маршрут зупиненого скрипта, що залишився, скасовується на ігровому потоці; новий маршрут користувача, який його замінив, зберігається. Вже надіслані пакети руху не скасовуються.
- Скасування не відкочує вже надіслані серверу дії. Код сторонніх нативних плагінів без підтримки скасування не можна безпечно знищити разом із потоком. Нові явні запуски після виконання команди дозволені; при включеній галочці вони чекають на звільнення місця в тому сенсі, що спроба до завершення очищення пропускається, а не ставиться в чергу.

<a name="entry-api-uo-terminateall-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-terminateall-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TerminateAll");
UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-1-зупинити-всі-скрипти-з-перевірки-всередині-робочого-скрипта--прямий-скрипт"></a>
#### 1. Зупинити всі скрипти з перевірки всередині робочого скрипта – прямий скрипт

**Параметри та порядок виконання:**

- TerminateAll немає параметрів. Умова UO.Dead() перевіряє смерть персонажа перед черговою ітерацією.
- Під час виконання умови скасовуються і поточний Main, та інші запуски C#. Повідомлення Print розташоване до зупинки, оскільки після неї код цієї процедури припиняється.
- WaitAsync(250) задає паузу 250 мілісекунд між перевірками у цьому прикладі. Команда зупинки не змінює тривалість звичайних пауз скрипту.

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-terminateall-2-сумісна-форма-з-all---функція-сценарію"></a>
#### 2. Сумісна форма з all - функція сценарію

**Параметри та порядок виконання:**

- У цьому альтернативному записі використовується UO.Terminate з одним параметром subrutineName="all". Це еквівалент UO.TerminateAll().
- Рядок all – спеціальне значення, а не ім'я процедури, яке потрібно оголосити. Скасується і EmergencyStop.
- Для аварійної ігрової клавіші використовуйте однорядкову команду з першого прикладу: окрема процедура EmergencyStop сама підпорядковується забороні паралельних запусків.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

<a name="entry-api-uo-terminateall-3-зупинити-спільну-роботу-якщо-обовязковий-обєкт-став-недоступним--клас-сценарію"></a>
#### 3. Зупинити спільну роботу, якщо обов'язковий об'єкт став недоступним — клас сценарію

**Параметри та порядок виконання:**

- GetSerial зберігає serial обов'язкового об'єкта, тут власного рюкзака. Exists=0 означає, що цей об'єкт зараз невідомий клієнту.
- TerminateAll викликається без аргументів лише при порушенні вибраної умови. Ця політика зупиняє всі процедури, а не лише роботу з цим рюкзаком.
- Спочатку виводиться причина зупинки. Після запиту скасування поточна процедура також припиняється; розраховувати виконання наступного дії не можна.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-terminateall-4-зупинити-всю-роботу-після-втрати-зєднання"></a>
#### 4. Зупинити всю роботу після втрати з'єднання.

**Параметри та порядок виконання:**

- За відсутності з'єднання вибирається зупинка всіх запусків. Команда не повертає кількість скасованих скриптів і скасовує поточний запуск.

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminateall-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-terminateall-uoterminateall--uoterminateall"></a>
#### `UO.TerminateAll()` — `UO.TerminateAll()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TerminateAll`](Runtime-Helpers-0#helper-0673761e99013dfe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate("all")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textclear"></a>

[Українська](UO-Commands-29#entry-api-uo-textclear) · [Русский](RU-UO-Commands-29#entry-api-uo-textclear) · [English](EN-UO-Commands-23#entry-api-uo-textclear) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textclear) · [Français](FR-UO-Commands-25#entry-api-uo-textclear) · [Italiano](IT-UO-Commands-24#entry-api-uo-textclear) · [Español](ES-UO-Commands-24#entry-api-uo-textclear) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textclear) · [日本語](JA-UO-Commands-27#entry-api-uo-textclear) · [한국어](KO-UO-Commands-25#entry-api-uo-textclear)

<a name="entry-api-uo-textclear-uotextclear"></a>
## UO.TextClear

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-textclear-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TextClear();
```

Очищає буфер локального вікна.

<a name="entry-api-uo-textclear-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-textclear-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-textclear-поведінка"></a>
### Поведінка

- Очищає _textWindow; якщо вікно було відкрито, знову показує його з порожнім списком. Зачинене вікно залишається зачиненим. Журнал клієнта не очищується.
- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

<a name="entry-api-uo-textclear-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-textclear-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="entry-api-uo-textclear-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Очищає буфер локального вікна.

```csharp
UO.TextClear();
```

<a name="entry-api-uo-textclear-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Очищає _textWindow; якщо вікно було відкрито, знову показує його з порожнім списком. Зачинене вікно залишається зачиненим. Журнал клієнта не очищується.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="entry-api-uo-textclear-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textclear-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](Runtime-Helpers-0#helper-009cc8c5e186a5b0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textclose"></a>

[Українська](UO-Commands-29#entry-api-uo-textclose) · [Русский](RU-UO-Commands-29#entry-api-uo-textclose) · [English](EN-UO-Commands-23#entry-api-uo-textclose) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textclose) · [Français](FR-UO-Commands-25#entry-api-uo-textclose) · [Italiano](IT-UO-Commands-24#entry-api-uo-textclose) · [Español](ES-UO-Commands-24#entry-api-uo-textclose) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textclose) · [日本語](JA-UO-Commands-27#entry-api-uo-textclose) · [한국어](KO-UO-Commands-25#entry-api-uo-textclose)

<a name="entry-api-uo-textclose-uotextclose"></a>
## UO.TextClose

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-textclose-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TextClose();
```

Закриває локальне вікно тексту, зберігаючи буфер.

<a name="entry-api-uo-textclose-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-textclose-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-textclose-поведінка"></a>
### Поведінка

- Задає _textWindowOpen=false та Dispose існуючого BadNewbieTextWindowGump. Список _textWindow не очищається; TextOpen знову покаже рядки.
- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

<a name="entry-api-uo-textclose-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-textclose-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="entry-api-uo-textclose-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Закриває локальне вікно тексту, зберігаючи буфер.

```csharp
UO.TextClose();
```

<a name="entry-api-uo-textclose-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Задає _textWindowOpen=false та Dispose існуючого BadNewbieTextWindowGump. Список _textWindow не очищається; TextOpen знову покаже рядки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="entry-api-uo-textclose-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textclose-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](Runtime-Helpers-9#helper-943f68a281f99c3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textopen"></a>

[Українська](UO-Commands-29#entry-api-uo-textopen) · [Русский](RU-UO-Commands-29#entry-api-uo-textopen) · [English](EN-UO-Commands-23#entry-api-uo-textopen) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textopen) · [Français](FR-UO-Commands-25#entry-api-uo-textopen) · [Italiano](IT-UO-Commands-24#entry-api-uo-textopen) · [Español](ES-UO-Commands-24#entry-api-uo-textopen) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textopen) · [日本語](JA-UO-Commands-27#entry-api-uo-textopen) · [한국어](KO-UO-Commands-25#entry-api-uo-textopen)

<a name="entry-api-uo-textopen-uotextopen"></a>
## UO.TextOpen

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-textopen-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TextOpen();
```

Відкриває локальне вікно тексту.

<a name="entry-api-uo-textopen-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-textopen-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-textopen-поведінка"></a>
### Поведінка

- Зберігає _textWindowOpen=true і викликає BadNewbieTextWindowGump.Show з поточним _textWindow. Буфер не очищується; повторне відкриття показує накопичені рядки.
- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

<a name="entry-api-uo-textopen-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-textopen-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="entry-api-uo-textopen-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відкриває локальне вікно тексту.

```csharp
UO.TextOpen();
```

<a name="entry-api-uo-textopen-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Зберігає _textWindowOpen=true і викликає BadNewbieTextWindowGump.Show з поточним _textWindow. Буфер не очищується; повторне відкриття показує накопичені рядки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="entry-api-uo-textopen-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textopen-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](Runtime-Helpers-6#helper-68926b02930238ec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textprint"></a>

[Українська](UO-Commands-29#entry-api-uo-textprint) · [Русский](RU-UO-Commands-29#entry-api-uo-textprint) · [English](EN-UO-Commands-23#entry-api-uo-textprint) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textprint) · [Français](FR-UO-Commands-25#entry-api-uo-textprint) · [Italiano](IT-UO-Commands-24#entry-api-uo-textprint) · [Español](ES-UO-Commands-24#entry-api-uo-textprint) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textprint) · [日本語](JA-UO-Commands-27#entry-api-uo-textprint) · [한국어](KO-UO-Commands-25#entry-api-uo-textprint)

<a name="entry-api-uo-textprint-uotextprint"></a>
## UO.TextPrint

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-textprint-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.TextPrint(object? text);
```

Додає рядок до локального текстового вікна та відкриває його.

<a name="entry-api-uo-textprint-параметри"></a>
### Параметри

- `text` — Текст через ToString; зберігається як переданий.

<a name="entry-api-uo-textprint-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="entry-api-uo-textprint-поведінка"></a>
### Поведінка

- При ліміті MaxTextWindowLines=2000 видаляє старі рядки, потім додає text або порожній рядок, задає _textWindowOpen=true і показує вікно. Це не UO.Print у журнал і не мова серверу.
- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

<a name="entry-api-uo-textprint-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-textprint-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="entry-api-uo-textprint-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Додає рядок до локального текстового вікна та відкриває його.

```csharp
UO.TextPrint("Example");
```

<a name="entry-api-uo-textprint-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- При ліміті MaxTextWindowLines=2000 видаляє старі рядки, потім додає text або порожній рядок, задає _textWindowOpen=true і показує вікно. Це не UO.Print у журнал і не мова серверу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="entry-api-uo-textprint-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Дія відноситься до локального інтерфейсу/буфера; мережного повідомлення та серверного підтвердження немає.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textprint-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**Параметри:** `text` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](Runtime-Helpers-C#helper-c869807c1683b0ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ticksdead"></a>

[Українська](UO-Commands-29#entry-api-uo-ticksdead) · [Русский](RU-UO-Commands-29#entry-api-uo-ticksdead) · [English](EN-UO-Commands-23#entry-api-uo-ticksdead) · [Deutsch](DE-UO-Commands-24#entry-api-uo-ticksdead) · [Français](FR-UO-Commands-25#entry-api-uo-ticksdead) · [Italiano](IT-UO-Commands-24#entry-api-uo-ticksdead) · [Español](ES-UO-Commands-24#entry-api-uo-ticksdead) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-ticksdead) · [日本語](JA-UO-Commands-27#entry-api-uo-ticksdead) · [한국어](KO-UO-Commands-25#entry-api-uo-ticksdead)

<a name="entry-api-uo-ticksdead-uoticksdead"></a>
## UO.TicksDead

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-ticksdead-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TicksDead();
```

Читає чи вперше встановлює позначку поміченої смерті.

<a name="entry-api-uo-ticksdead-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-ticksdead-повернене-значення"></a>
### Повернене значення

int - UO.Timer в десятих секунди від старту runtime, спочатку 0. Чи не число смертей і не тривалість смерті.

<a name="entry-api-uo-ticksdead-поведінка"></a>
### Поведінка

- При кожному дзвінку, якщо bridge.Dead()!=0 та ticksDead==0, зберігає Timer(). Інакше повертає колишнє ticksDead. Після пожвавлення поле цим способом не скидається.
- Це позначка першого дзвінка TicksDead під час поміченої смерті, не точний час серверної події. У першій десятій секунді значення 0 може бути встановлене повторно.

<a name="entry-api-uo-ticksdead-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-ticksdead-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TicksDead();
UO.Print("TicksDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-ticksdead-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає чи вперше встановлює позначку поміченої смерті.

```csharp
UO.Print(UO.TicksDead());
```

<a name="entry-api-uo-ticksdead-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- При кожному дзвінку, якщо bridge.Dead()!=0 та ticksDead==0, зберігає Timer(). Інакше повертає колишнє ticksDead. Після пожвавлення поле цим способом не скидається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ticksdead-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це позначка першого дзвінка TicksDead під час поміченої смерті, не точний час серверної події. У першій десятій секунді значення 0 може бути встановлене повторно.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ticksdead-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-ticksdead-uoticksdead--uoticksdead"></a>
#### `UO.TicksDead()` — `UO.TicksDead()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksDead`](Runtime-Helpers-4#helper-41d6f60b1ca1b7a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TicksDead()

        {

            if (bridge.Dead() != 0 && ticksDead == 0)

                ticksDead = Timer();

            return ticksDead;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tickstarget"></a>

[Українська](UO-Commands-29#entry-api-uo-tickstarget) · [Русский](RU-UO-Commands-29#entry-api-uo-tickstarget) · [English](EN-UO-Commands-23#entry-api-uo-tickstarget) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tickstarget) · [Français](FR-UO-Commands-25#entry-api-uo-tickstarget) · [Italiano](IT-UO-Commands-24#entry-api-uo-tickstarget) · [Español](ES-UO-Commands-24#entry-api-uo-tickstarget) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tickstarget) · [日本語](JA-UO-Commands-27#entry-api-uo-tickstarget) · [한국어](KO-UO-Commands-25#entry-api-uo-tickstarget)

<a name="entry-api-uo-tickstarget-uotickstarget"></a>
## UO.TicksTarget

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-tickstarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.TicksTarget();
```

Читає позначку часу останньої підготовки мети через WaitTargetObject/WaitTargetTile та їх оболонки, що викликають.

<a name="entry-api-uo-tickstarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-tickstarget-повернене-значення"></a>
### Повернене значення

int - значення UO.Timer в момент підготовки, в десятих частках секунди від запуску runtime. До першої такої підготовки - "0". Це позначка, не тривалість очікування, не мілісекунди і не ID цілі.

<a name="entry-api-uo-tickstarget-поведінка"></a>
### Поведінка

- Безпосередні TargetToObject/TargetToTile/TargetToXYZ не готують чергу і цю позначку не оновлюють.
- Деякі команди пошуку відповідають безпосередньо через bridge; TicksTarget не є універсальним часом будь-якої зміни target.

<a name="entry-api-uo-tickstarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-tickstarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.TicksTarget();
UO.Print("TicksTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-tickstarget-1-запамятати-момент-підготовки--прямий-скрипт"></a>
#### 1. Запам'ятати момент підготовки – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає; WaitTargetSelf оновлює позначку.
- stamp вимірюється десятими частками секунди.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-tickstarget-2-обчислити-минулий-час--функція-сценарію"></a>
#### 2. Обчислити минулий час – функція сценарію

**Параметри та порядок виконання:**

- UO.Wait=250 мілісекунд.
- Через дискретність позначки elapsed зазвичай 2 або 3, а не 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tickstarget-3-переконатись-у-однаковому-часі-для-числового-serial--клас-сценарію"></a>
#### 3. Переконатись у однаковому часі для числового serial — клас сценарію

**Параметри та порядок виконання:**

- selfId - int serial свого персонажа.
- Числова форма оновлює позначку як рядкова; параметрів у TicksTarget немає.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tickstarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-tickstarget-uotickstarget--uotickstarget"></a>
#### `UO.TicksTarget()` — `UO.TicksTarget()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksTarget`](Runtime-Helpers-1#helper-1b7ec99ebaac6a6e).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-time"></a>

[Українська](UO-Commands-29#entry-api-uo-time) · [Русский](RU-UO-Commands-30#entry-api-uo-time) · [English](EN-UO-Commands-23#entry-api-uo-time) · [Deutsch](DE-UO-Commands-24#entry-api-uo-time) · [Français](FR-UO-Commands-25#entry-api-uo-time) · [Italiano](IT-UO-Commands-24#entry-api-uo-time) · [Español](ES-UO-Commands-24#entry-api-uo-time) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-time) · [日本語](JA-UO-Commands-27#entry-api-uo-time) · [한국어](KO-UO-Commands-25#entry-api-uo-time)

<a name="entry-api-uo-time-uotime"></a>
## UO.Time

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-time-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Time();
```

Читає місцеву добу комп'ютера числом HHMMSS. Зручна для вибору дозволеного часу, не для вимірювання тривалості.

<a name="entry-api-uo-time-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-time-повернене-значення"></a>
### Повернене значення

int HHMMSS, 0..235959 з допустимими хвилинами та секундами. 07:29:35 -> 72935; опівночі -> 0. Нуль - допустимий час, а не помилка і не логічний прапор false.

<a name="entry-api-uo-time-поведінка"></a>
### Поведінка

- Параметрів немає, форм із аргументами немає. Порожні дужки лише читають час: виклик не чекає, не запускає таймер та не відправляє пакети у гру.
- RealTimeSource.Now читає DateTime.Now: місцеву дату/час комп'ютера, не UTC, не час шарду та не ігровий годинник. Часовий пояс, літній час та ручний переведення годинника впливають на результат. Кожен дзвінок фіксує окремий момент.
- Початкові нулі не зберігаються, мілісекунд немає. Чисельно ?13:00:00? мінус ?12:59:59? дає ?4041?, хоча пройшла одна секунда. Опівночі значення знову стає нулем.
- Не віднімайте календарні коди для розрахунку затримки. Використовуйте Timer() та дві позначки одного запуску. Календарний годинник може перевестися назад.

<a name="entry-api-uo-time-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-time-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Time();
UO.Print("Time: " + Convert.ToString(result));
```

<a name="entry-api-uo-time-1-показати-окремі-поля-часу--прямий-скрипт"></a>
#### 1. Показати окремі поля часу – прямий скрипт

**Параметри та порядок виконання:**

- stamp читається один раз, щоб не змішати різні секунди. Int(stamp/10000) - годинник; Int(stamp/100) MOD 100 - хвилини; MOD 100 - секунди. Простий рядок не доповнює поля нулями.

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

<a name="entry-api-uo-time-2-дозволити-серію-лише-у-вечірньому-інтервалі--функція-сценарію"></a>
#### 2. Дозволити серію лише у вечірньому інтервалі – функція сценарію

**Параметри та порядок виконання:**

- 180000 - 18:00:00 включно; 220000 — 22:00:00 не включно. Одна перевірка вирішує, чи продовжувати Main. Розклад не реєструється, серія автоматично не запускається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-time-3-врахувати-інтервал-через-північ--клас-сценарію"></a>
#### 3. Врахувати інтервал через північ — клас сценарію

**Параметри та порядок виконання:**

- ClockInWindow(stamp,first,last) приймає допустимі HHMMSS. 230000..20000 означає від 23:00 включно до 02:00 не включно: OR враховує північ. Рівні межі означають пустий інтервал. У тихий період Main завершується; функцію наведено цілком.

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-time-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-time-uotime--uotime"></a>
#### `UO.Time()` — `UO.Time()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Time`](Runtime-Helpers-A#helper-ae980b23d1c98929).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Time()

        {

            var now = timeSource.Now;

            return now.Hour * 10000 + now.Minute * 100 + now.Second;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-timer"></a>

[Українська](UO-Commands-29#entry-api-uo-timer) · [Русский](RU-UO-Commands-30#entry-api-uo-timer) · [English](EN-UO-Commands-23#entry-api-uo-timer) · [Deutsch](DE-UO-Commands-24#entry-api-uo-timer) · [Français](FR-UO-Commands-25#entry-api-uo-timer) · [Italiano](IT-UO-Commands-24#entry-api-uo-timer) · [Español](ES-UO-Commands-24#entry-api-uo-timer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-timer) · [日本語](JA-UO-Commands-27#entry-api-uo-timer) · [한국어](KO-UO-Commands-25#entry-api-uo-timer)

<a name="entry-api-uo-timer-uotimer"></a>
## UO.Timer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-timer-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Timer();
```

Читає час роботи поточного runtime в десятих частках секунди. Підходить для власних затримок та позначок дій.

<a name="entry-api-uo-timer-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-timer-повернене-значення"></a>
### Повернене значення

int 0..2147483647; одиниця - 100 мс. При 399 мс повернеться 3. Це показує годинник, а не true/false і не залишок перезаряджання.

<a name="entry-api-uo-timer-поведінка"></a>
### Поведінка

- Параметрів немає, форм із аргументами немає. Порожні дужки лише читають час: виклик не чекає, не запускає таймер та не відправляє пакети у гру.
- Початок відліку належить цьому екземпляру runtime. Нова запущена процедура може отримати новий годинник; не можна порівнювати значення різних запусків або зберігати їх як абсолютну дату. Під час UO.Wait та паузи скрипту реальний час продовжує йти.
- Дробна частина десятих відкидається. Приблизно через 2485.5 діб число досягає 2147483647 і залишається таким, не переповнюючись.
- Це ваша затримка, а не серверна перезарядка навички/заклинання та не підтвердження успіху. Команда не дозволяє обходити обмеження сервера на рух, заклинання чи скрипти.

<a name="entry-api-uo-timer-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-timer-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Timer();
UO.Print("Timer: " + Convert.ToString(result));
```

<a name="entry-api-uo-timer-1-виміряти-тривалість-операції---прямий-скрипт"></a>
#### 1. Виміряти тривалість операції - прямий скрипт

**Параметри та порядок виконання:**

- WaitAsync(250) запитує 250 мс; фактична затримка може бути більшою. Різниця двох позначок поділяється на 10.0 для отримання секунд. Крок показань UO.Timer - 100 мс.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-timer-2-обмежити-очікування-вже-запрошеного-прицілу-трьома-секундами--функція-сценарію"></a>
#### 2. Обмежити очікування вже запрошеного прицілу трьома секундами – функція сценарію

**Параметри та порядок виконання:**

- Межа 30 задана в одиницях цієї функції. UO.Wait(50) звільняє виконання між перевірками. UO.Targeting читає наявність прицілу; приклад не кастує і вибирає мету. Якщо приціл з'явився, цикл закінчується.
- Додаткова перевірка верхньої межі завершує очікування навіть при лічильнику, що зупинився на межі int. Статус прицілу читається повторно та може змінитися між читаннями.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-timer-3-власна-функція-інтервалу-між-спробами--клас-сценарію"></a>
#### 3. Власна функція інтервалу між спробами – клас сценарію.

**Параметри та порядок виконання:**

- IntervalPassed(started,current,interval) повністю визначена під Main. interval=5 — половина секунди в одиницях цього годинника. Негативний інтервал, зворотний хід та int на верхньому кордоні дають false; точне досягнення інтервалу дає true.
- Це ваша затримка, а не серверна перезарядка навички/заклинання та не підтвердження успіху. Команда не дозволяє обходити обмеження сервера на рух, заклинання чи скрипти.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-timer-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-timer-uotimer--uotimer"></a>
#### `UO.Timer()` — `UO.Timer()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-togglefly"></a>

[Українська](UO-Commands-29#entry-api-uo-togglefly) · [Русский](RU-UO-Commands-30#entry-api-uo-togglefly) · [English](EN-UO-Commands-23#entry-api-uo-togglefly) · [Deutsch](DE-UO-Commands-24#entry-api-uo-togglefly) · [Français](FR-UO-Commands-25#entry-api-uo-togglefly) · [Italiano](IT-UO-Commands-24#entry-api-uo-togglefly) · [Español](ES-UO-Commands-24#entry-api-uo-togglefly) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-togglefly) · [日本語](JA-UO-Commands-27#entry-api-uo-togglefly) · [한국어](KO-UO-Commands-25#entry-api-uo-togglefly)

<a name="entry-api-uo-togglefly-uotogglefly"></a>
## UO.ToggleFly

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-togglefly-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ToggleFly();
```

Запитує перемикання польоту свого Gargoyle: із землі — у політ, із польоту — на землю. Це дія, а UO.Flying() тільки перевіряє стан. Команда стане в нагоді перед маршрутом, що вимагає певного режиму.

<a name="entry-api-uo-togglefly-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-togglefly-повернене-значення"></a>
### Повернене значення

void - значення немає. Це не true/false і не підтвердження сервера. Фактичний результат перевіряйте через UO.Flying() після обробки серверної відповіді.

<a name="entry-api-uo-togglefly-поведінка"></a>
### Поведінка

- Єдина форма - UO.ToggleFly(), без ID, координат і параметра true/false. Належить до свого персонажа; політ іншого mobile змінити не можна.
- Відправляє запит 0xBF з підкомандою 0x0032. Сам виклик не перевіряє расу, версію протоколу, дозволу сервера та поточний режим; вибирайте його для свого Gargoyle на сервері з підтримкою польоту.
- Сервер може відмовити, а оновлення стану надходить пізніше. Не викликайте ToggleFly у циклі очікування: повторний запит може скасувати попереднє перемикання. Надішліть один запит і читайте Flying до тайм-ауту.
- Висота Z та ознака польоту - різні дані. UO.Flying() повертає int 1/true або 0/false; false також можливий за відсутності персонажа або старого протоколу.

<a name="entry-api-uo-togglefly-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-togglefly-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ToggleFly");
UO.ToggleFly();
```

<a name="entry-api-uo-togglefly-1-увімкнути-політ-за-потреби-та-перевірити-результат--прямий-скрипт"></a>
#### 1. Увімкнути політ за потреби та перевірити результат — прямий скрипт

**Параметри та порядок виконання:**

- Приклад призначений для свого Gargoyle на сервері, що підтримує політ. EnsureFlight(timeoutMs) повертає 1/true, якщо спостерігається політ, інакше 0/false. 2000 - межа очікування в мілісекундах; перевірки кожні 50 мс. Якщо вже летить, ToggleFly не викликається. Відправляється не більше одного запиту, потім перевіряється стан у відповідь. Пауза скрипта/затримка планувальника може збільшити реальний час.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-togglefly-2-запросити-посадку-лише-під-час-польоту--функція-сценарію"></a>
#### 2. Запросити посадку лише під час польоту – функція сценарію

**Параметри та порядок виконання:**

- До 40 очікувань по 50 мс, лише один запит. Перевірка Connected не дає прийняти вимкнення за успішну посадку. Пауза скрипта може збільшити час.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-togglefly-3-команда-ручного-перемикання-для-гарячої-клавіші--клас-сценарію"></a>
#### 3. Команда ручного перемикання для гарячої клавіші – клас сценарію

**Параметри та порядок виконання:**

- Призначте Main на клавішу одного запиту перемикання. Це не EnsureFlight: повторне натискання під час польоту запитує посадку. Повторні клавіші або два паралельні скрипти можуть надіслати кілька запитів; обмежувач тут не встановлюється.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-togglefly-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-togglefly-uotogglefly--uotogglefly"></a>
#### `UO.ToggleFly()` — `UO.ToggleFly()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2e386a3a55928f91).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`](Runtime-Helpers-B#helper-b22f68177b160b13): `bridge.ToggleFly()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "togglefly": bridge.ToggleFly(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-track"></a>

[Українська](UO-Commands-29#entry-api-uo-track) · [Русский](RU-UO-Commands-30#entry-api-uo-track) · [English](EN-UO-Commands-23#entry-api-uo-track) · [Deutsch](DE-UO-Commands-24#entry-api-uo-track) · [Français](FR-UO-Commands-25#entry-api-uo-track) · [Italiano](IT-UO-Commands-24#entry-api-uo-track) · [Español](ES-UO-Commands-24#entry-api-uo-track) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-track) · [日本語](JA-UO-Commands-27#entry-api-uo-track) · [한국어](KO-UO-Commands-25#entry-api-uo-track)

<a name="entry-api-uo-track-uotrack"></a>
## UO.Track

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-track-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Track();
void UO.Track(object? flag);
void UO.Track(object? flagRaw, object? x, object? y);
```

Створює або видаляє локальну стрілку до координат. Допомагає відзначити місце повернення. Не запускає досвід Tracking, не шукає істот і не переміщає персонажа.

<a name="entry-api-uo-track-параметри"></a>
### Параметри

- `flag` - 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.
- `flagRaw` - 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.
- `x` - Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.
- `y` - Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.

<a name="entry-api-uo-track-повернене-значення"></a>
### Повернене значення

void - значення немає; команда не повертає успіху руху або bool. Змінюється лише локальний маркер.

<a name="entry-api-uo-track-поведінка"></a>
### Поведінка

- Серверні та локальні стрілки зберігаються окремо. Track(0) не видаляє серверну стрілку. Без графіки маркер зберігається та з'являється під час відкриття вікна. Закриття вікна не видаляє маркери; розрив з'єднання очищає їх. Сервер може перемістити або усунути свою стрілку. Координати не доводять, що ціль досяжна.
- Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.
- 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.

<a name="entry-api-uo-track-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-track-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Track");
UO.Track();
```

<a name="entry-api-uo-track-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- UO.Track() запам'ятовує поточну точку: після відходу стрілка показує назад. Точка не оновлюється автоматично за персонажем.

```csharp
UO.Track();
```

<a name="entry-api-uo-track-2-ігрова-умова--функція-сценарію"></a>
#### 2. Ігрова умова – функція сценарію

**Параметри та порядок виконання:**

- Показується локальна стрілка до 1450,1690 на поточній карті. Якщо ви вже в межах однієї клітини, Track(0) прибирає її. Підставте свої координати.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-track-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Функція MarkIfDistant використовує самі X/Y і distance: якщо мета далі двох клітин, ставить стрілку, інакше прибирає. Функція повністю наведена нижче; руху чи очікування досягнення тут немає.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-track-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-track-uotrack--uotrack"></a>
#### `UO.Track()` — `UO.Track()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](Runtime-Helpers-C#helper-cfd336780e1cc50d).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(1, GetX(), GetY())`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```

<a name="entry-api-uo-track-uotrackflag--uotrackany"></a>
#### `UO.Track(flag)` — `UO.Track(Any)`

**Параметри:** `flag` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](Runtime-Helpers-6#helper-6cbc3862ce739a06).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flag), GetX(), GetY())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flag)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```

<a name="entry-api-uo-track-uotrackflagraw-x-y--uotrackanyanyany"></a>
#### `UO.Track(flagRaw, x, y)` — `UO.Track(Any,Any,Any)`

**Параметри:** `flagRaw` (Any), `x` (Any), `y` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](Runtime-Helpers-8#helper-8d9d6e46aa94a6d8).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flagRaw)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


