# Команди UO 3

<a name="entry-api-uo-backpack"></a>

[Українська](UO-Commands-03#entry-api-uo-backpack) · [Русский](RU-UO-Commands-03#entry-api-uo-backpack) · [English](EN-UO-Commands-02#entry-api-uo-backpack) · [Deutsch](DE-UO-Commands-02#entry-api-uo-backpack) · [Français](FR-UO-Commands-02#entry-api-uo-backpack) · [Italiano](IT-UO-Commands-02#entry-api-uo-backpack) · [Español](ES-UO-Commands-02#entry-api-uo-backpack) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-backpack) · [日本語](JA-UO-Commands-02#entry-api-uo-backpack) · [한국어](KO-UO-Commands-02#entry-api-uo-backpack)

<a name="entry-api-uo-backpack-uobackpack"></a>
## UO.Backpack

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-backpack-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Backpack();
```

Повертає ID одягненого рюкзака поточного персонажа.

<a name="entry-api-uo-backpack-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-backpack-повернене-значення"></a>
### Повернене значення

int — serial/ID, не graphic/type, шар, кількість предметів або bool. 0 — поточного об'єкта немає. Зберігаються всі 32 біта serial; перевіряйте != 0, не == true або > 0. Збережений результат сам не оновлюється. Шукає невіддалений предмет на шарі Backpack поточного Player. Немає/знищений Player, немає рюкзака або сумка видалена - 0. Повертає контейнер, який не містить; нову сумку не створює.

<a name="entry-api-uo-backpack-поведінка"></a>
### Поведінка

- Параметрів немає. Читає локальні дані через Invoke на ігровому потоці; скасування скрипта перериває очікування цього потоку. Не надсилає пакет, не відкриває контейнер/target і не переносить предмет.
- Вбудований self/backpack без дужок читається заново, якщо його не перекрила змінна скрипта. Строкові імена обробляє команда, що приймає. У призначенні перенесення "self" означає рюкзак, а UO.Self() повертає serial персонажа. Для ID контейнера явно використовуйте UO.Backpack().
- World.Clear видаляє Player; наступні читання дають 0. Вхід у світ або заміна сумки можуть змінити ID. Окремі читання не є атомарними. Ненульова ID не доводить підключення, дозвіл сервера або завантаження вмісту.

<a name="entry-api-uo-backpack-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-backpack-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="entry-api-uo-backpack-1-прочитати-та-вивести-id--прямий-скрипт"></a>
#### 1. Прочитати та вивести ID — прямий скрипт

**Параметри та порядок виконання:**

- id зберігає результат одного дзвінка; HEX форматує serial для журналу. Приклад нічого не вибирає та не використовує.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-backpack-2-виявити-зміну-id--функція-сценарію"></a>
#### 2. Виявити зміну ID — функція сценарію

**Параметри та порядок виконання:**

- before/after читаються з інтервалом 250 мс. UO.Wait доданий лише у приклад. Рівність означає однакові кінцеві ID; проміжні зміни можуть бути пропущені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-backpack-3-повна-функція-isownserial---клас-сценарію"></a>
#### 3. Повна функція IsOwnSerial - клас сценарію

**Параметри та порядок виконання:**

- candidate - збережений ID LastTarget. IsOwnSerial(candidate) приймає один serial і повертає bool: true для поточного ненулевого власного ID, інакше false. Визначення функції наведено повністю; target не змінюється.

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-backpack-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**Параметри:** Немає параметрів.

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a66c65e9431dafe7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bandageself"></a>

[Українська](UO-Commands-03#entry-api-uo-bandageself) · [Русский](RU-UO-Commands-03#entry-api-uo-bandageself) · [English](EN-UO-Commands-02#entry-api-uo-bandageself) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bandageself) · [Français](FR-UO-Commands-02#entry-api-uo-bandageself) · [Italiano](IT-UO-Commands-02#entry-api-uo-bandageself) · [Español](ES-UO-Commands-02#entry-api-uo-bandageself) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bandageself) · [日本語](JA-UO-Commands-02#entry-api-uo-bandageself) · [한국어](KO-UO-Commands-02#entry-api-uo-bandageself)

<a name="entry-api-uo-bandageself-uobandageself"></a>
## UO.BandageSelf

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-bandageself-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.BandageSelf();
```

Ставить персонажа як UO.Wait-target і використовує на собі бинт типу `0x0E21`, вибраний з рюкзака. Операція надсилається клієнтом і виконується сервером асинхронно.

<a name="entry-api-uo-bandageself-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-bandageself-повернене-значення"></a>
### Повернене значення

`void`. Метод не повертає статус лікування та не чекає завершення бинтування.

<a name="entry-api-uo-bandageself-поведінка"></a>
### Поведінка

- Runtime ставить мету `Self`, потім шукає в рюкзаку найближчий відповідний предмет типу `0x0E21` з будь-яким hue і використовує його. Якщо бинт не знайдено, пошук повідомляє про це системний журнал; результат пошуку не повертається скрипту, що викликає. Можливість та результат лікування залежать від серверного стану персонажа.

<a name="entry-api-uo-bandageself-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-bandageself-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.BandageSelf");
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-1-одноразово-використати-знайдений-у-рюкзаку-бинт-на-собі---прямий-скрипт"></a>
#### 1. Одноразово використати знайдений у рюкзаку бинт на собі. - Прямий скрипт

**Параметри та порядок виконання:**

- Одноразово використати знайдений у рюкзаку бинт на собі.

```csharp
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-2-спочатку-перевірити-зєднання-потім-відправити-дію-виклик-не-чекає-на-закінчення-лікування---функція-сценарію"></a>
#### 2. Спочатку перевірити з'єднання, потім відправити дію; виклик не чекає на закінчення лікування. - Функція сценарію

**Параметри та порядок виконання:**

- Спочатку перевірити з'єднання, потім відправити дію; виклик не чекає на закінчення лікування.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bandageself-3-процедура-тільки-надсилає-використання-бинта-і-не-повідомляє-про-успіх-лікування---клас-сценарію"></a>
#### 3. Процедура тільки надсилає використання бинта і не повідомляє про успіх лікування. - Клас сценарію

**Параметри та порядок виконання:**

- Процедура тільки надсилає використання бинта і не повідомляє про успіх лікування.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bandageself-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-bandageself-uobandageself--uobandageself"></a>
#### `UO.BandageSelf()` — `UO.BandageSelf()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.BandageSelf`](Runtime-Helpers-2#helper-257a7a7130e3fa8e).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookcleartext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookcleartext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookcleartext) · [English](EN-UO-Commands-02#entry-api-uo-bookcleartext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookcleartext) · [Français](FR-UO-Commands-02#entry-api-uo-bookcleartext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookcleartext) · [Español](ES-UO-Commands-02#entry-api-uo-bookcleartext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookcleartext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookcleartext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookcleartext)

<a name="entry-api-uo-bookcleartext-uobookcleartext"></a>
## UO.BookClearText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-bookcleartext-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.BookClearText();
```

Видаляє текст усіх сторінок відкритої книги, що редагується, зберігаючи заголовок і автора.

<a name="entry-api-uo-bookcleartext-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-bookcleartext-повернене-значення"></a>
### Повернене значення

void - значення немає. Це запит запису, а не true/false і не підтвердження сервера. Сервер може заборонити редагування.

<a name="entry-api-uo-bookcleartext-поведінка"></a>
### Поведінка

- Спочатку відкрийте потрібну книгу ігровою дією. Команди використовують останню відкриту книгу: ID книги не приймаються. При кількох книгах переконайтеся, що вибрано потрібну. Get читає вже завантажені сторінки і сам не запитує сторінку, що бракує.
- У менеджері вміст книги зберігається у сеансі та доступний без графіки. Закриття ігрового вікна зберігає книгу та чернетку, повторне відкриття відновлює їх. Закриття самої книги видаляє її з відкритих книг; розрив з'єднання скидає серверні книги.
- Зміни доступні лише для редагованої книги. Неправильна сторінка або надто довгий текст відхиляються. BookSetText перевіряє всі сторінки до першої відправки: помилкова пізня сторінка не викликає часткового запису.
- BookClearText надсилає порожній текст для кожної сторінки. Це знищує колишній текст книги; використовуйте на своїй редагованій копії. Заголовок та автор залишаються колишніми.

<a name="entry-api-uo-bookcleartext-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-bookcleartext-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-2-практичний-сценарій--функція-сценарію"></a>
#### 2. Практичний сценарій – функція сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="entry-api-uo-bookcleartext-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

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
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookcleartext-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookgetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookgetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookgetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookgetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookgetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookgetpagetext)

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetext"></a>
## UO.BookGetPageText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-bookgetpagetext-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.BookGetPageText(object? page);
```

Читає текст однієї сторінки останньої відкритої книги.

<a name="entry-api-uo-bookgetpagetext-параметри"></a>
### Параметри

- `page` — Номер сторінки від 1, не serial книги. Верхня межа – кількість сторінок, повідомлена сервером.

<a name="entry-api-uo-bookgetpagetext-повернене-значення"></a>
### Повернене значення

string — рядки сторінки через символ перекладу рядка без порожніх рядків наприкінці. Порожній рядок також повертається, якщо книга не відкрита, сторінку ще не отримано або номер неправильний. Це не є ознакою, що сторінка існує або доступна для запису.

<a name="entry-api-uo-bookgetpagetext-поведінка"></a>
### Поведінка

- Спочатку відкрийте потрібну книгу ігровою дією. Команди використовують останню відкриту книгу: ID книги не приймаються. При кількох книгах переконайтеся, що вибрано потрібну. Get читає вже завантажені сторінки і сам не запитує сторінку, що бракує.
- У менеджері вміст книги зберігається у сеансі та доступний без графіки. Закриття ігрового вікна зберігає книгу та чернетку, повторне відкриття відновлює їх. Закриття самої книги видаляє її з відкритих книг; розрив з'єднання скидає серверні книги.
- Зміни доступні лише для редагованої книги. Неправильна сторінка або надто довгий текст відхиляються. BookSetText перевіряє всі сторінки до першої відправки: помилкова пізня сторінка не викликає часткового запису.

<a name="entry-api-uo-bookgetpagetext-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-bookgetpagetext-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-bookgetpagetext-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-2-практичний-сценарій--функція-сценарію"></a>
#### 2. Практичний сценарій – функція сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookgetpagetext-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**Параметри:** `page` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetheader"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetheader) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetheader) · [English](EN-UO-Commands-02#entry-api-uo-booksetheader) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetheader) · [Français](FR-UO-Commands-02#entry-api-uo-booksetheader) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetheader) · [Español](ES-UO-Commands-02#entry-api-uo-booksetheader) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetheader) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetheader) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetheader)

<a name="entry-api-uo-booksetheader-uobooksetheader"></a>
## UO.BookSetHeader

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-booksetheader-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.BookSetHeader(object? title, object? author);
```

Задає заголовок і автора відкритої книги, що редагується.

<a name="entry-api-uo-booksetheader-параметри"></a>
### Параметри

- `title` - Заголовок; графічний редактор та команда зберігають перші 47 символів.
- `author` - Автор; зберігаються перші 29 символів.

<a name="entry-api-uo-booksetheader-повернене-значення"></a>
### Повернене значення

void - значення немає. Це запит запису, а не true/false і не підтвердження сервера. Сервер може заборонити редагування.

<a name="entry-api-uo-booksetheader-поведінка"></a>
### Поведінка

- Спочатку відкрийте потрібну книгу ігровою дією. Команди використовують останню відкриту книгу: ID книги не приймаються. При кількох книгах переконайтеся, що вибрано потрібну. Get читає вже завантажені сторінки і сам не запитує сторінку, що бракує.
- У менеджері вміст книги зберігається у сеансі та доступний без графіки. Закриття ігрового вікна зберігає книгу та чернетку, повторне відкриття відновлює їх. Закриття самої книги видаляє її з відкритих книг; розрив з'єднання скидає серверні книги.
- Зміни доступні лише для редагованої книги. Неправильна сторінка або надто довгий текст відхиляються. BookSetText перевіряє всі сторінки до першої відправки: помилкова пізня сторінка не викликає часткового запису.

<a name="entry-api-uo-booksetheader-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-booksetheader-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-2-практичний-сценарій--функція-сценарію"></a>
#### 2. Практичний сценарій – функція сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="entry-api-uo-booksetheader-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.
- Допоміжна функція наведена цілком. Її true означає лише виконання локальної перевірки та виклику; підтвердження запису сервером вона не повертає.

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
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetheader-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**Параметри:** `title` (Any), `author` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-booksetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-booksetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetpagetext)

<a name="entry-api-uo-booksetpagetext-uobooksetpagetext"></a>
## UO.BookSetPageText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-booksetpagetext-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.BookSetPageText(object? page, object? text);
```

Замінює текст однієї сторінки відкритої книги, що редагується.

<a name="entry-api-uo-booksetpagetext-параметри"></a>
### Параметри

- `page` — Номер сторінки від 1, не serial книги. Верхня межа – кількість сторінок, повідомлена сервером.
- `text` - Текст. Рядки поділяються Chr(10); Chr(13) видаляється. До 10 рядків на сторінку та 53 символів у рядку. Нульовий символ заборонено.

<a name="entry-api-uo-booksetpagetext-повернене-значення"></a>
### Повернене значення

void - значення немає. Це запит запису, а не true/false і не підтвердження сервера. Сервер може заборонити редагування.

<a name="entry-api-uo-booksetpagetext-поведінка"></a>
### Поведінка

- Спочатку відкрийте потрібну книгу ігровою дією. Команди використовують останню відкриту книгу: ID книги не приймаються. При кількох книгах переконайтеся, що вибрано потрібну. Get читає вже завантажені сторінки і сам не запитує сторінку, що бракує.
- У менеджері вміст книги зберігається у сеансі та доступний без графіки. Закриття ігрового вікна зберігає книгу та чернетку, повторне відкриття відновлює їх. Закриття самої книги видаляє її з відкритих книг; розрив з'єднання скидає серверні книги.
- Зміни доступні лише для редагованої книги. Неправильна сторінка або надто довгий текст відхиляються. BookSetText перевіряє всі сторінки до першої відправки: помилкова пізня сторінка не викликає часткового запису.

<a name="entry-api-uo-booksetpagetext-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-booksetpagetext-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-2-практичний-сценарій--функція-сценарію"></a>
#### 2. Практичний сценарій – функція сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksetpagetext-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.
- Допоміжна функція наведена цілком. Її true означає лише виконання локальної перевірки та виклику; підтвердження запису сервером вона не повертає.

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
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetpagetext-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**Параметри:** `page` (Any), `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksettext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksettext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksettext) · [English](EN-UO-Commands-02#entry-api-uo-booksettext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksettext) · [Français](FR-UO-Commands-02#entry-api-uo-booksettext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksettext) · [Español](ES-UO-Commands-02#entry-api-uo-booksettext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksettext) · [日本語](JA-UO-Commands-03#entry-api-uo-booksettext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksettext)

<a name="entry-api-uo-booksettext-uobooksettext"></a>
## UO.BookSetText

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-booksettext-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.BookSetText(object? text);
```

Записує текст з першої сторінки відкритої книги, що редагується.

<a name="entry-api-uo-booksettext-параметри"></a>
### Параметри

- `text` - Текст. Рядки поділяються Chr(10); Chr(13) видаляється. До 10 рядків на сторінку та 53 символів у рядку. Нульовий символ заборонено.

<a name="entry-api-uo-booksettext-повернене-значення"></a>
### Повернене значення

void - значення немає. Це запит запису, а не true/false і не підтвердження сервера. Сервер може заборонити редагування.

<a name="entry-api-uo-booksettext-поведінка"></a>
### Поведінка

- Спочатку відкрийте потрібну книгу ігровою дією. Команди використовують останню відкриту книгу: ID книги не приймаються. При кількох книгах переконайтеся, що вибрано потрібну. Get читає вже завантажені сторінки і сам не запитує сторінку, що бракує.
- У менеджері вміст книги зберігається у сеансі та доступний без графіки. Закриття ігрового вікна зберігає книгу та чернетку, повторне відкриття відновлює їх. Закриття самої книги видаляє її з відкритих книг; розрив з'єднання скидає серверні книги.
- Зміни доступні лише для редагованої книги. Неправильна сторінка або надто довгий текст відхиляються. BookSetText перевіряє всі сторінки до першої відправки: помилкова пізня сторінка не викликає часткового запису.
- BookSetText: Chr(12) явно поділяє сторінки. Якщо Chr(12) немає, кожні 10 рядків утворюють сторінку. Старі сторінки, що залишилися, не очищаються: для повної заміни спочатку окремо викличте BookClearText. Порожній текст замінює лише першу сторінку.

<a name="entry-api-uo-booksettext-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-booksettext-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="entry-api-uo-booksettext-1-пряме-застосування--прямий-скрипт"></a>
#### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-2-практичний-сценарій--функція-сценарію"></a>
#### 2. Практичний сценарій – функція сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Всі приклади припускають, що потрібна книга вже відкрита, необхідні сторінки отримані, а для запису редагована книга. Числа 1, 2 та 3 — номери сторінок; переконайтеся, що вони є. Текст/імена демонстраційні.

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
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksettext-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**Параметри:** `text` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bow"></a>

[Українська](UO-Commands-03#entry-api-uo-bow) · [Русский](RU-UO-Commands-03#entry-api-uo-bow) · [English](EN-UO-Commands-02#entry-api-uo-bow) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bow) · [Français](FR-UO-Commands-02#entry-api-uo-bow) · [Italiano](IT-UO-Commands-02#entry-api-uo-bow) · [Español](ES-UO-Commands-02#entry-api-uo-bow) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bow) · [日本語](JA-UO-Commands-03#entry-api-uo-bow) · [한국어](KO-UO-Commands-02#entry-api-uo-bow)

<a name="entry-api-uo-bow-uobow"></a>
## UO.Bow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-bow-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Bow();
```

Відправляє дію персонажа bow через GameActions.EmoteAction.

<a name="entry-api-uo-bow-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-bow-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-bow-поведінка"></a>
### Поведінка

- Це анімація/дія персонажа. Команда не повертає підтвердження сервера і не чекає на закінчення анімації.

<a name="entry-api-uo-bow-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-bow-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="entry-api-uo-bow-1-уклін---прямий-скрипт"></a>
#### 1. Уклін - прямий скрипт

**Параметри та порядок виконання:**

- Надіслати один уклін.

```csharp
UO.Bow();
```

<a name="entry-api-uo-bow-2-лук-при-підключенні---функція-скрипта"></a>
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

<a name="entry-api-uo-bow-3-процедура-привітання--клас-сценарію"></a>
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
<a name="entry-api-uo-bow-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-bow-uobow--uobow"></a>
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


<a name="entry-api-uo-buy"></a>

<a name="entry-api-uo-buy-uo-buy"></a>
<a name="entry-api-uo-buy-uobuy"></a>
## UO.Buy

[Код точки входу](Runtime-Entry-Points#entry-uo-buy)

[Українська](UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="entry-api-uo-buy-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

<a name="entry-api-uo-buy-призначення"></a>
### Призначення

Створює, оновлює або видаляє правило в списку default цього виконання. Нове правило ввімкнене, але вимкнений список не вмикається автоматично. Налаштування графічного профілю не змінюються.

<a name="entry-api-uo-buy-параметри"></a>
### Параметри

- `type` / `itemType` — Точний graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 або 65535 — будь-який колір; 0 — незабарвлений предмет; для точного hue використовуйте 0…65534.
- `quantity` — Додатна кількість одиниць в одній пропозиції, максимум 65535. 0 або від’ємне значення видаляє правило, на відміну від Amount=0 у типізованому DTO. Це не цільовий залишок у рюкзаку.
- `maxPrice` / `price` — Максимальна ціна одиниці у пропозиції продавця; 0 — без межі. Для здобичі не використовується.
- `name` — Необов’язковий фрагмент назви без урахування регістру; порожньо — будь-яка назва.

Початкове значення: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

<a name="entry-api-uo-buy-повернене-значення"></a>
### Повернене значення

`void`. це не підтвердження результату на сервері.

<a name="entry-api-uo-buy-область-дії"></a>
### Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

<a name="entry-api-uo-buy-реальна-поведінка"></a>
### Реальна поведінка

Контролер обробляє фактичну пропозицію продавця, отриману від сервера, обмежує кількість і ціну та надсилає запит купівлі/продажу. Getter не відкриває торгівлю. Затримка планується після запиту, не є Wait і не змінює вже запланований час. Автоматизація скрипта припиняється після завершення його виконання або Stop. Залишайте виконання активним протягом потрібних дій; скрипт, який лише задає правила та повертається, не залишає фоновий контролер.

Автоматизація скрипта працює, поки його виконання активне; завершення або Stop прибирає його контролер. У прикладі 5000 — час очікування у мілісекундах, протягом якого вручну відкрийте пропозицію потрібного NPC. Команда налаштування сама не відкриває магазин і не підтверджує угоду.

Виконуються правила з усіх увімкнених списків (`Enabled=true`), а не лише зі списку, відкритого у GUI-редакторі. Список `default` зберігається; загублені посилання на списки відновлюються вимкненими.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

<a name="entry-api-uo-buy-самостійні-приклади"></a>
### Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

<a name="entry-api-uo-buy-через-чат"></a>
### Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Купівля та продаж: власники правил і пропозиція продавця](Shop-Lists)


<a name="entry-api-uo-calcdir"></a>

<a name="entry-api-uo-calcdir-uocalcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="entry-api-uo-calcdir-uo-calcdir-c-сигнатури"></a>
<a name="entry-api-uo-calcdir-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.CalcDir(object? xfrom, object? yfrom, object? xto, object? yto);
```

Обчислює напрямок від однієї світової точки до іншої. Персонаж у своїй не пересувається.

<a name="entry-api-uo-calcdir-uo-calcdir-параметри"></a>
<a name="entry-api-uo-calcdir-параметри"></a>
### Параметри

- `xfrom` - Координата X вихідної точки.
- `yfrom` - Координата Y вихідної точки.
- `xto` - Координата X призначення.
- `yto` - Координата Y призначення.

<a name="entry-api-uo-calcdir-uo-calcdir-повернене-значення"></a>
<a name="entry-api-uo-calcdir-повернене-значення"></a>
### Повернене значення

int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.

<a name="entry-api-uo-calcdir-uo-calcdir-поведінка"></a>
<a name="entry-api-uo-calcdir-поведінка"></a>
### Поведінка

- Тільки обчислення координат: без пакетів, очікувань, завантаження карти, перевірки перешкод, Z та карти світу. Команда не шукає прохідного маршруту і не гарантує досягнення мети. Крапки повинні відноситися до однієї системи координат; обхід перешкод може збільшити шлях.
- Потрібні всі чотири параметри. Передавайте світові координати int у документованому діапазоні 0..65535. object? у сигнатурі позначає універсальний адаптер, а не ID предмета. Значень за умовчанням координат всередині скрині, п'ятого Z і перевантаження з одним об'єктом у цих команд немає.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

<a name="entry-api-uo-calcdir-uo-calcdir-самостійні-c-скрипти"></a>
<a name="entry-api-uo-calcdir-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-calcdir-uo-calcdir-простий-приклад"></a>
<a name="entry-api-uo-calcdir-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="entry-api-uo-calcdir-uo-calcdir-1-пряме-обчислення--прямий-скрипт"></a>
<a name="entry-api-uo-calcdir-1-пряме-обчислення--прямий-скрипт"></a>
#### 1. Пряме обчислення – прямий скрипт

**Параметри та порядок виконання:**

- Вихідна точка (100,100), призначення (101,100): X збільшується, Y не змінюється. Main повертає int 2 - схід. Команда пересування не викликається.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="entry-api-uo-calcdir-uo-calcdir-2-правильна-перевірка-результату--функція-сценарію"></a>
<a name="entry-api-uo-calcdir-2-правильна-перевірка-результату--функція-сценарію"></a>
#### 2. Правильна перевірка результату – функція сценарію

**Параметри та порядок виконання:**

- Обидві точки дорівнюють (100,100). direction=100 означає збіг, тому Main повертає string "already there". При різних точках спрацює інша гілка. Перевіряється саме 100, а не true.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-calcdir-uo-calcdir-3-повний-аналіз-сценарію---клас-сценарію"></a>
<a name="entry-api-uo-calcdir-3-повний-аналіз-сценарію---клас-сценарію"></a>
#### 3. Повний аналіз сценарію - клас сценарію

**Параметри та порядок виконання:**

- При переході від (20,20) до (19,21) X зменшується, Y збільшується: UO.CalcDir повертає 5. RebuildDirection показує всі гілки цього алгоритму і теж дає 5. Main повертає "5:5". Усі чотири параметри помічника мають той самий сенс координат.
- int - код напряму: 0=північ, 1=північний схід, 2=схід, 3= південний схід, 4=південь, 5=південний захід, 6=захід, 7=північний захід. Збіглі точки дають 100. Це не bool: 0 означає північ, а чи не невдачу; 1 означає північний схід, а чи не успіх. Не передавайте 100 команді кроку як напрямок.
- З координат призначення віднімаються вихідні, потім перевіряються знаки різниці. Зменшення Y – північ, збільшення X – схід. Якщо обидві координати змінюються, вибирається діагональ незалежно від величини різниць. Якщо обидві різниці нульові - 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-calcdir-uo-calcdir-реалізація-команди"></a>
<a name="entry-api-uo-calcdir-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-calcdir-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
<a name="entry-api-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
#### `UO.CalcDir(xfrom, yfrom, xto, yto)` — `UO.CalcDir(Any,Any,Any,Any)`

**Параметри:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-3#helper-32ffd4a835a5d606).
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-calcdir-uo-cancelmove"></a>


<a name="entry-api-uo-callsub"></a>

[Українська](UO-Commands-03#entry-api-uo-callsub) · [Русский](RU-UO-Commands-03#entry-api-uo-callsub) · [English](EN-UO-Commands-02#entry-api-uo-callsub) · [Deutsch](DE-UO-Commands-03#entry-api-uo-callsub) · [Français](FR-UO-Commands-03#entry-api-uo-callsub) · [Italiano](IT-UO-Commands-03#entry-api-uo-callsub) · [Español](ES-UO-Commands-03#entry-api-uo-callsub) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-callsub) · [日本語](JA-UO-Commands-03#entry-api-uo-callsub) · [한국어](KO-UO-Commands-03#entry-api-uo-callsub)

<a name="entry-api-uo-callsub-uocallsub"></a>
## UO.CallSub

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-callsub-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CallSub(object? subrutineName);
```

Запускає C#-делегат, заздалегідь зареєстрований у поточному виконанні через RegisterRoutine(name, handler). Виклик повертає керування до завершення помічника; одне зареєстроване завдання не можна накладати на себе.

<a name="entry-api-uo-callsub-параметри"></a>
### Параметри

- `subrutineName` — рядкове ім’я, задане RegisterRoutine. Пробіли по краях видаляються; пошук зареєстрованого імені не залежить від регістру.

<a name="entry-api-uo-callsub-повернене-значення"></a>
### Повернене значення

void - результату немає; невідоме ім'я CallSub викликає помилку, а повторний запуск активного імені вже пропускається.

<a name="entry-api-uo-callsub-поведінка"></a>
### Поведінка

Значення `UO.FunRunning(name) == 0` також можливе одразу після запиту скасування. Воно не означає, що блок `finally` попереднього callback уже завершився. Повторний `CallSub` або `Exec` того самого локального імені пропускається, поки попередній обробник фактично не завершить роботу.

- Реєстрація та завдання належать одному виконанню. Інший персонаж, профіль чи наступний запуск має власний реєстр.
- ?RegisterRoutine? приймає ?`Action`?, ?`Func<Task>`? або делегат з масивом рядкових аргументів для ?Exec?. Видалення реєстрації не запускає код і унеможливлює подальший пошук імені.
- Основний скрипт повинен залишатися активним, поки потрібні його помічники: після закінчення завдання скасовуються, а реєстрації та підписки звільняються.
- FunRunning не є індексом менеджера. GetScriptsList та GetScriptState описують самостійні запуски файлів; локальний callback окремого індексу не отримує.
- Помилка callback передається основному скрипту на наступній перевірці. WaitAsync, UO.Wait та інструментовані C#-цикли підтримують паузу, скасування та обробку черги подій.

<a name="entry-api-uo-callsub-завантажені-c-файли"></a>
### Завантажені C#-файли

Крім локальних делегатів, поточний менеджер підтримує явно завантажені C#-входи з ключем на кшталт Child.csx::Main. SubExists та FunRunning приймають такий ключ; CallSub запускає файл без Args, а Exec("exec Child.csx::Main 'north gate' 42") передає Args. Ключ із пробілами полягає в лапки всередині Exec. Унікальне коротке ім'я припустимо, неоднозначне ім'я не вибирає випадкового файлу. Локальна реєстрація має пріоритет. Файловий запуск отримує власний контекст та час життя у поточному світі/менеджері; локальні делегати належать до виконання, яке їх зареєструвало.

<a name="entry-api-uo-callsub-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-callsub-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.CallSub("Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-callsub-1-запустити-спостерігача-і-продовжити-main---прямий-скрипт"></a>
#### 1. Запустити спостерігача і продовжити Main - прямий скрипт

**Параметри та порядок виконання:**

- WeightWatch - ім'я процедури нижче. Main повертає 77, не чекаючи трьох вимірів; 77 — результат Main, не CallSub.
- Збережіть приклад як окремий файл, завантажте його в IDE/менеджер і запускайте Main, щоб інші процедури потрапили до каталогу. WeightWatch/ManaWatch — повністю визначені тут навчальні процедури: три виміри ваги/мани з інтервалом UO.Wait(1000), тобто 1000 мс, висновок лише при вході у світ. Це не постійний моніторинг; пауза може розтягнути час. Для прикладу із двома завданнями має бути дозволено одночасний запуск процедур.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);
return 77;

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

<a name="entry-api-uo-callsub-2-не-перезапускати-активне-чи-призупинене-завдання--функція-сценарію"></a>
#### 2. Не перезапускати активне чи призупинене завдання — функція сценарію

**Параметри та порядок виконання:**

- StartIfIdle спочатку перевіряє визначення, потім активність. false означає, що запит не надіслано. true означає лише надісланий запит CallSub, а не підтвердження запуску або завершення.
- Збережіть приклад як окремий файл, завантажте його в IDE/менеджер і запускайте Main, щоб інші процедури потрапили до каталогу. WeightWatch/ManaWatch — повністю визначені тут навчальні процедури: три виміри ваги/мани з інтервалом UO.Wait(1000), тобто 1000 мс, висновок лише при вході у світ. Це не постійний моніторинг; пауза може розтягнути час. Для прикладу із двома завданнями має бути дозволено одночасний запуск процедур.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
    var launched = StartIfIdle("WeightWatch");
    while (UO.FunRunning("WeightWatch") != 0)
        await WaitAsync(25);
    return launched;
    return null;
}

dynamic StartIfIdle(dynamic name)
{
    if (!(Truth(UO.SubExists(name))))
    {
        return false;
    }

    if (Truth(UO.FunRunning(name)))
    {
        return false;
    }

    UO.CallSub(name);
    return true;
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

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-callsub-3-два-незалежні-спостерігачі--клас-сценарію"></a>
#### 3. Два незалежні спостерігачі — клас сценарію

**Параметри та порядок виконання:**

- Перший CallSub запускає WeightWatch, другий - ManaWatch. Запуски незалежні та не обмінюються локальними змінними; порядок їхнього виведення не гарантований.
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
        UO.CallSub("WeightWatch");
        UO.CallSub("ManaWatch");
        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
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
<a name="entry-api-uo-callsub-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-callsub-uocallsubsubrutinename--uocallsubstring"></a>
#### `UO.CallSub(subrutineName)` — `UO.CallSub(String)`

**Параметри:** `subrutineName` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](Runtime-Helpers-C#helper-caa7d4eeab0ee40d).
- [`InjectionScript.Runtime.InjectionApiUO.CallSub`](Runtime-Helpers-B#helper-b956df90f4c1f5ef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(subrutineName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "CallSub":
                string called = Convert.ToString(arguments[0]) ?? "";
                if (Exists(called)) Start(called);
                else if (events is ICSharpScriptHost host && host.HasCSharpScript(called)) host.ExecuteCSharpScript("exec \"" + called + "\"");
                else throw new ArgumentException($"Register the C# routine or load a C# script entry named '{called}' before calling it.");
                return true;
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CallSub(string subrutineName) => bridge.Exec(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-canchangename"></a>

[Українська](UO-Commands-03#entry-api-uo-canchangename) · [Русский](RU-UO-Commands-03#entry-api-uo-canchangename) · [English](EN-UO-Commands-02#entry-api-uo-canchangename) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canchangename) · [Français](FR-UO-Commands-03#entry-api-uo-canchangename) · [Italiano](IT-UO-Commands-03#entry-api-uo-canchangename) · [Español](ES-UO-Commands-03#entry-api-uo-canchangename) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canchangename) · [日本語](JA-UO-Commands-03#entry-api-uo-canchangename) · [한국어](KO-UO-Commands-03#entry-api-uo-canchangename)

<a name="entry-api-uo-canchangename-uocanchangename"></a>
## UO.CanChangeName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-canchangename-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.CanChangeName(object? id);
```

Перевіряє відомий клієнту ознака можливості перейменувати mobile.

<a name="entry-api-uo-canchangename-параметри"></a>
### Параметри

- `id` — Обов'язковий serial/ID конкретного об'єкта: int, hex-рядок або аліас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse або ім'я AddObject. Це не graphic/type. Невстановлене ім'я дозволяється у 0; ніякий новий target команда не відкриває. Аргумент обов'язковий; для себе передайте self.

<a name="entry-api-uo-canchangename-повернене-значення"></a>
### Повернене значення

int 1 — завантажений mobile має ознаку IsRenamable. int 0 — ознака відсутня, об'єкт не є mobile, невідомий чи видалений. Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-canchangename-поведінка"></a>
### Поведінка

- Читається локальна модель клієнта; запитів серверу, очікування та переміщення немає.
- Результат відноситься до моменту читання. Після UO.Wait або іншої дії об'єкт та його прапори можуть змінитися.
- Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

<a name="entry-api-uo-canchangename-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-canchangename-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.CanChangeName("self");
UO.Print("CanChangeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-canchangename-1-перевірити-власний-стан--прямий-скрипт"></a>
#### 1. Перевірити власний стан – прямий скрипт

**Параметри та порядок виконання:**

- Аргумент self явно вибирає свого персонажа. state — лише 1/0.
- Це остання серверна роздільна здатність, наприклад для вихованця. Команда не перейменовує об'єкт і не гарантує, що наступний запит буде прийнято сервером.

```csharp
var state = UO.CanChangeName("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canchangename-2-перевірити-вибраного-mobile---функція-сценарію"></a>
#### 2. Перевірити вибраного mobile - функція сценарію

**Параметри та порядок виконання:**

- IsNpc виключає предмет та невідомий об'єкт. target зберігає один serial, а не живе посилання на змінний lasttarget.
- Результат відноситься до поля IsRenamable. Дані оновлюються лише після отримання відповідного стану клієнтом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.CanChangeName(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canchangename-3-порівняти-стан-до-та-після-паузи--клас-сценарію"></a>
#### 3. Порівняти стан до та після паузи – клас сценарію

**Параметри та порядок виконання:**

- UO.Wait(500) - пауза в мілісекундах. Після неї окремо перевіряється, що mobile ще існує.
- Порівнюються два знімки. Проміжні зміни можуть бути пропущені, і це не безперервна передплата серверних подій.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.CanChangeName(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.CanChangeName(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canchangename-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-canchangename-uocanchangenameid--uocanchangenameany"></a>
#### `UO.CanChangeName(id)` — `UO.CanChangeName(Any)`

**Параметри:** `id` (Any)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CanChangeName`](Runtime-Helpers-E#helper-ef0b888b7853bffc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelallmenuhooks"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [English](EN-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Français](FR-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [Español](ES-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelallmenuhooks) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelallmenuhooks) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelallmenuhooks)

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks"></a>
## UO.CancelAllMenuHooks

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-cancelallmenuhooks-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CancelAllMenuHooks();
```

Видаляє всі зареєстровані автоматичні hooks старих серверних меню клієнта.

<a name="entry-api-uo-cancelallmenuhooks-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-cancelallmenuhooks-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-cancelallmenuhooks-поведінка"></a>
### Поведінка

- Викликає ClearMenuHooks менеджера. Видаляються одноразові та постійні правила вибору, включаючи AutoMenu та WaitMenu. Вже відкриті меню команда не закриває; для цього служить CloseMenu.

<a name="entry-api-uo-cancelallmenuhooks-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-cancelallmenuhooks-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelAllMenuHooks");
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-1-зняти-всі-hooks---прямий-скрипт"></a>
#### 1. Зняти всі hooks - прямий скрипт

**Параметри та порядок виконання:**

- Видалення відноситься до всього набору menu hooks клієнта.

```csharp
UO.CancelAllMenuHooks();
```

<a name="entry-api-uo-cancelallmenuhooks-2-обмежити-дію-automenu---функція-сценарію"></a>
#### 2. Обмежити дію AutoMenu - функція сценарію

**Параметри та порядок виконання:**

- Hook відразу видаляється; майбутні меню, що збіглися, більше не вибираються автоматично.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoMenu("Choose material", "Iron");
    UO.CancelAllMenuHooks();
    return null;
}
```

<a name="entry-api-uo-cancelallmenuhooks-3-зупинити-автоматичний-вибір-та-закрити-меню--клас-сценарію"></a>
#### 3. Зупинити автоматичний вибір та закрити меню – клас сценарію

**Параметри та порядок виконання:**

- Перша команда видаляє hooks; друга окремо скасовує відкриті старі меню.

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
        UO.CancelAllMenuHooks();
        UO.CloseMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelallmenuhooks-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-cancelallmenuhooks-uocancelallmenuhooks--uocancelallmenuhooks"></a>
#### `UO.CancelAllMenuHooks()` — `UO.CancelAllMenuHooks()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-5d0fb477b04eb64e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelmove"></a>

<a name="entry-api-uo-cancelmove-uocancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="entry-api-uo-cancelmove-uo-cancelmove-c-сигнатури"></a>
<a name="entry-api-uo-cancelmove-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CancelMove();
```

Викликає `UO.MoveOff()` та встановлює застарілий прапорець `MoveEnabled` поточного виконання в `false`.

<a name="entry-api-uo-cancelmove-uo-cancelmove-параметри"></a>
<a name="entry-api-uo-cancelmove-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-cancelmove-uo-cancelmove-повернене-значення"></a>
<a name="entry-api-uo-cancelmove-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-cancelmove-uo-cancelmove-поведінка"></a>
<a name="entry-api-uo-cancelmove-поведінка"></a>
### Поведінка

- Викликає `UO.MoveOff()` та встановлює застарілий прапорець `MoveEnabled` поточного виконання в `false`. `UO.MoveOn()` знову встановлює прапорець у `true`. Щоб зупинити активний `Follow` або маршрут, викличте `UO.MoverStop()`.

<a name="entry-api-uo-cancelmove-uo-cancelmove-самостійні-c-скрипти"></a>
<a name="entry-api-uo-cancelmove-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-cancelmove-uo-cancelmove-простий-приклад"></a>
<a name="entry-api-uo-cancelmove-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-1-заборонити-рух---прямий-скрипт"></a>
<a name="entry-api-uo-cancelmove-1-установити-moveenabled-у-false--прямий-скрипт"></a>
#### 1. Установити MoveEnabled у false — прямий скрипт

**Параметри та порядок виконання:**

- `UO.CancelMove()` → `MoveEnabled=false`.

```csharp
UO.CancelMove();
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-2-знову-дозволити-рух--функція-сценарію"></a>
<a name="entry-api-uo-cancelmove-2-відновити-moveenabled--функція-сценарію"></a>
#### 2. Відновити MoveEnabled — функція сценарію

**Параметри та порядок виконання:**

- `UO.MoveOn()` знову встановлює прапорець у `true`.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="entry-api-uo-cancelmove-uo-cancelmove-3-захисна-зупинка-за-відсутності-зєднання--клас-сценарію"></a>
<a name="entry-api-uo-cancelmove-3-захисна-зупинка-за-відсутності-зєднання--клас-сценарію"></a>
#### 3. Захисна зупинка за відсутності з'єднання — клас сценарію

**Параметри та порядок виконання:**

- Щоб зупинити активний `Follow` або маршрут, викличте `UO.MoverStop()`.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelmove-uo-cancelmove-реалізація-команди"></a>
<a name="entry-api-uo-cancelmove-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-cancelmove-uo-cancelmove-uocancelmove--uocancelmove"></a>
<a name="entry-api-uo-cancelmove-uocancelmove--uocancelmove"></a>
#### `UO.CancelMove()` — `UO.CancelMove()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-0#helper-0b81f3e8d845601e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelmove": MoveOff(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-cancelmove-uo-dir"></a>


<a name="entry-api-uo-canceltrade"></a>

[Українська](UO-Commands-03#entry-api-uo-canceltrade) · [Русский](RU-UO-Commands-03#entry-api-uo-canceltrade) · [English](EN-UO-Commands-02#entry-api-uo-canceltrade) · [Deutsch](DE-UO-Commands-03#entry-api-uo-canceltrade) · [Français](FR-UO-Commands-03#entry-api-uo-canceltrade) · [Italiano](IT-UO-Commands-03#entry-api-uo-canceltrade) · [Español](ES-UO-Commands-03#entry-api-uo-canceltrade) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-canceltrade) · [日本語](JA-UO-Commands-03#entry-api-uo-canceltrade) · [한국어](KO-UO-Commands-03#entry-api-uo-canceltrade)

<a name="entry-api-uo-canceltrade-uocanceltrade"></a>
## UO.CancelTrade

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-canceltrade-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.CancelTrade(object? tradeNum);
```

Скасує обраний обмін і закриває вікно.

<a name="entry-api-uo-canceltrade-параметри"></a>
### Параметри

- `tradeNum` — ціле число: поточний номер вікна від 1 до TradeCount(). 0 та негативні значення неприпустимі. Це не serial.

<a name="entry-api-uo-canceltrade-повернене-значення"></a>
### Повернене значення

int: 1 (умова виконана) — вікно знайдено, закрито та запит скасування надіслано через закриття; 0 (умова не виконана) - вікна немає. Це не очікування серверної відповіді. Повторне скасування закритого вікна не надсилає другий пакет.

Результат команди — числовий прапор: 1 означає виконану умову, 0 — невиконану. Після var result = команда (...) перевіряйте if (result != 0) або if (result == 0). Збережіть результат одного виклику: повторний виклик може виконати дію знову або прочитати стан, що вже змінився.

<a name="entry-api-uo-canceltrade-поведінка"></a>
### Поведінка

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade нумерують вікна з 1; TradeContainer/TradeOpponent/TradeName і всі форми TradeCheck — з 0. Це очевидна сумісність даного клієнта: зовнішні довідники різних двигунів застосовують різні початку відліку.
- Читання виконується на ігровому потоці живими вікнами поточного світу. Закриті вікна не рахуються. Виклики читання не надсилають пакетів і не чекають на відповідь. Порядок UI може змінюватися під час відкриття, закриття та перенесення вікна нагору; номер не є незмінним ідентифікатором.
- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

<a name="entry-api-uo-canceltrade-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-canceltrade-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.CancelTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-canceltrade-1-пряме-читання-чи-дія--прямий-скрипт"></a>
#### 1. Пряме читання чи дія – прямий скрипт

**Параметри та порядок виконання:**

- Виклик зроблено один раз, результат збережено у value/result. 0 – перший індекс, 1 – перший номер (див. синтаксис цієї команди). HEX показує числовий serial; Convert.ToString — число чи рядок.

```csharp
var result = UO.CancelTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-2-інший-сценарій-та-параметри---функція-сценарію"></a>
#### 2. Інший сценарій та параметри - функція сценарію

**Параметри та порядок виконання:**

- ConfirmTrade та запис свого TradeCheck відправляють пакет тільки при зміні згоди. Чужу згоду ставить сервер. CancelTrade відправляє скасування один раз. 1/true — локальний стан/обробка, а не гарантія завершення обміну. Імена та обидві згоди не доводять, що склад предметів не змінився.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.CancelTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-canceltrade-3-повний-помічник-з-усіма-функціями-клас-сценарію"></a>
#### 3. Повний помічник з усіма функціями клас сценарію

**Параметри та порядок виконання:**

- Помічник наведений повністю і дійсно викликається з Main. Перевірки діапазону/ID знижують ризик помилки, але кілька викликів не атомарні: вікно може змінитися між ними. Для дії expectedPartner - збережений serial персонажа; це не є перевіркою ціни або вмісту обміну.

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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.CancelTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-canceltrade-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-canceltrade-uocanceltradetradenum--uocanceltradeany"></a>
#### `UO.CancelTrade(tradeNum)` — `UO.CancelTrade(Any)`

**Параметри:** `tradeNum` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-6#helper-6adf0f3d34b02c99).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cancelwaittarget"></a>

[Українська](UO-Commands-03#entry-api-uo-cancelwaittarget) · [Русский](RU-UO-Commands-03#entry-api-uo-cancelwaittarget) · [English](EN-UO-Commands-02#entry-api-uo-cancelwaittarget) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Français](FR-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Italiano](IT-UO-Commands-03#entry-api-uo-cancelwaittarget) · [Español](ES-UO-Commands-03#entry-api-uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cancelwaittarget) · [日本語](JA-UO-Commands-03#entry-api-uo-cancelwaittarget) · [한국어](KO-UO-Commands-03#entry-api-uo-cancelwaittarget)

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget"></a>
## UO.CancelWaitTarget

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-cancelwaittarget-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CancelWaitTarget();
```

Очищає підготовлені відповіді приціл.

<a name="entry-api-uo-cancelwaittarget-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-cancelwaittarget-повернене-значення"></a>
### Повернене значення

void — значення, що повертається, немає. Викликайте окремим рядком; не використовуйте як true/false, serial або type. Метадату object? у сумісних форм не змінює фактичний результат void.

<a name="entry-api-uo-cancelwaittarget-поведінка"></a>
### Поведінка

- Вже надіслані серверу відповіді не відгукуються.
- Відкритий курсор залишається активним; пізніше його можна обробити вручну.
- Черга загальна клієнта: її очищення належить до підготовленим відповідей всіх процедур.

<a name="entry-api-uo-cancelwaittarget-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-cancelwaittarget-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-1-зняти-підготовку--прямий-скрипт"></a>
#### 1. Зняти підготовку – прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Відкладена відповідь на self видаляється.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="entry-api-uo-cancelwaittarget-2-замінити-раніше-підготовлену-точку--функція-сценарію"></a>
#### 2. Замінити раніше підготовлену точку – функція сценарію

**Параметри та порядок виконання:**

- 1445/1690/0 — приклад нової точки світу.
- Старі відповіді забираються до постановки нової мети.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="entry-api-uo-cancelwaittarget-3-відмовитись-після-тайм-ауту--клас-сценарію"></a>
#### 3. Відмовитись після тайм-ауту — клас сценарію

**Параметри та порядок виконання:**

- UO.Wait=1000 мс - обмеження цього прикладу.
- Перевіряється черга, що залишилася, а не успішність навички. За відсутності серверного прицілу, наступна стороння команда не отримає стару відповідь.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cancelwaittarget-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-cancelwaittarget-uocancelwaittarget--uocancelwaittarget"></a>
#### `UO.CancelWaitTarget()` — `UO.CancelWaitTarget()`

**Параметри:** Немає параметрів.

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-8#helper-8a41c22f02754ec9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`](Runtime-Helpers-D#helper-d2b93e82972cdefd): `bridge.CancelWaitTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-cast"></a>

[Українська](UO-Commands-03#entry-api-uo-cast) · [Русский](RU-UO-Commands-03#entry-api-uo-cast) · [English](EN-UO-Commands-03#entry-api-uo-cast) · [Deutsch](DE-UO-Commands-03#entry-api-uo-cast) · [Français](FR-UO-Commands-03#entry-api-uo-cast) · [Italiano](IT-UO-Commands-03#entry-api-uo-cast) · [Español](ES-UO-Commands-03#entry-api-uo-cast) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-cast) · [日本語](JA-UO-Commands-03#entry-api-uo-cast) · [한국어](KO-UO-Commands-03#entry-api-uo-cast)

<a name="entry-api-uo-cast-uocast"></a>
## UO.Cast

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-cast-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.Cast(object? spellName);
```

Запитує застосування заклинання за назвою. Рівно один параметр: spellName, наприклад UO.Cast("Heal"). Мета вибирається окремо: мишкою прицілом, що з'явився, або через WaitTargetObject перед Cast. Прийняття запиту не підтверджує успішного ефекту.

<a name="entry-api-uo-cast-параметри"></a>
### Параметри

- `spellName` - Обов'язковий рядок - англійська назва заклинання в лапках: "Heal", "Cure", "Greater Heal". Імена не перекладаються разом із інтерфейсом. Словник також розпізнає вбудовані аліаси та слова заклинань. Числовий ID, включаючи рядок "29", target, відстань, notoriety, maxZ та очікування не є параметрами Cast. [Всі імена та школи](Spell-Catalog).

<a name="entry-api-uo-cast-повернене-значення"></a>
### Повернене значення

int: 1/true — клієнт прийняв запит; 0/false - назва не розпізнана або запит локально відхилений. Можна писати if UO.Cast("Heal") { ... } або порівнювати з 1/true. Це не ID заклинання та не підтвердження лікування/урону. Відсутній чи зайвий аргумент викликає помилку. Приціл та завершення заклинання команда не чекає.

<a name="entry-api-uo-cast-поведінка"></a>
### Поведінка

- Єдина форма: UO.Cast(spellName). Другого та наступних аргументів немає. Пошук мети, підготовка відповіді, очікування та очищення виконуються окремими командами.
- Для ручного вибору очистіть колишню чергу CancelWaitTarget, викличте Cast і клацніть потрібний об'єкт прицілом. Сам Cast черга не очищає: сценарій міг підготувати її наперед.
- Для автоматичної мети спочатку викличте WaitTargetObject(serial/аліас), потім Cast(name). Такий порядок дозволяє відповісти на швидкий сервер сервера. Для заклинань без прицілу відповіді не готуйте.
- Сервер визначає доступність заклинання, ресурси, допустиму мету, дальність та ефект. Позитивний результат підтверджує лише локальне прийняття запиту.
- Підготовлена ​​черга може залишитися у разі відмови сервера без прицілу. Видаліть її CancelWaitTarget після обмеженого очікування або локальної відмови. Не запускайте паралельно інші сценарії з target.
- Прийнятий запит оновлює TicksSpell. Cast не чекає на анімацію, лікування або зміну HP. Каталожний ID пояснює внутрішній протокол, але не замінює назву аргументу.

<a name="entry-api-uo-cast-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-cast-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.Cast("Cure");
UO.Print("Cast: " + Convert.ToString(result));
```

<a name="entry-api-uo-cast-1-cure-вибрати-мету-мишкою--прямий-скрипт"></a>
#### 1. Cure: вибрати мету мишкою — прямий скрипт

**Параметри та порядок виконання:**

- Cure – єдиний аргумент Cast. Після запуску оберіть персонажа ігровим прицілом. Серверну відмову та результат перевіряйте у грі.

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

<a name="entry-api-uo-cast-2-heal-окрема-мета-на-себе--функція-сценарію"></a>
#### 2. Heal: окрема мета на себе – функція сценарію

**Параметри та порядок виконання:**

- self - аргумент WaitTargetObject; Heal – єдиний аргумент Cast. 3000 — три секунди для прицілу у цьому прикладі, не гарантія завершення лікування. Finally видаляє відповідь, що залишилася, і при відмові.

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

<a name="entry-api-uo-cast-3-повна-функція-для-обраного-союзника--клас-сценарію"></a>
#### 3. Повна функція для обраного союзника – клас сценарію

**Параметри та порядок виконання:**

- spellName, target, cleanupDelayMs — параметри вашої функції CastAtObject, не навантаження UO.Cast. Всередині Cast приймає лише spellName. ASC переводить рядковий ID до числа; 4000 - затримка очищення черги. true означає прийняття запиту, що не успіх лікування.

<a name="entry-api-uo-cast-spells--заклинання"></a>
### Spells / Заклинання

[Spells / Заклинання](Spell-Catalog)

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-cast-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-cast-uocastspellname--uocaststring"></a>
#### `UO.Cast(spellName)` — `UO.Cast(String)`

**Параметри:** `spellName` (String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.Cast`](Runtime-Helpers-F#helper-fc74e9e407031700).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").")`.
- [`InjectionScript.Runtime.InjectionApiUO.CastCore`](Runtime-Helpers-0#helper-03658929093ca8af): `CastCore(spellName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Cast(string spellName)

        {

            if (NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _))

            {

                SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").");

                return 0;

            }

            return CastCore(spellName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-castability"></a>

[Українська](UO-Commands-03#entry-api-uo-castability) · [Русский](RU-UO-Commands-03#entry-api-uo-castability) · [English](EN-UO-Commands-03#entry-api-uo-castability) · [Deutsch](DE-UO-Commands-03#entry-api-uo-castability) · [Français](FR-UO-Commands-03#entry-api-uo-castability) · [Italiano](IT-UO-Commands-03#entry-api-uo-castability) · [Español](ES-UO-Commands-03#entry-api-uo-castability) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-castability) · [日本語](JA-UO-Commands-03#entry-api-uo-castability) · [한국어](KO-UO-Commands-03#entry-api-uo-castability)

<a name="entry-api-uo-castability-uocastability"></a>
## UO.CastAbility

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-castability-c-сигнатури"></a>
### C#-сигнатури

```csharp
int UO.CastAbility(object? abilityId);
```

Перемикає вибрану здатність поточної зброї через UseAbility: повторний виклик вже вибраної здатності знімає вибір.

<a name="entry-api-uo-castability-параметри"></a>
### Параметри

- `abilityId` — Назва здібності або числовий рядок, що дозволяється ResolveClassicUOAbilityId; невідоме значення дає 0.

<a name="entry-api-uo-castability-повернене-значення"></a>
### Повернене значення

int 1 - клієнт викликав поточну primary/secondary здатність; 0 — немає персонажа, невідомий ID або здатність не відповідає поточній зброї.

<a name="entry-api-uo-castability-поведінка"></a>
### Поведінка

- 1 описує прийняття клієнтського запиту, а чи не успішний удар чи списання ресурсів сервером. ID, який не є поточною primary/secondary здатністю, повертає 0 навіть якщо є в каталозі.
- GameActions.UsePrimaryAbility/UseSecondaryAbility перевіряють біт 0x80. При вимкненому биті знімають інший вибір та відправляють обрану здатність; при вже увімкненому відправляють ID 0 для відключення. Потім перемикають біт. Повернення 1 підтверджує виклик цієї клієнтської гілки, включаючи вимкнення.

<a name="entry-api-uo-castability-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-castability-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.CastAbility(UO.GetAbilityID("Armor Ignore"));
UO.Print("CastAbility: " + Convert.ToString(result));
```

<a name="entry-api-uo-castability-1-дозволити-імя-здібності---прямий-скрипт"></a>
#### 1. Дозволити ім'я здібності - прямий скрипт

**Параметри та порядок виконання:**

- Наявність у каталозі окремо від відповідності зброї.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-castability-2-виклик-на-імя--функція-сценарію"></a>
#### 2. Виклик на ім'я — функція сценарію

**Параметри та порядок виконання:**

- Ім'я дозволяється в ID та перевіряється проти поточної зброї.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-castability-3-невірний-id---клас-сценарію"></a>
#### 3. Невірний ID - клас сценарію

**Параметри та порядок виконання:**

- Нуль знаходиться поза каталогом і повертає 0 без активації.

<a name="entry-api-uo-castability-spells--заклинання"></a>
### Spells / Заклинання

[Spells / Заклинання](Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-castability-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-castability-uocastabilityabilityid--uocastabilityinteger"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(Integer)`

**Параметри:** `abilityId` (Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="entry-api-uo-castability-uocastabilityabilityid--uocastabilitystring"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(String)`

**Параметри:** `abilityId` (Integer/String)

**Результат:** `int` / `Integer`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-casttoobject"></a>

[Українська](UO-Commands-03#entry-api-uo-casttoobject) · [Русский](RU-UO-Commands-03#entry-api-uo-casttoobject) · [English](EN-UO-Commands-03#entry-api-uo-casttoobject) · [Deutsch](DE-UO-Commands-03#entry-api-uo-casttoobject) · [Français](FR-UO-Commands-03#entry-api-uo-casttoobject) · [Italiano](IT-UO-Commands-03#entry-api-uo-casttoobject) · [Español](ES-UO-Commands-03#entry-api-uo-casttoobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-casttoobject) · [日本語](JA-UO-Commands-03#entry-api-uo-casttoobject) · [한국어](KO-UO-Commands-03#entry-api-uo-casttoobject)

<a name="entry-api-uo-casttoobject-uocasttoobject"></a>
## UO.CastToObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-casttoobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.CastToObject(object? spellName, object? objID);
```

Ставить очікувану об'єктну мету і відправляє заклинання на ім'я або числове ID.

<a name="entry-api-uo-casttoobject-параметри"></a>
### Параметри

- `spellName` - string з ім'ям заклинання, у тому числі underscore замість пробілу, або числовий ID для bridge.Cast.
- `objID` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

<a name="entry-api-uo-casttoobject-повернене-значення"></a>
### Повернене значення

int/логічний результат 1 - клієнт прийняв запит Cast; 0 — запит відхилено. Успіх заклинання сервером не підтверджується.

<a name="entry-api-uo-casttoobject-поведінка"></a>
### Поведінка

- Рядкова форма йде через CastAtTarget; числова форма ставить WaitTargetObject, потім bridge.Cast. При відмові Cast скасовується очікувана мета. При прийнятті оновлюється ticksSpell.
- Bridge відхиляє непозитивний spellId, відсутність з'єднання та мертвого персонажа. Таймер відзначає відправлення, а чи не закінчення кастування; Результат впливу об'єкт залежить від сервера.

<a name="entry-api-uo-casttoobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-casttoobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.CastToObject("Heal", "self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-casttoobject-1-лікувати-себе--прямий-скрипт"></a>
#### 1. Лікувати себе – прямий скрипт

**Параметри та порядок виконання:**

- Heal ставить self метою наступного серверного курсору.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

<a name="entry-api-uo-casttoobject-2-числовий-id---функція-сценарію"></a>
#### 2. Числовий ID - функція сценарію

**Параметри та порядок виконання:**

- Числова форма передає ID 4 клієнту; 1 означає надсилання запиту.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="entry-api-uo-casttoobject-3-перевірити-вибраний-обєкт--клас-сценарію"></a>
#### 3. Перевірити вибраний об'єкт — клас сценарію

**Параметри та порядок виконання:**

- Локальна перевірка існування допомагає не використовувати відсутній lasttarget.

<a name="entry-api-uo-casttoobject-spells--заклинання"></a>
### Spells / Заклинання

[Spells / Заклинання](Spell-Catalog)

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-casttoobject-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-casttoobject-uocasttoobjectspellname-objid--uocasttoobjectanyany"></a>
#### `UO.CastToObject(spellName, objID)` — `UO.CastToObject(Any,Any)`

**Параметри:** `spellName` (Any), `objID` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-dead15661a0b61b8).
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "casttoobject":

                    if (arguments[0].Kind == InjectionValueKind.String)

                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;



                    WaitTargetObject(Arg(1));

                    int castAccepted = bridge.Cast(Arg(0));

                    if (castAccepted != 0)

                    {

                        ticksSpell = Timer();

                        return InjectionValue.True;

                    }



                    bridge.CancelTarget();

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changejournallength"></a>

[Українська](UO-Commands-03#entry-api-uo-changejournallength) · [Русский](RU-UO-Commands-03#entry-api-uo-changejournallength) · [English](EN-UO-Commands-03#entry-api-uo-changejournallength) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changejournallength) · [Français](FR-UO-Commands-03#entry-api-uo-changejournallength) · [Italiano](IT-UO-Commands-03#entry-api-uo-changejournallength) · [Español](ES-UO-Commands-03#entry-api-uo-changejournallength) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changejournallength) · [日本語](JA-UO-Commands-03#entry-api-uo-changejournallength) · [한국어](KO-UO-Commands-03#entry-api-uo-changejournallength)

<a name="entry-api-uo-changejournallength-uochangejournallength"></a>
## UO.ChangeJournalLength

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-changejournallength-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.ChangeJournalLength(object? newLength);
```

Змінює межу історії журналів клієнта, що зберігається.

<a name="entry-api-uo-changejournallength-параметри"></a>
### Параметри

- `newLength` — Число записів, що перетворюється на int. Runtime обмежує знизу до 1; JournalManager обмежує зверху Constants.MAX_JOURNAL_HISTORY_COUNT.

<a name="entry-api-uo-changejournallength-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає.

<a name="entry-api-uo-changejournallength-поведінка"></a>
### Поведінка

- Зберігає state.JournalLength, потім викликає SetJournalLength. JournalManager зменшує існуючу історію, видаляючи найстаріші записи до нового ліміту. Відфільтровані записи та відображення журналу – окремі механізми.

<a name="entry-api-uo-changejournallength-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-changejournallength-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.ChangeJournalLength");
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-1-історія-на-100-записів---прямий-скрипт"></a>
#### 1. Історія на 100 записів - прямий скрипт

**Параметри та порядок виконання:**

- Нова межа обмежує кількість записів, що зберігаються.

```csharp
UO.ChangeJournalLength(100);
```

<a name="entry-api-uo-changejournallength-2-мінімальна-історія--функція-сценарію"></a>
#### 2. Мінімальна історія – функція сценарію

**Параметри та порядок виконання:**

- При зменшенні ліміту старі записи видаляються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

<a name="entry-api-uo-changejournallength-3-нульове-введення---клас-сценарію"></a>
#### 3. Нульове введення - клас сценарію

**Параметри та порядок виконання:**

- Нуль нормалізується в 1, а не очищає журнал.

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changejournallength-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-changejournallength-uochangejournallengthnewlength--uochangejournallengthany"></a>
#### `UO.ChangeJournalLength(newLength)` — `UO.ChangeJournalLength(Any)`

**Параметри:** `newLength` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](Runtime-Helpers-F#helper-fe4fd1249a6c11f9).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-changeprofile"></a>

[Українська](UO-Commands-03#entry-api-uo-changeprofile) · [Русский](RU-UO-Commands-03#entry-api-uo-changeprofile) · [English](EN-UO-Commands-03#entry-api-uo-changeprofile) · [Deutsch](DE-UO-Commands-03#entry-api-uo-changeprofile) · [Français](FR-UO-Commands-03#entry-api-uo-changeprofile) · [Italiano](IT-UO-Commands-03#entry-api-uo-changeprofile) · [Español](ES-UO-Commands-03#entry-api-uo-changeprofile) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-changeprofile) · [日本語](JA-UO-Commands-03#entry-api-uo-changeprofile) · [한국어](KO-UO-Commands-03#entry-api-uo-changeprofile)

<a name="entry-api-uo-changeprofile-uochangeprofile"></a>
## UO.ChangeProfile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-changeprofile-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ChangeProfile(object? name);
```

Змінює вибраний профіль наступного підключення самостійного клієнта, коли сесія вимкнена.

<a name="entry-api-uo-changeprofile-параметри"></a>
### Параметри

- `name` — Ім'я збереженого профілю/персонажу, що дозволяється TryResolveProfileCharacter для вибраного shard. Порожнє/невідоме ім'я дає -4.

<a name="entry-api-uo-changeprofile-повернене-значення"></a>
### Повернене значення

int: 0 - вибір підготовлений; -2 - менеджерська сесія або підключення / ігровий світ активні; -3 - виконується більше одного скрипта; -4 - ім'я профілю/shard не дозволяється.

<a name="entry-api-uo-changeprofile-поведінка"></a>
### Поведінка

- ChangeProfile передає порожні shard/character; ExtChangeProfile допускає явний shard та character. У менеджерській сесії потрібно вибрати іншу сесію в ClassicUO Manager — сесія, що працює, зберігає свій профіль.
- При успіху зберігає та вивантажує поточний профіль, змінює LastServerName, зберігає налаштування та призначає наступний character. Саме підключення не починається; для нього окремо викликається Connect.

<a name="entry-api-uo-changeprofile-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-changeprofile-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-changeprofile-1-перевірити-код-відмови---прямий-скрипт"></a>
#### 1. Перевірити код відмови - прямий скрипт

**Параметри та порядок виконання:**

- Використовуйте збережене ім'я профілю; негативний код визначає відмову.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-changeprofile-2-порожнє-імя--функція-сценарію"></a>
#### 2. Порожнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відключений standalone клієнт без іншого порушення повертає -4 для порожнього імені.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-changeprofile-3-підключення-після-успішного-вибору--клас-сценарію"></a>
#### 3. Підключення після успішного вибору – клас сценарію

**Параметри та порядок виконання:**

- Connect викликається лише після коду 0; відповідь сервера ще не підтверджена.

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-changeprofile-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**Параметри:** `name` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-4#helper-48e2e9ffdaced83c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charname"></a>

[Українська](UO-Commands-03#entry-api-uo-charname) · [Русский](RU-UO-Commands-03#entry-api-uo-charname) · [English](EN-UO-Commands-03#entry-api-uo-charname) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charname) · [Français](FR-UO-Commands-03#entry-api-uo-charname) · [Italiano](IT-UO-Commands-03#entry-api-uo-charname) · [Español](ES-UO-Commands-03#entry-api-uo-charname) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charname) · [日本語](JA-UO-Commands-03#entry-api-uo-charname) · [한국어](KO-UO-Commands-03#entry-api-uo-charname)

<a name="entry-api-uo-charname-uocharname"></a>
## UO.CharName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-charname-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.CharName();
```

Читає ім'я персонажа.

<a name="entry-api-uo-charname-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-charname-повернене-значення"></a>
### Повернене значення

string – відоме клієнту ім'я. Порожній рядок означає порожнє/невідоме значення або відсутність об'єкта. Це не serial та не шлях профілю. Ігрове ім'я/титул не перекладається мовою IDE.

<a name="entry-api-uo-charname-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-charname-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-charname-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.CharName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-charname-1-показати-текст-після-входу--прямий-скрипт"></a>
#### 1. Показати текст після входу – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає: читається self.
- Порожній рядок опрацьовується явно; це не текст "0".

```csharp
var text = UO.CharName();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charname-2-додати-текст-до-повідомлення-журналу--функція-сценарію"></a>
#### 2. Додати текст до повідомлення журналу — функція сценарію

**Параметри та порядок виконання:**

- Читається свій персонаж, значення зберігається рядком.
- Оператор + з'єднує рядки; Convert.ToString для цього результату не потрібний.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharName();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-charname-3-порівняти-два-знімки--клас-сценарію"></a>
#### 3. Порівняти два знімки – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики відносяться до self; UO.Wait задає паузу 1000 мс.
- Різниця може означати оновлення даних або вихід зі світу. Приклад не змінює ім'я чи титул.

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
        var previous = UO.CharName();
        await Delay(1000);
        var current = UO.CharName();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charname-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-charname-uocharname--uocharname"></a>
#### `UO.CharName()` — `UO.CharName()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-B#helper-b325dfd5b1521cd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charprint"></a>

[Українська](UO-Commands-03#entry-api-uo-charprint) · [Русский](RU-UO-Commands-03#entry-api-uo-charprint) · [English](EN-UO-Commands-03#entry-api-uo-charprint) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charprint) · [Français](FR-UO-Commands-03#entry-api-uo-charprint) · [Italiano](IT-UO-Commands-03#entry-api-uo-charprint) · [Español](ES-UO-Commands-03#entry-api-uo-charprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charprint) · [日本語](JA-UO-Commands-03#entry-api-uo-charprint) · [한국어](KO-UO-Commands-03#entry-api-uo-charprint)

<a name="entry-api-uo-charprint-uocharprint"></a>
## UO.CharPrint

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-charprint-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

Створює видимий лише вам напис над завантаженим об’єктом: наприклад, позначку вибраної цілі або попередження над власним персонажем. Це не мовлення персонажа й не повідомлення внизу ігрового вікна.

<a name="entry-api-uo-charprint-параметри"></a>
### Параметри

- `id` — Serial об'єкта, а не graphic/type або координата. UO.CharPrint у формі з трьома аргументами розуміє також self, lasttarget та збережені імена об'єктів. Для SenderID у UO.ClientPrintEx використовуйте число, наприклад UO.Hex2Int(UO.GetSerial("self")); рядкові псевдоніми там не дозволяються як об'єкти.
- `color` - UO hue, а не RGB. Беруться молодші 16 біт числа; 0x0044 - приклад. -1 перетворюється на 0xFFFF, а не означає «будь-який колір». Колір ConColor тут не використовується.

<a name="entry-api-uo-charprint-повернене-значення"></a>
### Повернене значення

Виклик методу з типом, що повертається `void` пишеться як самостійний оператор C#; привласнювати чи перевіряти результат не можна. Завершення оператора не є підтвердженням сервера.

<a name="entry-api-uo-charprint-поведінка"></a>
### Поведінка

- Об'єкт повинен існувати у завантаженому світі та не бути віддаленим; пустий текст або відсутня мета не малюються. Команда не завантажує об'єкт із сервера. Сервер та інші гравці цей напис не отримують. Без ігрового вікна напис неможливо побачити у світі; це не заміна системного журналу менеджера.
- UO.CharPrint(color, msg) вибирає свого персонажа. UO.CharPrint(id, color, msg) вибирає вказаний об'єкт. Обидві форми використовують шрифт 3. UO.ClientPrintEx вимагає всіх чотирьох аргументів у порядку SenderID, Color, Font, Text.
- Номер шрифту UO, не розмір у пунктах та не ім'я Windows-шрифту. Число обмежується діапазоном 0..255; Наявність конкретного шрифту залежить від файлів гри. У прикладі 3 - звичайний номер шрифту.
- GetSerial повертає hex-рядок. Hex2Int перетворює її на int перед порівнянням з числом 0; рядок "0x00000000" не можна перевіряти як число "0".
- [UO.Print](UO-Commands-25#entry-api-uo-print) · [UO.CharPrint](UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-charprint-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-charprint-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-1-uocharprint---1---прямий-скрипт"></a>
#### 1. UO.CharPrint - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Перша форма CharPrint вміщує Ready над своїм персонажем. ClientPrintEx отримує його serial через UO.Hex2Int(UO.GetSerial("self")) і явно передає шрифт 3. Напис не містить жодного ігрового режиму.
- GetSerial повертає hex-рядок. Hex2Int перетворює її на int перед порівнянням з числом 0; рядок "0x00000000" не можна перевіряти як число "0".

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="entry-api-uo-charprint-2-uocharprint--2--функція-сценарію"></a>
#### 2. UO.CharPrint — 2 — функція сценарію

**Параметри та порядок виконання:**

- target - serial останньої мети. Нуль означає, що в цьому прикладі відзначати нема кого. Selected target — лише локальний підпис: ціль не атакується і активний серверний таргет не заповнюється.
- GetSerial повертає hex-рядок. Hex2Int перетворює її на int перед порівнянням з числом 0; рядок "0x00000000" не можна перевіряти як число "0".

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charprint-3-uocharprint---3---клас-сценарію"></a>
#### 3. UO.CharPrint - 3 - клас сценарію

**Параметри та порядок виконання:**

- ShowWeightWarning повністю оголошено нижче. Вона порівнює вагу з позитивною відомою межею і пише над своїм персонажем тільки при перевантаженні; нічого не викидає. Convert.ToString перетворює вагу на текст.
- GetSerial повертає hex-рядок. Hex2Int перетворює її на int перед порівнянням з числом 0; рядок "0x00000000" не можна перевіряти як число "0".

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charprint-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**Параметри:** `color` (Integer/String), `msg` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="entry-api-uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**Параметри:** `color` (Integer/String), `msg` (String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**Параметри:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="entry-api-uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**Параметри:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-chartitle"></a>

[Українська](UO-Commands-03#entry-api-uo-chartitle) · [Русский](RU-UO-Commands-03#entry-api-uo-chartitle) · [English](EN-UO-Commands-03#entry-api-uo-chartitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-chartitle) · [Français](FR-UO-Commands-03#entry-api-uo-chartitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-chartitle) · [Español](ES-UO-Commands-03#entry-api-uo-chartitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-chartitle) · [日本語](JA-UO-Commands-03#entry-api-uo-chartitle) · [한국어](KO-UO-Commands-03#entry-api-uo-chartitle)

<a name="entry-api-uo-chartitle-uochartitle"></a>
## UO.CharTitle

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-chartitle-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.CharTitle();
```

Читає титул персонажа.

<a name="entry-api-uo-chartitle-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-chartitle-повернене-значення"></a>
### Повернене значення

string - відомий клієнту титул. Порожній рядок означає порожнє/невідоме значення або відсутність об'єкта. Це не serial та не шлях профілю. Ігрове ім'я/титул не перекладається мовою IDE.

<a name="entry-api-uo-chartitle-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-chartitle-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-chartitle-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.CharTitle();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-chartitle-1-показати-текст-після-входу--прямий-скрипт"></a>
#### 1. Показати текст після входу – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає: читається self.
- Порожній рядок опрацьовується явно; це не текст "0".

```csharp
var text = UO.CharTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-chartitle-2-додати-текст-до-повідомлення-журналу--функція-сценарію"></a>
#### 2. Додати текст до повідомлення журналу — функція сценарію

**Параметри та порядок виконання:**

- Читається свій персонаж, значення зберігається рядком.
- Оператор + з'єднує рядки; Convert.ToString для цього результату не потрібний.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-chartitle-3-порівняти-два-знімки--клас-сценарію"></a>
#### 3. Порівняти два знімки – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики відносяться до self; UO.Wait задає паузу 1000 мс.
- Різниця може означати оновлення даних або вихід зі світу. Приклад не змінює ім'я чи титул.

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
        var previous = UO.CharTitle();
        await Delay(1000);
        var current = UO.CharTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-chartitle-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-chartitle-uochartitle--uochartitle"></a>
#### `UO.CharTitle()` — `UO.CharTitle()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-abdb35ebecf059ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-charactertitle"></a>

[Українська](UO-Commands-03#entry-api-uo-charactertitle) · [Русский](RU-UO-Commands-04#entry-api-uo-charactertitle) · [English](EN-UO-Commands-03#entry-api-uo-charactertitle) · [Deutsch](DE-UO-Commands-03#entry-api-uo-charactertitle) · [Français](FR-UO-Commands-03#entry-api-uo-charactertitle) · [Italiano](IT-UO-Commands-03#entry-api-uo-charactertitle) · [Español](ES-UO-Commands-03#entry-api-uo-charactertitle) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-charactertitle) · [日本語](JA-UO-Commands-03#entry-api-uo-charactertitle) · [한국어](KO-UO-Commands-03#entry-api-uo-charactertitle)

<a name="entry-api-uo-charactertitle-uocharactertitle"></a>
## UO.CharacterTitle

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

<a name="entry-api-uo-charactertitle-c-сигнатури"></a>
### C#-сигнатури

```csharp
string UO.CharacterTitle();
```

Читає титул персонажа.

<a name="entry-api-uo-charactertitle-параметри"></a>
### Параметри

Параметрів немає.

<a name="entry-api-uo-charactertitle-повернене-значення"></a>
### Повернене значення

string - відомий клієнту титул. Порожній рядок означає порожнє/невідоме значення або відсутність об'єкта. Це не serial та не шлях профілю. Ігрове ім'я/титул не перекладається мовою IDE.

<a name="entry-api-uo-charactertitle-поведінка"></a>
### Поведінка

- Читаються вже отримані локальні дані. Запит не відкриває статус і не змушує сервер надіслати оновлення. Після смерті, переходу на карту або видалення об'єкта значення можуть змінитися між двома викликами.
- C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-charactertitle-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="entry-api-uo-charactertitle-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
var result = UO.CharacterTitle();
UO.Print("CharacterTitle: " + Convert.ToString(result));
```

<a name="entry-api-uo-charactertitle-1-показати-текст-після-входу--прямий-скрипт"></a>
#### 1. Показати текст після входу – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає: читається self.
- Порожній рядок опрацьовується явно; це не текст "0".

```csharp
var text = UO.CharacterTitle();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-charactertitle-2-додати-текст-до-повідомлення-журналу--функція-сценарію"></a>
#### 2. Додати текст до повідомлення журналу — функція сценарію

**Параметри та порядок виконання:**

- Читається свій персонаж, значення зберігається рядком.
- Оператор + з'єднує рядки; Convert.ToString для цього результату не потрібний.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.CharacterTitle();
    UO.Print("Player титул: " + text);
    return null;
}
```

<a name="entry-api-uo-charactertitle-3-порівняти-два-знімки--клас-сценарію"></a>
#### 3. Порівняти два знімки – клас сценарію

**Параметри та порядок виконання:**

- Обидва виклики відносяться до self; UO.Wait задає паузу 1000 мс.
- Різниця може означати оновлення даних або вихід зі світу. Приклад не змінює ім'я чи титул.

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
        var previous = UO.CharacterTitle();
        await Delay(1000);
        var current = UO.CharacterTitle();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-charactertitle-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="entry-api-uo-charactertitle-uocharactertitle--uocharactertitle"></a>
#### `UO.CharacterTitle()` — `UO.CharacterTitle()`

**Параметри:** Немає параметрів.

**Результат:** `string` / `String`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`](Runtime-Helpers-2#helper-25f1a82d3cec42ab).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

**Створення API:** Ці функції створюють реєстрацію API; вони не виконуються заново під час кожного виклику команди.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


