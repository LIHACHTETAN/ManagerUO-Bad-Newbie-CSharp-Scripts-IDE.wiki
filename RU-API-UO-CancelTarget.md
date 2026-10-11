[Українська](API-UO-CancelTarget) · [Русский](RU-API-UO-CancelTarget) · [English](EN-API-UO-CancelTarget) · [Deutsch](DE-API-UO-CancelTarget) · [Français](FR-API-UO-CancelTarget) · [Italiano](IT-API-UO-CancelTarget) · [Español](ES-API-UO-CancelTarget) · [繁體中文](ZH-TW-API-UO-CancelTarget) · [日本語](JA-API-UO-CancelTarget) · [한국어](KO-API-UO-CancelTarget)

# UO.CancelTarget

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.CancelTarget();
```

Отменяет активный курсор и очищает подготовленные ответы на прицел.

## Параметры

Параметров нет.

## Возвращает

void — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата object? у совместимых форм не меняет фактический результат void.

## Поведение

- Уже отправленные серверу ответы не отзываются.
- Локальный callback-прицел получает отмену; для активного серверного прицела отправляется отмена цели.
- Очередь общая для клиента: её очистка относится к подготовленным ответам всех процедур.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Снять подготовку — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет.
- Отложенный ответ на self удаляется.

```csharp
UO.WaitTargetSelf();
UO.CancelTarget();
```

### 2. Заменить ранее подготовленную точку — функция сценария

**Параметры и ход выполнения:**

- 1445/1690/0 — пример новой точки мира.
- Старые ответы убираются до постановки новой цели.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

### 3. Отказаться после тайм-аута — класс сценария

**Параметры и ход выполнения:**

- UO.Wait=1000 мс — ограничение этого примера.
- Проверяется оставшаяся очередь, а не успешность навыка. При отсутствии серверного прицела следующая посторонняя команда не получит старый ответ.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
