[Українська](API-UO-GetAbilityID) · [Русский](RU-API-UO-GetAbilityID) · [English](EN-API-UO-GetAbilityID) · [Deutsch](DE-API-UO-GetAbilityID) · [Français](FR-API-UO-GetAbilityID) · [Italiano](IT-API-UO-GetAbilityID) · [Español](ES-API-UO-GetAbilityID) · [繁體中文](ZH-TW-API-UO-GetAbilityID) · [日本語](JA-API-UO-GetAbilityID) · [한국어](KO-API-UO-GetAbilityID)

# UO.GetAbilityID

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.GetAbilityID(object? arg0);
```

Разрешает имя способности оружия или числовую строку в ID каталога клиента.

## Параметры

- `abilityName` — string: имя AbilityData, имя enum Ability или десятичный ID. Пробелы/пунктуация удаляются при сравнении имён, регистр не учитывается.

## Возвращает

int 1..AbilityData.Abilities.Length — известная способность; 0 — неизвестное имя, пустая нормализованная строка или числовой ID вне каталога.

## Поведение

- ResolveClassicUOAbilityId сначала разбирает десятичный int, затем сравнивает нормализованные имена каталога и enum. Команда не активирует способность и не проверяет соответствие текущему оружию.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Разрешить имя — прямой скрипт

**Параметры и ход выполнения:**

- Число обозначает ID каталога, а не применение способности.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

### 2. Числовая строка — функция сценария

**Параметры и ход выполнения:**

- Строка 1 проходит числовой путь резолвера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

### 3. Неизвестное имя — класс сценария

**Параметры и ход выполнения:**

- Отсутствующее имя возвращает 0.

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
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```
