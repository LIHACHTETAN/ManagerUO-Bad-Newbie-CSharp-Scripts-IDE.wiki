[Українська](API-UO-ProxyPort) · [Русский](RU-API-UO-ProxyPort) · [English](EN-API-UO-ProxyPort) · [Deutsch](DE-API-UO-ProxyPort) · [Français](FR-API-UO-ProxyPort) · [Italiano](IT-API-UO-ProxyPort) · [Español](ES-API-UO-ProxyPort) · [繁體中文](ZH-TW-API-UO-ProxyPort) · [日本語](JA-API-UO-ProxyPort) · [한국어](KO-API-UO-ProxyPort)

# UO.ProxyPort

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.ProxyPort();
```

Читает порт прокси текущего профиля для проверки пары адрес/порт.

## Параметры

Параметров нет.

## Возвращает

int: настроенный порт прокси в 1..65535; 0 при прямом соединении. Это не порт игрового сервера.

## Поведение

- Параметров нет. Читает настройки владельца этого сеанса, в том числе без соединения. Не включает и не отключает прокси, не обращается к нему, не переподключает и не раскрывает пароль. Обычный Full без управляемого прокси возвращает значения прямого соединения. Чтобы применить изменения подключения, измените профиль и перезапустите его сеанс. Профиль используется и для входа, и для игрового соединения.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. UO.ProxyPort — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Main возвращает текущую настройку. Для proxy.example.invalid:1080 адрес равен "proxy.example.invalid", порт 1080, UseProxy == 1. Для прямого соединения соответственно "", 0, 0. Домен примера — заглушка, а не работающий прокси.

```csharp
return UO.ProxyPort();
```

### 2. UO.ProxyPort — 2 — функция сценария

**Параметры и ход выполнения:**

- RouteLabel строит подпись настроенного маршрута: адрес:порт либо "direct" для прямого соединения. Логин и пароль не читаются.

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

### 3. UO.ProxyPort — 3 — класс сценария

**Параметры и ход выполнения:**

- RequireRoute получает address="proxy.example.invalid", port=1080. Проверяет все три настройки до UO.Connect. Несовпадение даёт 0 без подключения. Совпадение запрашивает подключение и даёт 1; это запрос, а не подтверждение входа в игру. Замените обе заглушки; UO.Connected проверяйте отдельно.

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
