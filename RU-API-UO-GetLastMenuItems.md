[Українська](API-UO-GetLastMenuItems) · [Русский](RU-API-UO-GetLastMenuItems) · [English](EN-API-UO-GetLastMenuItems) · [Deutsch](DE-API-UO-GetLastMenuItems) · [Français](FR-API-UO-GetLastMenuItems) · [Italiano](IT-API-UO-GetLastMenuItems) · [Español](ES-API-UO-GetLastMenuItems) · [繁體中文](ZH-TW-API-UO-GetLastMenuItems) · [日本語](JA-API-UO-GetLastMenuItems) · [한국어](KO-API-UO-GetLastMenuItems)

# UO.GetLastMenuItems

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.GetLastMenuItems();
```

Читает пункты уже открытого старого серверного меню.

## Параметры

Параметров нет.

## Возвращает

Array строк. Строки имён/описаний пунктов GetYokoItems. Отсутствующее подходящее меню даёт пустой массив.

## Поведение

- Выбирается последнее меню снимка ServerMenus. Команда не открывает меню, не ставит hook и не выбирает пункт. Это не контекстное меню и не обычный серверный gump.
- Порядок соответствует пунктам модели. Список является снимком; последующие изменения меню не обновляют сохранённый массив.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Вывести все пункты — прямой скрипт

**Параметры и ход выполнения:**

- Пустой массив безопасно обрабатывается циклом.

```csharp
var items = UO.GetLastMenuItems();
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Первый пункт — функция сценария

**Параметры и ход выполнения:**

- Индекс 0 читается только после проверки размера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetLastMenuItems();
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Сохранить снимок перед закрытием — класс сценария

**Параметры и ход выполнения:**

- Массив остаётся доступен после отмены серверного меню.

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
        var items = UO.GetLastMenuItems();
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
