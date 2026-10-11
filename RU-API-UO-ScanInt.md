[Українська](API-UO-ScanInt) · [Русский](RU-API-UO-ScanInt) · [English](EN-API-UO-ScanInt) · [Deutsch](DE-API-UO-ScanInt) · [Français](FR-API-UO-ScanInt) · [Italiano](IT-API-UO-ScanInt) · [Español](ES-API-UO-ScanInt) · [繁體中文](ZH-TW-API-UO-ScanInt) · [日本語](JA-API-UO-ScanInt) · [한국어](KO-API-UO-ScanInt)

# UO.ScanInt

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

Находит первое подписанное double/hex-число в строке, начиная с позиции.

## Параметры

- `textValue` — Текст через ToString. Ищется первое совпадение регулярного выражения [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — int, нулевая позиция UTF-16. Ограничивается до 0..text.Length; не индекс от 1.

## Возвращает

int — первое распознанное 32-битное число. Нет совпадения или число не помещается — 0; настоящий ноль также даёт 0.

## Поведение

- Regex.Match применяется к Substring(start). Если первое совпадение не удаётся преобразовать TryStr2Int, следующие числа не ищутся. Дробная часть, например .5, не входит в числовой токен.
- Отрицательный start становится 0, start за концом строки — text.Length и результат 0. Исходная строка не меняется.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Находит первое подписанное double/hex-число в строке, начиная с позиции.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Regex.Match применяется к Substring(start). Если первое совпадение не удаётся преобразовать TryStr2Int, следующие числа не ищутся. Дробная часть, например .5, не входит в числовой токен.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Отрицательный start становится 0, start за концом строки — text.Length и результат 0. Исходная строка не меняется.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```
