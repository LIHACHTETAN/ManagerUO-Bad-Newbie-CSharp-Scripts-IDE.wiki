[Українська](API-UO-Snap) · [Русский](RU-API-UO-Snap) · [English](EN-API-UO-Snap) · [Deutsch](DE-API-UO-Snap) · [Français](FR-API-UO-Snap) · [Italiano](IT-API-UO-Snap) · [Español](ES-API-UO-Snap) · [繁體中文](ZH-TW-API-UO-Snap) · [日本語](JA-API-UO-Snap) · [한국어](KO-API-UO-Snap)

# UO.Snap

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
```

Зберігає фотографію графічного вікна клієнта.

## Параметри

- `name` — Необов'язкове ім'я файлу. .jpg/.jpeg вибирає JPEG, інше/відсутність - PNG. Каталоги з імені видаляються; використовується лише базове ім'я.
- `file` — Необов'язкове ім'я файлу. .jpg/.jpeg вибирає JPEG, інше/відсутність - PNG. Каталоги з імені видаляються; використовується лише базове ім'я.
- `quality` — Необов'язковий int, за умовчанням 100, обмежується 1..100. Впливає на JPEG; PNG не використовує lossy quality.
- `includeUI` — Необов'язковий bool, за замовчуванням true. false малює світ/освітлення без UI.

## Повернене значення

Числовий прапор int: 1 – файл знімка збережений, 0 – помилка захоплення/запису. Без графічного вікна RequireGameView кидає помилку до TakeScreenshot.

## Поведінка

- TakeScreenshot пише в ExecutablePath/Data/Client/Screenshots, очищає неприпустимі символи імені, вибирає автоматично ім'я за датою при порожньому, додає _2/_3 при існуючому файлі. Довільний абсолютний шлях не використовується.
- З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot логуються і дають 0.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Зберігає фотографію графічного вікна клієнта.

```csharp
UO.Print(UO.Snap());
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- TakeScreenshot пише в ExecutablePath/Data/Client/Screenshots, очищає неприпустимі символи імені, вибирає автоматично ім'я за датою при порожньому, додає _2/_3 при існуючому файлі. Довільний абсолютний шлях не використовується.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- З UI читає backbuffer; без UI створює RenderTarget2D та рендерит світ. JPEG тимчасово задає FNA_GRAPHICS_JPEG_SAVE_QUALITY з відновленням; PNG SaveAsPng. Помилки всередині TakeScreenshot логуються і дають 0.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```
