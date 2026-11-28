[Українська](API-UO-Connected) · [Русский](RU-API-UO-Connected) · [English](EN-API-UO-Connected) · [Deutsch](DE-API-UO-Connected) · [Français](FR-API-UO-Connected) · [Italiano](IT-API-UO-Connected) · [Español](ES-API-UO-Connected) · [繁體中文](ZH-TW-API-UO-Connected) · [日本語](JA-API-UO-Connected) · [한국어](KO-API-UO-Connected)

# UO.Connected

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.Connected();
```

Проверяет, находится ли текущий сеанс в игровом мире и открыто ли его игровое соединение. Используйте перед действием персонажа или при ожидании входа.

## Параметры

Параметров нет.

## Возвращает

int. 1 — одновременно есть игрок, загруженная карта и активный игровой сокет; иначе 0. Открытое окно клиента, список персонажей или TCP-соединение на этапе входа ещё не означают 1. Числовой флаг int: 1 (условие выполнено), 0 (условие не выполнено). Это числовой флаг: в C# проверяйте result != 0 либо result == 0. Прямое сравнение int с true/false и if (result) недопустимо.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

## Поведение

- Параметров нет: serial, type, имя персонажа и IP передавать нельзя. UO.Online(), UO.Connected() и UO.IsOnline() проверяют одно и то же. Это состояние данного владельца сеанса, а не другого профиля менеджера.
- Команда только читает локальное состояние. Она не посылает ping, не подключается, не снимает паузу и не проверяет доступность интернета. После чтения связь может измениться; 1 не гарантирует успех следующего действия.
- UO.Wait принимает миллисекунды. Автопауза при разрыве связи и ручная пауза задерживают выполнение примеров: проверка таймаута продолжится только после снятия паузы. Эти команды сами не снимают паузу и не включают автореконнект.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. Не выполнять игровой навык офлайн — прямой скрипт

**Параметры и ход выполнения:**

- false равнозначно 0. return завершает Main до UseSkill. Hiding — единственный параметр UseSkill, название навыка. При 1 скрипт лишь запрашивает применение навыка; результат зависит от состояния персонажа и сервера.
- Команда только читает локальное состояние. Она не посылает ping, не подключается, не снимает паузу и не проверяет доступность интернета. После чтения связь может измениться; 1 не гарантирует успех следующего действия.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Запросить подключение при отсутствии связи — функция сценария

**Параметры и ход выполнения:**

- Сравнение с 0 проверяет текущее подключение, а не настройку автореконнекта. Connect без аргументов использует сохранённые настройки и не ждёт завершения входа. Повторная команда во время уже начатого входа не должна создавать второй сеанс.
- Команда только читает локальное состояние. Она не посылает ping, не подключается, не снимает паузу и не проверяет доступность интернета. После чтения связь может измениться; 1 не гарантирует успех следующего действия.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Подождать готовность мира с ограничением времени — класс сценария

**Параметры и ход выполнения:**

- WaitForWorld(timeoutMs) — полностью показанная пользовательская функция, не встроенная команда. 5000 — бюджет в мс, UO.Wait(50) — интервал проверок. Отрицательное значение даёт false; 0 разрешает только уже готовый мир. Timer измеряет секунды, поэтому разница умножается на 1000. Автопауза должна быть заранее выключена, иначе Main выходит. Функция не вызывает Connect и не отменяет начатый вход при истечении времени.
- Команда только читает локальное состояние. Она не посылает ping, не подключается, не снимает паузу и не проверяет доступность интернета. После чтения связь может измениться; 1 не гарантирует успех следующего действия.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

### `UO.Connected()` — `UO.Connected()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](RU-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
