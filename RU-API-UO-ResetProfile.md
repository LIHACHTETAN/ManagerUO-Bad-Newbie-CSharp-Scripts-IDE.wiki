[Українська](API-UO-ResetProfile) · [Русский](RU-API-UO-ResetProfile) · [English](EN-API-UO-ResetProfile) · [Deutsch](DE-API-UO-ResetProfile) · [Français](FR-API-UO-ResetProfile) · [Italiano](IT-API-UO-ResetProfile) · [Español](ES-API-UO-ResetProfile) · [繁體中文](ZH-TW-API-UO-ResetProfile) · [日本語](JA-API-UO-ResetProfile) · [한국어](KO-API-UO-ResetProfile)

# UO.ResetProfile

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.ResetProfile();
```

Сбрасывает активный профиль к значениям по умолчанию.

## Параметры

Параметров нет.

## Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ResetProfile вызывает ProfileManager.ResetCurrentProfileToDefault; если активного профиля нет, выводится ошибка. Меняет локальные настройки, поэтому сохранённые пользовательские значения могут быть потеряны.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сбрасывает активный профиль к значениям по умолчанию.

```csharp
UO.ResetProfile();
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ResetProfile вызывает ProfileManager.ResetCurrentProfileToDefault; если активного профиля нет, выводится ошибка. Меняет локальные настройки, поэтому сохранённые пользовательские значения могут быть потеряны.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```
