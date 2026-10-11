[Українська](API-UO-MoveOff) · [Русский](RU-API-UO-MoveOff) · [English](EN-API-UO-MoveOff) · [Deutsch](DE-API-UO-MoveOff) · [Français](FR-API-UO-MoveOff) · [Italiano](IT-API-UO-MoveOff) · [Español](ES-API-UO-MoveOff) · [繁體中文](ZH-TW-API-UO-MoveOff) · [日本語](JA-API-UO-MoveOff) · [한국어](KO-API-UO-MoveOff)

# UO.MoveOff

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.MoveOff();
```

Забороняє сумісні кроки PMove.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

## Поведінка

- Змінює прапор MoveEnabled у стані runtime. Це не універсальне блокування персонажа: NewMoveXY, MoveXYZ, Step і миша не керуються цим прапором.
- MoveOff не зупиняє вже працюючий Pathfinder; йому потрібна MoverStop.
- У звичайному клієнтському host ці дані стану беруться з GetPersistentState менеджера та загальні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial все одно перевіряються по завантаженому світу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Змінити роздільну здатність клавіш — прямий скрипт

**Параметри та порядок виконання:**

- Аргументів немає.
- Змінюється прапор PMove, без значення, що повертається.

```csharp
UO.MoveOff();
```

### 2. Очевидно дозволити наступний PMove - функція сценарію

**Параметри та порядок виконання:**

- MoveOn включає клавішні кроки перед PMove; MoveOff вимикає після його звичайного завершення.
- Це послідовні команди; вимкнений прапор не є аварійною зупинкою всіх процедур.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

### 3. Вимкнути кроки та окремо зняти автоматичний маршрут – клас сценарію

**Параметри та порядок виконання:**

- Дві команди керують різними механізмами руху.
- Move() читає автоматичний маршрут; не вважайте його перевіркою MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```
