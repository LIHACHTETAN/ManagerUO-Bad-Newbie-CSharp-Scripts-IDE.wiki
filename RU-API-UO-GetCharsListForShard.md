[Українська](API-UO-GetCharsListForShard) · [Русский](RU-API-UO-GetCharsListForShard) · [English](EN-API-UO-GetCharsListForShard) · [Deutsch](DE-API-UO-GetCharsListForShard) · [Français](FR-API-UO-GetCharsListForShard) · [Italiano](IT-API-UO-GetCharsListForShard) · [Español](ES-API-UO-GetCharsListForShard) · [繁體中文](ZH-TW-API-UO-GetCharsListForShard) · [日本語](JA-API-UO-GetCharsListForShard) · [한국어](KO-API-UO-GetCharsListForShard)

# UO.GetCharsListForShard

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetCharsListForShard();
```

Возвращает известные клиенту имена персонажей текущего shard.

## Параметры

Параметров нет.

## Возвращает

Array строк. Нет известных имён и текущего персонажа — пустой массив.

## Поведение

- В менеджерской сессии читается SessionControl.Characters. В standalone сначала используются LastCharacterManager для account/server; если список пуст, читается LoginScene.Characters без пустых имён; затем используется текущий Player.Name как единственный элемент.
- Это локальные известные имена; команда не запрашивает полный список у сервера и не гарантирует свежесть кэша.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Вывести имена — прямой скрипт

**Параметры и ход выполнения:**

- Цикл работает с фактическим массивом известных имён.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Первое известное имя — функция сценария

**Параметры и ход выполнения:**

- Индекс 0 используется только для непустого массива.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Число имён — класс сценария

**Параметры и ход выполнения:**

- Размер списка не сообщает число слотов аккаунта на сервере.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
