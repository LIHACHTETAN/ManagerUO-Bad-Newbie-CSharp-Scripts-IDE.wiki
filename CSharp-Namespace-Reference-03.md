# Простори імен C# 3

<a name="entry-csharp-using-system-text-encodings-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web)

<a name="entry-csharp-using-system-text-encodings-web-using-systemtextencodingsweb"></a>
## `using System.Text.Encodings.Web;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-text-encodings-web-призначення"></a>
### Призначення

Екранування тексту для HTML, JavaScript й адрес URL.

Основний тип `HtmlEncoder`.

<a name="entry-csharp-using-system-text-encodings-web-коли-використовувати"></a>
### Коли використовувати

Пропускайте звичайний текст через `HtmlEncoder`, коли виводите його в HTML і символи на кшталт `<` мають залишитися видимим текстом.

<a name="entry-csharp-using-system-text-encodings-web-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Text.Encodings.Web;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Encodings.Web.dll`

<a name="entry-csharp-using-system-text-encodings-web-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

<a name="entry-csharp-using-system-text-encodings-web-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

<a name="entry-csharp-using-system-text-encodings-web-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-nodes"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes)

<a name="entry-csharp-using-system-text-json-nodes-using-systemtextjsonnodes"></a>
## `using System.Text.Json.Nodes;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-nodes-призначення"></a>
### Призначення

Змінне дерево JSON для локального редагування.

Основний тип `JsonObject`.

<a name="entry-csharp-using-system-text-json-nodes-коли-використовувати"></a>
### Коли використовувати

Беріть `JsonObject`, коли потрібно замінити одне поле JSON у пам’яті й зберегти решту структури для подальшого запису.

<a name="entry-csharp-using-system-text-json-nodes-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Text.Json.Nodes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-nodes-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

<a name="entry-csharp-using-system-text-json-nodes-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

<a name="entry-csharp-using-system-text-json-nodes-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema)

<a name="entry-csharp-using-system-text-json-schema-using-systemtextjsonschema"></a>
## `using System.Text.Json.Schema;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-schema-призначення"></a>
### Призначення

Експорт JSON Schema за контрактом серіалізації .NET.

Основний тип `JsonSchemaExporter`.

<a name="entry-csharp-using-system-text-json-schema-коли-використовувати"></a>
### Коли використовувати

Генеруйте схему через `JsonSchemaExporter`, коли документація чи перевірка формату має відобразити контракт типу з поточними параметрами серіалізації.

<a name="entry-csharp-using-system-text-json-schema-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Text.Json.Schema;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-schema-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

<a name="entry-csharp-using-system-text-json-schema-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

<a name="entry-csharp-using-system-text-json-schema-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization-metadata"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata)

<a name="entry-csharp-using-system-text-json-serialization-metadata-using-systemtextjsonserializationmetadata"></a>
## `using System.Text.Json.Serialization.Metadata;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-metadata-призначення"></a>
### Призначення

Налаштування контракту відбиття для серіалізації JSON.

Основний тип `DefaultJsonTypeInfoResolver`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-коли-використовувати"></a>
### Коли використовувати

Використовуйте `DefaultJsonTypeInfoResolver`, коли діагностика чи налаштування серіалізації потребують перегляду контракту типу, який бачить `JsonSerializer`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Text.Json.Serialization.Metadata;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-metadata-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization)

<a name="entry-csharp-using-system-text-json-serialization-using-systemtextjsonserialization"></a>
## `using System.Text.Json.Serialization;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-призначення"></a>
### Призначення

Імена JSON-властивостей, конвертери й генерація контрактів.

Основний тип `JsonPropertyNameAttribute`.

<a name="entry-csharp-using-system-text-json-serialization-коли-використовувати"></a>
### Коли використовувати

Задавайте `JsonPropertyName`, коли ім’я поля зовнішнього JSON-контракту має зберегтися навіть після перейменування властивості C#.

<a name="entry-csharp-using-system-text-json-serialization-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Text.Json.Serialization;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

<a name="entry-csharp-using-system-text-json-serialization-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json)

<a name="entry-csharp-using-system-text-json-using-systemtextjson"></a>
## `using System.Text.Json;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-призначення"></a>
### Призначення

Читання JSON й серіалізація звичайних об’єктів .NET.

Основний тип `JsonDocument`.

<a name="entry-csharp-using-system-text-json-коли-використовувати"></a>
### Коли використовувати

Використовуйте `JsonDocument`, коли треба прочитати кілька конкретних полів з отриманого JSON і потім звільнити документ через `using`.

<a name="entry-csharp-using-system-text-json-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Text.Json;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

<a name="entry-csharp-using-system-text-json-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

<a name="entry-csharp-using-system-text-json-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-unicode"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode)

<a name="entry-csharp-using-system-text-unicode-using-systemtextunicode"></a>
## `using System.Text.Unicode;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-text-unicode-призначення"></a>
### Призначення

Блоки Unicode й операції з текстом у UTF-8.

Основний тип `UnicodeRanges`.

<a name="entry-csharp-using-system-text-unicode-коли-використовувати"></a>
### Коли використовувати

Вибирайте `UnicodeRanges`, коли параметрам кодувальника треба передати дозволені діапазони символів, наприклад Basic Latin для формату з обмеженим алфавітом.

<a name="entry-csharp-using-system-text-unicode-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Text.Unicode;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-text-unicode-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

<a name="entry-csharp-using-system-text-unicode-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

<a name="entry-csharp-using-system-text-unicode-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text)

<a name="entry-csharp-using-system-text-using-systemtext"></a>
## `using System.Text;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-text-призначення"></a>
### Призначення

Побудова й кодування тексту, робота зі скалярами Unicode.

Основний тип `StringBuilder`.

<a name="entry-csharp-using-system-text-коли-використовувати"></a>
### Коли використовувати

Вибирайте `StringBuilder`, коли звіт або журнал складається з багатьох послідовних дописувань і кінцевий рядок потрібен після завершення циклу.

<a name="entry-csharp-using-system-text-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Text;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

<a name="entry-csharp-using-system-text-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

<a name="entry-csharp-using-system-text-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-text-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-channels"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels)

<a name="entry-csharp-using-system-threading-channels-using-systemthreadingchannels"></a>
## `using System.Threading.Channels;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-channels-призначення"></a>
### Призначення

Асинхронні черги між виробником і споживачем.

Основний тип `Channel`.

<a name="entry-csharp-using-system-threading-channels-коли-використовувати"></a>
### Коли використовувати

Використовуйте `Channel.CreateBounded`, коли виробник додає роботу швидше за споживача й треба обмежити кількість заявок, що чекають у пам’яті.

<a name="entry-csharp-using-system-threading-channels-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Threading.Channels;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Threading.Channels.dll`

<a name="entry-csharp-using-system-threading-channels-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

<a name="entry-csharp-using-system-threading-channels-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

<a name="entry-csharp-using-system-threading-channels-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-dataflow"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow)

<a name="entry-csharp-using-system-threading-tasks-dataflow-using-systemthreadingtasksdataflow"></a>
## `using System.Threading.Tasks.Dataflow;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-dataflow-призначення"></a>
### Призначення

Конвеєри обробки з асинхронних блоків.

Основний тип `BufferBlock<int>`.

<a name="entry-csharp-using-system-threading-tasks-dataflow-коли-використовувати"></a>
### Коли використовувати

Додавайте `BufferBlock<T>` між етапами конвеєра, коли кожен етап працює асинхронно, а проміжні повідомлення треба зберігати до отримання.

<a name="entry-csharp-using-system-threading-tasks-dataflow-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Threading.Tasks.Dataflow;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Threading.Tasks.Dataflow.dll`

<a name="entry-csharp-using-system-threading-tasks-dataflow-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-sources"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources)

<a name="entry-csharp-using-system-threading-tasks-sources-using-systemthreadingtaskssources"></a>
## `using System.Threading.Tasks.Sources;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-sources-призначення"></a>
### Призначення

Низькорівневі джерела результатів ValueTask.

Основний тип `ManualResetValueTaskSourceCore<int>`.

<a name="entry-csharp-using-system-threading-tasks-sources-коли-використовувати"></a>
### Коли використовувати

Під час реалізації повторно використовуваного джерела `ValueTask` зберігайте `Version` у токені й викликайте `Reset` після споживання результату.

<a name="entry-csharp-using-system-threading-tasks-sources-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Threading.Tasks.Sources;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-threading-tasks-sources-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-sources-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

<a name="entry-csharp-using-system-threading-tasks-sources-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading)

<a name="entry-csharp-using-system-threading-using-systemthreading"></a>
## `using System.Threading;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-призначення"></a>
### Призначення

Скасування операцій, синхронізація й координація потоків.

Основний тип `CancellationTokenSource`.

<a name="entry-csharp-using-system-threading-коли-використовувати"></a>
### Коли використовувати

Передавайте `CancellationTokenSource.Token` у довгу операцію, якщо закриття вікна чи відміна користувачем має зупинити подальшу роботу.

<a name="entry-csharp-using-system-threading-підключення-в-рушії"></a>
### Підключення в рушії

- Автоматично імпортується в .csx `using System.Threading;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

<a name="entry-csharp-using-system-threading-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

<a name="entry-csharp-using-system-threading-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

<a name="entry-csharp-using-system-threading-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-timers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers)

<a name="entry-csharp-using-system-timers-using-systemtimers"></a>
## `using System.Timers;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-timers-призначення"></a>
### Призначення

Періодичні й одноразові події таймера.

Основний тип `Timer`.

<a name="entry-csharp-using-system-timers-коли-використовувати"></a>
### Коли використовувати

Налаштуйте `System.Timers.Timer` з `AutoReset = false`, коли фоновій діагностиці потрібне одне відкладене сповіщення за вибраним інтервалом.

<a name="entry-csharp-using-system-timers-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Timers;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ComponentModel.TypeConverter.dll`
- Збірка перенаправляє типи до іншої DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-timers-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

<a name="entry-csharp-using-system-timers-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

<a name="entry-csharp-using-system-timers-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-transactions"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions)

<a name="entry-csharp-using-system-transactions-using-systemtransactions"></a>
## `using System.Transactions;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-transactions-призначення"></a>
### Призначення

Об’єднання дій у транзакцію з підтвердженням або відкотом.

Основний тип `TransactionScope`.

<a name="entry-csharp-using-system-transactions-коли-використовувати"></a>
### Коли використовувати

Використовуйте `TransactionScope`, коли кілька дій із сумісним сховищем мають завершитися разом, і позначайте успіх через `Complete`.

<a name="entry-csharp-using-system-transactions-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Transactions;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Transactions.Local.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

<a name="entry-csharp-using-system-transactions-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

<a name="entry-csharp-using-system-transactions-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

<a name="entry-csharp-using-system-transactions-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-web)

<a name="entry-csharp-using-system-web-using-systemweb"></a>
## `using System.Web;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-web-призначення"></a>
### Призначення

Кодування URL, HTML й рядків запиту.

Основний тип `HttpUtility`.

<a name="entry-csharp-using-system-web-коли-використовувати"></a>
### Коли використовувати

Використовуйте `HttpUtility.ParseQueryString`, коли старий або сумісний код має прочитати значення іменованого параметра з рядка запиту URL.

<a name="entry-csharp-using-system-web-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Web;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Web.HttpUtility.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

<a name="entry-csharp-using-system-web-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

<a name="entry-csharp-using-system-web-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

<a name="entry-csharp-using-system-web-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-input"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input)

<a name="entry-csharp-using-system-windows-input-using-systemwindowsinput"></a>
## `using System.Windows.Input;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-input-призначення"></a>
### Призначення

Контракт команд для прив’язки дій в інтерфейсі.

Основний тип `ICommand`.

<a name="entry-csharp-using-system-windows-input-коли-використовувати"></a>
### Коли використовувати

Прив’яжіть `ICommand` до кнопки в сумісному UI, коли та сама дія має визначати можливість запуску через `CanExecute`.

<a name="entry-csharp-using-system-windows-input-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Windows.Input;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ObjectModel.dll`
- Збірка перенаправляє типи до іншої DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-input-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

<a name="entry-csharp-using-system-windows-input-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

<a name="entry-csharp-using-system-windows-input-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-markup"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup)

<a name="entry-csharp-using-system-windows-markup-using-systemwindowsmarkup"></a>
## `using System.Windows.Markup;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-markup-призначення"></a>
### Призначення

Метадані для засобів серіалізації значень XAML.

Основний тип `ValueSerializerAttribute`.

<a name="entry-csharp-using-system-windows-markup-коли-використовувати"></a>
### Коли використовувати

Перевіряйте `ValueSerializerAttribute`, коли XAML-інструмент має використовувати призначений для типу механізм перетворення значень у текстове представлення.

<a name="entry-csharp-using-system-windows-markup-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Windows.Markup;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.ObjectModel.dll`
- Збірка перенаправляє типи до іншої DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-markup-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-linq"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq)

<a name="entry-csharp-using-system-xml-linq-using-systemxmllinq"></a>
## `using System.Xml.Linq;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-linq-призначення"></a>
### Призначення

XML-дерева із запитами й редагуванням через LINQ.

Основний тип `XElement`.

<a name="entry-csharp-using-system-xml-linq-коли-використовувати"></a>
### Коли використовувати

Беріть `XElement`, коли невеликий XML-документ треба завантажити в дерево й зручно дістатися елементів та їхніх атрибутів.

<a name="entry-csharp-using-system-xml-linq-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Xml.Linq;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.Linq.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-linq-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

<a name="entry-csharp-using-system-xml-linq-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

<a name="entry-csharp-using-system-xml-linq-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-resolvers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers)

<a name="entry-csharp-using-system-xml-resolvers-using-systemxmlresolvers"></a>
## `using System.Xml.Resolvers;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-resolvers-призначення"></a>
### Призначення

Розв’язання XML-сутностей із попередньо завантажених даних.

Основний тип `XmlPreloadedResolver`.

<a name="entry-csharp-using-system-xml-resolvers-коли-використовувати"></a>
### Коли використовувати

Налаштуйте `XmlPreloadedResolver`, коли обробник відомих XML-ресурсів має отримувати заздалегідь завантажені копії, зокрема в автономному режимі.

<a name="entry-csharp-using-system-xml-resolvers-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Xml.Resolvers;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-resolvers-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

<a name="entry-csharp-using-system-xml-resolvers-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

<a name="entry-csharp-using-system-xml-resolvers-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema)

<a name="entry-csharp-using-system-xml-schema-using-systemxmlschema"></a>
## `using System.Xml.Schema;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-schema-призначення"></a>
### Призначення

Завантаження XSD й перевірка структури XML-документа.

Основний тип `XmlSchemaSet`.

<a name="entry-csharp-using-system-xml-schema-коли-використовувати"></a>
### Коли використовувати

Зберіть пов’язані XSD у `XmlSchemaSet`, коли перед імпортом документа потрібно перевірити структуру XML за заздалегідь підготовленими схемами.

<a name="entry-csharp-using-system-xml-schema-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Xml.Schema;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-schema-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

<a name="entry-csharp-using-system-xml-schema-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

<a name="entry-csharp-using-system-xml-schema-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization)

<a name="entry-csharp-using-system-xml-serialization-using-systemxmlserialization"></a>
## `using System.Xml.Serialization;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-serialization-призначення"></a>
### Призначення

Перетворення відкритих властивостей об’єктів на елементи й атрибути XML.

Основний тип `XmlSerializer`.

<a name="entry-csharp-using-system-xml-serialization-коли-використовувати"></a>
### Коли використовувати

Використовуйте `XmlSerializer`, коли узгоджений із клієнтом XML має утворюватися з публічних членів об’єкта або простого типу.

<a name="entry-csharp-using-system-xml-serialization-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Xml.Serialization;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

<a name="entry-csharp-using-system-xml-serialization-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

<a name="entry-csharp-using-system-xml-serialization-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-xml-serialization-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xpath"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath)

<a name="entry-csharp-using-system-xml-xpath-using-systemxmlxpath"></a>
## `using System.Xml.XPath;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xpath-призначення"></a>
### Призначення

Вирази XPath і навігація XML-документом.

Основний тип `XPathDocument`.

<a name="entry-csharp-using-system-xml-xpath-коли-використовувати"></a>
### Коли використовувати

Використовуйте `XPathDocument` і `CreateNavigator`, коли однаковий XPath-вираз потрібно виконувати над документами схожої структури.

<a name="entry-csharp-using-system-xml-xpath-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Xml.XPath;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

<a name="entry-csharp-using-system-xml-xpath-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

<a name="entry-csharp-using-system-xml-xpath-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

<a name="entry-csharp-using-system-xml-xpath-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl-runtime"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime)

<a name="entry-csharp-using-system-xml-xsl-runtime-using-systemxmlxslruntime"></a>
## `using System.Xml.Xsl.Runtime;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-runtime-призначення"></a>
### Призначення

Інфраструктура виконання згенерованих XSLT-перетворень.

Основний тип `XmlQueryRuntime`.

<a name="entry-csharp-using-system-xml-xsl-runtime-коли-використовувати"></a>
### Коли використовувати

Вивчайте `XmlQueryRuntime`, коли діагностика стосується внутрішнього виконання скомпільованого XSLT; застосунки запускають перетворення через `XslCompiledTransform`.

<a name="entry-csharp-using-system-xml-xsl-runtime-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Xml.Xsl.Runtime;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.dll`

<a name="entry-csharp-using-system-xml-xsl-runtime-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl)

<a name="entry-csharp-using-system-xml-xsl-using-systemxmlxsl"></a>
## `using System.Xml.Xsl;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-призначення"></a>
### Призначення

Параметри й виконання XSLT-перетворень XML.

Основний тип `XsltArgumentList`.

<a name="entry-csharp-using-system-xml-xsl-коли-використовувати"></a>
### Коли використовувати

Передавайте параметри через `XsltArgumentList`, коли одне перетворення XSLT має підтримувати кілька режимів виведення, наприклад різний ліміт записів.

<a name="entry-csharp-using-system-xml-xsl-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Xml.Xsl;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Private.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-xsl-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

<a name="entry-csharp-using-system-xml-xsl-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

<a name="entry-csharp-using-system-xml-xsl-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml)

<a name="entry-csharp-using-system-xml-using-systemxml"></a>
## `using System.Xml;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-призначення"></a>
### Призначення

Потокове читання й запис XML, робота з DOM.

Основний тип `XmlReader`.

<a name="entry-csharp-using-system-xml-коли-використовувати"></a>
### Коли використовувати

Беріть `XmlReader`, коли документ потрібно читати послідовно і діставати окремі елементи без побудови повного дерева.

<a name="entry-csharp-using-system-xml-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using System.Xml;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- Збірка перенаправляє типи до іншої DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

<a name="entry-csharp-using-system-xml-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

<a name="entry-csharp-using-system-xml-дивіться-також"></a>
### Дивіться також

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


<a name="entry-csharp-using-zlibnative"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [한국어](KO-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative)

<a name="entry-csharp-using-zlibnative-using-zlibnative"></a>
## `using ZLibNative;`

[Простори імен C#](CSharp-Using-Index)

<a name="entry-csharp-using-zlibnative-призначення"></a>
### Призначення

Обгортка zlib для нативної інтеграції рушія.

Основний тип `ZLIBStream`.

<a name="entry-csharp-using-zlibnative-коли-використовувати"></a>
### Коли використовувати

Перевіряйте збірку `ZLIBStream`, коли діагностика клієнта має встановити, яку нативну оболонку стиснення завантажено.

<a name="entry-csharp-using-zlibnative-підключення-в-рушії"></a>
### Підключення в рушії

- Явна директива `using ZLibNative;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.Utility.dll`

<a name="entry-csharp-using-zlibnative-мінімальний-приклад--cs"></a>
### Мінімальний приклад · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

<a name="entry-csharp-using-zlibnative-практичний-приклад--cs"></a>
### Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

<a name="entry-csharp-using-zlibnative-дивіться-також"></a>
### Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)


