[Українська](API-UO-PlayWav) · [Русский](RU-API-UO-PlayWav) · [English](EN-API-UO-PlayWav) · [Deutsch](DE-API-UO-PlayWav) · [Français](FR-API-UO-PlayWav) · [Italiano](IT-API-UO-PlayWav) · [Español](ES-API-UO-PlayWav) · [繁體中文](ZH-TW-API-UO-PlayWav) · [日本語](JA-API-UO-PlayWav) · [한국어](KO-API-UO-PlayWav)

# UO.PlayWav

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.PlayWav(object? arg0);
```

Воспроизводит локальный звуковой файл.

## Параметры

- `file` — Путь к аудиофайлу. Абсолютный путь сохраняется, относительный разрешается от CUOEnviroment.ExecutablePath. Расширение само не проверяется: файл читает SoundEffect.FromStream.
- `FileName` — Путь к аудиофайлу. Абсолютный путь сохраняется, относительный разрешается от CUOEnviroment.ExecutablePath. Расширение само не проверяется: файл читает SoundEffect.FromStream.

## Возвращает

Числовой флаг int: 1 — sound.Play() принят, 0 — нет файла, отказ воспроизведения или пойманная ошибка. Это не завершение воспроизведения.

## Поведение

- Bridge открывает файл для чтения, декодирует SoundEffect.FromStream, хранит принятые звуки в ограниченном _sounds списке и удаляет/Dispose старые при достижении лимита.
- При несуществующем файле/ошибке выводится сообщение, результат 0. Команда не ждёт окончания звучания и не передаёт файл серверу.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Воспроизводит локальный звуковой файл.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge открывает файл для чтения, декодирует SoundEffect.FromStream, хранит принятые звуки в ограниченном _sounds списке и удаляет/Dispose старые при достижении лимита.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- При несуществующем файле/ошибке выводится сообщение, результат 0. Команда не ждёт окончания звучания и не передаёт файл серверу.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
