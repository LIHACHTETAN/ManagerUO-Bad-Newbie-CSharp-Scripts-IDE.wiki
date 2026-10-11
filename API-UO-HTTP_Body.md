[Українська](API-UO-HTTP_Body) · [Русский](RU-API-UO-HTTP_Body) · [English](EN-API-UO-HTTP_Body) · [Deutsch](DE-API-UO-HTTP_Body) · [Français](FR-API-UO-HTTP_Body) · [Italiano](IT-API-UO-HTTP_Body) · [Español](ES-API-UO-HTTP_Body) · [繁體中文](ZH-TW-API-UO-HTTP_Body) · [日本語](JA-API-UO-HTTP_Body) · [한국어](KO-API-UO-HTTP_Body)

# UO.HTTP_Body

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.HTTP_Body();
```

Читає текст останнього HTTP-відповіді цього скрипта. Наприклад, після HTTP_Get можна розібрати JSON з налаштуваннями або порівняти відповідь свого сервісу з очікуваним рядком. Саме читання не звертається до мережі.

## Параметри

Параметрів немає.

## Повернене значення

string - збережений текст. До першого запиту цього runtime, після GET в потік і після мережевої помилки — порожній рядок. Порожнє тіло також буває у нормальної відповіді, наприклад HTTP 204. Не порівнюйте результат із true/false як ознака доставки.

## Поведінка

- Остання відповідь зберігається тільки в поточному скрипті runtime. Наступний GET/POST це runtime замінює його; інші одночасно працюючі скрипти його не змінюють. Відповідь не зберігається у профіль. Якщо він потрібен після наступного запиту, заздалегідь скопіюйте тіло та заголовки у змінні.
- GET/POST чекають відповіді в потоці скрипту. Загальний термін запиту та читання тіла - 20 секунд. Зупинка скрипта скасовує очікування; HTTP_Body/HTTP_Header нічого не чекають. Все тіло завантажується в пам'ять навіть під час передачі FileStream; це не потокове завантаження великих файлів.
- Текст декодується за charset відповіді, за відсутності/невідомого кодування - UTF-8. Відповіді HTTP 4xx/5xx також читаються. При мережній помилці або таймуут клієнт пише помилку, тіло та заголовки стають порожніми; Try/Catch не замінює перевірку очікуваної відповіді. Скасування скрипта поширюється далі. Помилка локального запису файлу або неправильного аргументу може бути перехоплена Try/Catch.
- HTTP_Body тільки читає останній буфер: не повторює запит, не очищає відповідь та не видає дані іншого скрипту. Після двійкового GET використовуйте MemoryStream.ToArray() або збережений файл, а не цей текстовий буфер.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Дозволити дію лише за очікуваного тексту — прямий скрипт

**Параметри та порядок виконання:**

- Сервіс повинен повернути allow. Інша відповідь, включаючи порожню, дає false. Приклад лише обчислює дозвіл; не запускає рух чи бій.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Зібрати опис із двох відповідей — функція сценарію

**Параметри та порядок виконання:**

- Спочатку зберігається назва маршруту, потім запитується опис. Без routeName другий GET замінив би першу відповідь.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

### 3. Відокремити бінарний потік від текстового буфера – клас сценарію.

**Параметри та порядок виконання:**

- Після GET з System.IO.MemoryStream байти знаходяться в потоці, а HTTP_Body порожній. Це діє і для коректної бінарної відповіді; порожній текст означає відсутність байтів.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```
