[Українська](API-UO-ProxyPort) · [Русский](RU-API-UO-ProxyPort) · [English](EN-API-UO-ProxyPort) · [Deutsch](DE-API-UO-ProxyPort) · [Français](FR-API-UO-ProxyPort) · [Italiano](IT-API-UO-ProxyPort) · [Español](ES-API-UO-ProxyPort) · [繁體中文](ZH-TW-API-UO-ProxyPort) · [日本語](JA-API-UO-ProxyPort) · [한국어](KO-API-UO-ProxyPort)

# UO.ProxyPort

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.ProxyPort();
```

Читає порт проксі поточного профілю, щоб перевірити пару адрес/порт.

## Параметри

Параметрів немає.

## Повернене значення

int: налаштований порт проксі в 1..65535; 0 при прямому з'єднанні. Це не порт ігрового сервера.

## Поведінка

- Параметрів немає. Читає налаштування власника цього сеансу, зокрема без з'єднання. Не включає та не відключає проксі, не звертається до нього, не перепідключає та не розкриває пароль. Звичайний Full без керованого проксі повертає значення прямого з'єднання. Щоб змінити підключення, змініть профіль та перезапустіть його сеанс. Профіль використовується як для входу, так і для ігрового з'єднання.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. UO.ProxyPort - 1 - прямий скрипт

**Параметри та порядок виконання:**

- Main повертає поточне налаштування. Для proxy.example.invalid:1080 адреса дорівнює "proxy.example.invalid", порт 1080, UseProxy == 1. Для прямого з'єднання відповідно "", 0, 0. Домен прикладу - заглушка, а не працюючий проксі.

```csharp
return UO.ProxyPort();
```

### 2. UO.ProxyPort — 2 — функція сценарію

**Параметри та порядок виконання:**

- RouteLabel будує підпис налаштованого маршруту: адресу: порт або "direct" для прямого з'єднання. Логін та пароль не читаються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. UO.ProxyPort - 3 - клас сценарію

**Параметри та порядок виконання:**

- RequireRoute отримує address="proxy.example.invalid", port=1080. Перевіряє всі три параметри до UO.Connect. Розбіжність дає 0 без підключення. Збіг запитує підключення та дає 1; це запит, а чи не підтвердження входу в гру. Замініть обидві заглушки; UO.Connected перевіряйте окремо.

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
