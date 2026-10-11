[Українська](API-UO-UseSecondaryAbility) · [Русский](RU-API-UO-UseSecondaryAbility) · [English](EN-API-UO-UseSecondaryAbility) · [Deutsch](DE-API-UO-UseSecondaryAbility) · [Français](FR-API-UO-UseSecondaryAbility) · [Italiano](IT-API-UO-UseSecondaryAbility) · [Español](ES-API-UO-UseSecondaryAbility) · [繁體中文](ZH-TW-API-UO-UseSecondaryAbility) · [日本語](JA-API-UO-UseSecondaryAbility) · [한국어](KO-API-UO-UseSecondaryAbility)

# UO.UseSecondaryAbility

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.UseSecondaryAbility();
```

Вызывает дополнительную способность оружия.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- UseSecondaryAbility передаёт GameActions.UseSecondaryAbility(_world) через Invoke. Возвращаемого признака принятия нет; активная способность проверяется отдельно.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
- GameActions переключает бит выбора способности 0x80. Уже выбранная способность посылает ID 0 и снимает выбор; иначе очищаются оба бита выбора, посылается выбранный ID, затем локально ставится его бит. Поэтому повторный вызов может выключить способность. Локальное изменение не означает успешный удар или подтверждение сервера.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Вызывает дополнительную способность оружия.

```csharp
UO.UseSecondaryAbility();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- UseSecondaryAbility передаёт GameActions.UseSecondaryAbility(_world) через Invoke. Возвращаемого признака принятия нет; активная способность проверяется отдельно.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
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
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
