[Українська](API-UO-CastAbility) · [Русский](RU-API-UO-CastAbility) · [English](EN-API-UO-CastAbility) · [Deutsch](DE-API-UO-CastAbility) · [Français](FR-API-UO-CastAbility) · [Italiano](IT-API-UO-CastAbility) · [Español](ES-API-UO-CastAbility) · [繁體中文](ZH-TW-API-UO-CastAbility) · [日本語](JA-API-UO-CastAbility) · [한국어](KO-API-UO-CastAbility)

# UO.CastAbility

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.CastAbility(object? arg0);
```

Переключает выбранную способность текущего оружия через UseAbility: повторный вызов уже выбранной способности снимает выбор.

## Параметры

- `abilityName` — Название способности или числовая строка, разрешаемая ResolveClassicUOAbilityId; неизвестное значение даёт 0.
- `abilityId` — int от 1 до длины каталога AbilityData.Abilities; способность должна совпадать с primary или secondary текущего персонажа.

## Возвращает

int 1 — клиент вызвал текущую primary/secondary способность; 0 — нет персонажа, неизвестный ID или способность не соответствует текущему оружию.

## Поведение

- 1 описывает принятие клиентского запроса, а не успешный удар или списание ресурсов сервером. ID, не являющийся текущей primary/secondary способностью, возвращает 0 даже если есть в каталоге.
- GameActions.UsePrimaryAbility/UseSecondaryAbility проверяют бит 0x80. При выключенном бите снимают другой выбор и отправляют выбранную способность; при уже включённом отправляют ID 0 для отключения. Затем переключают бит. Возврат 1 подтверждает вызов этой клиентской ветки, включая отключение.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Разрешить имя способности — прямой скрипт

**Параметры и ход выполнения:**

- Наличие в каталоге отдельно от соответствия оружию.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Вызов по имени — функция сценария

**Параметры и ход выполнения:**

- Имя разрешается в ID и проверяется против текущего оружия.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. Неверный ID — класс сценария

**Параметры и ход выполнения:**

- Ноль находится вне каталога и возвращает 0 без активации.

## Spells / Заклинания

[Spells / Заклинания](RU-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```
