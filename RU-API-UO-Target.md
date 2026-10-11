[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.

## Параметры

- `object` — Один аргумент: serial/алиас ставится через WaitTargetObject. Без аргументов — CancelTarget.
- `targetKey` — В формах 2/7 аргументов int ID target-запроса, обычно UO.TargetID(). Он передаётся прямо в пакет, не является keypress.
- `target` — Форма 2: serial/алиас либо "lasttile". Форма 7: serial объекта; "ground" оставляет serial=0.
- `targetType` — Только форма 7: протокольный тип target, обычно 0 объект, 1 tile. Приводится к byte.
- `type` — Только форма 7: graphic и мировые координаты для tile/неизвестного объекта; graphic/X/Y приводятся к ushort, Z к sbyte. Для известного entity bridge заменяет их актуальными полями entity.
- `x` — Только форма 7: graphic и мировые координаты для tile/неизвестного объекта; graphic/X/Y приводятся к ushort, Z к sbyte. Для известного entity bridge заменяет их актуальными полями entity.
- `y` — Только форма 7: graphic и мировые координаты для tile/неизвестного объекта; graphic/X/Y приводятся к ushort, Z к sbyte. Для известного entity bridge заменяет их актуальными полями entity.
- `z` — Только форма 7: graphic и мировые координаты для tile/неизвестного объекта; graphic/X/Y приводятся к ushort, Z к sbyte. Для известного entity bridge заменяет их актуальными полями entity.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Формы без аргументов/с одним идут по ExecuteLegacyManualAlias и управляют очередью. Формы 2/7 вызывают Target напрямую и отправляют Send_TargetObject, не очередь следующей цели.
- В форме 2 "lasttile" берёт graphic/X/Y/Z сохранённой tile-цели; её отсутствие выводит сообщение. Неизвестный алиас объекта тоже выводит сообщение. Форма 7 при targetType=0 пытается разрешить serial; прочие типы оставляют serial=0.
- Bridge.Target не проверяет активный cursor/совпадение targetKey; передайте актуальный ID. Не используйте старый key от предыдущего запроса. Вызов не ждёт принятия сервером.
- Явные формы 2/7 аргументов отправляют пакет напрямую: отрицательный serial становится 0, targetKey приводится к uint; эта ветка не очищает локальный cursor/очередь и не обновляет TicksTarget. TargetToObject/TargetToTile для активного прицела клиента используют другой путь.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Отменяет/ставит ожидаемую цель либо отправляет явный target-пакет.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Формы без аргументов/с одним идут по ExecuteLegacyManualAlias и управляют очередью. Формы 2/7 вызывают Target напрямую и отправляют Send_TargetObject, не очередь следующей цели.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Bridge.Target не проверяет активный cursor/совпадение targetKey; передайте актуальный ID. Не используйте старый key от предыдущего запроса. Вызов не ждёт принятия сервером.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
