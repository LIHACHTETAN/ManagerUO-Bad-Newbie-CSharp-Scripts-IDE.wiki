[Українська](API-UO-TargetByResource) · [Русский](RU-API-UO-TargetByResource) · [English](EN-API-UO-TargetByResource) · [Deutsch](DE-API-UO-TargetByResource) · [Français](FR-API-UO-TargetByResource) · [Italiano](IT-API-UO-TargetByResource) · [Español](ES-API-UO-TargetByResource) · [繁體中文](ZH-TW-API-UO-TargetByResource) · [日本語](JA-API-UO-TargetByResource) · [한국어](KO-API-UO-TargetByResource)

# UO.TargetByResource

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.

## Параметры

- `ObjID` — Serial/ID объекта: int, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `Resource` — Graphic/type предмета для поиска, разрешается ResolveType; это не номер поля resource из Pascal API.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- В этой реализации FindType(ResolveType(Resource), -1, 0, -1, true) ищет предмет. Если found != 0, сначала bridge.WaitTargetObject(ObjID), затем bridge.UseObject(found).
- Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Ищет предмет по graphic, готовит заданную цель и использует найденный предмет.

```csharp
UO.TargetByResource("self", "0x0E21");
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- В этой реализации FindType(ResolveType(Resource), -1, 0, -1, true) ищет предмет. Если found != 0, сначала bridge.WaitTargetObject(ObjID), затем bridge.UseObject(found).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Ничего не найдено — ничего не ставится и не используется. Команда не отправляет отдельный resource-target-пакет; scope=0 выбирает предметы с RootContainer=Player.Serial, включая содержимое инвентаря/экипировку; recursive=true передаётся bridge, но эта ветка scope0 сама использует RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
