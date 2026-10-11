[Українська](API-UO-Inj2EUO) · [Русский](RU-API-UO-Inj2EUO) · [English](EN-API-UO-Inj2EUO) · [Deutsch](DE-API-UO-Inj2EUO) · [Français](FR-API-UO-Inj2EUO) · [Italiano](IT-API-UO-Inj2EUO) · [Español](ES-API-UO-Inj2EUO) · [繁體中文](ZH-TW-API-UO-Inj2EUO) · [日本語](JA-API-UO-Inj2EUO) · [한국어](KO-API-UO-Inj2EUO)

# UO.Inj2EUO

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
string UO.Inj2EUO(object? arg0);
```

Кодирует 32-битное число serial буквами A..Z для EasyUO.

## Параметры

- `serialValue` — Число через NumberConversions.ToInt, затем unsigned uint с сохранением битов. Для алиаса сначала получите GetSerial/Hex2Int.

## Возвращает

string — обычные цифры основания 26 с A=0..Z=25. Ноль даёт "A". Это не hex и не имя объекта.

## Поведение

- Алгоритм вставляет слева букву A + value % 26 и делит uint на 26 до нуля. Это собственная конвертация проекта, не Excel A1-номер колонки.
- EUO2Inj выполняет обратную конвертацию в hex-строку. Кодирование не создаёт объект и не запрашивает его у клиента.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Кодирует 32-битное число serial буквами A..Z для EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Алгоритм вставляет слева букву A + value % 26 и делит uint на 26 до нуля. Это собственная конвертация проекта, не Excel A1-номер колонки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- EUO2Inj выполняет обратную конвертацию в hex-строку. Кодирование не создаёт объект и не запрашивает его у клиента.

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```
