[Українська](API-UO-PlayWav) · [Русский](RU-API-UO-PlayWav) · [English](EN-API-UO-PlayWav) · [Deutsch](DE-API-UO-PlayWav) · [Français](FR-API-UO-PlayWav) · [Italiano](IT-API-UO-PlayWav) · [Español](ES-API-UO-PlayWav) · [繁體中文](ZH-TW-API-UO-PlayWav) · [日本語](JA-API-UO-PlayWav) · [한국어](KO-API-UO-PlayWav)

# UO.PlayWav

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.PlayWav(object? arg0);
```

Відтворює локальний звуковий файл.

## Параметри

- `file` - Шлях до аудіофайлу. Абсолютний шлях зберігається, відносний дозволяється від CUOEnviroment. ExecutablePath. Розширення саме не перевіряється: файл читає SoundEffect.FromStream.
- `FileName` - Шлях до аудіофайлу. Абсолютний шлях зберігається, відносний дозволяється від CUOEnviroment. ExecutablePath. Розширення саме не перевіряється: файл читає SoundEffect.FromStream.

## Повернене значення

Числовий прапор int: 1 — sound.Play() прийнятий, 0 — немає файлу, відмова відтворення або спіймана помилка. Це не завершення відтворення.

## Поведінка

- Bridge відкриває файл для читання, декодує SoundEffect.FromStream, зберігає прийняті звуки в обмеженому списку _sounds і видаляє/Dispose старі при досягненні ліміту.
- У разі неіснуючого файлу/помилки виводиться повідомлення, результат 0. Команда не чекає на закінчення звучання і не передає файл серверу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відтворює локальний звуковий файл.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge відкриває файл для читання, декодує SoundEffect.FromStream, зберігає прийняті звуки в обмеженому списку _sounds і видаляє/Dispose старі при досягненні ліміту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У разі неіснуючого файлу/помилки виводиться повідомлення, результат 0. Команда не чекає на закінчення звучання і не передає файл серверу.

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
