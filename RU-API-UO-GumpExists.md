[Українська](API-UO-GumpExists) · [Русский](RU-API-UO-GumpExists) · [English](EN-API-UO-GumpExists) · [Deutsch](DE-API-UO-GumpExists) · [Français](FR-API-UO-GumpExists) · [Italiano](IT-API-UO-GumpExists) · [Español](ES-API-UO-GumpExists) · [繁體中文](ZH-TW-API-UO-GumpExists) · [日本語](JA-API-UO-GumpExists) · [한국어](KO-API-UO-GumpExists)

# UO.GumpExists

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

Проверяет наличие серверного гампа по одному селектору или точной паре serial/GumpID.

## Параметры

- `id` — Одноаргументная форма: числовой serial, GumpID либо индекс с 0. -1 здесь не выбирает последний гамп.
- `firstId` — Двухаргументная форма: числовой 32-битный serial, включая отрицательный int со старшим битом.
- `secondId` — Двухаргументная форма: точный 32-битный GumpID. 0 — точное число, не wildcard. Только -1 переключает обратно на одноаргументную проверку firstId как serial/GumpID/индекса.

## Возвращает

int — 1, если соответствующее окно существует сейчас; 0 иначе. Не возвращает индекс, serial или число совпадений.

## Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Проверка не выбирает окно и не резервирует его. Пара ID проверяется целиком; ID со старшим битом не отключает фильтр.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Проверить известный ID — прямой скрипт

**Параметры и ход выполнения:**

- 0x87654321 — искомый GumpID либо serial. Один аргумент не различает эти пространства ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

### 2. Проверить точную пару — функция сценария

**Параметры и ход выполнения:**

- Первое число — serial, второе — GumpID. Оба отрицательны в знаковом int, но сравнение сохраняет все 32 бита.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Проверить сохранённые идентификаторы — класс сценария

**Параметры и ход выполнения:**

- info[0]/info[1] принадлежат одному снимку. exists=1 означает наличие пары сейчас; повторно открытое окно с той же парой не отличается от прежнего.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
