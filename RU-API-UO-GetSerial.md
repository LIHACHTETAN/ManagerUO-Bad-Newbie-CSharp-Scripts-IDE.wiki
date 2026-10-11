[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

Разрешает имя объекта в его serial и форматирует serial как hex-строку.

## Параметры

- `id` — Необязательная строка: стандартный алиас, имя AddObject или числовой текст (десятичный/hex). Без аргумента используется serial текущего персонажа.

## Возвращает

string вида "0x40001234" — уникальный serial/ID объекта, восемь hex-цифр после 0x. Неразрешённое имя даёт "0x00000000". Это не type. Числовой текст форматируется даже если такой объект не загружен; GetSerial сам по себе не проверяет Exists.

## Поведение

- Имена алиасов читаются из текущего состояния скрипта/клиента. Сохранённая строка serial не меняется автоматически, если алиас впоследствии указывает на другой объект.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Получить ID своего персонажа — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет, выбран self.
- serial — hex-строка. Значение 0x00000000 означает отсутствие serial персонажа.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2. Безопасно использовать последнее выбранное имя — функция сценария

**Параметры и ход выполнения:**

- id="lasttarget" разрешается в serial последней цели.
- Exists проверяет наличие объекта, GetName читает его известное клиенту имя.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Сравнить числовые представления — класс сценария

**Параметры и ход выполнения:**

- id — строка с десятичным serial 1073746484.
- Результат 0x40001234 показывает форматирование. Это пример числа, он не создаёт объект и не гарантирует его наличие.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```
