[Українська](API-UO-DisconnectedTime) · [Русский](RU-API-UO-DisconnectedTime) · [English](EN-API-UO-DisconnectedTime) · [Deutsch](DE-API-UO-DisconnectedTime) · [Français](FR-API-UO-DisconnectedTime) · [Italiano](IT-API-UO-DisconnectedTime) · [Español](ES-API-UO-DisconnectedTime) · [繁體中文](ZH-TW-API-UO-DisconnectedTime) · [日本語](JA-API-UO-DisconnectedTime) · [한국어](KO-API-UO-DisconnectedTime)

# UO.DisconnectedTime

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.DisconnectedTime();
```

Повертає календарну позначку останньої втрати ігрового підключення. Потрібна для діагностики обриву та оцінки тривалості завершеного підключення, а не для визначення кількості спроб входу.

## Параметри

Параметрів немає.

## Повернене значення

double: кількість днів від 1899-12-30 із дробовою частиною доби. Після розриву з’єднання — час, коли клієнт помітив відключення; до першого розриву — час створення власника сеансу. Це не прапорець офлайн і не мілісекунди.

## Поведінка

- Аргументів немає. Історія спільна для скриптів одного власника сеансу: пізній запуск, пауза та закриття IDE не змінюють позначки. Новий процес сеансу розпочинає нову історію; це не журнал усіх підключень.
- Невдала спроба входу без появи персонажа у світі не вважається успішним підключенням. Повторні перевірки офлайн не змінюють час вимкнення. Для поточного стану використовуйте UO.Connected(), а не ненульову дату.
- Позначки беруться по локальному годиннику комп'ютера. Різниця, помножена на 86400, дає календарні секунди; зміна годин/часового поясу може спотворити результат. Для тайм-аут використовуйте монотонний Timer(). Окремі дзвінки не утворюють атомарний знімок; однакова позначка не є унікальним ID підключення.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. Оцінити тривалість завершеного підключення – прямий скрипт

**Параметри та порядок виконання:**

- CompletedConnectionSeconds() повертає секунди або -1, якщо немає завершеного підключення або вхід змінився між читаннями. 86400 - секунд на добу. Перераховується лише остання пара вхід/обрив; історію всіх сеансів функція не підсумовує.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Запросити вхід після короткого очікування офлайн - функція сценарію

**Параметри та порядок виконання:**

- При включеній автопаузі цей контролер одразу виходить; для роботи офлайн вона має бути заздалегідь вимкнена. Після UO.Wait(1000) повторно перевіряються офлайн та колишня позначка обриву. Connect не гарантує успіх і не замінює налаштування автореконнекту.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Помітити урвища між перевірками — клас сценарію

**Параметри та порядок виконання:**

- Порівняння з previousLoss помічає обрив навіть після повторного входу, що вже відбувся. 30 секунд обмежують спостереження при скрипті, що виконується, WaitAsync(250) звільняє потік між перевірками. Декілька обривів можуть об'єднатися в одне повідомлення.
- UO.Wait приймає мілісекунди. Автопауза при розриві зв'язку та ручна пауза затримують виконання прикладів: перевірка таймауту продовжиться лише після зняття паузи. Ці команди самі не знімають паузу і не включають автореконнект.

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
