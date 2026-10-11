[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.UseAbility(object? arg0);
```

Запрашивает способность, доступную текущему оружию.

## Параметры

- `abilityName` — Имя способности либо int ID 1..AbilityData.Abilities.Length. Имена нормализуются: сохраняются только буквы/цифры и сравниваются в верхнем регистре. Числовой текст означает ID.
- `abilityId` — Имя способности либо int ID 1..AbilityData.Abilities.Length. Имена нормализуются: сохраняются только буквы/цифры и сравниваются в верхнем регистре. Числовой текст означает ID.

## Возвращает

Числовой флаг int: 1 — ID совпал с основной/дополнительной способностью текущего Player и соответствующий GameActions вызван; 0 — нет Player, неизвестный ID/имя либо способность не принадлежит текущему оружию.

## Поведение

- Строковая форма использует ResolveAbility; числовая сразу bridge.UseAbility. Bridge маскирует 0x80 у двух текущих способностей и сопоставляет ID, затем вызывает UsePrimaryAbility или UseSecondaryAbility.
- Это принятие локального запроса, не подтверждение попадания, расхода mana или активации сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.
- GameActions переключает бит выбора способности 0x80. Уже выбранная способность посылает ID 0 и снимает выбор; иначе очищаются оба бита выбора, посылается выбранный ID, затем локально ставится его бит. Поэтому повторный вызов может выключить способность. Локальное изменение не означает успешный удар или подтверждение сервера.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает способность, доступную текущему оружию.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Строковая форма использует ResolveAbility; числовая сразу bridge.UseAbility. Bridge маскирует 0x80 у двух текущих способностей и сопоставляет ID, затем вызывает UsePrimaryAbility или UseSecondaryAbility.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это принятие локального запроса, не подтверждение попадания, расхода mana или активации сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
