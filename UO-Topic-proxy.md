[Українська](UO-Topic-proxy) · [Русский](RU-UO-Topic-proxy) · [English](EN-UO-Topic-proxy) · [Deutsch](DE-UO-Topic-proxy) · [Français](FR-UO-Topic-proxy) · [Italiano](IT-UO-Topic-proxy) · [Español](ES-UO-Topic-proxy) · [繁體中文](ZH-TW-UO-Topic-proxy) · [日本語](JA-UO-Topic-proxy) · [한국어](KO-UO-Topic-proxy)

# Проксі

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Команди налаштування проміжного сервера — проксі. Перевіряйте опис кожної команди: збережене в API ім’я саме по собі не означає, що підключення через проксі реалізовано.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Увімкнення проксі | [UO.UseProxy](UO-Topic-proxy#uouseproxy) |
| Адреса проксі | [UO.ProxyIP](UO-Topic-proxy#uoproxyip-1) |
| Порт проксі | [UO.ProxyPort](UO-Topic-proxy#uoproxyport-1) |
| Автентифікація | [UO.UseProxy](UO-Topic-proxy#uouseproxy) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Конфігурація проксі

[UO.UseProxy](UO-Topic-proxy#uouseproxy) · [UO.ProxyIP](UO-Topic-proxy#uoproxyip-1) · [UO.ProxyPort](UO-Topic-proxy#uoproxyport-1)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.ProxyIP

[Параметри, результат та всі сценарії](UO-Topic-proxy#uoproxyip-1)

```csharp
return UO.ProxyIP();
```

### UO.ProxyPort

[Параметри, результат та всі сценарії](UO-Topic-proxy#uoproxyport-1)

```csharp
return UO.ProxyPort();
```

## Повний опис команд

---

<a name="uo-proxyip"></a>
## UO.ProxyIP

[Українська](UO-Topic-proxy#uoproxyip-1) · [Русский](RU-UO-Topic-proxy#uoproxyip-1) · [English](EN-UO-Topic-proxy#uoproxyip-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyip-1) · [Français](FR-UO-Topic-proxy#uoproxyip-1) · [Italiano](IT-UO-Topic-proxy#uoproxyip-1) · [Español](ES-UO-Topic-proxy#uoproxyip-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyip-1) · [日本語](JA-UO-Topic-proxy#uoproxyip-1) · [한국어](KO-UO-Topic-proxy#uoproxyip-1)

<a name="uo-proxyip-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ProxyIP();
```

Читає адресу проксі поточного профілю, щоб перевірити вибраний маршрут перед підключенням.

<a name="uo-proxyip-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-proxyip-повернене-значення"></a>
### Повернене значення

string: вказаний IP або DNS-ім'я проксі. Порожній рядок під час прямого з'єднання. DNS-ім'я тут не перетворюється на IP; це не адреса ігрового сервера.

<a name="uo-proxyip-поведінка"></a>
### Поведінка

- Параметрів немає. Читає налаштування власника цього сеансу, зокрема без з'єднання. Не включає та не відключає проксі, не звертається до нього, не перепідключає та не розкриває пароль. Звичайний Full без керованого проксі повертає значення прямого з'єднання. Щоб змінити підключення, змініть профіль та перезапустіть його сеанс. Профіль використовується як для входу, так і для ігрового з'єднання.

<a name="uo-proxyip-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-proxyip-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ProxyIP();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyip-1-uoproxyip---1---прямий-скрипт"></a>
#### 1. UO.ProxyIP - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Main повертає поточне налаштування. Для proxy.example.invalid:1080 адреса дорівнює "proxy.example.invalid", порт 1080, UseProxy == 1. Для прямого з'єднання відповідно "", 0, 0. Домен прикладу - заглушка, а не працюючий проксі.

```csharp
return UO.ProxyIP();
```

<a name="uo-proxyip-2-uoproxyip--2--функція-сценарію"></a>
#### 2. UO.ProxyIP — 2 — функція сценарію

**Параметри та порядок виконання:**

- У масиві дві дозволені адреси з точним збігом. Цикл порівнює налаштоване ім'я тільки при UseProxy == 1 і повертає 1 при збігу, інакше 0. Замініть імена своїми. Це перевірка налаштування, а не автентичності віддаленого проксі.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-proxyip-3-uoproxyip---3---клас-сценарію"></a>
#### 3. UO.ProxyIP - 3 - клас сценарію

**Параметри та порядок виконання:**

- RequireRoute отримує address="proxy.example.invalid", port=1080. Перевіряє всі три параметри до UO.Connect. Розбіжність дає 0 без підключення. Збіг запитує підключення та дає 1; це запит, а чи не підтвердження входу в гру. Замініть обидві заглушки; UO.Connected перевіряйте окремо.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-proxyip-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-proxyip-uoproxyip--uoproxyip"></a>
#### `UO.ProxyIP()` — `UO.ProxyIP()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-5#helper-553e956dc1c03feb).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "proxyip": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyAddress ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-proxyport"></a>
## UO.ProxyPort

[Українська](UO-Topic-proxy#uoproxyport-1) · [Русский](RU-UO-Topic-proxy#uoproxyport-1) · [English](EN-UO-Topic-proxy#uoproxyport-1) · [Deutsch](DE-UO-Topic-proxy#uoproxyport-1) · [Français](FR-UO-Topic-proxy#uoproxyport-1) · [Italiano](IT-UO-Topic-proxy#uoproxyport-1) · [Español](ES-UO-Topic-proxy#uoproxyport-1) · [繁體中文](ZH-TW-UO-Topic-proxy#uoproxyport-1) · [日本語](JA-UO-Topic-proxy#uoproxyport-1) · [한국어](KO-UO-Topic-proxy#uoproxyport-1)

<a name="uo-proxyport-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.ProxyPort();
```

Читає порт проксі поточного профілю, щоб перевірити пару адрес/порт.

<a name="uo-proxyport-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-proxyport-повернене-значення"></a>
### Повернене значення

int: налаштований порт проксі в 1..65535; 0 при прямому з'єднанні. Це не порт ігрового сервера.

<a name="uo-proxyport-поведінка"></a>
### Поведінка

- Параметрів немає. Читає налаштування власника цього сеансу, зокрема без з'єднання. Не включає та не відключає проксі, не звертається до нього, не перепідключає та не розкриває пароль. Звичайний Full без керованого проксі повертає значення прямого з'єднання. Щоб змінити підключення, змініть профіль та перезапустіть його сеанс. Профіль використовується як для входу, так і для ігрового з'єднання.

<a name="uo-proxyport-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-proxyport-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.ProxyPort();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-proxyport-1-uoproxyport---1---прямий-скрипт"></a>
#### 1. UO.ProxyPort - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Main повертає поточне налаштування. Для proxy.example.invalid:1080 адреса дорівнює "proxy.example.invalid", порт 1080, UseProxy == 1. Для прямого з'єднання відповідно "", 0, 0. Домен прикладу - заглушка, а не працюючий проксі.

```csharp
return UO.ProxyPort();
```

<a name="uo-proxyport-2-uoproxyport--2--функція-сценарію"></a>
#### 2. UO.ProxyPort — 2 — функція сценарію

**Параметри та порядок виконання:**

- RouteLabel будує підпис налаштованого маршруту: адресу: порт або "direct" для прямого з'єднання. Логін та пароль не читаються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-proxyport-3-uoproxyport---3---клас-сценарію"></a>
#### 3. UO.ProxyPort - 3 - клас сценарію

**Параметри та порядок виконання:**

- RequireRoute отримує address="proxy.example.invalid", port=1080. Перевіряє всі три параметри до UO.Connect. Розбіжність дає 0 без підключення. Збіг запитує підключення та дає 1; це запит, а чи не підтвердження входу в гру. Замініть обидві заглушки; UO.Connected перевіряйте окремо.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-proxyport-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-proxyport-uoproxyport--uoproxyport"></a>
#### `UO.ProxyPort()` — `UO.ProxyPort()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-9#helper-9bb9af5afb96e1a3).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "proxyport": return new InjectionValue((bridge as IProxyMetadataBridge)?.ProxyPort ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useproxy"></a>
## UO.UseProxy

[Українська](UO-Topic-proxy#uouseproxy) · [Русский](RU-UO-Topic-proxy#uouseproxy) · [English](EN-UO-Topic-proxy#uouseproxy) · [Deutsch](DE-UO-Topic-proxy#uouseproxy) · [Français](FR-UO-Topic-proxy#uouseproxy) · [Italiano](IT-UO-Topic-proxy#uouseproxy) · [Español](ES-UO-Topic-proxy#uouseproxy) · [繁體中文](ZH-TW-UO-Topic-proxy#uouseproxy) · [日本語](JA-UO-Topic-proxy#uouseproxy) · [한국어](KO-UO-Topic-proxy#uouseproxy)

<a name="uo-useproxy-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.UseProxy();
```

Перевіряє, чи підключено цей сеанс через проксі.

<a name="uo-useproxy-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-useproxy-повернене-значення"></a>
### Повернене значення

int 1 (true), якщо проксі налаштований, інакше 0 (false). У C# перевіряйте if (result != 0) або if (result == 1); result має тип int, тому if (result) та порівняння з true неприпустимі. Одиниця не підтверджує доступність проксі або успішної авторизації.

<a name="uo-useproxy-поведінка"></a>
### Поведінка

- Параметрів немає. Читає налаштування власника цього сеансу, зокрема без з'єднання. Не включає та не відключає проксі, не звертається до нього, не перепідключає та не розкриває пароль. Звичайний Full без керованого проксі повертає значення прямого з'єднання. Щоб змінити підключення, змініть профіль та перезапустіть його сеанс. Профіль використовується як для входу, так і для ігрового з'єднання.

<a name="uo-useproxy-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-useproxy-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-useproxy-1-uouseproxy---1---прямий-скрипт"></a>
#### 1. UO.UseProxy - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Main повертає поточне налаштування. Для proxy.example.invalid:1080 адреса дорівнює "proxy.example.invalid", порт 1080, UseProxy == 1. Для прямого з'єднання відповідно "", 0, 0. Домен прикладу - заглушка, а не працюючий проксі.

```csharp
return UO.UseProxy();
```

<a name="uo-useproxy-2-uouseproxy--2--функція-сценарію"></a>
#### 2. UO.UseProxy — 2 — функція сценарію

**Параметри та порядок виконання:**

- RouteLabel будує підпис налаштованого маршруту: адресу: порт або "direct" для прямого з'єднання. Логін та пароль не читаються.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useproxy-3-uouseproxy---3---клас-сценарію"></a>
#### 3. UO.UseProxy - 3 - клас сценарію

**Параметри та порядок виконання:**

- RequireRoute отримує address="proxy.example.invalid", port=1080. Перевіряє всі три параметри до UO.Connect. Розбіжність дає 0 без підключення. Збіг запитує підключення та дає 1; це запит, а чи не підтвердження входу в гру. Замініть обидві заглушки; UO.Connected перевіряйте окремо.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useproxy-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-D#helper-d6e629239f63f115).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
