[Українська](API-UO-GameServerIPString) · [Русский](RU-API-UO-GameServerIPString) · [English](EN-API-UO-GameServerIPString) · [Deutsch](DE-API-UO-GameServerIPString) · [Français](FR-API-UO-GameServerIPString) · [Italiano](IT-API-UO-GameServerIPString) · [Español](ES-API-UO-GameServerIPString) · [繁體中文](ZH-TW-API-UO-GameServerIPString) · [日本語](JA-API-UO-GameServerIPString) · [한국어](KO-API-UO-GameServerIPString)

# UO.GameServerIPString

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GameServerIPString();
```

Читает настроенный адрес сервера из глобальных настроек клиента.

## Параметры

Параметров нет.

## Возвращает

string — Settings.GlobalSettings.IP либо пустая строка, если значение отсутствует.

## Поведение

- GameServerAddress в текущем bridge читает глобальную настройку IP. Это не DNS/сетевой запрос и не проверка адреса фактического peer; менеджерская сессия может иметь собственные параметры соединения.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прочитать адрес — прямой скрипт

**Параметры и ход выполнения:**

- Возвращается текущая глобальная настройка IP.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

### 2. Проверить пустой адрес — функция сценария

**Параметры и ход выполнения:**

- Пустое значение означает отсутствие настройки, а не измеренный сетевой отказ.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Сохранить снимок — класс сценария

**Параметры и ход выполнения:**

- Переменная сохраняет строку, полученную первым вызовом.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
