[Українська](UO-Topic-mouse-keyboard) · [Русский](RU-UO-Topic-mouse-keyboard) · [English](EN-UO-Topic-mouse-keyboard) · [Deutsch](DE-UO-Topic-mouse-keyboard) · [Français](FR-UO-Topic-mouse-keyboard) · [Italiano](IT-UO-Topic-mouse-keyboard) · [Español](ES-UO-Topic-mouse-keyboard) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard) · [日本語](JA-UO-Topic-mouse-keyboard) · [한국어](KO-UO-Topic-mouse-keyboard)

# Миша та клавіатура

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Натискання кнопок миші та клавіш. Екранні координати, координати в ігровому вікні й координати світу вимірюються по-різному; потрібну систему вказано в параметрах команди.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Натискання миші | [UO.Click](UO-Topic-mouse-keyboard#uo-click) |
| Ліва кнопка миші | [UO.LClick](UO-Topic-mouse-keyboard#uo-lclick) |
| Права кнопка миші | [UO.RClick](UO-Topic-mouse-keyboard#uo-rclick) |
| Подвійне натискання | [UO.LDblClick](UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](UO-Topic-mouse-keyboard#uo-rdblclick) |
| Натискання клавіші | [UO.KeyPress](UO-Topic-mouse-keyboard#uo-keypress) |
| Імітація натискання | [UO.Press](UO-Topic-mouse-keyboard#uo-press) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Введення

[UO.Click](UO-Topic-mouse-keyboard#uo-click) · [UO.LClick](UO-Topic-mouse-keyboard#uo-lclick) · [UO.RClick](UO-Topic-mouse-keyboard#uo-rclick) · [UO.LDblClick](UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](UO-Topic-mouse-keyboard#uo-rdblclick) · [UO.KeyPress](UO-Topic-mouse-keyboard#uo-keypress) · [UO.Press](UO-Topic-mouse-keyboard#uo-press)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.LClick

[Параметри, результат та всі сценарії](UO-Topic-mouse-keyboard#uo-lclick)

```csharp
UO.LClick(100, 100);
```

### UO.KeyPress

[Параметри, результат та всі сценарії](UO-Topic-mouse-keyboard#uo-keypress)

```csharp
UO.KeyPress(0x70);
```

## Повний опис команд

---

<a name="uo-click"></a>
## UO.Click

[Українська](UO-Topic-mouse-keyboard#uo-click) · [Русский](RU-UO-Topic-mouse-keyboard#uo-click) · [English](EN-UO-Topic-mouse-keyboard#uo-click) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-click) · [Français](FR-UO-Topic-mouse-keyboard#uo-click) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-click) · [Español](ES-UO-Topic-mouse-keyboard#uo-click) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-click) · [日本語](JA-UO-Topic-mouse-keyboard#uo-click) · [한국어](KO-UO-Topic-mouse-keyboard#uo-click)

<a name="uo-click-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Click(object? name);
```

Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.

<a name="uo-click-параметри"></a>
### Параметри

- `name` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

<a name="uo-click-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="uo-click-поведінка"></a>
### Поведінка

- Click дозволяє посилання через ObjectChecked. ClickOnObject спочатку використовує Arg для serial і викликає Click(int). Це запит підпису/інформації об'єкта, а не DoubleClick та не використання предмета. Серверна відповідь надходить асинхронно.

<a name="uo-click-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-click-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="uo-click-1-клацнути-по-персонажу---прямий-скрипт"></a>
#### 1. Клацнути по персонажу - прямий скрипт

**Параметри та порядок виконання:**

- Одиночне клацання вирушає self.

```csharp
UO.Click("self");
```

<a name="uo-click-2-натиснути-на-останню-мету--функція-сценарію"></a>
#### 2. Натиснути на останню мету — функція сценарію

**Параметри та порядок виконання:**

- Перед відправкою перевіряється локальне існування цілі.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-click-3-натиснути-на-рюкзак--клас-сценарію"></a>
#### 3. Натиснути на рюкзак — клас сценарію

**Параметри та порядок виконання:**

- Одиночне клацання по рюкзаку не відкриває його як подвійне клацання.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-click-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**Параметри:** `name` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-keypress"></a>
## UO.KeyPress

[Українська](UO-Topic-mouse-keyboard#uo-keypress) · [Русский](RU-UO-Topic-mouse-keyboard#uo-keypress) · [English](EN-UO-Topic-mouse-keyboard#uo-keypress) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-keypress) · [Français](FR-UO-Topic-mouse-keyboard#uo-keypress) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-keypress) · [Español](ES-UO-Topic-mouse-keyboard#uo-keypress) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress) · [日本語](JA-UO-Topic-mouse-keyboard#uo-keypress) · [한국어](KO-UO-Topic-mouse-keyboard#uo-keypress)

<a name="uo-keypress-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

Синтезує одне чи кілька натискань virtual-key.

<a name="uo-keypress-параметри"></a>
### Параметри

- `key` - int virtual-key Windows, наводиться до byte. Це не рядок символу та не ID target.
- `count` — Необов'язкова кількість повторів за промовчанням 1. 0/негативне — жодного натискання та очікування.
- `delay` — Необов'язкова пауза мілісекунд після кожного натискання, включаючи останнє; за замовчуванням 105. Надсилається bridge.Wait без додаткового обмеження цією функцією.

<a name="uo-keypress-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-keypress-поведінка"></a>
### Поведінка

- Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.
- Потрібен відкритий графічний ClassicUO з ​​фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

<a name="uo-keypress-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-keypress-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="uo-keypress-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує одне чи кілька натискань virtual-key.

```csharp
UO.KeyPress(0x70);
```

<a name="uo-keypress-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="uo-keypress-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібен відкритий графічний ClassicUO з ​​фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-keypress-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**Параметри:** `key` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**Параметри:** `key` (Integer), `count` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**Параметри:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lclick"></a>
## UO.LClick

[Українська](UO-Topic-mouse-keyboard#uo-lclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-lclick) · [English](EN-UO-Topic-mouse-keyboard#uo-lclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-lclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-lclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-lclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-lclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-lclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-lclick)

<a name="uo-lclick-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.LClick(object? x, object? y);
```

Синтезує поодиноке натискання миші: ліва кнопка.

<a name="uo-lclick-параметри"></a>
### Параметри

- `x` — int X у пікселях вікна ClassicUO, не світова координата.
- `y` — int Y у пікселях вікна ClassicUO, не світова координата.

<a name="uo-lclick-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-lclick-поведінка"></a>
### Поведінка

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.
- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

<a name="uo-lclick-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-lclick-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="uo-lclick-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує поодиноке натискання миші: ліва кнопка.

```csharp
UO.LClick(100, 100);
```

<a name="uo-lclick-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="uo-lclick-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lclick-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**Параметри:** `x` (Integer), `y` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ldblclick"></a>
## UO.LDblClick

[Українська](UO-Topic-mouse-keyboard#uo-ldblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-ldblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-ldblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-ldblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-ldblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-ldblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-ldblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-ldblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-ldblclick)

<a name="uo-ldblclick-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.LDblClick(object? x, object? y);
```

Синтезує подвійне натискання миші: ліва кнопка.

<a name="uo-ldblclick-параметри"></a>
### Параметри

- `x` — int X у пікселях вікна ClassicUO, не світова координата.
- `y` — int Y у пікселях вікна ClassicUO, не світова координата.

<a name="uo-ldblclick-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-ldblclick-поведінка"></a>
### Поведінка

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.
- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

<a name="uo-ldblclick-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ldblclick-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує подвійне натискання миші: ліва кнопка.

```csharp
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="uo-ldblclick-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ldblclick-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**Параметри:** `x` (Integer), `y` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-press"></a>
## UO.Press

[Українська](UO-Topic-mouse-keyboard#uo-press) · [Русский](RU-UO-Topic-mouse-keyboard#uo-press) · [English](EN-UO-Topic-mouse-keyboard#uo-press) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-press) · [Français](FR-UO-Topic-mouse-keyboard#uo-press) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-press) · [Español](ES-UO-Topic-mouse-keyboard#uo-press) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-press) · [日本語](JA-UO-Topic-mouse-keyboard#uo-press) · [한국어](KO-UO-Topic-mouse-keyboard#uo-press)

<a name="uo-press-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Press(object? key);
void UO.Press(object? key, object? count);
void UO.Press(object? key, object? count, object? delay);
```

Синтезує одне чи кілька натискань virtual-key.

<a name="uo-press-параметри"></a>
### Параметри

- `key` - int virtual-key Windows, наводиться до byte. Це не рядок символу та не ID target.
- `count` — Необов'язкова кількість повторів за промовчанням 1. 0/негативне — жодного натискання та очікування.
- `delay` — Необов'язкова пауза мілісекунд після кожного натискання, включаючи останнє; за замовчуванням 105. Надсилається bridge.Wait без додаткового обмеження цією функцією.

<a name="uo-press-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-press-поведінка"></a>
### Поведінка

- Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.
- Потрібен відкритий графічний ClassicUO з ​​фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

<a name="uo-press-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-press-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="uo-press-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує одне чи кілька натискань virtual-key.

```csharp
UO.Press(0x70);
```

<a name="uo-press-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Press пересилає всі форми KeyPress. KeyPress виконує цикл count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge відправляє user32 keybd_event вниз/вгору.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Press(0x70, 2, 250);
    return null;
}
```

<a name="uo-press-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібен відкритий графічний ClassicUO з ​​фокусом введення; інакше RequireGameInput кидає помилку. Натискання обробляє поточний інтерфейс/макро, результат серверної команди не повертається.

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
        UO.Press(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-press-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-press-uopresskey--uopressinteger"></a>
#### `UO.Press(key)` — `UO.Press(Integer)`

**Параметри:** `key` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](Runtime-Helpers-8#helper-86c1ba7c248bd5b3).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-B#helper-bf13ca12b8aed727): `KeyPress(key)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Press(int key) => KeyPress(key);
```

<a name="uo-press-uopresskey-count--uopressintegerinteger"></a>
#### `UO.Press(key, count)` — `UO.Press(Integer,Integer)`

**Параметри:** `key` (Integer), `count` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](Runtime-Helpers-4#helper-49017d38d65f4f75).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, count)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```

<a name="uo-press-uopresskey-count-delay--uopressintegerintegerinteger"></a>
#### `UO.Press(key, count, delay)` — `UO.Press(Integer,Integer,Integer)`

**Параметри:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](Runtime-Helpers-A#helper-a21a08da92d099ca).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, delay)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count, int delay) => KeyPress(key, count, delay);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-rclick"></a>
## UO.RClick

[Українська](UO-Topic-mouse-keyboard#uo-rclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rclick)

<a name="uo-rclick-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RClick(object? x, object? y);
```

Синтезує одиночний натиск миші: права кнопка.

<a name="uo-rclick-параметри"></a>
### Параметри

- `x` — int X у пікселях вікна ClassicUO, не світова координата.
- `y` — int Y у пікселях вікна ClassicUO, не світова координата.

<a name="uo-rclick-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-rclick-поведінка"></a>
### Поведінка

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.
- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

<a name="uo-rclick-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-rclick-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RClick");
UO.RClick(100, 100);
```

<a name="uo-rclick-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує одиночний натиск миші: права кнопка.

```csharp
UO.RClick(100, 100);
```

<a name="uo-rclick-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім один раз MouseButton down/up. Пауза між подвійними кліками не додається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RClick(x, y);
    return null;
}
```

<a name="uo-rclick-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rclick-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-rclick-uorclickx-y--uorclickintegerinteger"></a>
#### `UO.RClick(x, y)` — `UO.RClick(Integer,Integer)`

**Параметри:** `x` (Integer), `y` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RClick`](Runtime-Helpers-E#helper-edca463230848e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`](Runtime-Helpers-3#helper-37aafedad230a938): `bridge.RClick(x, y)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-rdblclick"></a>
## UO.RDblClick

[Українська](UO-Topic-mouse-keyboard#uo-rdblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rdblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rdblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rdblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rdblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rdblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rdblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rdblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rdblclick)

<a name="uo-rdblclick-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.RDblClick(object? x, object? y);
```

Синтезує подвійне натискання миші: права кнопка.

<a name="uo-rdblclick-параметри"></a>
### Параметри

- `x` — int X у пікселях вікна ClassicUO, не світова координата.
- `y` — int Y у пікселях вікна ClassicUO, не світова координата.

<a name="uo-rdblclick-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-rdblclick-поведінка"></a>
### Поведінка

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.
- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

<a name="uo-rdblclick-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-rdblclick-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.RDblClick");
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Синтезує подвійне натискання миші: права кнопка.

```csharp
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge викликає WarpMouse(x,y), оновлює Mouse.Position та SDL_WarpMouseInWindow, потім двічі MouseButton down/up. Пауза між подвійними кліками не додається.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

<a name="uo-rdblclick-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Потрібне відкрите графічне вікно ClassicUO із фокусом введення; інакше RequireGameInput кидає InvalidOperationException. user32 mouse_event доступний на Windows. Кнопка/об'єкт під точкою залежить від поточного інтерфейсу.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rdblclick-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-rdblclick-uordblclickx-y--uordblclickintegerinteger"></a>
#### `UO.RDblClick(x, y)` — `UO.RDblClick(Integer,Integer)`

**Параметри:** `x` (Integer), `y` (Integer)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RDblClick`](Runtime-Helpers-6#helper-6a68a1150730bca4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`](Runtime-Helpers-E#helper-e9d0cde1421da7f8): `bridge.RDblClick(x, y)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => bridge.RDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
