[Українська](API-UO-SetRec) · [Русский](RU-API-UO-SetRec) · [English](EN-API-UO-SetRec) · [Deutsch](DE-API-UO-SetRec) · [Français](FR-API-UO-SetRec) · [Italiano](IT-API-UO-SetRec) · [Español](ES-API-UO-SetRec) · [繁體中文](ZH-TW-API-UO-SetRec) · [日本語](JA-API-UO-SetRec) · [한국어](KO-API-UO-SetRec)

# UO.SetRec

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.SetRec();
```

Готовит запись следующей legacy-команды UO.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias очищает state.RecordedAction и задаёт recordNextLegacyAction=true. Следующий вызов того же legacy-dispatcher, кроме SetRec/UseRec, сериализует имя и аргументы до выполнения команды, затем снимает флаг.
- Это не запись всех действий мышью, любых UO getters или серверных событий. Повторяет только одну команду поддерживаемого legacy-dispatcher. Старое сохранение стирается сразу.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.
- Запись сохраняет виды аргументов int, double, string, рекурсивный Array и void. Другие Object записываются как текст ToString; живой объект/handle при повторе не восстанавливается.
- RecordedAction — общее состояние профиля, а recordNextLegacyAction/replayingLegacyAction — private-поля этого InjectionApiUO. Только этот экземпляр записывает свой следующий legacy-вызов. Другой скрипт может очистить или повторить общую запись, но не расходует флаг ожидания записи этого экземпляра.
- Зарегистрирована только SetRec() строго без аргументов. Она сразу очищает RecordedAction, поэтому remain() возвращает 0 до записи последующего legacy-действия этим экземпляром; включение ожидания записи само не создаёт сохранённое действие. remain() только читает и не расходует флаг ожидания.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Готовит запись следующей legacy-команды UO.

```csharp
UO.SetRec();
UO.Light(15);
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias очищает state.RecordedAction и задаёт recordNextLegacyAction=true. Следующий вызов того же legacy-dispatcher, кроме SetRec/UseRec, сериализует имя и аргументы до выполнения команды, затем снимает флаг.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это не запись всех действий мышью, любых UO getters или серверных событий. Повторяет только одну команду поддерживаемого legacy-dispatcher. Старое сохранение стирается сразу.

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```
