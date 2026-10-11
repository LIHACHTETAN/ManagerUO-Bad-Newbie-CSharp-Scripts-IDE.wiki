[Українська](API-UO-GetARStatus) · [Русский](RU-API-UO-GetARStatus) · [English](EN-API-UO-GetARStatus) · [Deutsch](DE-API-UO-GetARStatus) · [Français](FR-API-UO-GetARStatus) · [Italiano](IT-API-UO-GetARStatus) · [Español](ES-API-UO-GetARStatus) · [繁體中文](ZH-TW-API-UO-GetARStatus) · [日本語](JA-API-UO-GetARStatus) · [한국어](KO-API-UO-GetARStatus)

# UO.GetARStatus

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetARStatus();
```

Читает флаг автоматического переподключения текущей менеджерской сессии или глобального клиента.

## Параметры

Параметров нет.

## Возвращает

int 1 — автоматический reconnect включён; 0 — выключен.

## Поведение

- SessionControl.AutoReconnect имеет приоритет. При отсутствии SessionControl используется Settings.GlobalSettings.Reconnect. Это настройка, а не состояние текущего соединения или число попыток.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прочитать настройку — прямой скрипт

**Параметры и ход выполнения:**

- Чтение не выполняет подключение.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

### 2. Сопоставить с соединением — функция сценария

**Параметры и ход выполнения:**

- Настройка AR и фактическое соединение — два отдельных значения.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

### 3. Подключение вручную при выключенном AR — класс сценария

**Параметры и ход выполнения:**

- Connect вручную допускается при выключенном автоматическом reconnect.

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
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
