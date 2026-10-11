[Українська](API-UO-InParty) · [Русский](RU-API-UO-InParty) · [English](EN-API-UO-InParty) · [Deutsch](DE-API-UO-InParty) · [Français](FR-API-UO-InParty) · [Italiano](IT-API-UO-InParty) · [Español](ES-API-UO-InParty) · [繁體中文](ZH-TW-API-UO-InParty) · [日本語](JA-API-UO-InParty) · [한국어](KO-API-UO-InParty)

# UO.InParty

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.InParty();
```

Проверяет наличие текущей группы по состоянию Party клиента.

## Параметры

Параметров нет.

## Возвращает

int 1 — в Party известен ненулевой serial лидера. int 0 — лидера нет. Это не число участников и не индекс собственного персонажа в списке.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

## Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.
- В этом клиенте проверяется Party.Leader, а не просто число непустых строк списка. При принятом приглашении состояние изменится после серверного обновления.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Разветвить скрипт по наличию группы — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет. Проверяется группа текущего персонажа.
- Команда не создаёт группу и не принимает приглашение.

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Сохранить состояние один раз — функция сценария

**Параметры и ход выполнения:**

- inParty — числовой bool, не число участников.
- Повторное использование переменной не перечитывает изменившуюся группу.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

### 3. Подождать обновления не больше нескольких проверок — класс сценария

**Параметры и ход выполнения:**

- Не больше 10 пауз по 200 мс; цикл ограничен примерно двумя секундами плюс выполнение команд.
- Ожидание не отправляет приглашений и не гарантирует вступление в группу.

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
