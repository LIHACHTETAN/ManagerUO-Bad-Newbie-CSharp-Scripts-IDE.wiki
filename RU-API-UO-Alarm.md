[Українська](API-UO-Alarm) · [Русский](RU-API-UO-Alarm) · [English](EN-API-UO-Alarm) · [Deutsch](DE-API-UO-Alarm) · [Français](FR-API-UO-Alarm) · [Italiano](IT-API-UO-Alarm) · [Español](ES-API-UO-Alarm) · [繁體中文](ZH-TW-API-UO-Alarm) · [日本語](JA-API-UO-Alarm) · [한국어](KO-API-UO-Alarm)

# UO.Alarm

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Alarm();
```

Печатает слово Alarm в локальный системный журнал ClassicUO. Используйте как заметку о наступившем условии в скрипте.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Выполняйте отдельной строкой. Это не bool и не подтверждение, что пользователь увидел сообщение.

## Поведение

- Зарегистрирована только форма UO.Alarm() без параметров. Для собственного текста используйте UO.Print(text).
- Команда не воспроизводит звук, не мигает значком и не активирует окно. Сообщение остаётся локальным: оно не отправляется в игровой чат.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Поставить отметку в журнале — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет; в системном журнале появляется слово Alarm.

```csharp
UO.Alarm();
```

### 2. Предупредить при низком здоровье — функция сценария

**Параметры и ход выполнения:**

- У Alarm нет параметра текста. Life возвращает число HP; Print добавляет понятное описание причины.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Отметить результат поиска — класс сценария

**Параметры и ход выполнения:**

- 0x0EED — тип золота, -1 — любой цвет, backpack — рюкзак. Alarm вызывается только при найденном serial; не ставьте такой вызов в цикл без задержки.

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
