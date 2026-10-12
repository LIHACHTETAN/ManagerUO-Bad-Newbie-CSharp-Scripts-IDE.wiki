[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP-запити та зовнішні повідомлення

[Головна](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [Команди UO](UO-API-by-Topic) · [За абеткою](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Мови](Languages)

Надсилання HTTP-запитів і читання відповіді: коду стану, заголовків та тексту. Для повідомлень у Telegram, Discord і Viber є команда Messenger.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| GET-запит | [UO.HTTP_Get](UO-Topic-http#uo-http_get) |
| POST-запит | [UO.HTTP_Post](UO-Topic-http#uo-http_post) |
| Заголовки відповіді | [UO.HTTP_Header](UO-Topic-http#uo-http_header) |
| Текст відповіді | [UO.HTTP_Body](UO-Topic-http#uo-http_body) |
| Зовнішні повідомлення | [UO.Messenger](UO-Topic-http#uo-messenger) - Telegram, Discord та Viber |

<a id="все-команды-темы"></a>
## Усі команди теми

### HTTP-запити

[UO.HTTP_Get](UO-Topic-http#uo-http_get) · [UO.HTTP_Post](UO-Topic-http#uo-http_post) · [UO.HTTP_Header](UO-Topic-http#uo-http_header) · [UO.HTTP_Body](UO-Topic-http#uo-http_body)

## Приклади на тему

Нижче наведено короткі приклади. У повному описі кожної команди є параметри, результат, обмеження та кілька самостійних скриптів: прямий код, варіант із функцією та варіант із класом.

### UO.HTTP_Get

[Параметри, результат та всі сценарії](UO-Topic-http#uo-http_get)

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

### UO.HTTP_Body

[Параметри, результат та всі сценарії](UO-Topic-http#uo-http_body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

## Повний опис команд

---

<a name="uo-http_body"></a>
## UO.HTTP_Body

[Українська](UO-Topic-http#uo-http_body) · [Русский](RU-UO-Topic-http#uo-http_body) · [English](EN-UO-Topic-http#uo-http_body) · [Deutsch](DE-UO-Topic-http#uo-http_body) · [Français](FR-UO-Topic-http#uo-http_body) · [Italiano](IT-UO-Topic-http#uo-http_body) · [Español](ES-UO-Topic-http#uo-http_body) · [繁體中文](ZH-TW-UO-Topic-http#uo-http_body) · [日本語](JA-UO-Topic-http#uo-http_body) · [한국어](KO-UO-Topic-http#uo-http_body)

<a name="uo-http_body-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.HTTP_Body();
```

Читає текст останнього HTTP-відповіді цього скрипта. Наприклад, після HTTP_Get можна розібрати JSON з налаштуваннями або порівняти відповідь свого сервісу з очікуваним рядком. Саме читання не звертається до мережі.

<a name="uo-http_body-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-http_body-повернене-значення"></a>
### Повернене значення

string - збережений текст. До першого запиту цього runtime, після GET в потік і після мережевої помилки — порожній рядок. Порожнє тіло також буває у нормальної відповіді, наприклад HTTP 204. Не порівнюйте результат із true/false як ознака доставки.

<a name="uo-http_body-поведінка"></a>
### Поведінка

- Остання відповідь зберігається тільки в поточному скрипті runtime. Наступний GET/POST це runtime замінює його; інші одночасно працюючі скрипти його не змінюють. Відповідь не зберігається у профіль. Якщо він потрібен після наступного запиту, заздалегідь скопіюйте тіло та заголовки у змінні.
- GET/POST чекають відповіді в потоці скрипту. Загальний термін запиту та читання тіла - 20 секунд. Зупинка скрипта скасовує очікування; HTTP_Body/HTTP_Header нічого не чекають. Все тіло завантажується в пам'ять навіть під час передачі FileStream; це не потокове завантаження великих файлів.
- Текст декодується за charset відповіді, за відсутності/невідомого кодування - UTF-8. Відповіді HTTP 4xx/5xx також читаються. При мережній помилці або таймуут клієнт пише помилку, тіло та заголовки стають порожніми; Try/Catch не замінює перевірку очікуваної відповіді. Скасування скрипта поширюється далі. Помилка локального запису файлу або неправильного аргументу може бути перехоплена Try/Catch.
- HTTP_Body тільки читає останній буфер: не повторює запит, не очищає відповідь та не видає дані іншого скрипту. Після двійкового GET використовуйте MemoryStream.ToArray() або збережений файл, а не цей текстовий буфер.

<a name="uo-http_body-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-http_body-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Body();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-http_body-1-дозволити-дію-лише-за-очікуваного-тексту--прямий-скрипт"></a>
#### 1. Дозволити дію лише за очікуваного тексту — прямий скрипт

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

<a name="uo-http_body-2-зібрати-опис-із-двох-відповідей--функція-сценарію"></a>
#### 2. Зібрати опис із двох відповідей — функція сценарію

**Параметри та порядок виконання:**

- Спочатку зберігається назва маршруту, потім запитується опис. Без routeName другий GET замінив би першу відповідь.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

<a name="uo-http_body-3-відокремити-бінарний-потік-від-текстового-буфера--клас-сценарію"></a>
#### 3. Відокремити бінарний потік від текстового буфера – клас сценарію.

**Параметри та порядок виконання:**

- Після GET з System.IO.MemoryStream байти знаходяться в потоці, а HTTP_Body порожній. Це діє і для коректної бінарної відповіді; порожній текст означає відсутність байтів.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-http_body-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-http_body-uohttp_body--uohttp_body"></a>
#### `UO.HTTP_Body()` — `UO.HTTP_Body()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-2#helper-2ea1efdd7dc33b9b).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-http_get"></a>
## UO.HTTP_Get

[Українська](UO-Topic-http#uo-http_get) · [Русский](RU-UO-Topic-http#uo-http_get) · [English](EN-UO-Topic-http#uo-http_get) · [Deutsch](DE-UO-Topic-http#uo-http_get) · [Français](FR-UO-Topic-http#uo-http_get) · [Italiano](IT-UO-Topic-http#uo-http_get) · [Español](ES-UO-Topic-http#uo-http_get) · [繁體中文](ZH-TW-UO-Topic-http#uo-http_get) · [日本語](JA-UO-Topic-http#uo-http_get) · [한국어](KO-UO-Topic-http#uo-http_get)

<a name="uo-http_get-c-сигнатури"></a>
### C#-сигнатури

```csharp
void UO.HTTP_Get(object? url);
void UO.HTTP_Get(object? url, object? lStream);
```

Завантажує дані по HTTP/HTTPS. Підходить для читання налаштувань зі свого сервісу чи отримання файлу; не керує ігровим підключенням та не запускає завантажений код.

<a name="uo-http_get-параметри"></a>
### Параметри

- `url` — Обов'язкова string: повна адреса http:// або https://. Замініть example.com на адресу свого сервісу. Гра та ігровий сервер для цього запиту не потрібні; використовується звичайне мережне підключення процесу, а не ігровий проксі профілю.
- `lStream` – необов'язковий стандартний .NET System.IO.Stream, доступний для запису: наприклад new System.IO.MemoryStream() або System.IO.File.Create(path). Без нього або з 0/null текст читається HTTP_Body(). Потік отримує вихідні байти. Для seekable-потоку колишній вміст обнулюється, а позиція до та після запису стає 0; non-seekable-потік отримує запис у поточну позицію. Створення FileStream через File.Create обнулює файл відразу; батьківський каталог має існувати. Невідповідний аргумент чи потік лише для читання відхиляється до запиту.

<a name="uo-http_get-повернене-значення"></a>
### Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; результат не можна використовувати як bool, ID або кількість байтів. Текст після звичайного запиту читається HTTP_Body(), двійкові дані з переданого потоку.

<a name="uo-http_get-поведінка"></a>
### Поведінка

- Остання відповідь зберігається тільки в поточному скрипті runtime. Наступний GET/POST це runtime замінює його; інші одночасно працюючі скрипти його не змінюють. Відповідь не зберігається у профіль. Якщо він потрібен після наступного запиту, заздалегідь скопіюйте тіло та заголовки у змінні.
- GET/POST чекають відповіді в потоці скрипту. Загальний термін запиту та читання тіла - 20 секунд. Зупинка скрипта скасовує очікування; HTTP_Body/HTTP_Header нічого не чекають. Все тіло завантажується в пам'ять навіть під час передачі FileStream; це не потокове завантаження великих файлів.
- Текст декодується за charset відповіді, за відсутності/невідомого кодування - UTF-8. Відповіді HTTP 4xx/5xx також читаються. При мережній помилці або таймуут клієнт пише помилку, тіло та заголовки стають порожніми; Try/Catch не замінює перевірку очікуваної відповіді. Скасування скрипта поширюється далі. Помилка локального запису файлу або неправильного аргументу може бути перехоплена Try/Catch.
- GET без потоку оновлює текст та заголовки. GET з потоком записує байти, очищає HTTP_Body та зберігає заголовки. Навіть порожня відповідь/мережева помилка замінюють вміст потоку порожніми даними: для збереження попереднього файлу спочатку скачайте в MemoryStream і перевірте дані.

<a name="uo-http_get-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-http_get-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Команда викликається окремим рядком. Повідомлення перед нею показує початок виклику, а не підтвердження дії сервера.

```csharp
UO.Print("Calling UO.HTTP_Get");
UO.HTTP_Get("https://example.com/");
```

<a name="uo-http_get-1-прочитати-json-конфігурацію-з-перевіркою-діапазону---прямий-скрипт"></a>
#### 1. Прочитати JSON-конфігурацію з перевіркою діапазону - прямий скрипт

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

<a name="uo-http_get-2-перевірити-бінарні-байти-перед-збереженням-файлу--функція-сценарію"></a>
#### 2. Перевірити бінарні байти перед збереженням файлу – функція сценарію

**Параметри та порядок виконання:**

- Передається стандартний System.IO.MemoryStream. Він отримує оригінальні байти відповіді; HTTP_Body стає порожнім. Існуючий download.bin замінюється лише після отримання непустих даних. Перевірка довжини не доводить правильність вмісту.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-http_get-3-завантажити-бінарну-відповідь-прямо-в-filestream--клас-сценарію"></a>
#### 3. Завантажити бінарну відповідь прямо в FileStream — клас сценарію

**Параметри та порядок виконання:**

- System.IO.File.Create створює або відразу обнуляє файл; GET записує вихідні байти. Якщо пуста відповідь, файл залишиться порожнім. Для збереження попередньої версії спочатку використовуйте MemoryStream, як у попередньому сценарії. using закриває потік.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-http_get-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-http_get-uohttp_geturl--uohttp_getany"></a>
#### `UO.HTTP_Get(url)` — `UO.HTTP_Get(Any)`

**Параметри:** `url` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-c4186dd529d7b722).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<a name="uo-http_get-uohttp_geturl-lstream--uohttp_getanyany"></a>
#### `UO.HTTP_Get(url, lStream)` — `UO.HTTP_Get(Any,Any)`

**Параметри:** `url` (Any), `lStream` (Any)

**Результат:** `void` / `Unit`.

**Під час виклику:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.CSharpScriptGlobals`](Runtime-Helpers-A#helper-a70b7441b189e55a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-C#helper-c4186dd529d7b722).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
if (name == "HTTP_Get" && arguments.Length == 2 && arguments[1] is Stream stream)
            {
                if (!stream.CanWrite) throw new ArgumentException("HTTP_Get requires a writable .NET stream.");
                // Adapt the existing binary response path without fetching the
                // response twice or converting its bytes through text encoding.
                var type = typeof(InjectionValue).Assembly.GetType("InjectionScript.Runtime.ObjectTypes.MemoryStreamObject", throwOnError: true)!;
                using var native = (IDisposable)Activator.CreateInstance(type, nonPublic: true)!;
                value = Invoke(name, [arguments[0], native]);
                var bytes = (InjectionValue)type.GetMethod("ToArray")!.Invoke(native, null)!;
                byte[] payload = bytes.Array.Select(item => checked((byte)item.Integer)).ToArray();
                if (stream.CanSeek) { stream.SetLength(0); stream.Position = 0; }
                stream.Write(payload);
                if (stream.CanSeek) stream.Position = 0;
            }
            else value = Invoke(name, arguments);
```

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-http_header"></a>
## UO.HTTP_Header

[Українська](UO-Topic-http#uo-http_header) · [Русский](RU-UO-Topic-http#uo-http_header) · [English](EN-UO-Topic-http#uo-http_header) · [Deutsch](DE-UO-Topic-http#uo-http_header) · [Français](FR-UO-Topic-http#uo-http_header) · [Italiano](IT-UO-Topic-http#uo-http_header) · [Español](ES-UO-Topic-http#uo-http_header) · [繁體中文](ZH-TW-UO-Topic-http#uo-http_header) · [日本語](JA-UO-Topic-http#uo-http_header) · [한국어](KO-UO-Topic-http#uo-http_header)

<a name="uo-http_header-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.HTTP_Header();
```

Читає заголовки останнього HTTP-відповіді цього скрипту: наприклад Content-Type, щоб дізнатися заявлений формат даних. Це не тіло відповіді, не заголовки запиту та не числовий код HTTP.

<a name="uo-http_header-параметри"></a>
### Параметри

Параметрів немає.

<a name="uo-http_header-повернене-значення"></a>
### Повернене значення

string — рядки виду Ім'я: значення, розділені CRLF. До першого запиту та після мережевої помилки – порожній рядок. Рядки HTTP/1.1 200 OK тут немає; код стану не представлений окремою командою. Порядок та регістр імен не гарантовано.

<a name="uo-http_header-поведінка"></a>
### Поведінка

- Остання відповідь зберігається тільки в поточному скрипті runtime. Наступний GET/POST це runtime замінює його; інші одночасно працюючі скрипти його не змінюють. Відповідь не зберігається у профіль. Якщо він потрібен після наступного запиту, заздалегідь скопіюйте тіло та заголовки у змінні.
- GET/POST чекають відповіді в потоці скрипту. Загальний термін запиту та читання тіла - 20 секунд. Зупинка скрипта скасовує очікування; HTTP_Body/HTTP_Header нічого не чекають. Все тіло завантажується в пам'ять навіть під час передачі FileStream; це не потокове завантаження великих файлів.
- Текст декодується за charset відповіді, за відсутності/невідомого кодування - UTF-8. Відповіді HTTP 4xx/5xx також читаються. При мережній помилці або таймуут клієнт пише помилку, тіло та заголовки стають порожніми; Try/Catch не замінює перевірку очікуваної відповіді. Скасування скрипта поширюється далі. Помилка локального запису файлу або неправильного аргументу може бути перехоплена Try/Catch.
- HTTP_Header поєднує заголовки відповіді та її вмісту. Після двійкового GET вони також доступні. Перевіряти ім'я слід без урахування регістру. Content-Type – заява сервера, а не перевірка вмісту; не виконуйте завантажений текст як код.

<a name="uo-http_header-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-http_header-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Header();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-http_header-1-прочитати-заголовок-відповіді-без-залежності-від-регістру--прямий-скрипт"></a>
#### 1. Прочитати заголовок відповіді без залежності від регістру – прямий скрипт

**Параметри та порядок виконання:**

- Заголовки розбираються рядками. Ім'я Content-Type порівнюється без урахування регістру; за відсутності рядка повертається порожній рядок.

```csharp
UO.HTTP_Get("https://example.com/csharp-status");
return ReadHeader(Convert.ToString(UO.HTTP_Header()) ?? "", "Content-Type");

string ReadHeader(string headers, string name)
{
    foreach (string line in headers.Split(new[] { "\r\n", "\n" }, StringSplitOptions.RemoveEmptyEntries))
    {
        int separator = line.IndexOf(':');
        if (separator > 0 && line[..separator].Trim().Equals(name, StringComparison.OrdinalIgnoreCase))
            return line[(separator + 1)..].Trim();
    }
    return "";
}
```

<a name="uo-http_header-2-перевірити-оголошений-json-content-type--функція-сценарію"></a>
#### 2. Перевірити оголошений JSON Content-Type — функція сценарію

**Параметри та порядок виконання:**

- Перевіряється локально збережений текст заголовків. Content-Type сам по собі не гарантує правильність JSON; Вміст окремо перевіряйте System.Text.Json.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.HTTP_Get("https://example.com/csharp-status");
    string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
    return headers.Contains("application/json", StringComparison.OrdinalIgnoreCase);
    return null;
}
```

<a name="uo-http_header-3-зберегти-заголовки-бінарної-відповіді--клас-сценарію"></a>
#### 3. Зберегти заголовки бінарної відповіді – клас сценарію

**Параметри та порядок виконання:**

- GET спрямовує вихідні байти в System.IO.MemoryStream. Заголовки останньої відповіді, як і раніше, читаються HTTP_Header; текстовий HTTP_Body для цієї форми порожній. У файл зберігаються лише заголовки.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
            System.IO.File.WriteAllText("http-response-headers.txt", headers);
            UO.Print($"Saved response headers; downloaded {data.Length} binary bytes.");
            return headers;
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-http_header-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-http_header-uohttp_header--uohttp_header"></a>
#### `UO.HTTP_Header()` — `UO.HTTP_Header()`

**Параметри:** Немає параметрів.

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-1#helper-17577a5a2b5bfda3).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "http_header": return new InjectionValue(httpHeader);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-http_post"></a>
## UO.HTTP_Post

[Українська](UO-Topic-http#uo-http_post) · [Русский](RU-UO-Topic-http#uo-http_post) · [English](EN-UO-Topic-http#uo-http_post) · [Deutsch](DE-UO-Topic-http#uo-http_post) · [Français](FR-UO-Topic-http#uo-http_post) · [Italiano](IT-UO-Topic-http#uo-http_post) · [Español](ES-UO-Topic-http#uo-http_post) · [繁體中文](ZH-TW-UO-Topic-http#uo-http_post) · [日本語](JA-UO-Topic-http#uo-http_post) · [한국어](KO-UO-Topic-http#uo-http_post)

<a name="uo-http_post-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.HTTP_Post(object? url, object? postData);
```

Відправляє текст своєму HTTP-сервісу методом POST та повертає текст відповіді. Наприклад, скрипт може передати звіт про зупинку маршруту. Це не готова команда Telegram/Discord: їх протокол, авторизація та формат запиту потребують окремої підтримки.

<a name="uo-http_post-параметри"></a>
### Параметри

- `url` — Обов'язкова string: повна адреса http:// або https://. Замініть example.com на адресу свого сервісу. Гра та ігровий сервер для цього запиту не потрібні; використовується звичайне мережне підключення процесу, а не ігровий проксі профілю.
- `postData` — Обов'язкова string з тілом запиту. Надсилається UTF-8 з Content-Type: text/plain; charset=utf-8. Немає автоматичного кодування форми та перемикання на application/json. System.Text.Json.JsonSerializer.Serialize лише формує текст: сервер прикладу повинен приймати JSON саме як text/plain. Налаштувати довільні заголовки цими командами не можна.

<a name="uo-http_post-повернене-значення"></a>
### Повернене значення

string - текст відповіді; він доступний через HTTP_Body(). Це не bool і не код HTTP. Порожній рядок не доводить помилку, а непустий — успіх операції на сервері.

<a name="uo-http_post-поведінка"></a>
### Поведінка

- Остання відповідь зберігається тільки в поточному скрипті runtime. Наступний GET/POST це runtime замінює його; інші одночасно працюючі скрипти його не змінюють. Відповідь не зберігається у профіль. Якщо він потрібен після наступного запиту, заздалегідь скопіюйте тіло та заголовки у змінні.
- GET/POST чекають відповіді в потоці скрипту. Загальний термін запиту та читання тіла - 20 секунд. Зупинка скрипта скасовує очікування; HTTP_Body/HTTP_Header нічого не чекають. Все тіло завантажується в пам'ять навіть під час передачі FileStream; це не потокове завантаження великих файлів.
- Текст декодується за charset відповіді, за відсутності/невідомого кодування - UTF-8. Відповіді HTTP 4xx/5xx також читаються. При мережній помилці або таймуут клієнт пише помилку, тіло та заголовки стають порожніми; Try/Catch не замінює перевірку очікуваної відповіді. Скасування скрипта поширюється далі. Помилка локального запису файлу або неправильного аргументу може бути перехоплена Try/Catch.
- POST оновлює тіло та заголовки та повертає те ж тіло рядком. Не повторюйте POST автоматично лише через порожню відповідь: сервер міг уже виконати дію. Перевірка accepted/status у прикладах — домовленість із вашим сервісом, не вбудована ознака HTTP-успіху.

<a name="uo-http_post-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-http_post-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

Результат одного виклику виводиться в журнал. Число не перетворюється на `bool`; для масиву показано кількість елементів.

```csharp
object? result = UO.HTTP_Post("https://example.com/", "Hello from C#");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-http_post-1-перевірити-домовлену-відповідь-сервісу--прямий-скрипт"></a>
#### 1. Перевірити домовлену відповідь сервісу — прямий скрипт

**Параметри та порядок виконання:**

- Сервіс приймає текст Route stopped та за домовленістю відповідає accepted. Main повертає true тільки за такого тексту; це перевірка протоколу вашого сервісу, не перевірка HTTP-коду.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="uo-http_post-2-надіслати-серіалізовану-json-та-розібрати-json-відповідь--функція-сценарію"></a>
#### 2. Надіслати серіалізовану JSON та розібрати JSON-відповідь — функція сценарію

**Параметри та порядок виконання:**

- System.Text.Json.JsonSerializer екранує рядки словника. Значення status читається після перевірки JSON; демонстраційну адресу замініть своєю.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

<a name="uo-http_post-3-зберегти-відповідь-до-наступного-запиту---клас-сценарію"></a>
#### 3. Зберегти відповідь до наступного запиту - клас сценарію

**Параметри та порядок виконання:**

- firstReply та firstHeaders зберігають відповідь POST. Наступний GET замінює внутрішні буфери, але локальні змінні, як і раніше, містять першу відповідь.
- Адреси example.com ілюстративні та не надають такий сервіс. Замініть їх своїми; запуск прикладу робить реальний HTTP-запит. Ігрових дій приклад не виконує.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-http_post-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-http_post-uohttp_posturl-postdata--uohttp_postanyany"></a>
#### `UO.HTTP_Post(url, postData)` — `UO.HTTP_Post(Any,Any)`

**Параметри:** `url` (Any), `postData` (Any)

**Результат:** `dynamic` / `Any`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](Runtime-Helpers-A#helper-a7652629a4d66010).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("POST", Text(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "http_post":

                {

                    string[] response = bridge.HttpRequest("POST", Text(0), Text(1));

                    httpBody = response.Length > 0 ? response[0] : string.Empty;

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    return new InjectionValue(httpBody);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-messenger"></a>
## UO.Messenger

[Українська](UO-Topic-http#uo-messenger) · [Русский](RU-UO-Topic-http#uo-messenger) · [English](EN-UO-Topic-http#uo-messenger) · [Deutsch](DE-UO-Topic-http#uo-messenger) · [Français](FR-UO-Topic-http#uo-messenger) · [Italiano](IT-UO-Topic-http#uo-messenger) · [Español](ES-UO-Topic-http#uo-messenger) · [繁體中文](ZH-TW-UO-Topic-http#uo-messenger) · [日本語](JA-UO-Topic-http#uo-messenger) · [한국어](KO-UO-Topic-http#uo-messenger)

<a name="uo-messenger-c-сигнатури"></a>
### C#-сигнатури

```csharp
dynamic UO.Messenger(object? provider);
```

Створює об'єкт для текстових повідомлень та отримання повідомлень Telegram, Discord або Viber. Наприклад, скрипт може повідомити про закінчення збору ресурсів або перевірити запит зупинки від вказаного користувача. Створення об'єкта ще не підключає робота і нічого не відправляє.

<a name="uo-messenger-параметри"></a>
### Параметри

- `provider` - string: "telegram", "discord" або "viber"; регістр не важливий. Інші значення викликають помилку.

<a name="uo-messenger-повернене-значення"></a>
### Повернене значення

Object Messenger. Це не bool і не ID. ID повідомлень, відправників і чатів у цьому об'єкті завжди string: порівнюйте їх з рядками, не перетворюйте через Convert.ToInt32/Convert.ToDouble.

<a name="uo-messenger-поведінка"></a>
### Поведінка

- `Provider() → string`; `Connected() → 1/0` (true/false): постачальник та результат останньої перевірки авторизації. Connected не гарантує доступність Інтернету цієї секунди.
- `Connect(token) → null`: перевіряє токен бота; `ConnectFromFile(path) → null`: читає токен UTF-8 з файлу до 1024 байт. Відносний шлях вважається від поточного папки скрипта. Повторне підключення вимагає Disconnect. Помилки можна перехопити Try/Catch.
- `Disconnect() → null`: припиняє локальний прийом, очищує токен та курсори; об'єкт можна знову підключити. `Dispose() → null`: закриває об'єкт остаточно.
- `SendMessage(text, recipient) → string`: ID прийнятого повідомлення. Параметри - текст і рядковий chat ID Telegram, channel ID Discord або ID передплатника Viber. Ліміти довжини: 4096/2000/7000 відповідно; також Viber JSON ≤30000 байт. Порожній текст заборонено. Discord не створює згадки everyone/ролей.
- `WatchChannel(channelId) → null`: Discord, запам'ятовує поточне останнє повідомлення та читає лише наступні. `WatchChannel(channelId, afterMessageId) → null`: починає після заданого рядкового ID; "0" включає історію. До 32 каналів на об'єкт.
- `Receive(timeoutSeconds) → Array`; `Receive()`: таймойт 0. Діапазон 0..20 секунд; пустий масив означає відсутність доступних текстових повідомлень. Telegram використовує long polling, Discord опитує вибрані канали, Viber читає чергу webhook. Запит може зайняти до 30 секунд.
- Кожен «MessengerMessage»: «`Id()`», «`SenderId()`», «`SenderName()`», «`ChatId()`», «`Text()`» → string. Поста Telegram від каналу може не бути SenderId. Вкладення, нетекстові події та повідомлення Discord від роботів не повертаються.
- `RetryAfter() → int`: скільки секунд чекати після обмеження сервісу. До закінчення цього терміну нові HTTP-запити не виконуються. Надсилання після збою не повторюється автоматично: сервер міг уже прийняти повідомлення.
- `StartReceiver(localPort, publicHttpsUrl) → int`: тільки Viber; порт 1..65535, повертає зайнятий локальний порт. Публічна HTTPS-адреса повинна закінчуватися /viber/ і заздалегідь пересилати POST на 127.0.0.1:порт/viber/ з вихідним тілом та заголовком підпису. Метод реєструє webhook у Viber.
- Потрібен токен бота, не пароль особистого облікового запису. Telegram з існуючим webhook відхиляється без його видалення. Discord вимагає прав читання/надсилання каналу та MESSAGE_CONTENT для доступного тексту; Viber відправляє користувачам, що підписалися.
- Receive зберігає курсор лише після розбору всієї пачки. Telegram/Discord повертають до 100 записів за запит; викликайте Receive знову для наступних пачок. Discord без другого аргументу WatchChannel пропускає стару історію.
- Viber перевіряє HMAC-SHA256 вихідного тіла. Черга - 100 повідомлень, повторні ID зберігаються для останніх 2048 доставок; переповнення дає HTTP 503 для повтору сервісом. Потрібен HTTPS-проксі з Content-Length; chunked-запити на локальному вході відхиляються.
- Токен не записується у профіль, текст помилок та історію аргументів Connect. Використовуйте ConnectFromFile, щоб не зберігати його в змінних скриптах, видимих ​​відладчику. Не публікуйте файли токенів.
- Створюйте об'єкт усередині процедури. Не більше 32 одночасно; Using/Dispose звільняє його раніше. При завершенні, помилці або зупинці скрипту всі його messenger-об'єкти закриваються. Закриття Viber-приймача не видаляє webhook у сервісу.
- Це текстовий інтерфейс: він не виконує отриманий текст як код і не підключає ігрові облікові записи. Умови довіри до відправника ставить сам скрипт.

<a name="uo-messenger-самостійні-c-скрипти"></a>
### Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

<a name="uo-messenger-простий-приклад"></a>
#### Простий приклад

Виконайте цей код як окремий файл `.csx`. Аргументи видно безпосередньо у виклику; демонстраційні імена, serial та адреси замініть своїми.

```csharp
dynamic messenger = UO.Messenger("telegram");
UO.Print(messenger.Provider());
messenger.Dispose();
```

<a name="uo-messenger-1-telegram-повідомлення-після-завершення-роботи--прямий-скрипт"></a>
#### 1. Telegram: повідомлення після завершення роботи – прямий скрипт

**Параметри та порядок виконання:**

- Покладіть telegram-token.txt поряд зі скриптом, замініть 12345678 на свій chat ID. Приклад відправляє одне повідомлення та повертає рядковий ID; отримання відповіді сервера не підтверджує прочитання людиною.
- Вам потрібні власні налаштування бота. Приклади перевіряються локальними тестовими відповідями; вони не були надіслані реальним користувачам.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

<a name="uo-messenger-2-discord-запит-зупинки-від-вибраного-користувача--функція-сценарію"></a>
#### 2. Discord: запит зупинки від вибраного користувача – функція сценарію

**Параметри та порядок виконання:**

- Вкажіть свій канал і ID дозволеного відправника. true означає, що за цю перевірку надійшов текст stop від нього; сам приклад не зупиняє рух. Цей результат можна використовувати за умови власного робочого циклу.
- Вам потрібні власні налаштування бота. Приклади перевіряються локальними тестовими відповідями; вони не були надіслані реальним користувачам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="uo-messenger-3-завантажити-налаштування-приймача-з-json-файлу---клас-сценарію"></a>
#### 3. Завантажити налаштування приймача з JSON-файлу - клас сценарію

**Параметри та порядок виконання:**

- System.Text.Json читає локальний port/publicUrl. Токен зберігається в окремому локальному файлі; реальні відправки не виконуються цим прикладом. Перевіряється довірений SenderId, а не довільний вхідний текст.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-messenger-реалізація-команди"></a>
### Реалізація команди

C# враховує регістр. Використовуйте точне ім’я UO. Числові прапорці порівнюйте з 0; bool використовуйте лише там, де сигнатура повертає bool.

<a name="uo-messenger-uomessengerprovider--uomessengerstring"></a>
#### `UO.Messenger(provider)` — `UO.Messenger(String)`

**Параметри:** `provider` (String)

**Результат:** `dynamic` / `Object`.

**Під час виклику:**
- [`InjectionScript.Runtime.InjectionRuntime.CreateMessenger`](Runtime-Helpers-E#helper-e67c5ad95c8134c0).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private InjectionObject CreateMessenger(string provider)
        {
            var owner=NativeScriptResourceScope.Current??throw new StatementFailedException("Create messenger objects inside an active C# script execution.");owner.Checkpoint();
            var client=MessengerFactory!=null?MessengerFactory(provider,()=>owner.Cancellation,owner.Checkpoint):new Messaging.MessengerClient(provider,()=>owner.Cancellation,owner.Checkpoint);
            var resource=new MessengerObject(client,owner.Forget,file=>Path.GetFullPath(Path.Combine(paths.ScriptPath??string.Empty,file)));owner.Track(resource);return resource;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
