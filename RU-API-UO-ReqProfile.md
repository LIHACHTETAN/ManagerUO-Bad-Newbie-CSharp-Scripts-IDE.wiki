[Українська](API-UO-ReqProfile) · [Русский](RU-API-UO-ReqProfile) · [English](EN-API-UO-ReqProfile) · [Deutsch](DE-API-UO-ReqProfile) · [Français](FR-API-UO-ReqProfile) · [Italiano](IT-API-UO-ReqProfile) · [Español](ES-API-UO-ReqProfile) · [繁體中文](ZH-TW-API-UO-ReqProfile) · [日本語](JA-API-UO-ReqProfile) · [한국어](KO-API-UO-ReqProfile)

# UO.ReqProfile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? arg0);
```

Печатает известный profile-текст персонажа.

## Параметры

- `mobile` — Необязательный serial/алиас. Без аргумента — "lasttarget". Это не локальный профиль настроек ClassicUO.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.
- Для значения string используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Печатает известный profile-текст персонажа.

```csharp
UO.ReqProfile();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias вызывает GetProfile, затем SystemMessage. Bridge.GetProfile отправляет RequestProfile, затем до 3 секунд проверяет CharacterPanels.Profile.CurrentText с паузами 25 ms. Уже имеющийся текст может вернуться сразу; при timeout выводит сообщение и даёт пустую строку. Эта команда печатает текст, но не возвращает его.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ReqProfile("self");
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Для значения string используйте UO.GetProfile. Наличие текста не является доказательством успешного переименования или статуса персонажа.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
