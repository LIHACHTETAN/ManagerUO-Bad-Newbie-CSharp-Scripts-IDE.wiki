[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetActiveAbility();
```

Читает имя активированной боевой способности своего персонажа.

## Параметры

Параметров нет.

## Возвращает

string — английское имя активированной способности, например Armor Ignore. Строка "0", если ни одна способность не активирована или персонаж отсутствует. Это не int 0, не ID способности и не подтверждение успешного удара.

## Поведение

- Читаются флаги PrimaryAbility/SecondaryAbility текущего персонажа. Если активны оба, выбирается первичная способность. Флаг активности исключается из номера перед поиском имени.
- Данные читаются локально; сам getter не активирует способность и не расходует ману. После атаки сервер может снять активацию.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Показать активную способность — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет; читается персонаж текущего клиента.
- При отсутствии активации печатается строка 0.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2. Активировать первичную способность только при отсутствии активной — функция сценария

**Параметры и ход выполнения:**

- Сравнение выполняется со строкой 0. UsePrimaryAbility вызывается отдельно.
- Это запрос активации, а не доказательство успешного удара. Доступность зависит от оружия и правил сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Преобразовать имя в ID способности — класс сценария

**Параметры и ход выполнения:**

- GetAbilityID получает имя, возвращённое getter.
- ID способности не является serial оружия или персонажа. Сначала исключается отсутствие активной способности.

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
