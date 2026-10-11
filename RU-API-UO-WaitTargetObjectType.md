[Українська](API-UO-WaitTargetObjectType) · [Русский](RU-API-UO-WaitTargetObjectType) · [English](EN-API-UO-WaitTargetObjectType) · [Deutsch](DE-API-UO-WaitTargetObjectType) · [Français](FR-API-UO-WaitTargetObjectType) · [Italiano](IT-API-UO-WaitTargetObjectType) · [Español](ES-API-UO-WaitTargetObjectType) · [繁體中文](ZH-TW-API-UO-WaitTargetObjectType) · [日本語](JA-API-UO-WaitTargetObjectType) · [한국어](KO-API-UO-WaitTargetObjectType)

# UO.WaitTargetObjectType

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.WaitTargetObjectType(object? arg0, object? arg1);
void UO.WaitTargetObjectType(object? arg0, object? arg1, object? arg2);
```

Готовит две последовательные цели: заданный объект и найденный предмет на земле.

## Параметры

- `id` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `type` — Graphic/type второго предмета, int/hex/именованный type.
- `color` — Необязательный hue второго предмета; -1 по умолчанию любой.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Разрешает первый serial через GetObject; второй ищет FindType(type,color,1,-1,false). Если оба положительные, вызывает bridge.WaitTargetObject(first,second). Порядок целей сохраняется.
- Если хотя бы одна цель отсутствует/неположительная — сообщение и CancelNextTarget, обе цели не ставятся. Ветка не обновляет TicksTarget и не использует предмет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Готовит две последовательные цели: заданный объект и найденный предмет на земле.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Разрешает первый serial через GetObject; второй ищет FindType(type,color,1,-1,false). Если оба положительные, вызывает bridge.WaitTargetObject(first,second). Порядок целей сохраняется.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Если хотя бы одна цель отсутствует/неположительная — сообщение и CancelNextTarget, обе цели не ставятся. Ветка не обновляет TicksTarget и не использует предмет.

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
