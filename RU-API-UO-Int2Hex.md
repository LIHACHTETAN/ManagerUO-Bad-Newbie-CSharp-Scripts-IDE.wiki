[Українська](API-UO-Int2Hex) · [Русский](RU-API-UO-Int2Hex) · [English](EN-API-UO-Int2Hex) · [Deutsch](DE-API-UO-Int2Hex) · [Français](FR-API-UO-Int2Hex) · [Italiano](IT-API-UO-Int2Hex) · [Español](ES-API-UO-Int2Hex) · [繁體中文](ZH-TW-API-UO-Int2Hex) · [日本語](JA-API-UO-Int2Hex) · [한국어](KO-API-UO-Int2Hex)

# UO.Int2Hex

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
string UO.Int2Hex(object? arg0);
```

Форматирует int как hexadecimal serial-строку.

## Параметры

- `value` — int либо числовой/hex-текст; double усекается к нулю с проверкой переполнения. Не выполняется поиск алиаса объекта.

## Возвращает

string "0xXXXXXXXX": восемь hex-цифр, все 32 бита int. Отрицательное значение представлено в дополнительном коде.

## Поведение

- NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования serial.
- Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Форматирует int как hexadecimal serial-строку.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- NumberConversions.ToInt выполняет преобразование, затем ToHex использует формат X8. Например -1 даёт "0xFFFFFFFF". Неверный числовой текст вызывает ошибку; это не проверка существования serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Для представления числа достаточно конвертации; наличие объекта проверяется UO.Exists отдельно.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```
