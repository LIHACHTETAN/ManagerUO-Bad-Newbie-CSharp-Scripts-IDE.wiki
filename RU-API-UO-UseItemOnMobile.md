[Українська](API-UO-UseItemOnMobile) · [Русский](RU-API-UO-UseItemOnMobile) · [English](EN-API-UO-UseItemOnMobile) · [Deutsch](DE-API-UO-UseItemOnMobile) · [Français](FR-API-UO-UseItemOnMobile) · [Italiano](IT-API-UO-UseItemOnMobile) · [Español](ES-API-UO-UseItemOnMobile) · [繁體中文](ZH-TW-API-UO-UseItemOnMobile) · [日本語](JA-API-UO-UseItemOnMobile) · [한국어](KO-API-UO-UseItemOnMobile)

# UO.UseItemOnMobile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.UseItemOnMobile(object? arg0, object? arg1);
```

Готовит цель персонажа и использует предмет.

## Параметры

- `ItemSerial` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `TargetSerial` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteClientApiCompatibility сначала вызывает bridge.WaitTargetObject(TargetSerial), затем bridge.UseObject(ItemSerial). Аргументы не переставляются. Эти прямые bridge-вызовы не обновляют runtime TicksTarget/TicksUse.
- Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость действия.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Готовит цель персонажа и использует предмет.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteClientApiCompatibility сначала вызывает bridge.WaitTargetObject(TargetSerial), затем bridge.UseObject(ItemSerial). Аргументы не переставляются. Эти прямые bridge-вызовы не обновляют runtime TicksTarget/TicksUse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не проверяет тип цели/предмета и не ждёт cursor. Подготовка цели раньше использования предотвращает пропуск быстро пришедшего target, но сервер всё равно определяет допустимость действия.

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
