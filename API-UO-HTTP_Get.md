[Українська](API-UO-HTTP_Get) · [Русский](RU-API-UO-HTTP_Get) · [English](EN-API-UO-HTTP_Get) · [Deutsch](DE-API-UO-HTTP_Get) · [Français](FR-API-UO-HTTP_Get) · [Italiano](IT-API-UO-HTTP_Get) · [Español](ES-API-UO-HTTP_Get) · [繁體中文](ZH-TW-API-UO-HTTP_Get) · [日本語](JA-API-UO-HTTP_Get) · [한국어](KO-API-UO-HTTP_Get)

# UO.HTTP_Get

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

Завантажує дані по HTTP/HTTPS. Підходить для читання налаштувань зі свого сервісу чи отримання файлу; не керує ігровим підключенням та не запускає завантажений код.

## Параметри

- `URL` — Обов'язкова string: повна адреса http:// або https://. Замініть example.com на адресу свого сервісу. Гра та ігровий сервер для цього запиту не потрібні; використовується звичайне мережне підключення процесу, а не ігровий проксі профілю.
- `LStream` – необов'язковий стандартний .NET System.IO.Stream, доступний для запису: наприклад new System.IO.MemoryStream() або System.IO.File.Create(path). Без нього або з 0/null текст читається HTTP_Body(). Потік отримує вихідні байти. Для seekable-потоку колишній вміст обнулюється, а позиція до та після запису стає 0; non-seekable-потік отримує запис у поточну позицію. Створення FileStream через File.Create обнулює файл відразу; батьківський каталог має існувати. Невідповідний аргумент чи потік лише для читання відхиляється до запиту.

## Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; результат не можна використовувати як bool, ID або кількість байтів. Текст після звичайного запиту читається HTTP_Body(), двійкові дані з переданого потоку.

## Поведінка

- Остання відповідь зберігається тільки в поточному скрипті runtime. Наступний GET/POST це runtime замінює його; інші одночасно працюючі скрипти його не змінюють. Відповідь не зберігається у профіль. Якщо він потрібен після наступного запиту, заздалегідь скопіюйте тіло та заголовки у змінні.
- GET/POST чекають відповіді в потоці скрипту. Загальний термін запиту та читання тіла - 20 секунд. Зупинка скрипта скасовує очікування; HTTP_Body/HTTP_Header нічого не чекають. Все тіло завантажується в пам'ять навіть під час передачі FileStream; це не потокове завантаження великих файлів.
- Текст декодується за charset відповіді, за відсутності/невідомого кодування - UTF-8. Відповіді HTTP 4xx/5xx також читаються. При мережній помилці або таймуут клієнт пише помилку, тіло та заголовки стають порожніми; Try/Catch не замінює перевірку очікуваної відповіді. Скасування скрипта поширюється далі. Помилка локального запису файлу або неправильного аргументу може бути перехоплена Try/Catch.
- GET без потоку оновлює текст та заголовки. GET з потоком записує байти, очищає HTTP_Body та зберігає заголовки. Навіть порожня відповідь/мережева помилка замінюють вміст потоку порожніми даними: для збереження попереднього файлу спочатку скачайте в MemoryStream і перевірте дані.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати JSON-конфігурацію з перевіркою діапазону - прямий скрипт

**Параметри та порядок виконання:**

- example.com - демонстраційна адреса; замініть його своїм. System.Text.Json читає тіло відповіді і приймає тільки ціле minMana від 0 до 100. Порожній/неправильний JSON дає значення за замовчуванням 30.

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### 2. Перевірити бінарні байти перед збереженням файлу – функція сценарію

**Параметри та порядок виконання:**

- Передається стандартний System.IO.MemoryStream. Він отримує оригінальні байти відповіді; HTTP_Body стає порожнім. Існуючий download.bin замінюється лише після отримання непустих даних. Перевірка довжини не доводить правильність вмісту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

### 3. Завантажити бінарну відповідь прямо в FileStream — клас сценарію

**Параметри та порядок виконання:**

- System.IO.File.Create створює або відразу обнуляє файл; GET записує вихідні байти. Якщо пуста відповідь, файл залишиться порожнім. Для збереження попередньої версії спочатку використовуйте MemoryStream, як у попередньому сценарії. using закриває потік.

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```
