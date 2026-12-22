# Команди UO 1

<a name="entry-api-uo-activatehandle"></a>

[Українська](UO-Commands-01#entry-api-uo-activatehandle) · [Русский](RU-UO-Commands-01#entry-api-uo-activatehandle) · [English](EN-UO-Commands-01#entry-api-uo-activatehandle) · [Deutsch](DE-UO-Commands-01#entry-api-uo-activatehandle) · [Français](FR-UO-Commands-01#entry-api-uo-activatehandle) · [Italiano](IT-UO-Commands-01#entry-api-uo-activatehandle) · [Español](ES-UO-Commands-01#entry-api-uo-activatehandle) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-activatehandle) · [日本語](JA-UO-Commands-01#entry-api-uo-activatehandle) · [한국어](KO-UO-Commands-01#entry-api-uo-activatehandle)

<a name="entry-api-uo-activatehandle-uoactivatehandle"></a>
## UO.ActivateHandle

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-activatehandle-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ActivateHandle();
```

Надсилає Windows/SDL запит підняти вікно поточного клієнта на передній план. Аргументів та результату немає. Це команда керування вікном, а не застосування предмета, навички чи мети; фактичний фокус залежить від віконної системи.

<a name="entry-api-uo-activatehandle-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-activatehandle-повернене-значення"></a>
### Повернене значення

`void`. Виклик лише запитує активацію вікна; він не підтверджує, що віконна система перевела його на передній план.

<a name="entry-api-uo-activatehandle-поведінка"></a>
### Поведінка

- Клієнт піднімає вікно ігрового представлення через SDL. Команда не надсилає ігровий пакет і не виконує дії у світі. Згорнуте вікно або обмеження віконної системи можуть завадити фактичному фокусу.
- RequireGameView вимагає Client.Game. Якщо графічне вікно ClassicUO не відкрито, bridge викидає InvalidOperationException. SDL_RaiseWindow запитує підняття існуючого вікна; рішення про фокус залишається у віконної системи.

<a name="entry-api-uo-activatehandle-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-activatehandle-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-1-запросити-виведення-вікна-клієнта-на-передній-план---прямий-скрипт"></a>
#### 1. Запросити виведення вікна клієнта на передній план. - Прямий скрипт

**Параметри та порядок виконання:**

- Запросити виведення вікна клієнта на передній план.

```csharp
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-2-не-вимагати-фокус-вікна-до-підключення-до-гри---функція-сценарію"></a>
#### 2. Не вимагати фокус вікна до підключення до гри. - Функція сценарію

**Параметри та порядок виконання:**

- Не вимагати фокус вікна до підключення до гри.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-activatehandle-3-обернути-дію-вікном-у-процедуру-що-повторно-використовується---клас-сценарію"></a>
#### 3. Обернути дію вікном у процедуру, що повторно використовується. - Клас сценарію

**Параметри та порядок виконання:**

- Обернути дію вікном у процедуру, що повторно використовується.
- Виконати запит за допомогою допоміжної процедури.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-activatehandle-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](Runtime-Helpers-2#helper-29cd54cec880ce23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addchatuserignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addchatuserignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addchatuserignore) · [English](EN-UO-Commands-01#entry-api-uo-addchatuserignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addchatuserignore) · [Français](FR-UO-Commands-01#entry-api-uo-addchatuserignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addchatuserignore) · [Español](ES-UO-Commands-01#entry-api-uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addchatuserignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addchatuserignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addchatuserignore)

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignore"></a>
## UO.AddChatUserIgnore

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addchatuserignore-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddChatUserIgnore(object? userName);
```

Додає ім'я відправника до локального списку фільтрації повідомлень журналу. Фільтр діє у цьому клієнті і не надсилає запит на сервер.

<a name="entry-api-uo-addchatuserignore-параметри"></a>
### Параметри

- `userName` - ім'я відправника журналу. Порожнє або пробілів, що складається, значення ігнорується; пробіли по краях віддаляються.

<a name="entry-api-uo-addchatuserignore-повернене-значення"></a>
### Повернене значення

`void`. Команда не повертає ознаку успішного додавання.

<a name="entry-api-uo-addchatuserignore-поведінка"></a>
### Поведінка

- Порівняння імені відправника виконується без урахування регістру. Повідомлення від імені, що збіглося, приховуються локальним фільтром журналу; це не блокування гравця на сервері. `UO.ClearChatUserIgnore()` очищає весь локальний список імен. Очищення фільтра не відновлює записи, які вже виключені з відображення.

<a name="entry-api-uo-addchatuserignore-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addchatuserignore-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-1-приховувати-нові-записи-журналу-від-імені-в-поточному-клієнті---прямий-скрипт"></a>
#### 1. Приховувати нові записи журналу від імені в поточному клієнті. - Прямий скрипт

**Параметри та порядок виконання:**

- Приховувати нові записи журналу від імені в поточному клієнті.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-2-надіслати-імя-через-рядкову-змінну---функція-сценарію"></a>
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

<a name="entry-api-uo-addchatuserignore-3-додати-два-імені-у-локальний-фільтр-дзвінок-не-блокує-їх-на-сервері---клас-сценарію"></a>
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
<a name="entry-api-uo-addchatuserignore-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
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


<a name="entry-api-uo-adddir"></a>

<a name="entry-api-uo-adddir-uoadddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="entry-api-uo-adddir-uo-adddir-c-сигнатури"></a>
<a name="entry-api-uo-adddir-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddDir(object? directions);
```

<a name="entry-api-uo-adddir-uo-adddir-параметри"></a>
<a name="entry-api-uo-adddir-параметри"></a>
### Параметри

- `directions` - рядок, що зберігається в legacy-списку. Сенс і формат значення залежить від сумісного скрипта, який його використовує.

<a name="entry-api-uo-adddir-uo-adddir-повернене-значення"></a>
<a name="entry-api-uo-adddir-повернене-значення"></a>
### Повернене значення

`void`. Доданий запис не є підтвердженням руху.

<a name="entry-api-uo-adddir-uo-adddir-поведінка"></a>
<a name="entry-api-uo-adddir-поведінка"></a>
### Поведінка

- Значення додається до списку `AddDir` поточного стану runtime. Сам виклик не передає пакет руху, не рухає персонажа та не має документованого публічного getter для читання цього списку.

<a name="entry-api-uo-adddir-uo-adddir-самостійні-c-скрипти"></a>
<a name="entry-api-uo-adddir-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-adddir-uo-adddir-простий-приклад"></a>
<a name="entry-api-uo-adddir-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-1-зберегти-напрямок-як-сумісний-legacy-запис-не-рухаючи-персонажа---прямий-скрипт"></a>
<a name="entry-api-uo-adddir-1-зберегти-напрямок-як-сумісний-legacy-запис-не-рухаючи-персонажа---прямий-скрипт"></a>
#### 1. Зберегти напрямок як сумісний legacy-запис, не рухаючи персонажа. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти напрямок як сумісний legacy-запис, не рухаючи персонажа.

```csharp
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-2-передати-значення-зі-змінної-в-legacy-список-adddir---функція-сценарію"></a>
<a name="entry-api-uo-adddir-2-передати-значення-зі-змінної-в-legacy-список-adddir---функція-сценарію"></a>
#### 2. Передати значення зі змінної в legacy-список AddDir. - Функція сценарію

**Параметри та порядок виконання:**

- Передати значення зі змінної в legacy-список AddDir.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="entry-api-uo-adddir-uo-adddir-3-кожен-дзвінок-додає-ще-один-рядковий-запис-у-стан-runtime---клас-сценарію"></a>
<a name="entry-api-uo-adddir-3-кожен-дзвінок-додає-ще-один-рядковий-запис-у-стан-runtime---клас-сценарію"></a>
#### 3. Кожен дзвінок додає ще один рядковий запис у стан runtime. - Клас сценарію

**Параметри та порядок виконання:**

- Кожен дзвінок додає ще один рядковий запис у стан runtime.
- Допоміжна процедура також не надсилає команду руху.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adddir-uo-adddir-реалізація-команди"></a>
<a name="entry-api-uo-adddir-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-adddir-uo-adddir-uoadddirdirections--uoadddirany"></a>
<a name="entry-api-uo-adddir-uoadddirdirections--uoadddirany"></a>
#### `UO.AddDir(directions)` — `UO.AddDir(Any)`

**Параметри:** `directions` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-6#helper-685bbe2236caf830).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-adddir-uo-addstep"></a>


<a name="entry-api-uo-addfigure"></a>

[Українська](UO-Commands-01#entry-api-uo-addfigure) · [Русский](RU-UO-Commands-01#entry-api-uo-addfigure) · [English](EN-UO-Commands-01#entry-api-uo-addfigure) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfigure) · [Français](FR-UO-Commands-01#entry-api-uo-addfigure) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfigure) · [Español](ES-UO-Commands-01#entry-api-uo-addfigure) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfigure) · [日本語](JA-UO-Commands-01#entry-api-uo-addfigure) · [한국어](KO-UO-Commands-01#entry-api-uo-addfigure)

<a name="entry-api-uo-addfigure-uoaddfigure"></a>
## UO.AddFigure

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addfigure-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.AddFigure(object? figure);
```

Додає локальну фігуру на карту світу ClassicUO та повертає її ідентифікатор. Фігура зберігається на стороні клієнта, ігровий сервер не повідомляється.

<a name="entry-api-uo-addfigure-параметри"></a>
### Параметри

<a name="entry-api-uo-addfigure-повернене-значення"></a>
### Повернене значення

`int` — позитивний ID доданої фігури. `0` повертається при невірних даних фігури або відмови карти додати її. Передавайте отриманий ID у `UO.UpdateFigure` або `UO.RemoveFigure`.

<a name="entry-api-uo-addfigure-поведінка"></a>
### Поведінка

- Створює локальну фігуру для `WorldMapGump`. Підтримуються лінія, еліпс, прямокутник, стрілка напряму та текст. Координати `fcWorld` наслідують перетворення та масштаб карти; `fcScreen` відраховуються щодо вікна картки. Відображаються фігури для вибраного facet.

Формат масиву: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. ?`kind`?: ?`0`? лінія, ?`1`? еліпс, ?`2`? прямокутник, ?`3`? стрілка напряму, ?`4`? текст. `coord`: `0` world, `1` screen. `color` використовує порядок байтів Delphi `TColor` (`0x00BBGGRR`). Для стрілки зі світовими координатами та `x2=0,y2=0` початковою точкою служить поточний персонаж. Історичні `brushColor` та `brushStyle` приймаються для сумісності; візуальне заливання не гарантує повного збігу з Delphi.

Фігура залишається в клієнтській колекції до видалення/очищення або завершення процесу. Зміна facet тільки приховує фігури, що належать до іншого facet.
- Приймається мінімум 9 полів. Якщо worldNum немає, використовується поточна карта; без тексту береться порожній рядок. kind обмежений 0..4, coord - 0..1; інші значення дають 0. Негативний worldNum дозволяє відображення на будь-якому facet. Лічильник ID збільшується до перевірки SetBadNewbieMapFigure, тому відкинута фігура може залишити перепустку в ID. Колекція WorldMapGump статична у процесі; Звичайні скрипти одного manager використовують загальну persistent runtime state.
- brushColor та brushStyle зберігаються в записі, але поточний renderer їх не використовує. Лінія та прямокутник малюються контуром; еліпс складається з 32 відрізків. Підпис text малюється лише для kind=4; інші kind не виводять її. color визначає контур у форматі COLORREF 0x00BBGGRR.

<a name="entry-api-uo-addfigure-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addfigure-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-addfigure-1-червоний-контур-прямокутника-на-ігровій-карті"></a>
#### 1. Червоний контур прямокутника на ігровій карті.

**Параметри та порядок виконання:**

- kind = 2 малює червоний контур. Поле text зі значенням Area зберігається, але цього kind підпис не малюється; текст виводить kind=4.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

<a name="entry-api-uo-addfigure-2-стрілка-від-персонажа-до-точки-ігрової-карти--функція-сценарію"></a>
#### 2. Стрілка від персонажа до точки ігрової карти – функція сценарію

**Параметри та порядок виконання:**

- При world-координатах і x2 = 0, y2 = 0 початок стрілки береться зі становища персонажа при малюванні. text із значенням East для kind=3 не виводиться.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

<a name="entry-api-uo-addfigure-3-створити-синю-лінію-між-двома-точками-поточного-facet---клас-сценарію"></a>
#### 3. Створити синю лінію між двома точками поточного facet. - Клас сценарію

**Параметри та порядок виконання:**

- Створити синю лінію між двома точками поточного facet.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfigure-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**Параметри:** `figure` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-94fcaa9dd57afb0a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addfindlist"></a>

[Українська](UO-Commands-01#entry-api-uo-addfindlist) · [Русский](RU-UO-Commands-01#entry-api-uo-addfindlist) · [English](EN-UO-Commands-01#entry-api-uo-addfindlist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfindlist) · [Français](FR-UO-Commands-01#entry-api-uo-addfindlist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfindlist) · [Español](ES-UO-Commands-01#entry-api-uo-addfindlist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfindlist) · [日本語](JA-UO-Commands-01#entry-api-uo-addfindlist) · [한국어](KO-UO-Commands-01#entry-api-uo-addfindlist)

<a name="entry-api-uo-addfindlist-uoaddfindlist"></a>
## UO.AddFindList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addfindlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddFindList(object? list, object? @type);
void UO.AddFindList(object? list, object? @type, object? color);
```

Додає правило type/hue до іменованого набору для UO.FindList. Набір дозволяє повторно шукати кілька видів предметів або тіл mobiles і задавати пріоритет типів порядку додавання.

<a name="entry-api-uo-addfindlist-параметри"></a>
### Параметри

- `list` - Ім'я набору правил, наприклад "loot". Передавайте рядок без |: цей знак використовується всередині запису як роздільник. Реєстр імені не враховується. Це не serial контейнер та не масив знайдених предметів.
- `type` — Graphic/type предмета або body mobile, а не його serial. Зазвичай int 0..65535, включаючи 0x0EED; -1 або 0xFFFF означають будь-який type при пошуку. Вказуйте значення на запис. Декілька типів додаються окремими дзвінками.
- `color` — Hue предмета/тіла, не RGB. int 0..65535; 0 - звичайний hue 0, -1 або 0xFFFF - будь-який. У AddFindList пропуск color означає будь-який hue при пошуку.

<a name="entry-api-uo-addfindlist-повернене-значення"></a>
### Повернене значення

void: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на true/1. Стан визначень можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

<a name="entry-api-uo-addfindlist-поведінка"></a>
### Поведінка

- Визначення перебувають у стані даного скриптового runtime. Самостійний інший runtime має свій набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал "0x0EED" зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- Аргументи зберігаються одночасно; перевірка числового type/hue виконується при FindList. AddFindList не шукає, не переносить предмети і не додає serial у Ignore.

<a name="entry-api-uo-addfindlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addfindlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="entry-api-uo-addfindlist-1-підготувати-власний-набір-видобутку-та-отримати-результати--прямий-скрипт"></a>
#### 1. Підготувати власний набір видобутку та отримати результати – прямий скрипт

**Параметри та порядок виконання:**

- 0x0EED - золото, 0x0F7A - другий graphic набору. За інших даних сервера замініть graphics. Повна процедура BuildLoot наведена вище.
- FindCount(item) читає кількість одиниць конкретного стека; GetFoundItems містить distinct serial. Жодного перенесення цей приклад не виконує.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-2-шукати-тільки-предмет-потрібного-забарвлення-у-рюкзаку--функція-сценарію"></a>
#### 2. Шукати тільки предмет потрібного забарвлення у рюкзаку – функція сценарію

**Параметри та порядок виконання:**

- 0x0044 фільтрує hue; це не serial. backpack шукає прямий вміст рюкзака. AddObject зберігає вибраний об'єкт під ім'ям у цьому runtime.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-3-типи-тіл-та-кілька-значень-notoriety--клас-сценарію"></a>
#### 3. Типи тіл та кілька значень notoriety – клас сценарію

**Параметри та порядок виконання:**

- У кожному записі відсутній color означає будь-який hue. Рядок "5|6" дозволяє два коди notoriety; цей фільтр виключає звичайні Item. Пошук не атакує та не запускає Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfindlist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type--uoaddfindlistanyany"></a>
#### `UO.AddFindList(list, type)` — `UO.AddFindList(Any,Any)`

**Параметри:** `list` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type-color--uoaddfindlistanyanyany"></a>
#### `UO.AddFindList(list, type, color)` — `UO.AddFindList(Any,Any,Any)`

**Параметри:** `list` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgate"></a>

[Українська](UO-Commands-01#entry-api-uo-addgate) · [Русский](RU-UO-Commands-01#entry-api-uo-addgate) · [English](EN-UO-Commands-01#entry-api-uo-addgate) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgate) · [Français](FR-UO-Commands-01#entry-api-uo-addgate) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgate) · [Español](ES-UO-Commands-01#entry-api-uo-addgate) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgate) · [日本語](JA-UO-Commands-01#entry-api-uo-addgate) · [한국어](KO-UO-Commands-01#entry-api-uo-addgate)

<a name="entry-api-uo-addgate-uoaddgate"></a>
## UO.AddGate

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addgate-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddGate(object? bookSerial);
```

<a name="entry-api-uo-addgate-параметри"></a>
### Параметри

- `bookSerial` — значення-ідентифікатор, яке сумісний скрипт зберігає як запис legacy-списку. У поточному runtime значення серіалізується в рядок; команда не перевіряє наявність об'єкта у світі.

<a name="entry-api-uo-addgate-повернене-значення"></a>
### Повернене значення

`void`. Команда не підтверджує наявність книги або створення ігрового порталу.

<a name="entry-api-uo-addgate-поведінка"></a>
### Поведінка

- Значення додається до списку `AddGate` поточного стану runtime. У ClassicUO цей compatibility-list не викликає ігрову дію і немає документованого публічного getter для читання.

<a name="entry-api-uo-addgate-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addgate-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddGate");
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-1-зберегти-ідентифікатор-як-legacy-дані-не-відкриваючи-ворота---прямий-скрипт"></a>
#### 1. Зберегти ідентифікатор як legacy-дані, не відкриваючи ворота. - Прямий скрипт

**Параметри та порядок виконання:**

- Збережіть ідентифікатор як застарілі дані, не відкриваючи ворота.

```csharp
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-2-використовувати-значення-з-рядка-передане-сумісному-скрипту---функція-сценарію"></a>
#### 2. Використовувати значення з рядка передане сумісному скрипту. - Функція сценарію

**Параметри та порядок виконання:**

- Використовувати значення з рядка передане сумісному скрипту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

<a name="entry-api-uo-addgate-3-записати-значення-в-runtime-список-addgate---клас-сценарію"></a>
#### 3. Записати значення в runtime-список AddGate. - Клас сценарію

**Параметри та порядок виконання:**

- Записати значення в runtime-список AddGate.
- Виклик зберігає compatibility-дані; він не використовує книгу у світі.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgate-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addgate-uoaddgatebookserial--uoaddgateany"></a>
#### `UO.AddGate(bookSerial)` — `UO.AddGate(Any)`

**Параметри:** `bookSerial` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-1#helper-1114d0aca126fde8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyid"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyid)

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addgumpignorebyid-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddGumpIgnoreByID(object? id);
```

Додає числовий ID gump у локальний список винятків, що використовується `UO.GetGumpInfo`.

<a name="entry-api-uo-addgumpignorebyid-параметри"></a>
### Параметри

- `id` — числовий ID gump, який повертає `UO.GetGumpInfo`.

<a name="entry-api-uo-addgumpignorebyid-повернене-значення"></a>
### Повернене значення

`void`. Додавання ID не закриває вікно і не підтверджує його обробку сервером.

<a name="entry-api-uo-addgumpignorebyid-поведінка"></a>
### Поведінка

<a name="entry-api-uo-addgumpignorebyid-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addgumpignorebyid-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-1-виключити-gump-з-id-123-з-результату-uogetgumpinfo---прямий-скрипт"></a>
#### 1. Виключити gump з ID 123 з результату UO.GetGumpInfo. - Прямий скрипт

**Параметри та порядок виконання:**

- Виключити gump з ID 123 з результату UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-2-зберігати-id-у-змінній-перш-ніж-додати-виняток---функція-сценарію"></a>
#### 2. Зберігати ID у змінній, перш ніж додати виняток. - Функція сценарію

**Параметри та порядок виконання:**

- Зберігати ID у змінній, перш ніж додати виняток.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyid-3-додати-кілька-id-кожен-виняток-діє-на-getgumpinfo---клас-сценарію"></a>
#### 3. Додати кілька ID; кожен виняток діє на GetGumpInfo. - Клас сценарію

**Параметри та порядок виконання:**

- Додати кілька ID; кожен виняток діє на GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyid-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyidid--uoaddgumpignorebyidany"></a>
#### `UO.AddGumpIgnoreByID(id)` — `UO.AddGumpIgnoreByID(Any)`

**Параметри:** `id` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2a3188f0d83c8372).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyserial"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyserial)

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addgumpignorebyserial-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddGumpIgnoreBySerial(object? serial);
```

Додає serial gump до локального списку винятків, що використовується `UO.GetGumpInfo`.

<a name="entry-api-uo-addgumpignorebyserial-параметри"></a>
### Параметри

- `serial` — числовий serial gump, який повертає `UO.GetGumpInfo`.

<a name="entry-api-uo-addgumpignorebyserial-повернене-значення"></a>
### Повернене значення

`void`. Додавання serial не закриває вікно і не підтверджує його обробку сервером.

<a name="entry-api-uo-addgumpignorebyserial-поведінка"></a>
### Поведінка

<a name="entry-api-uo-addgumpignorebyserial-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addgumpignorebyserial-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-1-виключити-gump-із-serial-1073741824-з-результату-uogetgumpinfo---прямий-скрипт"></a>
#### 1. Виключити gump із serial 1073741824 з результату UO.GetGumpInfo. - Прямий скрипт

**Параметри та порядок виконання:**

- Виключити gump із serial 1073741824 з результату UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-2-передати-serial-зі-змінної---функція-сценарію"></a>
#### 2. Передати serial зі змінної. - Функція сценарію

**Параметри та порядок виконання:**

- Передати serial зі змінної.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyserial-3-виключити-два-serial-gump-із-видачі-getgumpinfo---клас-сценарію"></a>
#### 3. Виключити два serial gump із видачі GetGumpInfo. - Клас сценарію

**Параметри та порядок виконання:**

- Виключити два serial gump із видачі GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyserial-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserialserial--uoaddgumpignorebyserialany"></a>
#### `UO.AddGumpIgnoreBySerial(serial)` — `UO.AddGumpIgnoreBySerial(Any)`

**Параметри:** `serial` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-7#helper-7f1675c567b2c112).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addignorelist"></a>

[Українська](UO-Commands-01#entry-api-uo-addignorelist) · [Русский](RU-UO-Commands-01#entry-api-uo-addignorelist) · [English](EN-UO-Commands-01#entry-api-uo-addignorelist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addignorelist) · [Français](FR-UO-Commands-01#entry-api-uo-addignorelist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addignorelist) · [Español](ES-UO-Commands-01#entry-api-uo-addignorelist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addignorelist) · [日本語](JA-UO-Commands-01#entry-api-uo-addignorelist) · [한국어](KO-UO-Commands-01#entry-api-uo-addignorelist)

<a name="entry-api-uo-addignorelist-uoaddignorelist"></a>
## UO.AddIgnoreList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addignorelist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddIgnoreList(object? list, object? @type);
void UO.AddIgnoreList(object? list, object? @type, object? color);
```

Готує іменований набір речей, які треба пропускати під час пошуку: наприклад, не підбирати золото або не вибирати речі певного кольору. Правило задається за type і hue, тому поширюється на всі відповідні об’єкти, включно з тими, що з’являться пізніше. Після налаштування ввімкніть набір через SelectIgnoreList.

<a name="entry-api-uo-addignorelist-параметри"></a>
### Параметри

- `list` - Довільне непусте ім'я, наприклад "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не serial контейнера і не назва FindList.
- `type` - Graphic/type предмета або body mobile. Наприклад 0x0EED — золото, 0x0191 — жіноче людське тіло. Число або числовий рядок ("0x0EED", "3821"); -1/інше негативне/0xFFFF - будь-який type. Значення більше 65535 неприпустимі. Для кількох type додайте кілька правил.
- `color` - Hue: 0 - тільки незабарвлені, 0x0044 - приклад точного кольору; негативне або 0xFFFF - будь-який. Значення більше 65535 неприпустимі. У Add за замовчуванням - 1. Type і hue всередині одного правила з'єднуються умовою І; різні правила - АБО.

<a name="entry-api-uo-addignorelist-повернене-значення"></a>
### Повернене значення

void - значення немає. Використовуйте окремий рядок без var result = і без перевірки = true. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

<a name="entry-api-uo-addignorelist-поведінка"></a>
### Поведінка

- Додає до списку, вказаного ПЕРШИМ аргументом, незалежно від обраного списку. Повторна чисельно однакова пара не дублюється.
- Іменований список містить правила graphic/type + hue, а звичайний Ignore містить конкретні serial. Це різні фільтри: вони об'єднуються при підтримуючому їх пошуку. Об'єкти залишаються видимими та доступними прямому UseObject/MoveItem; це не Hide і не заборона дій.
- Ім'я списку не враховує регістр; пробіли з обох боків видаляються. Активний один іменований список, спочатку default. AddIgnoreList не вибирає його автоматично. SelectIgnoreList("") вимикає лише іменований фільтр.
- Правила діють нові пошуки, включаючи предмети, завантажені ПІСЛЯ їх додавання. Вже отриманий масив та попередній результат FindCount не перераховуються до нового пошуку. Не вибирайте список із правилом -1, -1, якщо не хочете виключити все.
- Фільтр враховують FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx та розширені вибірки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, де його передбачено, обходить і serial, і type/hue. Повний перелік GetContent/GetEquipment, GetWorldItems() без аргументів та словесний FindMobile(Human, near, ...) не використовують ці правила.
- GetIgnoreList повертає тільки явно додані serial; рядки іменованого списку до цього масиву не входять. IgnoreReset очищає весь serial-фільтр, IgnoreOff(serial) знімає одне serial-виключення; іменовані правила зберігаються. ClearIgnoreList() без аргументів очищає обидва види.
- Стан належить загальному стану скриптів профілю клієнта; зміна впливає інші скрипти з цим станом. Установки входять у знімок, що зберігається. Після зміни правил інший скрипт може вже виконувати пошук зі знятим раніше знімком наступний пошук побачить оновлення.

<a name="entry-api-uo-addignorelist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addignorelist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="entry-api-uo-addignorelist-1-пропускати-всі-чарки-золота-при-пошуку-на-землі---прямий-скрипт"></a>
#### 1. Пропускати всі чарки золота при пошуку на землі - прямий скрипт

**Параметри та порядок виконання:**

- loot_skip – назва набору. Пропущений color означає будь-який hue. FindType повертає hex-рядок ID або порожній рядок; тут результат зберігається під next_loot, а предмет не переміщується. Пошук землі може знайти і mobile.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-2-виключити-лише-одне-забарвлення-роби--функція-сценарію"></a>
#### 2. Виключити лише одне забарвлення роби – функція сценарію

**Параметри та порядок виконання:**

- 0x1F03 - graphic роби; 0x0044 — приклад забарвлення, що захищається. Робу іншого hue пошук допускає. Це захист від вибору фільтруючим пошуком, не від прямого MoveItem за відомим ID.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-3-створити-два-незалежні-набори-та-включити-один--клас-сценарію"></a>
#### 3. Створити два незалежні набори та включити один – клас сценарію

**Параметри та порядок виконання:**

- Правила зберігаються у обох списках. Щоб виключати і золото, і роби одночасно, додайте обидва type в один список.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addignorelist-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type--uoaddignorelistanyany"></a>
#### `UO.AddIgnoreList(list, type)` — `UO.AddIgnoreList(Any,Any)`

**Параметри:** `list` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type-color--uoaddignorelistanyanyany"></a>
#### `UO.AddIgnoreList(list, type, color)` — `UO.AddIgnoreList(Any,Any,Any)`

**Параметри:** `list` (Any), `type` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addjournalignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addjournalignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addjournalignore) · [English](EN-UO-Commands-01#entry-api-uo-addjournalignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addjournalignore) · [Français](FR-UO-Commands-01#entry-api-uo-addjournalignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addjournalignore) · [Español](ES-UO-Commands-01#entry-api-uo-addjournalignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addjournalignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addjournalignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addjournalignore)

<a name="entry-api-uo-addjournalignore-uoaddjournalignore"></a>
## UO.AddJournalIgnore

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addjournalignore-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddJournalIgnore(object? str);
```

Додає локальний фільтр для записів ігрового журналу ClassicUO.

<a name="entry-api-uo-addjournalignore-параметри"></a>
### Параметри

- `str` - непустий текстовий фрагмент для пошуку в тексті запису журналу.

<a name="entry-api-uo-addjournalignore-повернене-значення"></a>
### Повернене значення

`void`. Команда не повертає кількість збігів.

<a name="entry-api-uo-addjournalignore-поведінка"></a>
### Поведінка

- Текст обрізається з обох боків; порожній рядок не додається. Під час перевірки запису пошук підрядка виконується без урахування регістру. Збіг записується локально в журналі клієнта; сервер не одержує фільтр. `UO.ClearJournalIgnore()` очищає всі додані текстові фільтри. Вже відображені записи не відновлюються під час очищення.

<a name="entry-api-uo-addjournalignore-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addjournalignore-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddJournalIgnore");
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-1-приховувати-нові-записи-які-містять-фразу---прямий-скрипт"></a>
#### 1. Приховувати нові записи, які містять фразу. - Прямий скрипт

**Параметри та порядок виконання:**

- Приховувати нові записи, які містять фразу.

```csharp
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-2-фільтр-шукає-підрядок-без-урахування-регістру---функція-сценарію"></a>
#### 2. Фільтр шукає підрядок без урахування регістру. - Функція сценарію

**Параметри та порядок виконання:**

- Фільтр шукає підрядок без урахування регістру.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

<a name="entry-api-uo-addjournalignore-3-кілька-дзвінків-додають-незалежні-текстові-фільтри---клас-сценарію"></a>
#### 3. Кілька дзвінків додають незалежні текстові фільтри. - Клас сценарію

**Параметри та порядок виконання:**

- Кілька дзвінків додають незалежні текстові фільтри.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addjournalignore-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addjournalignore-uoaddjournalignorestr--uoaddjournalignoreany"></a>
#### `UO.AddJournalIgnore(str)` — `UO.AddJournalIgnore(Any)`

**Параметри:** `str` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-0#helper-00bbd67be8deef42).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](Runtime-Helpers-1#helper-18f04ebe48a83b58): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addobject"></a>

[Українська](UO-Commands-01#entry-api-uo-addobject) · [Русский](RU-UO-Commands-01#entry-api-uo-addobject) · [English](EN-UO-Commands-01#entry-api-uo-addobject) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addobject) · [Français](FR-UO-Commands-01#entry-api-uo-addobject) · [Italiano](IT-UO-Commands-01#entry-api-uo-addobject) · [Español](ES-UO-Commands-01#entry-api-uo-addobject) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addobject) · [日本語](JA-UO-Commands-01#entry-api-uo-addobject) · [한국어](KO-UO-Commands-01#entry-api-uo-addobject)

<a name="entry-api-uo-addobject-uoaddobject"></a>
## UO.AddObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddObject(object? name);
void UO.AddObject(object? name, object? objectRawId);
```

Зберігає названий serial об'єкта для подальшого використання скриптами. Двоххаргументна форма ставить об'єкт відразу; одноаргументна запускає вибір об'єкта курсором.

<a name="entry-api-uo-addobject-параметри"></a>
### Параметри

- `name` — непусте ім'я, яким об'єкт буде доступний в runtime.
- `objectRawId` - serial або вже збережене ім'я об'єкта. Одноаргументне навантаження цей параметр не приймає, а запитує вибір об'єкта.

<a name="entry-api-uo-addobject-повернене-значення"></a>
### Повернене значення

`void`. Перевіряйте збережену прив'язку читанням об'єкта на ім'я; виклик не повертає serial.

<a name="entry-api-uo-addobject-поведінка"></a>
### Поведінка

- За двох аргументів runtime визначає об’єкт за `objectRawId` і зберігає serial під `name`. За одного аргументу клієнт запитує вибір об’єкта: можна вибрати предмет або mobile, але не клітинку карти. Перед вибором попередня прив’язка з таким іменем видаляється; скасування/втрата курсору не відновлює її.

<a name="entry-api-uo-addobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="entry-api-uo-addobject-1-зберегти-serial-відомого-предмета-під-зручним-імям---прямий-скрипт"></a>
#### 1. Зберегти serial відомого предмета під зручним ім'ям. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти serial відомого предмета під зручним ім'ям.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="entry-api-uo-addobject-2-запросити-вибір-предмета-або-mobile-курсором-та-назвати-його-target---функція-сценарію"></a>
#### 2. Запросити вибір предмета або mobile курсором та назвати його target. - Функція сценарію

**Параметри та порядок виконання:**

- Запросити вибір предмета або mobile курсором та назвати його target.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("target");
    return null;
}
```

<a name="entry-api-uo-addobject-3-повторне-збереження-імені-замінює-привязку-на-новий-serial---клас-сценарію"></a>
#### 3. Повторне збереження імені замінює прив'язку на новий serial. - Клас сценарію

**Параметри та порядок виконання:**

- Повторне збереження імені замінює прив'язку на новий serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addobject-uoaddobjectname--uoaddobjectstring"></a>
#### `UO.AddObject(name)` — `UO.AddObject(String)`

**Параметри:** `name` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](Runtime-Helpers-8#helper-812cbe9bfc200785).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a name="entry-api-uo-addobject-uoaddobjectname-objectrawid--uoaddobjectanyany"></a>
#### `UO.AddObject(name, objectRawId)` — `UO.AddObject(Any,Any)`

**Параметри:** `name` (Any), `objectRawId` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](Runtime-Helpers-C#helper-c27bb2a862356f8d).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addrecall"></a>

[Українська](UO-Commands-01#entry-api-uo-addrecall) · [Русский](RU-UO-Commands-01#entry-api-uo-addrecall) · [English](EN-UO-Commands-01#entry-api-uo-addrecall) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addrecall) · [Français](FR-UO-Commands-01#entry-api-uo-addrecall) · [Italiano](IT-UO-Commands-01#entry-api-uo-addrecall) · [Español](ES-UO-Commands-01#entry-api-uo-addrecall) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addrecall) · [日本語](JA-UO-Commands-01#entry-api-uo-addrecall) · [한국어](KO-UO-Commands-01#entry-api-uo-addrecall)

<a name="entry-api-uo-addrecall-uoaddrecall"></a>
## UO.AddRecall

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addrecall-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddRecall(object? bookSerial);
```

<a name="entry-api-uo-addrecall-параметри"></a>
### Параметри

- `bookSerial` — значення-ідентифікатор, яке сумісний скрипт зберігає як запис legacy-списку. Runtime серіалізує передане значення у рядок.

<a name="entry-api-uo-addrecall-повернене-значення"></a>
### Повернене значення

`void`. Виклик не повертає результату та не підтверджує наявність книги.

<a name="entry-api-uo-addrecall-поведінка"></a>
### Поведінка

- Значення додається до списку `AddRecall` поточного стану runtime. У ClassicUO цей compatibility-list сам не відправляє ігрові команди і не має документованого публічного getter для читання.

<a name="entry-api-uo-addrecall-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addrecall-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddRecall");
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-1-зберегти-значення-як-compatibility-дані-не-запускати-recall---прямий-скрипт"></a>
#### 1. Зберегти значення як compatibility-дані, не запускати Recall. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти значення як compatibility-дані, не запускати Recall.

```csharp
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-2-надіслати-ідентифікатор-через-рядкову-змінну---функція-сценарію"></a>
#### 2. Надіслати ідентифікатор через рядкову змінну. - Функція сценарію

**Параметри та порядок виконання:**

- Надіслати ідентифікатор через рядкову змінну.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

<a name="entry-api-uo-addrecall-3-кожен-виклик-додає-окремий-запис-до-addrecall-поточного-runtime---клас-сценарію"></a>
#### 3. Кожен виклик додає окремий запис до AddRecall поточного runtime. - Клас сценарію

**Параметри та порядок виконання:**

- Кожен виклик додає окремий запис до AddRecall поточного runtime.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addrecall-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addrecall-uoaddrecallbookserial--uoaddrecallany"></a>
#### `UO.AddRecall(bookSerial)` — `UO.AddRecall(Any)`

**Параметри:** `bookSerial` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-B#helper-b5b1904f13e472a5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addstep"></a>

<a name="entry-api-uo-addstep-uoaddstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="entry-api-uo-addstep-uo-addstep-c-сигнатури"></a>
<a name="entry-api-uo-addstep-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddStep(object? directions);
```

<a name="entry-api-uo-addstep-uo-addstep-параметри"></a>
<a name="entry-api-uo-addstep-параметри"></a>
### Параметри

- `directions` — значення, яке runtime перетворює на текст і додає в compatibility-список `AddStep`. Напрямок сам собою не інтерпретується.

<a name="entry-api-uo-addstep-uo-addstep-повернене-значення"></a>
<a name="entry-api-uo-addstep-повернене-значення"></a>
### Повернене значення

`void`. Виклик не повертає значення та не підтверджує переміщення.

<a name="entry-api-uo-addstep-uo-addstep-поведінка"></a>
<a name="entry-api-uo-addstep-поведінка"></a>
### Поведінка

- Кожен виклик додає рядкове представлення аргументу до списку `AddStep` поточного стану runtime. Ця legacy-запис не відправляє команду руху і не має публічного getter у поточній реалізації.

<a name="entry-api-uo-addstep-uo-addstep-самостійні-c-скрипти"></a>
<a name="entry-api-uo-addstep-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addstep-uo-addstep-простий-приклад"></a>
<a name="entry-api-uo-addstep-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-1-записати-значення-в-legacy-список-персонаж-не-рухається---прямий-скрипт"></a>
<a name="entry-api-uo-addstep-1-записати-значення-в-legacy-список-персонаж-не-рухається---прямий-скрипт"></a>
#### 1. Записати значення в legacy-список; персонаж не рухається. - Прямий скрипт

**Параметри та порядок виконання:**

- Записати значення в legacy-список; персонаж не рухається.

```csharp
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-2-надіслати-текстове-значення-воно-зберігається-як-запис-а-не-виконується-як-напрямок---функція-сценарію"></a>
<a name="entry-api-uo-addstep-2-надіслати-текстове-значення-воно-зберігається-як-запис-а-не-виконується-як-напрямок---функція-сценарію"></a>
#### 2. Надіслати текстове значення: воно зберігається як запис, а не виконується як напрямок. - Функція сценарію

**Параметри та порядок виконання:**

- Надіслати текстове значення: воно зберігається як запис, а не виконується як напрямок.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="entry-api-uo-addstep-uo-addstep-3-кожен-виклик-додає-окремий-запис-до-addstep-поточного-runtime---клас-сценарію"></a>
<a name="entry-api-uo-addstep-3-кожен-виклик-додає-окремий-запис-до-addstep-поточного-runtime---клас-сценарію"></a>
#### 3. Кожен виклик додає окремий запис до AddStep поточного runtime. - Клас сценарію

**Параметри та порядок виконання:**

- Кожен виклик додає окремий запис до AddStep поточного runtime.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addstep-uo-addstep-реалізація-команди"></a>
<a name="entry-api-uo-addstep-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addstep-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
<a name="entry-api-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
#### `UO.AddStep(directions)` — `UO.AddStep(Any)`

**Параметри:** `directions` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-1#helper-17111d5c209122e5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-addstep-uo-alwaysrun"></a>


<a name="entry-api-uo-addtojournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtojournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtojournal) · [English](EN-UO-Commands-01#entry-api-uo-addtojournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtojournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtojournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtojournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtojournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtojournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtojournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtojournal)

<a name="entry-api-uo-addtojournal-uoaddtojournal"></a>
## UO.AddToJournal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addtojournal-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddToJournal(object? text);
```

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="entry-api-uo-addtojournal-параметри"></a>
### Параметри

<a name="entry-api-uo-addtojournal-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-addtojournal-поведінка"></a>
### Поведінка

- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- `UO.Print` додає новий запис до журналу ігрових повідомлень: спочатку прочитайте або збережіть потрібний рядок/результат пошуку, а потім запишіть діагностичне повідомлення. У швидкому циклі записуйте повідомлення за змін, а не на кожній ітерації.
- Використовується колір системних повідомлень даного скриптового runtime: спочатку 0x0440, змінюється UO.ConColor. Це локальний запис; Ім'я команди не означає надсилання серверу.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-addtojournal-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addtojournal-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddToJournal");
UO.AddToJournal("Script started");
```

<a name="entry-api-uo-addtojournal-1-короткий-звіт---прямий-скрипт"></a>
#### 1. Короткий звіт - прямий скрипт

**Параметри та порядок виконання:**

- processed = 12 - демонстраційне число вже оброблених предметів. Convert.ToString перетворює його на рядок. Цей приклад лише повідомляє число, що сам предмети не переносить.

```csharp
var processed = 12;
UO.AddToJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtojournal-2-попередження-про-перевантаження--функція-сценарію"></a>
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
        UO.AddToJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtojournal-3-повідомляти-лише-про-зміну-ваги--клас-сценарію"></a>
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
            UO.AddToJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtojournal-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addtojournal-uoaddtojournaltext--uoaddtojournalany"></a>
#### `UO.AddToJournal(text)` — `UO.AddToJournal(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6a597fd08c5390b6).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournal) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournal)

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournal"></a>
## UO.AddToSystemJournal

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addtosystemjournal-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddToSystemJournal(object? text);
```

Показує локальне повідомлення про хід скрипта або умову зупинки. Його бачите ви, а чи не інші гравці.

<a name="entry-api-uo-addtosystemjournal-параметри"></a>
### Параметри

<a name="entry-api-uo-addtosystemjournal-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-addtosystemjournal-поведінка"></a>
### Поведінка

- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- `UO.Print` додає новий запис до журналу ігрових повідомлень: спочатку прочитайте або збережіть потрібний рядок/результат пошуку, а потім запишіть діагностичне повідомлення. У швидкому циклі записуйте повідомлення за змін, а не на кожній ітерації.
- Використовується колір системних повідомлень даного скриптового runtime: спочатку 0x0440, змінюється UO.ConColor. Це локальний запис; Ім'я команди не означає надсилання серверу.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.Say](UO-Commands-26#entry-api-uo-say) · [UO.ConColor](UO-Commands-05#entry-api-uo-concolor)

<a name="entry-api-uo-addtosystemjournal-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addtosystemjournal-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddToSystemJournal");
UO.AddToSystemJournal("Script started");
```

<a name="entry-api-uo-addtosystemjournal-1-короткий-звіт---прямий-скрипт"></a>
#### 1. Короткий звіт - прямий скрипт

**Параметри та порядок виконання:**

- processed = 12 - демонстраційне число вже оброблених предметів. Convert.ToString перетворює його на рядок. Цей приклад лише повідомляє число, що сам предмети не переносить.

```csharp
var processed = 12;
UO.AddToSystemJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtosystemjournal-2-попередження-про-перевантаження--функція-сценарію"></a>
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
        UO.AddToSystemJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtosystemjournal-3-повідомляти-лише-про-зміну-ваги--клас-сценарію"></a>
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
            UO.AddToSystemJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournal-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournaltext--uoaddtosystemjournalany"></a>
#### `UO.AddToSystemJournal(text)` — `UO.AddToSystemJournal(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-ebbffb998462ea08).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournalex"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalex"></a>
## UO.AddToSystemJournalEx

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addtosystemjournalex-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddToSystemJournalEx(object? text, object? textColor, object? bgColor, object? fontSize, object? fontName);
```

Виводить локальний рядок у ігрове вікно та журнал із наближеним відображенням заданого оформлення. Корисно для помітних діагностичних повідомлень скрипта.

<a name="entry-api-uo-addtosystemjournalex-параметри"></a>
### Параметри

- `textColor` — Колір тексту у форматі 0xRRGGBB, не UO hue. Альфа-канал не використовується. Приклад 0xFF8800 - помаранчевий; двигун вибирає найближчий колір з палітри UO.
- `bgColor` - Негативне число - фон за замовчуванням; невід'ємне - RGB 0xRRGGBB. Запрошений фон записується у виведення IDE, але окремий кольоровий прямокутник за рядком у вікні не малюється.
- `fontSize` — Запитаний розмір у пунктах: значення <= 0 замінюється на 10, потім застосовується діапазон 4..72. Ігровий номер шрифту обчислюється цілочислово як (розмір + 1) / 3; Точного настільного розміру у вікні гри немає.
- `fontName` — Назва шрифту для запису відомостей про оформлення у висновок IDE. Прогалини по краях видаляються; порожнє значення означає Consolas. Довільний Windows-шрифт у вікно гри ця команда не завантажує.

<a name="entry-api-uo-addtosystemjournalex-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-addtosystemjournalex-поведінка"></a>
### Поведінка

- Усі п'ять аргументів обов'язкові: Text, TextColor, BGColor, ?FontSize?, ?FontName?. Текст видно локально, у IDE додатково зберігається запитане оформлення. Колір фону та ім'я шрифту є відомостями про оформлення, а не гарантією їх точного відтворення. ConColor не змінює явно переданий RGB.
- Повідомлення йде в нижню ліву область ігрового вікна та локальний журнал. Копія доступна у виведенні IDE. У загальному журналі менеджера увімкніть фільтр повідомлень скриптів (script): запис доступний і без вікна. Фільтр серверних системних повідомлень (system) такі записи не вибирає. Мережевий пакет мови не надсилається. Для напису над головою є UO.CharPrint.
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addtosystemjournalex-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddToSystemJournalEx");
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-1-uoaddtosystemjournalex---1---прямий-скрипт"></a>
#### 1. UO.AddToSystemJournalEx - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Помаранчеве повідомлення, фон -1 за замовчуванням, розмір 12: виходить ігровий шрифт 4. Consolas зберігається у відомостях IDE. Колір може відрізнятися від точного RGB через палітру гри.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-2-uoaddtosystemjournalex--2--функція-сценарію"></a>
#### 2. UO.AddToSystemJournalEx — 2 — функція сценарію

**Параметри та порядок виконання:**

- Позитивне значення BGColor 0x112233 зберігає запит фону в IDE. Для FontSize=0 використовується 10, порожній FontName стає Consolas. У ігровому вікні фон за цим параметром не забарвлюється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

<a name="entry-api-uo-addtosystemjournalex-3-uoaddtosystemjournalex---3---клас-сценарію"></a>
#### 3. UO.AddToSystemJournalEx - 3 - клас сценарію

**Параметри та порядок виконання:**

- ReportCount - повністю оголошена процедура. Вона повідомляє лише про зміну кількості, вибираючи зелений RGB при зростанні та червоний при зменшенні. Повертає нову кількість для наступного порівняння; результат належить ReportCount, а не AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournalex-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalextext-textcolor-bgcolor-fontsize-fontname--uoaddtosystemjournalexanyanyanyanyany"></a>
#### `UO.AddToSystemJournalEx(text, textColor, bgColor, fontSize, fontName)` — `UO.AddToSystemJournalEx(Any,Any,Any,Any,Any)`

**Параметри:** `text` (Any), `textColor` (Any), `bgColor` (Any), `fontSize` (Any), `fontName` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-cefdce47724a7b30).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`](Runtime-Helpers-8#helper-8981d83be496a9f8): `bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtosystemjournalex":

                    bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtype"></a>

[Українська](UO-Commands-01#entry-api-uo-addtype) · [Русский](RU-UO-Commands-01#entry-api-uo-addtype) · [English](EN-UO-Commands-01#entry-api-uo-addtype) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtype) · [Français](FR-UO-Commands-01#entry-api-uo-addtype) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtype) · [Español](ES-UO-Commands-01#entry-api-uo-addtype) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtype) · [日本語](JA-UO-Commands-01#entry-api-uo-addtype) · [한국어](KO-UO-Commands-01#entry-api-uo-addtype)

<a name="entry-api-uo-addtype-uoaddtype"></a>
## UO.AddType

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-addtype-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AddType(object? name);
void UO.AddType(object? name, object? @type);
```

Зберігає зрозуміле ім'я для графічного типу предмета або mobile тіла. Наприклад, після UO.AddType("bandage", 0x0E21) можна шукати або використовувати бинти через ім'я "bandage", не повторюючи числовий type у кожному рядку. Це налаштування відповідності ім'я → Graphic, а не створення предмета та не запам'ятовування одного конкретного ID.

<a name="entry-api-uo-addtype-параметри"></a>
### Параметри

- `name` — Обов'язковий рядок у лапках — ваше ім'я типу. Прогалини по краях видаляються, регістр не важливий: "Bandage" та "bandage" - один запис. Порожній рядок, числове ім'я, слово any, символ | та керуючі символи заборонені. Це значення параметра, а не нова змінна або UO-команда: у наступних дзвінках також потрібні лапки.
- `type` — Необов'язковий int 0..65535: Graphic/type, наприклад 0x0E21 або 3617. Допустима рядок з десятковим/шістнадцятковим числом або ім'я вже збереженого типу; останнє копіює його поточне число, не створює зв'язок між іменами. ID виду 0x40001001, від'ємне число, дріб та невідоме ім'я не приймаються. Якщо аргумент відсутній, з'являється курсор вибору: клацніть на завантаженому предметі, у тому числі всередині контейнера, або mobile. Зберігається Graphic вибраного об'єкта; поверхня землі та статичний тайл не підходять.

<a name="entry-api-uo-addtype-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Пишіть окремим рядком, без var result = і без порівняння з true/1. Команда не повертає вибраний type, serial або ознака успішного вибору. При скасуванні мишею старий запис зберігається; якщо імені раніше не було, воно залишається невизначеним. Наступний рядок скрипта виконується і після звичайного скасування, тому не запускайте дію автоматично, припускаючи, що користувач обов'язково вибрав новий предмет.

<a name="entry-api-uo-addtype-поведінка"></a>
### Поведінка

- Форма AddType(name, type) зберігає число відразу, без курсору та без мережевої дії. Повтор із тим самим ім'ям замінює його тип. Помилкове значення не знищує попередній запис. Форма AddType(name) чекає вибору; Esc, заміна курсора іншою дією або невідповідна мета залишають запис без зміни. Примусова зупинка скрипта перериває очікування і звільняє курсор, який йому належить.
- Імена типів зберігаються окремо від AddObject: однакове слово може позначати type в FindType і serial в UseObject. AddType("supply", 0x0E21) саме по собі не робить UseObject("supply") допустимим. Для конкретного предмета застосовуйте AddObject/GetSerial; для сімейства предметів - AddType і параметр type.
- Імена дозволяються у параметрах type у FindType (Всі форми), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround і WaitTargetObjectType. У масках типів GetMobiles/FindAnyType/WaitTarget можна комбінувати імена через | або масив; правила notoriety залишаються окремими. Слова human/near та інші фільтри FindMobile не перевизначаються.
- Зберігається лише Graphic, без кольору, кількості, контейнера, імені предмета, шару або властивостей. Два предмети одного типу різних кольорів вимагають окремого кольору у пошуку. Запис не підтверджує, що предмет існує, доступний або що сервер дозволить дію.

<a name="entry-api-uo-addtype-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-addtype-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="entry-api-uo-addtype-1-підняти-один-знайдений-стос-золота--прямий-скрипт"></a>
#### 1. Підняти один знайдений стос золота — прямий скрипт

**Параметри та порядок виконання:**

- gold_stack - ім'я; 0x0EED - Graphic золота. FindType: -1 - будь-який колір, ground - земля, 2 - радіус пошуку. Повертається рядок serial або порожній рядок.
- MoveItem отримує знайдений serial, 0 для всієї стопки та backpack як призначення. Це один стос, а не всі стоси в радіусі. Доступність перенесення та реальний результат залежить від сервера; визначення типу саме нічого не переносить.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-2-використовувати-бинт-тільки-за-браком-здоровя--функція-сценарію"></a>
#### 2. Використовувати бинт тільки за браком здоров'я — функція сценарію

**Параметри та порядок виконання:**

- Рядкове число 0x0E21 зберігається як int Graphic. Life/MaxHP порівнюють HP персонажа. FindType шукає будь-який колір рекурсивно у рюкзаку; -1 у distance використовує стандартну поведінку пошуку.
- self - мета застосування, bandage після FindType - змінна з serial. Черга націлення готується до використання предмета. Скрипт відправляє використання та не стверджує, що лікування вже завершилося; Таймер/правила лікування залежить від сервера.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-3-призначити-свій-інструмент-мишею-застосовувати-окремою-процедурою-клас-сценарію"></a>
#### 3. Призначити свій інструмент мишею, застосовувати окремою процедурою клас сценарію

**Параметри та порядок виконання:**

- В Main вказаний тільки name, тому відкривається курсор. Зберігається тип інструменту, що не його ID і не колір. UseSavedTool — звичайна окрема процедура C#, а не вбудована команда.
- UseType шукає екземпляр збереженого типу будь-якого кольору в рюкзаку та використовує його; повертає int serial або 0 за відсутності. Якщо ім'я ніколи не було визначено, це помилка аргументу, а не результат 0. Після скасування призначення Main не викликає UseSavedTool.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtype-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-addtype-uoaddtypename--uoaddtypeany"></a>
#### `UO.AddType(name)` — `UO.AddType(Any)`

**Параметри:** `name` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a name="entry-api-uo-addtype-uoaddtypename-type--uoaddtypeanyany"></a>
#### `UO.AddType(name, type)` — `UO.AddType(Any,Any)`

**Параметри:** `name` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-adduserstatic"></a>

[Українська](UO-Commands-01#entry-api-uo-adduserstatic) · [Русский](RU-UO-Commands-01#entry-api-uo-adduserstatic) · [English](EN-UO-Commands-01#entry-api-uo-adduserstatic) · [Deutsch](DE-UO-Commands-01#entry-api-uo-adduserstatic) · [Français](FR-UO-Commands-01#entry-api-uo-adduserstatic) · [Italiano](IT-UO-Commands-01#entry-api-uo-adduserstatic) · [Español](ES-UO-Commands-01#entry-api-uo-adduserstatic) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-adduserstatic) · [日本語](JA-UO-Commands-01#entry-api-uo-adduserstatic) · [한국어](KO-UO-Commands-01#entry-api-uo-adduserstatic)

<a name="entry-api-uo-adduserstatic-uoadduserstatic"></a>
## UO.AddUserStatic

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-adduserstatic-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.AddUserStatic(object? staticItem, object? worldNum);
int UO.AddUserStatic(object? graphic, object? x, object? y, object? z, object? hue, object? map);
```

Додає запис користувача статика в локальний стан скриптів. Числовий graphic використовується для локальної перевірки перешкод pathfinder'ом; об'єкт на сервері не створюється. Двоххаргументний виклик з ненумерованим текстом зберігає legacy-значення і не додає статик у pathfinder.

<a name="entry-api-uo-adduserstatic-параметри"></a>
### Параметри

- `staticItem` - числовий graphic або legacy-текстове значення.
- `worldNum` - індекс картки для запису або локального статика.
- `graphic` — ID статичний від `0` до `65535`.
- `z` - висота. При додаванні pathfinder значення обмежується діапазоном signed byte.
- `hue` - hue; при додаванні обмежується діапазоном від `0` до `65535`.
- `map` - індекс картки; для обробки менеджером діапазон обмежений `0`–`255`.
- `x` - Світова X користувача статика; int. Менеджер приймає координати всередині поточної завантаженої картки.
- `y` - Світова Y користувача статика; int. Менеджер приймає координати всередині поточної завантаженої картки.

<a name="entry-api-uo-adduserstatic-повернене-значення"></a>
### Повернене значення

Позитивний ID створеного запису. Для шестипараметричної форми негативні "`graphic`", "`x`", "`y`" або "`map`", а також "`graphic`" вище "`65535`" приводять до "`-1`". ID можна передати в `UO.UserStaticExists`, `UO.RemoveUserStatic` або використовувати для перевірки/видалення legacy-запису. Сам по собі повернутий ID не підтверджує, що статик буде видно або застосовано на сервері.

<a name="entry-api-uo-adduserstatic-поведінка"></a>
### Поведінка

- - `UO.AddUserStatic('tree', 0)` - оскільки `tree` не є числом, зберігає пару вихідних значень як legacy-запис у стані runtime; pathfinder її не використовує.
- Двопараметричний виклик з числовим graphic додає статик цього graphic на поточні координати персонажа, з `z` персонажа та hue `0`.
- Шестипараметричний виклик додає статик із заданими graphic, координатами, висотою, hue та картою. Pathfinding враховує його тільки на активній карті і відповідно до прапорів graphic в клієнтських tiledata.

Ці записи локальні для клієнта скриптів: вони не створюють ігровий об'єкт, не надсилають запит на мережу і не змінюють дані shard'а.

<a name="entry-api-uo-adduserstatic-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-adduserstatic-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-adduserstatic-1-зберегти-пару-як-legacy-дані-текстовий-staticitem-не-створює-перешкоди-pathfinderу---прямий-скрипт"></a>
#### 1. Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у. - Прямий скрипт

**Параметри та порядок виконання:**

- Зберегти пару як legacy-дані; текстовий StaticItem не створює перешкоди pathfinder'у.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="entry-api-uo-adduserstatic-2-числовий-graphic-додається-до-позиції-персонажа-на-поточній-карті---функція-сценарію"></a>
#### 2. Числовий graphic додається до позиції персонажа на поточній карті. - Функція сценарію

**Параметри та порядок виконання:**

- Числовий graphic додається до позиції персонажа на поточній карті.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="entry-api-uo-adduserstatic-3-явно-додати-локальний-static-graphic-у-вказану-позицію-та-на-вказану-карту---клас-сценарію"></a>
#### 3. Явно додати локальний static graphic у вказану позицію та на вказану карту. - Клас сценарію

**Параметри та порядок виконання:**

- Явно додати локальний static graphic у вказану позицію та на вказану карту.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adduserstatic-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-adduserstatic-uoadduserstaticstaticitem-worldnum--uoadduserstaticanyany"></a>
#### `UO.AddUserStatic(staticItem, worldNum)` — `UO.AddUserStatic(Any,Any)`

**Параметри:** `staticItem` (Any), `worldNum` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-fe538a1750e9b41d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "adduserstatic":

                {

                    int map = Arg(1, bridge.WorldNumber);

                    if (arguments[0].Kind != InjectionValueKind.Array)

                    {

                        int graphic = 0;

                        if (arguments[0].Kind == InjectionValueKind.String &&

                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))

                        {

                            int legacyId = state.NextUserStaticId++;

                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);

                            return new InjectionValue(legacyId);

                        }

                        graphic = arguments[0].Kind == InjectionValueKind.String

                            ? graphic

                            : NumberConversions.ToInt(arguments[0]);

                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),

                            bridge.GetZ(bridge.Self), 0, map));

                    }

                    if (arguments[0].Array.Length < 4)

                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");

                    InjectionValue[] item = arguments[0].Array;

                    return new InjectionValue(AddUserStatic(

                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),

                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));

                }
```

<a name="entry-api-uo-adduserstatic-uoadduserstaticgraphic-x-y-z-hue-map--uoadduserstaticanyanyanyanyanyany"></a>
#### `UO.AddUserStatic(graphic, x, y, z, hue, map)` — `UO.AddUserStatic(Any,Any,Any,Any,Any,Any)`

**Параметри:** `graphic` (Any), `x` (Any), `y` (Any), `z` (Any), `hue` (Any), `map` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`](Runtime-Helpers-4#helper-4dcc541a5551130a).
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alarm"></a>

[Українська](UO-Commands-01#entry-api-uo-alarm) · [Русский](RU-UO-Commands-01#entry-api-uo-alarm) · [English](EN-UO-Commands-01#entry-api-uo-alarm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alarm) · [Français](FR-UO-Commands-01#entry-api-uo-alarm) · [Italiano](IT-UO-Commands-01#entry-api-uo-alarm) · [Español](ES-UO-Commands-01#entry-api-uo-alarm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alarm) · [日本語](JA-UO-Commands-01#entry-api-uo-alarm) · [한국어](KO-UO-Commands-01#entry-api-uo-alarm)

<a name="entry-api-uo-alarm-uoalarm"></a>
## UO.Alarm

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-alarm-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Alarm();
```

Друкує слово Alarm у локальний системний журнал ClassicUO. Використовуйте як замітку про умову в скрипті.

<a name="entry-api-uo-alarm-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-alarm-повернене-значення"></a>
### Повернене значення

void - значення немає. Виконуйте окремим рядком. Це не bool та не підтвердження, що користувач побачив повідомлення.

<a name="entry-api-uo-alarm-поведінка"></a>
### Поведінка

- Зареєстровано лише форму UO.Alarm() без параметрів. Для власного тексту використовуйте UO.Print(text).
- Команда не відтворює звук, не блимає значком і не активує вікно. Повідомлення залишається локальним: воно не надсилається до ігрового чату.

<a name="entry-api-uo-alarm-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-alarm-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="entry-api-uo-alarm-1-поставити-позначку-в-журналі--прямий-скрипт"></a>
#### 1. Поставити позначку в журналі – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає; у системному журналі з'являється слово Alarm.

```csharp
UO.Alarm();
```

<a name="entry-api-uo-alarm-2-попередити-за-низького-здоровя--функція-сценарію"></a>
#### 2. Попередити за низького здоров'я — функція сценарію

**Параметри та порядок виконання:**

- Alarm не має параметра тексту. Life повертає число HP; Print додає зрозумілий опис причини.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alarm-3-відзначити-результат-пошуку---клас-сценарію"></a>
#### 3. Відзначити результат пошуку - клас сценарію

**Параметри та порядок виконання:**

- 0x0EED - тип золота, - 1 - будь-який колір, backpack - рюкзак. Alarm викликається тільки за знайденому serial; не ставте такий виклик у цикл без затримки.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alarm-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-alarm-uoalarm--uoalarm"></a>
#### `UO.Alarm()` — `UO.Alarm()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e93ee3951357252b).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alive"></a>

[Українська](UO-Commands-01#entry-api-uo-alive) · [Русский](RU-UO-Commands-01#entry-api-uo-alive) · [English](EN-UO-Commands-01#entry-api-uo-alive) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alive) · [Français](FR-UO-Commands-01#entry-api-uo-alive) · [Italiano](IT-UO-Commands-01#entry-api-uo-alive) · [Español](ES-UO-Commands-01#entry-api-uo-alive) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alive) · [日本語](JA-UO-Commands-01#entry-api-uo-alive) · [한국어](KO-UO-Commands-01#entry-api-uo-alive)

<a name="entry-api-uo-alive-uoalive"></a>
## UO.Alive

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-alive-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Alive();
int UO.Alive(object? value);
```

Перевіряє наявність об'єкта без ознак смерті.

<a name="entry-api-uo-alive-параметри"></a>
### Параметри

- `value` — Необов'язковий об'єкт у показаних формах: serial числом/hex-рядком, self, lasttarget або зареєстроване ім'я AddObject. Це не type. Без аргументу читається self. Невідомий текст у деяких формах викликає помилку перетворення; перевіряйте ім'я перед викликом.

<a name="entry-api-uo-alive-повернене-значення"></a>
### Повернене значення

Числовий прапор int: 1 (умова виконана), 0 (умова не виконано). Це числовий прапор: в C# перевіряйте result != 0 або result == 0. Пряме порівняння int з true/false та if (result) неприпустимо. 1 — позитивний serial існує і не помічений мертвим. Відомий предмет теж дає 1: це не фільтр mobile. Мертвий/відсутній об'єкт дає 0.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-alive-поведінка"></a>
### Поведінка

- Читає локальну модель: не відкриває target, не вимагає status, не змінює прапор і не відправляє пакет. Знищений об'єкт вважається відсутнім ще до видалення запису зі словника.
- Результат – окреме читання. Світ може змінитися між Exists та наступним викликом; Кілька запитів не утворюють атомарний знімок.

<a name="entry-api-uo-alive-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-alive-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Alive();
UO.Print("Alive: " + Convert.ToString(result));
```

<a name="entry-api-uo-alive-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Порожні дужки читають self. active зберігає результат один раз; true і false задають дві гілки. Print лише виводить приклад повідомлення.

```csharp
var active = UO.Alive();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alive-2-вибраний-обєкт-та-повна-функція-readstate--функція-сценарію"></a>
#### 2. Вибраний об'єкт та повна функція ReadState — функція сценарію

**Параметри та порядок виконання:**

- lasttarget — вибраний раніше об'єкт. Exists перевіряє його наявність. obj - єдиний параметр ReadState; функція повертає результат команди без зміни. Її визначення входить у код, що копіюється.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Alive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alive-3-помітити-зміну-за-півсекунди---клас-сценарію"></a>
#### 3. Помітити зміну за півсекунди - клас сценарію

**Параметри та порядок виконання:**

- Два виклики без аргументів читають self, UO.Wait(500) задає 500 мілісекунд. Порівнюються два знімки; проміжні переходи можуть бути пропущені. Нескінченного очікування немає.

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
        var before = UO.Alive();
        await Delay(500);
        var after = UO.Alive();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alive-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-alive-uoalive--uoalive"></a>
#### `UO.Alive()` — `UO.Alive()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-7#helper-792afe6d25ddc95a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-alive-uoalivevalue--uoaliveany"></a>
#### `UO.Alive(value)` — `UO.Alive(Any)`

**Параметри:** `value` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](Runtime-Helpers-F#helper-fdd5f51c4afe19ee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-allprice"></a>

[Українська](UO-Commands-01#entry-api-uo-allprice) · [Русский](RU-UO-Commands-01#entry-api-uo-allprice) · [English](EN-UO-Commands-01#entry-api-uo-allprice) · [Deutsch](DE-UO-Commands-01#entry-api-uo-allprice) · [Français](FR-UO-Commands-01#entry-api-uo-allprice) · [Italiano](IT-UO-Commands-01#entry-api-uo-allprice) · [Español](ES-UO-Commands-01#entry-api-uo-allprice) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-allprice) · [日本語](JA-UO-Commands-01#entry-api-uo-allprice) · [한국어](KO-UO-Commands-01#entry-api-uo-allprice)

<a name="entry-api-uo-allprice-uoallprice"></a>
## UO.AllPrice

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-allprice-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Умикає автоматичне введення ціни після розміщення предмета в інвентарі власного торговця. Сама команда не переносить предмети. Спочатку ввімкніть режим, а потім перетягніть предмет. Ціна надсилається лише після відповідного запиту сервера. Другий параметр фільтрує TYPE предмета.

<a name="entry-api-uo-allprice-параметри"></a>
### Параметри

- `price` — Перший параметр — ціла ціна за весь item/стек, що виставляється, від 0 до 2147483647. 125 означає ціну 125. 0 — явно нульова ціна (безкоштовно, якщо дозволено сервером), не вимкнення. Негативне значення вимикає режим; рекомендується UO.AllPrice() без аргументів.
- `type` — Другий необов'язковий параметр — TYPE/Graphic від 0 до 65535, число або hex-рядок, наприклад 0x0EED. 0 або відсутність - будь-які типи. Serial предмета та ім'я об'єкта не підходять. Колір не відфільтровується.

<a name="entry-api-uo-allprice-повернене-значення"></a>
### Повернене значення

void: немає значення. Activate AllPrice повідомляє про включення. Рядок sent price повідомляє про відправлену відповідь, не про підтверджений сервером прийняття ціни.

<a name="entry-api-uo-allprice-поведінка"></a>
### Поведінка

- Режим діє наступні переноси, доки його не вимкнуть. Запит ціни, який висів до включення/перенесення, автоматично не заповнюється. Не відповідає на запити на перейменування вендора/магазину.
- Потрібна відома клієнту приналежність контейнера до іншого персонажа/NPC. Право керувати вендором та допустимість ціни перевіряє сервер. Звичайний рюкзак персонажа, скриня на землі та земля не отримують автоматичної ціни.
- Для стандартного вендора розпізнається запит ціни cliloc 1043303 незалежно від мови клієнта. Також підтримані системні текстові запрошення, що починаються з Type in a price, Enter a price, Enter the price, Введіть ціну або Введіть ціну. Невідоме запрошення залишається для ручної відповіді.
- Підтримані ASCII та Unicode запити сервера. Якщо запрошення не надійшло за 10 секунд, відкладена відповідь скасовується. При масовому перенесенні також зупиняється черга. Вже надіслані відповіді не відгукуються.
- Предмет іншого TYPE не отримує ціни. Якщо включено MassMove, наступне відправлення чекає на обробку запиту ціни; невідомий чи невідповідний запит припиняє чергу, щоб не переплутати предмети.
- AllPrice() очищає відстрочені ціни та вимикає режим. TerminateAll(), вихід, смерть або зміна карти також скидають автоматичну ціну. Ця команда не змінює ціни вже виставлених товарів.

<a name="entry-api-uo-allprice-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-allprice-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="entry-api-uo-allprice-1-одна-ціна-для-наступних-предметів-будь-якого-типу--прямий-скрипт"></a>
#### 1. Одна ціна для наступних предметів будь-якого типу – прямий скрипт

**Параметри та порядок виконання:**

- price = 125 - ціна кожного item цілком. type відсутня: підходять будь-які типи.
- Після запуску вручну покладіть товар у інвентар свого вендора. На запит ціни клієнт відповість 125. Кожен наступний предмет отримує таку ціну до виключення.
- Print тільки нагадує дію; ця процедура сама нічого не переносить.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="entry-api-uo-allprice-2-автоматична-ціна-тільки-для-заданого-типу--функція-сценарію"></a>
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

<a name="entry-api-uo-allprice-3-явно-виставляти-предмети-безкоштовно--клас-сценарію"></a>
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

<a name="entry-api-uo-allprice-4-вимкнути-автоматичне-призначення-цін--прямий-скрипт"></a>
#### 4. Вимкнути автоматичне призначення цін – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає: вимикається режим і видаляються відповіді.
- Вже встановлена ​​сервером ціна не змінюється. Наступний запит ціни користувач заповнює сам.

<a name="entry-api-uo-allprice-shop-lists--списки-купівлі-та-продажу"></a>
### Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-allprice-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-allprice-uoallprice--uoallprice"></a>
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

<a name="entry-api-uo-allprice-uoallpriceprice--uoallpriceany"></a>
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

<a name="entry-api-uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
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


<a name="entry-api-uo-alwaysrun"></a>

<a name="entry-api-uo-alwaysrun-uo-alwaysrun"></a>
<a name="entry-api-uo-alwaysrun-uoalwaysrun"></a>
## UO.AlwaysRun

[Код точки входу](Runtime-Entry-Points#entry-uo-alwaysrun)

[Українська](UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="entry-api-uo-alwaysrun-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? enabled);
```

<a name="entry-api-uo-alwaysrun-призначення"></a>
### Призначення

постійний біг цього виконання.

<a name="entry-api-uo-alwaysrun-параметри"></a>
### Параметри

`value` — постійний біг цього виконання. `0` / `1`.

<a name="entry-api-uo-alwaysrun-повернене-значення"></a>
### Повернене значення

`int` → CLR `int`.

Початкове значення: `0`.

<a name="entry-api-uo-alwaysrun-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-alwaysrun-реальна-поведінка"></a>
### Реальна поведінка

`InjectionRuntimeState.AlwaysRun → ScriptGameActionContext → PlayerMobile.Walk`.

У поточному виконанні true встановлює `moveCheckStamina=0`, false — 1. Перевірки персонажів задаються окремим `moveThroughNPC`; явний поріг цієї команди не замінюється IgnoreStamina GUI. Сервер може відхилити рух.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-alwaysrun-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
int current = UO.AlwaysRun();
UO.Print("AlwaysRun: " + current);
```

```csharp
int previous = UO.AlwaysRun();
UO.AlwaysRun(1);
UO.Print("Local running policy: " + UO.AlwaysRun());
UO.AlwaysRun(previous);
```

<a name="entry-api-uo-alwaysrun-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,AlwaysRun 0
```


<a name="entry-api-uo-apinameexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apinameexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apinameexists) · [English](EN-UO-Commands-01#entry-api-uo-apinameexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apinameexists) · [Français](FR-UO-Commands-01#entry-api-uo-apinameexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apinameexists) · [Español](ES-UO-Commands-01#entry-api-uo-apinameexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apinameexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apinameexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apinameexists)

<a name="entry-api-uo-apinameexists-uoapinameexists"></a>
## UO.ApiNameExists

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-apinameexists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ApiNameExists(object? name);
```

Перевіряє реєстрацію імені викликаної нативної функції.

<a name="entry-api-uo-apinameexists-параметри"></a>
### Параметри

- `name` — Обов'язкова string: точне зареєстроване ім'я, не відображення виклику. Регістр і прогалини з обох боків не важливі; UO. автоматично не додається. Порожнє чи невідоме ім'я дає 0. Процедури користувача не враховуються.

<a name="entry-api-uo-apinameexists-повернене-значення"></a>
### Повернене значення

`int`: `1` — ім’я зареєстроване, `0` — ні. У C# використовуйте `result != 0` або `result == 0`; порівняння `int` з `true` чи `false` недопустиме. Реєстрація не підтверджує дію сервера.

<a name="entry-api-uo-apinameexists-поведінка"></a>
### Поведінка

<a name="entry-api-uo-apinameexists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-apinameexists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apinameexists-1-uoapinameexists---1---прямий-скрипт"></a>
#### 1. UO.ApiNameExists - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Перший приклад перевіряє ігрове ім'я з явним UO. та повертає 1. Точне ім'я, що перевіряється, і кількість аргументів, коли воно потрібно, видно у виклику.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="entry-api-uo-apinameexists-2-uoapinameexists--2--функція-сценарію"></a>
#### 2. UO.ApiNameExists — 2 — функція сценарію

Приклад перевіряє лише реєстрацію нативних імен. `Convert.ToInt32` — метод .NET, а не запис UO API, тому `ApiNameExists` повертає `0`. Сам метод доступний у звичайному C#.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="entry-api-uo-apinameexists-3-uoapinameexists---3---клас-сценарію"></a>
#### 3. UO.ApiNameExists - 3 - клас сценарію

Числові результати окремо порівнюються з `0`; оператор `&&` застосовується вже до двох значень `bool`. Для цих імен результат — `false`.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apinameexists-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**Параметри:** `name` (String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apiparameterexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apiparameterexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apiparameterexists) · [English](EN-UO-Commands-01#entry-api-uo-apiparameterexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apiparameterexists) · [Français](FR-UO-Commands-01#entry-api-uo-apiparameterexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apiparameterexists) · [Español](ES-UO-Commands-01#entry-api-uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apiparameterexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apiparameterexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apiparameterexists)

<a name="entry-api-uo-apiparameterexists-uoapiparameterexists"></a>
## UO.ApiParameterExists

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-apiparameterexists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ApiParameterExists(object? name);
```

Перевіряє реєстрацію значення runtime чи іменованого об'єкта.

<a name="entry-api-uo-apiparameterexists-параметри"></a>
### Параметри

- `name` — Обов'язкова string: точне зареєстроване ім'я, не відображення виклику. Регістр і прогалини з обох боків не важливі; UO. автоматично не додається. Порожнє чи невідоме ім'я дає 0. Процедури користувача не враховуються.

<a name="entry-api-uo-apiparameterexists-повернене-значення"></a>
### Повернене значення

`int`: `1` — ім’я зареєстроване, `0` — ні. У C# використовуйте `result != 0` або `result == 0`; порівняння `int` з `true` чи `false` недопустиме. Реєстрація не підтверджує дію сервера.

<a name="entry-api-uo-apiparameterexists-поведінка"></a>
### Поведінка

<a name="entry-api-uo-apiparameterexists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-apiparameterexists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apiparameterexists-1-uoapiparameterexists---1---прямий-скрипт"></a>
#### 1. UO.ApiParameterExists - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Перший приклад перевіряє ігрове ім'я з явним UO. та повертає 1. Точне ім'я, що перевіряється, і кількість аргументів, коли воно потрібно, видно у виклику.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="entry-api-uo-apiparameterexists-2-uoapiparameterexists--2--функція-сценарію"></a>
#### 2. UO.ApiParameterExists — 2 — функція сценарію

Перевіряється зареєстрований селектор `backpack`, результат — `1`. Це не перевірка параметрів методів C# та не підтвердження існування рюкзака у світі.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="entry-api-uo-apiparameterexists-3-uoapiparameterexists---3---клас-сценарію"></a>
#### 3. UO.ApiParameterExists - 3 - клас сценарію

**Параметри та порядок виконання:**

- Третій приклад містить повну допоміжну функцію. Він порівнює віддалену коротку форму або арність, що не підтримується, з доступною формою. Параметри name, first, second та count передають імена/кількість без змін. Результат – 0 для перевірок дзвінка та "0:1" для перевірки значень.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apiparameterexists-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**Параметри:** `name` (String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apisignatureexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apisignatureexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apisignatureexists) · [English](EN-UO-Commands-01#entry-api-uo-apisignatureexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apisignatureexists) · [Français](FR-UO-Commands-01#entry-api-uo-apisignatureexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apisignatureexists) · [Español](ES-UO-Commands-01#entry-api-uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apisignatureexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apisignatureexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apisignatureexists)

<a name="entry-api-uo-apisignatureexists-uoapisignatureexists"></a>
## UO.ApiSignatureExists

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-apisignatureexists-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
```

Перевіряє реєстрацію імені із заданим числом аргументів.

<a name="entry-api-uo-apisignatureexists-параметри"></a>
### Параметри

- `name` — Обов'язкова string: точне зареєстроване ім'я, не відображення виклику. Регістр і прогалини з обох боків не важливі; UO. автоматично не додається. Порожнє чи невідоме ім'я дає 0. Процедури користувача не враховуються.
- `argumentCount` - Обов'язковий int: повна кількість позиційних аргументів, включаючи явно передані необов'язкові. Негативну чи непідтримувану кількість дає 0. Типи самих аргументів не перевіряються.

<a name="entry-api-uo-apisignatureexists-повернене-значення"></a>
### Повернене значення

`int`: `1` — ім’я зареєстроване, `0` — ні. У C# використовуйте `result != 0` або `result == 0`; порівняння `int` з `true` чи `false` недопустиме. Реєстрація не підтверджує дію сервера.

<a name="entry-api-uo-apisignatureexists-поведінка"></a>
### Поведінка

<a name="entry-api-uo-apisignatureexists-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-apisignatureexists-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apisignatureexists-1-uoapisignatureexists---1---прямий-скрипт"></a>
#### 1. UO.ApiSignatureExists - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Перший приклад перевіряє ігрове ім'я з явним UO. та повертає 1. Точне ім'я, що перевіряється, і кількість аргументів, коли воно потрібно, видно у виклику.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="entry-api-uo-apisignatureexists-2-uoapisignatureexists--2--функція-сценарію"></a>
#### 2. UO.ApiSignatureExists — 2 — функція сценарію

Перевіряються форми `UO.FindType` з одним і нулем аргументів. Результат — рядок `"1:0"`; нульова форма не зареєстрована.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="entry-api-uo-apisignatureexists-3-uoapisignatureexists---3---клас-сценарію"></a>
#### 3. UO.ApiSignatureExists - 3 - клас сценарію

**Параметри та порядок виконання:**

- Третій приклад містить повну допоміжну функцію. Він порівнює віддалену коротку форму або арність, що не підтримується, з доступною формою. Параметри name, first, second та count передають імена/кількість без змін. Результат – 0 для перевірок дзвінка та "0:1" для перевірки значень.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apisignatureexists-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**Параметри:** `name` (String), `argumentCount` (Integer)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


