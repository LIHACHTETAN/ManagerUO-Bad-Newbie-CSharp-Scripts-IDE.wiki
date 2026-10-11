[Українська](API-UO-UsePrimaryAbility) · [Русский](RU-API-UO-UsePrimaryAbility) · [English](EN-API-UO-UsePrimaryAbility) · [Deutsch](DE-API-UO-UsePrimaryAbility) · [Français](FR-API-UO-UsePrimaryAbility) · [Italiano](IT-API-UO-UsePrimaryAbility) · [Español](ES-API-UO-UsePrimaryAbility) · [繁體中文](ZH-TW-API-UO-UsePrimaryAbility) · [日本語](JA-API-UO-UsePrimaryAbility) · [한국어](KO-API-UO-UsePrimaryAbility)

# UO.UsePrimaryAbility

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.UsePrimaryAbility();
```

Вызывает основную способность оружия.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- UsePrimaryAbility передаёт GameActions.UsePrimaryAbility(_world) через Invoke. Возвращаемого признака принятия нет; активная способность проверяется отдельно.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
- GameActions переключает бит выбора способности 0x80. Уже выбранная способность посылает ID 0 и снимает выбор; иначе очищаются оба бита выбора, посылается выбранный ID, затем локально ставится его бит. Поэтому повторный вызов может выключить способность. Локальное изменение не означает успешный удар или подтверждение сервера.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Вызывает основную способность оружия.

```csharp
UO.UsePrimaryAbility();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- UsePrimaryAbility передаёт GameActions.UsePrimaryAbility(_world) через Invoke. Возвращаемого признака принятия нет; активная способность проверяется отдельно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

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
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
