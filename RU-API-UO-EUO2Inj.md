[Українська](API-UO-EUO2Inj) · [Русский](RU-API-UO-EUO2Inj) · [English](EN-API-UO-EUO2Inj) · [Deutsch](DE-API-UO-EUO2Inj) · [Français](FR-API-UO-EUO2Inj) · [Italiano](IT-API-UO-EUO2Inj) · [Español](ES-API-UO-EUO2Inj) · [繁體中文](ZH-TW-API-UO-EUO2Inj) · [日本語](JA-API-UO-EUO2Inj) · [한국어](KO-API-UO-EUO2Inj)

# UO.EUO2Inj

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
string UO.EUO2Inj(object? arg0);
```

Декодирует буквенную запись EasyUO по основанию 26 с A=0.

## Параметры

- `easyValue` — Строка/значение EasyUO. Буквы приводятся к верхнему регистру; небуквенные символы пропускаются.

## Возвращает

string — hex-строка Injection полученного serial.

## Поведение

- Последовательно вычисляет value=value*26+(letter-A). Аккумулятор uint работает unchecked, поэтому переполнение оборачивается по 32 битам. Пустая строка и строка без букв дают 0. Никаких объектов мира не ищет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Однобуквенное значение — прямой скрипт

**Параметры и ход выполнения:**

- B кодирует число 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

### 2. Небуквенные символы — функция сценария

**Параметры и ход выполнения:**

- Регистр не важен; дефис и восклицательный знак пропускаются.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3. Нулевая запись — класс сценария

**Параметры и ход выполнения:**

- A кодирует ноль; результат не обозначает найденный объект.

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
