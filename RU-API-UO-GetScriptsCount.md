[Українська](API-UO-GetScriptsCount) · [Русский](RU-API-UO-GetScriptsCount) · [English](EN-API-UO-GetScriptsCount) · [Deutsch](DE-API-UO-GetScriptsCount) · [Français](FR-API-UO-GetScriptsCount) · [Italiano](IT-API-UO-GetScriptsCount) · [Español](ES-API-UO-GetScriptsCount) · [繁體中文](ZH-TW-API-UO-GetScriptsCount) · [日本語](JA-API-UO-GetScriptsCount) · [한국어](KO-API-UO-GetScriptsCount)

# UO.GetScriptsCount

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.GetScriptsCount();
```

Считает активные запуски в этом клиенте.

## Параметры

Параметров нет.

## Возвращает

int >= 0: число активных запусков, включая приостановленные. Это количество, а не bool и не индекс скрипта.

## Поведение

- Учитываются выполняющиеся и приостановленные запуски; завершённые и получившие запрос отмены исключаются. Работающий скрипт обычно учитывает и себя. Просто загруженная вкладка IDE запуском не считается.
- Индексы — текущие позиции в порядке запуска. Запуск/остановка скриптов могут сдвинуть позиции. Разные вызовы не образуют общий атомарный снимок; перед последующей командой управления перечитайте список.
- GetScriptsList даёт индексы, GetScriptsCount — количество, GetScriptState — код из трёх состояний. Не подменяйте одно другим и не считайте любой ненулевой результат значением true.
- Аргументов нет. Подсчёт не сортирует список и не меняет состояние запусков.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Первый вызов и результат — прямой скрипт

**Параметры и ход выполнения:**

- Запускайте приведённый C#-скрипт. Число 0, где оно передано, обозначает индекс; пустые скобки означают отсутствие аргументов. Текст Print — только сообщение примера.
- Аргументов нет. Подсчёт не сортирует список и не меняет состояние запусков.
- int >= 0: число активных запусков, включая приостановленные. Это количество, а не bool и не индекс скрипта.

```csharp
var count = UO.GetScriptsCount();
UO.Print(Convert.ToString(count));
```

### 2. Использование в цикле или условии — функция сценария

**Параметры и ход выполнения:**

- Это отдельный пример совместного использования команд. Индексация массива начинается с нуля; перед обращением проверяйте длину. UO.Wait(250), где он используется, ждёт 250 миллисекунд.
- Аргументов нет. Подсчёт не сортирует список и не меняет состояние запусков.
- int >= 0: число активных запусков, включая приостановленные. Это количество, а не bool и не индекс скрипта.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetScriptsCount();
    await Delay(250);
    var after = UO.GetScriptsCount();
    UO.Print(Convert.ToString(after - before));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Под Main приведена функция целиком. Её параметры и результат объясняются отдельно от API-команды, которую она вызывает.
- HasOtherScripts сравнивает количество с 1: вызывающий скрипт обычно занимает одну запись. В отличие от GetScriptsCount, вспомогательная функция возвращает true/false.
- int >= 0: число активных запусков, включая приостановленные. Это количество, а не bool и не индекс скрипта.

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
        if (Truth(HasOtherScripts()))
        {
            UO.Print("Other executions are active");
        }
        else
        {
            UO.Print("No other active executions");
        }

        return null;
    }

    dynamic HasOtherScripts()
    {
        var count = UO.GetScriptsCount();
        return count > 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
