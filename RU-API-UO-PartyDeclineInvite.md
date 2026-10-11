[Українська](API-UO-PartyDeclineInvite) · [Русский](RU-API-UO-PartyDeclineInvite) · [English](EN-API-UO-PartyDeclineInvite) · [Deutsch](DE-API-UO-PartyDeclineInvite) · [Français](FR-API-UO-PartyDeclineInvite) · [Italiano](IT-API-UO-PartyDeclineInvite) · [Español](ES-API-UO-PartyDeclineInvite) · [繁體中文](ZH-TW-API-UO-PartyDeclineInvite) · [日本語](JA-API-UO-PartyDeclineInvite) · [한국어](KO-API-UO-PartyDeclineInvite)

# UO.PartyDeclineInvite

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.PartyDeclineInvite();
```

Отклоняет сохранённое приглашение в группу.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Отклоняет сохранённое приглашение в группу.

```csharp
UO.PartyDeclineInvite();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```
