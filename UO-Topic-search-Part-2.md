[Українська](UO-Topic-search-Part-2) · [Русский](RU-UO-Topic-search-Part-2) · [English](EN-UO-Topic-search-Part-2) · [Deutsch](DE-UO-Topic-search-Part-2) · [Français](FR-UO-Topic-search-Part-2) · [Italiano](IT-UO-Topic-search-Part-2) · [Español](ES-UO-Topic-search-Part-2) · [繁體中文](ZH-TW-UO-Topic-search-Part-2) · [日本語](JA-UO-Topic-search-Part-2) · [한국어](KO-UO-Topic-search-Part-2)

# Пошук об’єктів — 2

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

## Частини довідника

[1](UO-Topic-search) · [2](UO-Topic-search-Part-2)

## Повний опис команд

---

<a name="uo-ignore"></a>
## UO.Ignore

[Українська](UO-Topic-search-Part-2#uo-ignore) · [Русский](RU-UO-Topic-search-Part-2#uo-ignore) · [English](EN-UO-Topic-search-Part-2#uo-ignore) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignore) · [Français](FR-UO-Topic-search-Part-2#uo-ignore) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignore) · [Español](ES-UO-Topic-search-Part-2#uo-ignore) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignore) · [日本語](JA-UO-Topic-search-Part-2#uo-ignore) · [한국어](KO-UO-Topic-search-Part-2#uo-ignore)

<a name="uo-ignore-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.Ignore(object? arg0);
void UO.Ignore(object? arg0, object? arg1);
```

Додає або видаляє serial у звичайному списку ігнорування пошуку.

<a name="uo-ignore-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `stateValue` — Необов'язковий режим. Число 0 вимикає, ненульове включає. Рядки "off", "false" (без урахування регістру) і рівно "0" вимикають; будь-який інший рядок включає. Без аргументу режиму додати.

<a name="uo-ignore-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-ignore-поведінка"></a>
### Поведінка

- Ignore(id) викликає bridge.Ignore(serial), що додає serial у State.IgnoredSerials. Ignore(id,stateValue) вибирає Ignore чи Unignore. Не можна вважати будь-який непустий рядок істинним: перелічені вимикаючі слова обробляються окремо.
- Це фільтр пошуку, не приховування та не видалення об'єкта. Іменовані фільтри типів AddIgnoreList зберігаються окремо.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-ignore-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ignore-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.Ignore");
UO.Ignore("lasttarget");
```

<a name="uo-ignore-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Додає або видаляє serial у звичайному списку ігнорування пошуку.

```csharp
UO.Ignore("lasttarget");
```

<a name="uo-ignore-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Ignore(id) викликає bridge.Ignore(serial), що додає serial у State.IgnoredSerials. Ignore(id,stateValue) вибирає Ignore чи Unignore. Не можна вважати будь-який непустий рядок істинним: перелічені вимикаючі слова обробляються окремо.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Ignore("lasttarget", "off");
    return null;
}
```

<a name="uo-ignore-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Це фільтр пошуку, не приховування та не видалення об'єкта. Іменовані фільтри типів AddIgnoreList зберігаються окремо.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Ignore(id, 1);
            UO.Print(UO.GetIgnoreList());
            UO.Ignore(id, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ignoreoff"></a>
## UO.IgnoreOff

[Українська](UO-Topic-search-Part-2#uo-ignoreoff) · [Русский](RU-UO-Topic-search-Part-2#uo-ignoreoff) · [English](EN-UO-Topic-search-Part-2#uo-ignoreoff) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignoreoff) · [Français](FR-UO-Topic-search-Part-2#uo-ignoreoff) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignoreoff) · [Español](ES-UO-Topic-search-Part-2#uo-ignoreoff) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignoreoff) · [日本語](JA-UO-Topic-search-Part-2#uo-ignoreoff) · [한국어](KO-UO-Topic-search-Part-2#uo-ignoreoff)

<a name="uo-ignoreoff-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.IgnoreOff(object? arg0);
```

Забирає один serial зі звичайного списку ігнорування.

<a name="uo-ignoreoff-параметри"></a>
### Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

<a name="uo-ignoreoff-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-ignoreoff-поведінка"></a>
### Поведінка

- Bridge.Unignore видаляє ID з State.IgnoredSerials. Інші serial та іменовані фільтри AddIgnoreList не очищаються; предмети не видаляються зі світу.
- локальна зміна фільтра пошуку; пакети не надсилаються.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-ignoreoff-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ignoreoff-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.IgnoreOff");
UO.IgnoreOff(UO.GetSerial("lasttarget"));
```

<a name="uo-ignoreoff-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Забирає один serial зі звичайного списку ігнорування.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.IgnoreOff(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.Unignore видаляє ID з State.IgnoredSerials. Інші serial та іменовані фільтри AddIgnoreList не очищаються; предмети не видаляються зі світу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.IgnoreOff(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ignoreoff-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- локальна зміна фільтра пошуку; пакети не надсилаються.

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
            UO.IgnoreOff(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ignorereset"></a>
## UO.IgnoreReset

[Українська](UO-Topic-search-Part-2#uo-ignorereset) · [Русский](RU-UO-Topic-search-Part-2#uo-ignorereset) · [English](EN-UO-Topic-search-Part-2#uo-ignorereset) · [Deutsch](DE-UO-Topic-search-Part-2#uo-ignorereset) · [Français](FR-UO-Topic-search-Part-2#uo-ignorereset) · [Italiano](IT-UO-Topic-search-Part-2#uo-ignorereset) · [Español](ES-UO-Topic-search-Part-2#uo-ignorereset) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-ignorereset) · [日本語](JA-UO-Topic-search-Part-2#uo-ignorereset) · [한국어](KO-UO-Topic-search-Part-2#uo-ignorereset)

<a name="uo-ignorereset-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.IgnoreReset();
```

Очищає звичайний список ігнорованих serial.

<a name="uo-ignorereset-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-ignorereset-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-ignorereset-поведінка"></a>
### Поведінка

- Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у загальній bridge-сесії.
- Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-ignorereset-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-ignorereset-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.IgnoreReset");
UO.IgnoreReset();
```

<a name="uo-ignorereset-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Очищає звичайний список ігнорованих serial.

```csharp
UO.IgnoreReset();
```

<a name="uo-ignorereset-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.IgnoreReset викликає State.IgnoredSerials.Clear. Видаляє всі serial з цього фільтра, включаючи додані іншим пошуком у загальній bridge-сесії.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetIgnoreList());
    UO.IgnoreReset();
    return null;
}
```

<a name="uo-ignorereset-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не очищає іменовані AddIgnoreList, не видаляє об'єкти та не скидає результати FindType.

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
        UO.Ignore("lasttarget");
        UO.IgnoreReset();
        UO.Print(UO.GetIgnoreList());
        return null;
    }
}
```

---

<a name="uo-infofindlist"></a>
## UO.InfoFindList

[Українська](UO-Topic-search-Part-2#uo-infofindlist) · [Русский](RU-UO-Topic-search-Part-2#uo-infofindlist) · [English](EN-UO-Topic-search-Part-2#uo-infofindlist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-infofindlist) · [Français](FR-UO-Topic-search-Part-2#uo-infofindlist) · [Italiano](IT-UO-Topic-search-Part-2#uo-infofindlist) · [Español](ES-UO-Topic-search-Part-2#uo-infofindlist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-infofindlist) · [日本語](JA-UO-Topic-search-Part-2#uo-infofindlist) · [한국어](KO-UO-Topic-search-Part-2#uo-infofindlist)

<a name="uo-infofindlist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.InfoFindList();
```

Виводить збережені визначення AddFindList у локальний журнал клієнта. Корисна для перевірки імені, порядку, type та hue після додавання чи видалення правил. Не відображає об'єктів, знайдених у світі.

<a name="uo-infofindlist-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-infofindlist-повернене-значення"></a>
### Повернене значення

void: значення, що повертається, немає. Не привласнюйте виклик змінною та не перевіряйте його на true/1. Стан визначень можна вивести UO.InfoFindList(); сам пошук запускається окремо через UO.FindList().

<a name="uo-infofindlist-поведінка"></a>
### Поведінка

- Чи не приймає аргументів; друкує всі набори поточного runtime одним рядком.
- У записі list|type|color колір відсутній, якщо AddFindList викликали з двома аргументами. Між записами використовується "|". Числові літерали відображаються десятковим текстом; порядок відповідає доданню.
- Не запускає FindList і не змінює FindItem/FindCount. Для порожнього сховища канал повідомлень передається порожній рядок; це не явне повідомлення "список порожній".
- Визначення перебувають у стані даного скриптового runtime. Самостійний інший runtime має свій набір; закриття вікна IDE не є очищенням цих правил. Це не файл налаштувань та не список глобальних об'єктів гри.
- AddFindList дописує запис до кінця; повторення не видаляються. Для повторної підготовки свого набору спершу викликайте ClearFindList("ім'я"). Зміна визначень не очищає вже отримані FindItem/FindCount/GetFoundItems.
- Запис зберігає текстові поля. Числовий літерал "0x0EED" зберігається як "3821", рядок "0x0EED" - як "0x0EED". Пошук перетворює обидва варіанти на число, а DeleteFindList порівнює саме збережений текст. Використовуйте однакову форму при додаванні та видаленні.
- Невідоме ім'я в FindList не є порожнім зареєстрованим набором: двигун намагається розібрати його як список числових типів. Число ім'я викликає помилку перетворення. Після видалення останнього запису створіть новий набір до пошуку цього імені.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-infofindlist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-infofindlist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.InfoFindList");
UO.InfoFindList();
```

<a name="uo-infofindlist-1-перевірити-створені-правила---прямий-скрипт"></a>
#### 1. Перевірити створені правила - прямий скрипт

**Параметри та порядок виконання:**

- Для цього набору видно рядок loot|3821|-1| loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Це type, а не serial знайденої речі.

```csharp
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-infofindlist-2-порівняти-визначення-до-та-після-видалення--функція-сценарію"></a>
#### 2. Порівняти визначення до та після видалення – функція сценарію

**Параметри та порядок виконання:**

- Висновок Before/After дозволяє побачити видалення лише одного забарвлення; інші іменовані набори будуть показані, якщо існують.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("check");
    UO.AddFindList("check", 0x0EED, 0);
    UO.AddFindList("check", 0x0EED, 0x0044);
    UO.Print("Before:");
    UO.InfoFindList();
    UO.DeleteFindList("check", 0x0EED, 0x0044);
    UO.Print("After:");
    UO.InfoFindList();
    return null;
}
```

<a name="uo-infofindlist-3-розрізнити-правила-та-фактичну-наявність-речей--клас-сценарію"></a>
#### 3. Розрізнити правила та фактичну наявність речей — клас сценарію

**Параметри та порядок виконання:**

- Наявність рядка stock|3821 підтверджує правило, але не наявність золота. Кількість serial та сума одиниць читаються після успішного пошуку.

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
        UO.ClearFindList("stock");
        UO.AddFindList("stock", 0x0EED);
        UO.InfoFindList();
        var first = UO.FindList("stock", "backpack");
        if (Truth(first == ""))
        {
            UO.Print("Rule exists, but no matching item is loaded");
        }
        else
        {
            UO.Print("Objects: " + Convert.ToString(UO.FindCount()));
            UO.Print("Units: " + Convert.ToString(UO.FindFullQuantity()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mfgi"></a>
## UO.MFGI

[Українська](UO-Topic-search-Part-2#uo-mfgi) · [Русский](RU-UO-Topic-search-Part-2#uo-mfgi) · [English](EN-UO-Topic-search-Part-2#uo-mfgi) · [Deutsch](DE-UO-Topic-search-Part-2#uo-mfgi) · [Français](FR-UO-Topic-search-Part-2#uo-mfgi) · [Italiano](IT-UO-Topic-search-Part-2#uo-mfgi) · [Español](ES-UO-Topic-search-Part-2#uo-mfgi) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-mfgi) · [日本語](JA-UO-Topic-search-Part-2#uo-mfgi) · [한국어](KO-UO-Topic-search-Part-2#uo-mfgi)

<a name="uo-mfgi-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.MFGI();
```

Друкує поточний список результатів пошуку.

<a name="uo-mfgi-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-mfgi-повернене-значення"></a>
### Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

<a name="uo-mfgi-поведінка"></a>
### Поведінка

- ExecuteLegacyManualAlias читає GetFoundItems, форматує кожен serial як 0xXXXXXXXX і з'єднує рядки роздільником " | ". Новий пошук не виконується; пустий список дає порожній рядок.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

<a name="uo-mfgi-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-mfgi-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="uo-mfgi-1-прямий-виклик--прямий-скрипт"></a>
#### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Друкує поточний список результатів пошуку.

```csharp
UO.MFGI();
```

<a name="uo-mfgi-2-явний-варіант--функція-сценарію"></a>
#### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteLegacyManualAlias читає GetFoundItems, форматує кожен serial як 0xXXXXXXXX і з'єднує рядки роздільником " | ". Новий пошук не виконується; пустий список дає порожній рядок.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="uo-mfgi-3-повна-допоміжна-функція--клас-сценарію"></a>
#### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

---

<a name="uo-selectignorelist"></a>
## UO.SelectIgnoreList

[Українська](UO-Topic-search-Part-2#uo-selectignorelist) · [Русский](RU-UO-Topic-search-Part-2#uo-selectignorelist) · [English](EN-UO-Topic-search-Part-2#uo-selectignorelist) · [Deutsch](DE-UO-Topic-search-Part-2#uo-selectignorelist) · [Français](FR-UO-Topic-search-Part-2#uo-selectignorelist) · [Italiano](IT-UO-Topic-search-Part-2#uo-selectignorelist) · [Español](ES-UO-Topic-search-Part-2#uo-selectignorelist) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-selectignorelist) · [日本語](JA-UO-Topic-search-Part-2#uo-selectignorelist) · [한국어](KO-UO-Topic-search-Part-2#uo-selectignorelist)

<a name="uo-selectignorelist-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SelectIgnoreList(object? arg0);
```

Перемикає активний іменований пошуковий фільтр. Корисно змінювати набір винятків між видобутком, сортуванням та вибором мети без видалення збережених правил. Сам пошук ця команда не виконує.

<a name="uo-selectignorelist-параметри"></a>
### Параметри

- `list` — Довільне непусте ім'я, наприклад "loot_skip". Ім'я не враховує регістру. Це не назва предмета, не serial контейнера і не назва FindList. Тут допустимий також порожній рядок "": відключити іменовані правила.

<a name="uo-selectignorelist-повернене-значення"></a>
### Повернене значення

void - значення немає. Використовуйте окремий рядок без var result = і без перевірки = true. Команда змінює локальний фільтр; не повертає кількість предметів і не надсилає серверу.

<a name="uo-selectignorelist-поведінка"></a>
### Поведінка

- Неіснуюче ім'я вибирає порожній фільтр. Пізній AddIgnoreList з цим ім'ям почне діяти у наступних пошуках. Звичайні Ignore(serial) продовжують діяти за будь-якого вибору.
- Іменований список містить правила graphic/type + hue, а звичайний Ignore містить конкретні serial. Це різні фільтри: вони об'єднуються при підтримуючому їх пошуку. Об'єкти залишаються видимими та доступними прямому UseObject/MoveItem; це не Hide і не заборона дій.
- Ім'я списку не враховує регістр; пробіли з обох боків видаляються. Активний один іменований список, спочатку default. AddIgnoreList не вибирає його автоматично. SelectIgnoreList("") вимикає лише іменований фільтр.
- Правила діють нові пошуки, включаючи предмети, завантажені ПІСЛЯ їх додавання. Вже отриманий масив та попередній результат FindCount не перераховуються до нового пошуку. Не вибирайте список із правилом -1, -1, якщо не хочете виключити все.
- Фільтр враховують FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx та розширені вибірки GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, де його передбачено, обходить і serial, і type/hue. Повний перелік GetContent/GetEquipment, GetWorldItems() без аргументів та словесний FindMobile(Human, near, ...) не використовують ці правила.
- GetIgnoreList повертає тільки явно додані serial; рядки іменованого списку до цього масиву не входять. IgnoreReset очищає весь serial-фільтр, IgnoreOff(serial) знімає одне serial-виключення; іменовані правила зберігаються. ClearIgnoreList() без аргументів очищає обидва види.
- Стан належить загальному стану скриптів профілю клієнта; зміна впливає інші скрипти з цим станом. Установки входять у знімок, що зберігається. Після зміни правил інший скрипт може вже виконувати пошук зі знятим раніше знімком наступний пошук побачить оновлення.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-selectignorelist-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-selectignorelist-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SelectIgnoreList");
UO.SelectIgnoreList("SORT");
```

<a name="uo-selectignorelist-1-переключити-режим-сортування--прямий-скрипт"></a>
#### 1. Переключити режим сортування – прямий скрипт

**Параметри та порядок виконання:**

- SORT та sort — один список. Пошук обирає перший дозволений об'єкт рюкзака; збереження імені не переносить його.

```csharp
UO.AddIgnoreList("sort", 0x0EED);
UO.SelectIgnoreList("SORT");
var item = UO.FindType(-1, -1, "backpack");
if (Truth(item != ""))
{
    UO.AddObject("sort_candidate", item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-2-вимкнути-правила-type-зберігши-самі-набори--функція-сценарію"></a>
#### 2. Вимкнути правила type, зберігши самі набори – функція сценарію

**Параметри та порядок виконання:**

- Порожній рядок вимикає лише іменований фільтр. Щоб відновити його, знову передайте ім'я набору.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SelectIgnoreList("");
    var gold = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(gold != ""))
    {
        UO.AddObject("gold_candidate", gold);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectignorelist-3-підготувати-фільтр-після-вибору-імені--клас-сценарію"></a>
#### 3. Підготувати фільтр після вибору імені — клас сценарію

**Параметри та порядок виконання:**

- До додавання правила later порожній. Після додавання жодна чарка золота не проходить наступний пошук, навіть якщо вона щойно з'явилася.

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
        UO.SelectIgnoreList("later");
        UO.AddIgnoreList("later", 0x0EED);
        var item = UO.FindType(0x0EED, -1, "ground");
        if (Truth(item == ""))
        {
            UO.Print("Gold is excluded by the selected rule");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setbadlocation"></a>
## UO.SetBadLocation

[Українська](UO-Topic-search-Part-2#uo-setbadlocation) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadlocation) · [English](EN-UO-Topic-search-Part-2#uo-setbadlocation) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadlocation) · [Français](FR-UO-Topic-search-Part-2#uo-setbadlocation) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadlocation) · [Español](ES-UO-Topic-search-Part-2#uo-setbadlocation) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadlocation) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadlocation) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadlocation)

<a name="uo-setbadlocation-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetBadLocation(object? arg0, object? arg1);
```

Додає X/Y до списку заборонених клітин для наступних маршрутів MoveXY, NewMoveXY, MoveXYZ, PMove та запитів GetPathArray/GetPathArray3D.

<a name="uo-setbadlocation-параметри"></a>
### Параметри

- `X` — Світовий X клітини, що виключається.
- `Y` — Світовий Y клітини, що виключається.

<a name="uo-setbadlocation-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="uo-setbadlocation-поведінка"></a>
### Поведінка

- Ключ складається з X/Y, без карти та Z. Координати мають бути цілими в межах 0..65535; Вихід за діапазон викликає помилку скрипта.
- Заборони відносяться до runtime скрипта. Новий маршрут або запит отримує їхній знімок. Вже маршрут, що йде, зберігає свій знімок, включаючи внутрішній перерахунок. Після зміни списку запустіть новий маршрут.
- Це не зміна карти: звичайний ручний рух та маршрути іншого runtime не отримують цю заборону. Вихідну клітину можна залишити, навіть якщо вона відзначена забороненою.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-setbadlocation-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setbadlocation-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetBadLocation");
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
```

<a name="uo-setbadlocation-1-виключити-сусідню-клітинку-з-розрахунку--прямий-скрипт"></a>
#### 1. Виключити сусідню клітинку з розрахунку – прямий скрипт

**Параметри та порядок виконання:**

- X/Y — клітина на схід від персонажа.
- Якщо можливий обхід, повертається інший шлях; персонаж не рухається.

```csharp
UO.SetBadLocation(UO.GetX() + 1, UO.GetY());
var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
UO.Print(Convert.ToString(ArrayLength(path)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadlocation-2-додати-дві-клітинки--функція-сценарію"></a>
#### 2. Додати дві клітинки – функція сценарію

**Параметри та порядок виконання:**

- Кожен дзвінок додає одну пару X/Y.
- Повторення пари не створює другої окремої заборони; Z не є параметром.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetBadLocation(1445, 1690);
    UO.SetBadLocation(1445, 1691);
    return null;
}
```

<a name="uo-setbadlocation-3-задати-відому-перешкоду-в-сусідній-клітині--клас-сценарію"></a>
#### 3. Задати відому перешкоду в сусідній клітині – клас сценарію

**Параметри та порядок виконання:**

- Координати замініть реально непрохідною клітиною. Команда налаштовує локальні дані маршруту та не створює об'єкт у світі.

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
        int x = UO.GetX() + 1;
        int y = UO.GetY();
        UO.SetBadLocation(x, y);
        UO.Print($"Marked known blocked location: {x},{y}");
        return null;
    }
}
```

---

<a name="uo-setbadobject"></a>
## UO.SetBadObject

[Українська](UO-Topic-search-Part-2#uo-setbadobject) · [Русский](RU-UO-Topic-search-Part-2#uo-setbadobject) · [English](EN-UO-Topic-search-Part-2#uo-setbadobject) · [Deutsch](DE-UO-Topic-search-Part-2#uo-setbadobject) · [Français](FR-UO-Topic-search-Part-2#uo-setbadobject) · [Italiano](IT-UO-Topic-search-Part-2#uo-setbadobject) · [Español](ES-UO-Topic-search-Part-2#uo-setbadobject) · [繁體中文](ZH-TW-UO-Topic-search-Part-2#uo-setbadobject) · [日本語](JA-UO-Topic-search-Part-2#uo-setbadobject) · [한국어](KO-UO-Topic-search-Part-2#uo-setbadobject)

<a name="uo-setbadobject-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Виключає з наступних маршрутів та запитів шляху клітини навколо завантажених предметів світу, вибраних graphic та hue.

<a name="uo-setbadobject-параметри"></a>
### Параметри

- `ObjType` — Graphic/type предмета, 0..65535. 0xFFFF або -1 дозволяє будь-який тип. Це не serial конкретного екземпляра.
- `Color` — Hue предмета, 0..65535. 0xFFFF або -1 дозволяє будь-який колір; 0 означає саме hue 0.
- `Radius` — Радіус у клітинах, 0..255 включно. 0 виключає клітину предмета. R виключає квадрат max(abs(dx),abs(dy)) <= R навколо нього, включаючи діагональні клітини.

<a name="uo-setbadobject-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

<a name="uo-setbadobject-поведінка"></a>
### Поведінка

- Параметри є обов'язковими. Невідповідний діапазон викликає помилку скрипта, а не мовчазне усічення числа.
- Правила накопичуються у поточному runtime. Збіглися правила об'єднуються: для одного предмета застосовується найбільший радіус. ClearBadObjectList видаляє всі ці правила.
- Враховуються завантажені динамічні предмети з Container=0, включаючи доступні для клієнта двері. Предмети всередині контейнерів, NPC та статика картки цим фільтром не вибираються. Для персонажів використовуйте avoidMobiles, для окремих клітин - SetBadLocation.
- На початку MoveXY/NewMoveXY/MoveXYZ/PMove або GetPathArray/GetPathArray3D створюється знімок правил та положень предметів. Подальші зміни світу та списку не змінюють цей знімок; новий запуск отримує нові дані.
- Фільтр не надсилає нічого серверу, не змушує закритий контейнер завантажити вміст та не змінює ручний рух. Правила X/Y не мають окремого обмеження Z.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

<a name="uo-setbadobject-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-setbadobject-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.SetBadObject");
UO.SetBadObject(0x398C, 0xFFFF, 1);
```

<a name="uo-setbadobject-1-обійти-предмети-певного-типу--прямий-скрипт"></a>
#### 1. Обійти предмети певного типу – прямий скрипт

**Параметри та порядок виконання:**

- ObjType=0x398C – приклад graphic: замініть типом перешкоди на своєму сервері. Color=0xFFFF вибирає будь-який колір; Radius=1 виключає квадрат 3×3 навколо кожного відповідного предмета.
- NewMoveXY йде на п'ять клітин на схід, з точними X/Y, пішки, без callback і з timeout=5000 мс. ok = 1 означає досягнення мети; 0 не підтверджує обхід.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

<a name="uo-setbadobject-2-перевірити-шлях-з-точним-кольором-без-руху--функція-сценарію"></a>
#### 2. Перевірити шлях з точним кольором без руху – функція сценарію

**Параметри та порядок виконання:**

- Color = 0x0044 вибирає тільки цей hue, а Radius = 0 виключає тільки зайняту предметом клітину. ClearBadObjectList видаляє колишні правила типу та кольору.
- GetPathArray повертає записи [x,y,z], включаючи вихідну точку. Порожній масив означає відсутність повного шляху за поточних обмежень. Персонаж залишається дома.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-setbadobject-3-тимчасово-виключити-клітини-будь-яких-предметів-світу--клас-сценарію"></a>
#### 3. Тимчасово виключити клітини будь-яких предметів світу – клас сценарію

**Параметри та порядок виконання:**

- ObjType=-1 і Color=-1 — обидва wildcard. Radius=0 виключає клітинки всіх завантажених предметів світу, але не NPC і не вміст сумок.
- Очищення діє на майбутні запити. Вже отриманий path зберігається; це масив координат, а чи не активний маршрут.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
