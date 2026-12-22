# Пространства имён C# 3

<a name="entry-csharp-using-system-servicemodel-syndication"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-servicemodel-syndication) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-servicemodel-syndication)

<a name="entry-csharp-using-system-servicemodel-syndication-using-systemservicemodelsyndication"></a>
## `using System.ServiceModel.Syndication;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-servicemodel-syndication-назначение"></a>
### Назначение

Ленты RSS и Atom, записи и их метаданные.

Основной тип `SyndicationFeed`.

<a name="entry-csharp-using-system-servicemodel-syndication-когда-использовать"></a>
### Когда использовать

Создайте `SyndicationFeed`, когда приложение должно подготовить заголовок, описание и элементы ленты обновлений для записи в RSS или Atom.

<a name="entry-csharp-using-system-servicemodel-syndication-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.ServiceModel.Syndication;`
- Сборки `System.ServiceModel.Syndication.dll`
- Сборка перенаправляет типы в другую DLL `System.ServiceModel.Syndication.dll`

<a name="entry-csharp-using-system-servicemodel-syndication-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.ServiceModel.Syndication;

System.Console.WriteLine(typeof(SyndicationFeed).Name);
```

<a name="entry-csharp-using-system-servicemodel-syndication-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.ServiceModel.Syndication;
using System;

var feed = new SyndicationFeed("Updates", "Example feed", new Uri("https://example.invalid/"));
Console.WriteLine(feed.Title.Text);
```

<a name="entry-csharp-using-system-servicemodel-syndication-см-также"></a>
### См. также

- [Microsoft Learn · System.ServiceModel.Syndication](https://learn.microsoft.com/dotnet/api/system.servicemodel.syndication?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-serviceprocess"></a>

[Українська](CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-serviceprocess) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-serviceprocess)

<a name="entry-csharp-using-system-serviceprocess-using-systemserviceprocess"></a>
## `using System.ServiceProcess;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-serviceprocess-назначение"></a>
### Назначение

Сведения о службах Windows и управление ими.

Основной тип `ServiceController`.

<a name="entry-csharp-using-system-serviceprocess-когда-использовать"></a>
### Когда использовать

Используйте `ServiceController` в Windows, когда административному инструменту нужно найти конкретную службу по её системному имени.

<a name="entry-csharp-using-system-serviceprocess-подключение-в-движке"></a>
### Подключение в движке

- Требуется дополнительная ссылка на сборку `using System.ServiceProcess;`
- Сборки `System.ServiceProcess.ServiceController.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

<a name="entry-csharp-using-system-serviceprocess-короткий-пример--cs"></a>
### Короткий пример · .cs

Для примера с внешней сборкой в комплектной конфигурации нужна дополнительная зависимость.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

<a name="entry-csharp-using-system-serviceprocess-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

<a name="entry-csharp-using-system-serviceprocess-см-также"></a>
### См. также

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-encodings-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-encodings-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-encodings-web)

<a name="entry-csharp-using-system-text-encodings-web-using-systemtextencodingsweb"></a>
## `using System.Text.Encodings.Web;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-encodings-web-назначение"></a>
### Назначение

Экранирование текста для HTML, JavaScript и адресов URL.

Основной тип `HtmlEncoder`.

<a name="entry-csharp-using-system-text-encodings-web-когда-использовать"></a>
### Когда использовать

Пропускайте обычный текст через `HtmlEncoder`, когда выводите его в HTML и символы наподобие `<` должны остаться видимым текстом.

<a name="entry-csharp-using-system-text-encodings-web-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Text.Encodings.Web;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Encodings.Web.dll`

<a name="entry-csharp-using-system-text-encodings-web-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

<a name="entry-csharp-using-system-text-encodings-web-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

<a name="entry-csharp-using-system-text-encodings-web-см-также"></a>
### См. также

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-nodes"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-nodes) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-nodes)

<a name="entry-csharp-using-system-text-json-nodes-using-systemtextjsonnodes"></a>
## `using System.Text.Json.Nodes;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-nodes-назначение"></a>
### Назначение

Изменяемое дерево JSON для локального редактирования.

Основной тип `JsonObject`.

<a name="entry-csharp-using-system-text-json-nodes-когда-использовать"></a>
### Когда использовать

Берите `JsonObject`, когда нужно заменить одно поле JSON в памяти и сохранить остальную структуру для дальнейшей записи.

<a name="entry-csharp-using-system-text-json-nodes-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Text.Json.Nodes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-nodes-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Text.Json.Nodes;

System.Console.WriteLine(typeof(JsonObject).Name);
```

<a name="entry-csharp-using-system-text-json-nodes-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Json.Nodes;
using System;

var item = new JsonObject { ["count"] = 3 };
item["count"] = 4;
Console.WriteLine(item["count"]!.GetValue<int>());
```

<a name="entry-csharp-using-system-text-json-nodes-см-также"></a>
### См. также

- [Microsoft Learn · System.Text.Json.Nodes](https://learn.microsoft.com/dotnet/api/system.text.json.nodes?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-schema)

<a name="entry-csharp-using-system-text-json-schema-using-systemtextjsonschema"></a>
## `using System.Text.Json.Schema;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-schema-назначение"></a>
### Назначение

Экспорт JSON Schema по контракту сериализации .NET.

Основной тип `JsonSchemaExporter`.

<a name="entry-csharp-using-system-text-json-schema-когда-использовать"></a>
### Когда использовать

Генерируйте схему через `JsonSchemaExporter`, когда документация или проверка формата должна отразить контракт типа с текущими настройками сериализации.

<a name="entry-csharp-using-system-text-json-schema-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Text.Json.Schema;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-schema-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

<a name="entry-csharp-using-system-text-json-schema-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

<a name="entry-csharp-using-system-text-json-schema-см-также"></a>
### См. также

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization-metadata"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization-metadata) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization-metadata)

<a name="entry-csharp-using-system-text-json-serialization-metadata-using-systemtextjsonserializationmetadata"></a>
## `using System.Text.Json.Serialization.Metadata;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-metadata-назначение"></a>
### Назначение

Настройка контракта отражения для сериализации JSON.

Основной тип `DefaultJsonTypeInfoResolver`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-когда-использовать"></a>
### Когда использовать

Используйте `DefaultJsonTypeInfoResolver`, когда диагностика или настройка сериализации требует посмотреть контракт типа, который видит `JsonSerializer`.

<a name="entry-csharp-using-system-text-json-serialization-metadata-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Text.Json.Serialization.Metadata;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-metadata-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

<a name="entry-csharp-using-system-text-json-serialization-metadata-см-также"></a>
### См. также

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json-serialization)

<a name="entry-csharp-using-system-text-json-serialization-using-systemtextjsonserialization"></a>
## `using System.Text.Json.Serialization;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-serialization-назначение"></a>
### Назначение

Имена JSON-свойств, конвертеры и генерация контрактов.

Основной тип `JsonPropertyNameAttribute`.

<a name="entry-csharp-using-system-text-json-serialization-когда-использовать"></a>
### Когда использовать

Задавайте `JsonPropertyName`, когда имя поля внешнего JSON-контракта должно сохраниться после переименования свойства C#.

<a name="entry-csharp-using-system-text-json-serialization-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Text.Json.Serialization;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-serialization-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

<a name="entry-csharp-using-system-text-json-serialization-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

<a name="entry-csharp-using-system-text-json-serialization-см-также"></a>
### См. также

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-json"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-json) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-json)

<a name="entry-csharp-using-system-text-json-using-systemtextjson"></a>
## `using System.Text.Json;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-json-назначение"></a>
### Назначение

Чтение JSON и сериализация обычных объектов .NET.

Основной тип `JsonDocument`.

<a name="entry-csharp-using-system-text-json-когда-использовать"></a>
### Когда использовать

Используйте `JsonDocument`, когда нужно прочитать несколько полей полученного JSON и затем освободить документ через `using`.

<a name="entry-csharp-using-system-text-json-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Text.Json;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Text.Json.dll`

<a name="entry-csharp-using-system-text-json-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

<a name="entry-csharp-using-system-text-json-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

<a name="entry-csharp-using-system-text-json-см-также"></a>
### См. также

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text-unicode"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text-unicode) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text-unicode)

<a name="entry-csharp-using-system-text-unicode-using-systemtextunicode"></a>
## `using System.Text.Unicode;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-unicode-назначение"></a>
### Назначение

Блоки Unicode и операции с текстом в UTF-8.

Основной тип `UnicodeRanges`.

<a name="entry-csharp-using-system-text-unicode-когда-использовать"></a>
### Когда использовать

Выбирайте `UnicodeRanges`, когда настройкам кодировщика нужно передать разрешённые диапазоны символов, например Basic Latin для формата с ограниченным алфавитом.

<a name="entry-csharp-using-system-text-unicode-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Text.Unicode;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Text.Encodings.Web.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

<a name="entry-csharp-using-system-text-unicode-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Text.Unicode;

System.Console.WriteLine(typeof(UnicodeRanges).Name);
```

<a name="entry-csharp-using-system-text-unicode-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text.Unicode;
using System;

Console.WriteLine(UnicodeRanges.BasicLatin.Length);
```

<a name="entry-csharp-using-system-text-unicode-см-также"></a>
### См. также

- [Microsoft Learn · System.Text.Unicode](https://learn.microsoft.com/dotnet/api/system.text.unicode?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-text"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-text) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-text) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-text)

<a name="entry-csharp-using-system-text-using-systemtext"></a>
## `using System.Text;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-text-назначение"></a>
### Назначение

Сборка и кодирование текста, работа со скалярами Unicode.

Основной тип `StringBuilder`.

<a name="entry-csharp-using-system-text-когда-использовать"></a>
### Когда использовать

Выбирайте `StringBuilder`, когда отчёт или журнал собирается последовательными добавлениями, а итоговая строка нужна после завершения цикла.

<a name="entry-csharp-using-system-text-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Text;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

<a name="entry-csharp-using-system-text-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

<a name="entry-csharp-using-system-text-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-text-см-также"></a>
### См. также

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-channels"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-channels) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-channels)

<a name="entry-csharp-using-system-threading-channels-using-systemthreadingchannels"></a>
## `using System.Threading.Channels;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-channels-назначение"></a>
### Назначение

Асинхронные очереди между производителем и потребителем.

Основной тип `Channel`.

<a name="entry-csharp-using-system-threading-channels-когда-использовать"></a>
### Когда использовать

Используйте `Channel.CreateBounded`, когда производитель добавляет работу быстрее потребителя и нужно ограничить число заявок, ожидающих в памяти.

<a name="entry-csharp-using-system-threading-channels-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Threading.Channels;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Threading.Channels.dll`

<a name="entry-csharp-using-system-threading-channels-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

<a name="entry-csharp-using-system-threading-channels-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

<a name="entry-csharp-using-system-threading-channels-см-также"></a>
### См. также

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-dataflow"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-dataflow) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-dataflow)

<a name="entry-csharp-using-system-threading-tasks-dataflow-using-systemthreadingtasksdataflow"></a>
## `using System.Threading.Tasks.Dataflow;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-dataflow-назначение"></a>
### Назначение

Конвейеры обработки из асинхронных блоков.

Основной тип `BufferBlock<int>`.

<a name="entry-csharp-using-system-threading-tasks-dataflow-когда-использовать"></a>
### Когда использовать

Добавляйте `BufferBlock<T>` между этапами конвейера, когда каждый этап работает асинхронно, а промежуточные сообщения нужно хранить до получения.

<a name="entry-csharp-using-system-threading-tasks-dataflow-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Threading.Tasks.Dataflow;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Threading.Tasks.Dataflow.dll`

<a name="entry-csharp-using-system-threading-tasks-dataflow-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

<a name="entry-csharp-using-system-threading-tasks-dataflow-см-также"></a>
### См. также

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading-tasks-sources"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading-tasks-sources) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading-tasks-sources)

<a name="entry-csharp-using-system-threading-tasks-sources-using-systemthreadingtaskssources"></a>
## `using System.Threading.Tasks.Sources;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-tasks-sources-назначение"></a>
### Назначение

Низкоуровневые источники результатов ValueTask.

Основной тип `ManualResetValueTaskSourceCore<int>`.

<a name="entry-csharp-using-system-threading-tasks-sources-когда-использовать"></a>
### Когда использовать

При реализации переиспользуемого источника `ValueTask` сохраняйте `Version` в токене и вызывайте `Reset` после получения результата.

<a name="entry-csharp-using-system-threading-tasks-sources-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Threading.Tasks.Sources;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

<a name="entry-csharp-using-system-threading-tasks-sources-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Threading.Tasks.Sources;

System.Console.WriteLine(typeof(ManualResetValueTaskSourceCore<int>).Name);
```

<a name="entry-csharp-using-system-threading-tasks-sources-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Threading.Tasks.Sources;
using System;

var source = new ManualResetValueTaskSourceCore<int>();
short token = source.Version;
source.SetResult(42);
Console.WriteLine(source.GetResult(token));
```

<a name="entry-csharp-using-system-threading-tasks-sources-см-также"></a>
### См. также

- [Microsoft Learn · System.Threading.Tasks.Sources](https://learn.microsoft.com/dotnet/api/system.threading.tasks.sources?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-threading"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-threading) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-threading)

<a name="entry-csharp-using-system-threading-using-systemthreading"></a>
## `using System.Threading;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-threading-назначение"></a>
### Назначение

Отмена операций, синхронизация и координация потоков.

Основной тип `CancellationTokenSource`.

<a name="entry-csharp-using-system-threading-когда-использовать"></a>
### Когда использовать

Передавайте `CancellationTokenSource.Token` в длительную операцию, когда закрытие окна или отмена пользователем должны остановить дальнейшую работу.

<a name="entry-csharp-using-system-threading-подключение-в-движке"></a>
### Подключение в движке

- Автоматически импортируется в .csx `using System.Threading;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

<a name="entry-csharp-using-system-threading-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

<a name="entry-csharp-using-system-threading-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

<a name="entry-csharp-using-system-threading-см-также"></a>
### См. также

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-timers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-timers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-timers)

<a name="entry-csharp-using-system-timers-using-systemtimers"></a>
## `using System.Timers;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-timers-назначение"></a>
### Назначение

Периодические и одноразовые события таймера.

Основной тип `Timer`.

<a name="entry-csharp-using-system-timers-когда-использовать"></a>
### Когда использовать

Настройте `System.Timers.Timer` с `AutoReset = false`, когда фоновой диагностике нужно одно отложенное уведомление через выбранный интервал.

<a name="entry-csharp-using-system-timers-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Timers;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ComponentModel.TypeConverter.dll`
- Сборка перенаправляет типы в другую DLL `System.ComponentModel.TypeConverter.dll`

<a name="entry-csharp-using-system-timers-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

<a name="entry-csharp-using-system-timers-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

<a name="entry-csharp-using-system-timers-см-также"></a>
### См. также

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-transactions"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-transactions) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-transactions)

<a name="entry-csharp-using-system-transactions-using-systemtransactions"></a>
## `using System.Transactions;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-transactions-назначение"></a>
### Назначение

Объединение действий в транзакцию с подтверждением или откатом.

Основной тип `TransactionScope`.

<a name="entry-csharp-using-system-transactions-когда-использовать"></a>
### Когда использовать

Используйте `TransactionScope`, когда несколько операций с поддерживающим транзакции хранилищем должны завершиться вместе, и отмечайте успех через `Complete`.

<a name="entry-csharp-using-system-transactions-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Transactions;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Transactions.Local.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

<a name="entry-csharp-using-system-transactions-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

<a name="entry-csharp-using-system-transactions-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

<a name="entry-csharp-using-system-transactions-см-также"></a>
### См. также

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-web"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-web) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-web) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-web)

<a name="entry-csharp-using-system-web-using-systemweb"></a>
## `using System.Web;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-web-назначение"></a>
### Назначение

Кодирование URL, HTML и строк запроса.

Основной тип `HttpUtility`.

<a name="entry-csharp-using-system-web-когда-использовать"></a>
### Когда использовать

Используйте `HttpUtility.ParseQueryString`, когда старый код или слой совместимости должен прочитать значение именованного параметра из строки запроса URL.

<a name="entry-csharp-using-system-web-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Web;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Web.HttpUtility.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

<a name="entry-csharp-using-system-web-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

<a name="entry-csharp-using-system-web-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

<a name="entry-csharp-using-system-web-см-также"></a>
### См. также

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-input"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-input) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-input)

<a name="entry-csharp-using-system-windows-input-using-systemwindowsinput"></a>
## `using System.Windows.Input;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-input-назначение"></a>
### Назначение

Контракт команд для привязки действий в интерфейсе.

Основной тип `ICommand`.

<a name="entry-csharp-using-system-windows-input-когда-использовать"></a>
### Когда использовать

Привяжите `ICommand` к кнопке в поддерживающем интерфейсе, когда сама команда должна определять возможность запуска через `CanExecute`.

<a name="entry-csharp-using-system-windows-input-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Windows.Input;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ObjectModel.dll`
- Сборка перенаправляет типы в другую DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-input-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

<a name="entry-csharp-using-system-windows-input-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

<a name="entry-csharp-using-system-windows-input-см-также"></a>
### См. также

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-windows-markup"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-windows-markup) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-windows-markup)

<a name="entry-csharp-using-system-windows-markup-using-systemwindowsmarkup"></a>
## `using System.Windows.Markup;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-windows-markup-назначение"></a>
### Назначение

Метаданные для средств сериализации значений XAML.

Основной тип `ValueSerializerAttribute`.

<a name="entry-csharp-using-system-windows-markup-когда-использовать"></a>
### Когда использовать

Проверяйте `ValueSerializerAttribute`, когда инструмент XAML должен найти назначенный для типа механизм преобразования значения в текстовое представление.

<a name="entry-csharp-using-system-windows-markup-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Windows.Markup;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.ObjectModel.dll`
- Сборка перенаправляет типы в другую DLL `System.ObjectModel.dll`

<a name="entry-csharp-using-system-windows-markup-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

<a name="entry-csharp-using-system-windows-markup-см-также"></a>
### См. также

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-linq"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-linq) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [日本語](JA-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-linq)

<a name="entry-csharp-using-system-xml-linq-using-systemxmllinq"></a>
## `using System.Xml.Linq;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-linq-назначение"></a>
### Назначение

XML-деревья с запросами и редактированием через LINQ.

Основной тип `XElement`.

<a name="entry-csharp-using-system-xml-linq-когда-использовать"></a>
### Когда использовать

Берите `XElement`, когда небольшой XML-документ можно загрузить в дерево и требуется удобный доступ к элементам и их атрибутам.

<a name="entry-csharp-using-system-xml-linq-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Xml.Linq;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.Linq.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-linq-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

<a name="entry-csharp-using-system-xml-linq-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

<a name="entry-csharp-using-system-xml-linq-см-также"></a>
### См. также

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-resolvers"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-resolvers) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-resolvers)

<a name="entry-csharp-using-system-xml-resolvers-using-systemxmlresolvers"></a>
## `using System.Xml.Resolvers;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-resolvers-назначение"></a>
### Назначение

Разрешение XML-сущностей из заранее загруженных данных.

Основной тип `XmlPreloadedResolver`.

<a name="entry-csharp-using-system-xml-resolvers-когда-использовать"></a>
### Когда использовать

Настройте `XmlPreloadedResolver`, когда обработчику известных XML-ресурсов нужно получать заранее загруженные копии, в том числе при автономной работе.

<a name="entry-csharp-using-system-xml-resolvers-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Xml.Resolvers;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-resolvers-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

<a name="entry-csharp-using-system-xml-resolvers-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

<a name="entry-csharp-using-system-xml-resolvers-см-также"></a>
### См. также

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-schema"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-schema) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-schema)

<a name="entry-csharp-using-system-xml-schema-using-systemxmlschema"></a>
## `using System.Xml.Schema;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-schema-назначение"></a>
### Назначение

Загрузка XSD и проверка структуры XML-документа.

Основной тип `XmlSchemaSet`.

<a name="entry-csharp-using-system-xml-schema-когда-использовать"></a>
### Когда использовать

Соберите связанные XSD в `XmlSchemaSet`, когда перед импортом документа нужно проверить структуру XML по заранее подготовленным схемам.

<a name="entry-csharp-using-system-xml-schema-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Xml.Schema;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

<a name="entry-csharp-using-system-xml-schema-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

<a name="entry-csharp-using-system-xml-schema-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

<a name="entry-csharp-using-system-xml-schema-см-также"></a>
### См. также

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-serialization"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-serialization) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-serialization)

<a name="entry-csharp-using-system-xml-serialization-using-systemxmlserialization"></a>
## `using System.Xml.Serialization;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-serialization-назначение"></a>
### Назначение

Преобразование открытых свойств объектов в элементы и атрибуты XML.

Основной тип `XmlSerializer`.

<a name="entry-csharp-using-system-xml-serialization-когда-использовать"></a>
### Когда использовать

Используйте `XmlSerializer`, когда согласованный с клиентом XML нужно формировать из публичных членов объекта или простого типа.

<a name="entry-csharp-using-system-xml-serialization-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Xml.Serialization;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

<a name="entry-csharp-using-system-xml-serialization-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

<a name="entry-csharp-using-system-xml-serialization-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

<a name="entry-csharp-using-system-xml-serialization-см-также"></a>
### См. также

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xpath"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xpath) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xpath)

<a name="entry-csharp-using-system-xml-xpath-using-systemxmlxpath"></a>
## `using System.Xml.XPath;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xpath-назначение"></a>
### Назначение

Выражения XPath и навигация по XML-документу.

Основной тип `XPathDocument`.

<a name="entry-csharp-using-system-xml-xpath-когда-использовать"></a>
### Когда использовать

Используйте `XPathDocument` и `CreateNavigator`, когда одинаковый XPath-запрос нужно выполнять над документами схожей структуры.

<a name="entry-csharp-using-system-xml-xpath-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Xml.XPath;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

<a name="entry-csharp-using-system-xml-xpath-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

<a name="entry-csharp-using-system-xml-xpath-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

<a name="entry-csharp-using-system-xml-xpath-см-также"></a>
### См. также

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl-runtime"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl-runtime) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl-runtime)

<a name="entry-csharp-using-system-xml-xsl-runtime-using-systemxmlxslruntime"></a>
## `using System.Xml.Xsl.Runtime;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-runtime-назначение"></a>
### Назначение

Инфраструктура выполнения сгенерированных XSLT-преобразований.

Основной тип `XmlQueryRuntime`.

<a name="entry-csharp-using-system-xml-xsl-runtime-когда-использовать"></a>
### Когда использовать

Изучайте `XmlQueryRuntime`, когда диагностика касается внутреннего исполнения скомпилированного XSLT; приложения запускают преобразование через `XslCompiledTransform`.

<a name="entry-csharp-using-system-xml-xsl-runtime-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Xml.Xsl.Runtime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.dll`

<a name="entry-csharp-using-system-xml-xsl-runtime-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

<a name="entry-csharp-using-system-xml-xsl-runtime-см-также"></a>
### См. также

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml-xsl"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml-xsl) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml-xsl)

<a name="entry-csharp-using-system-xml-xsl-using-systemxmlxsl"></a>
## `using System.Xml.Xsl;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-xsl-назначение"></a>
### Назначение

Параметры и выполнение XSLT-преобразований XML.

Основной тип `XsltArgumentList`.

<a name="entry-csharp-using-system-xml-xsl-когда-использовать"></a>
### Когда использовать

Передавайте параметры через `XsltArgumentList`, когда одно XSLT-преобразование должно поддерживать несколько режимов вывода, например разный лимит записей.

<a name="entry-csharp-using-system-xml-xsl-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Xml.Xsl;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-xsl-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

<a name="entry-csharp-using-system-xml-xsl-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

<a name="entry-csharp-using-system-xml-xsl-см-также"></a>
### См. также

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-system-xml"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-system-xml) · [한국어](KO-CSharp-Namespace-Reference-02#entry-csharp-using-system-xml)

<a name="entry-csharp-using-system-xml-using-systemxml"></a>
## `using System.Xml;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-system-xml-назначение"></a>
### Назначение

Потоковое чтение и запись XML, работа с DOM.

Основной тип `XmlReader`.

<a name="entry-csharp-using-system-xml-когда-использовать"></a>
### Когда использовать

Берите `XmlReader`, когда документ нужно читать последовательно и извлекать отдельные элементы без построения полного дерева.

<a name="entry-csharp-using-system-xml-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using System.Xml;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- Сборка перенаправляет типы в другую DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

<a name="entry-csharp-using-system-xml-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

<a name="entry-csharp-using-system-xml-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

<a name="entry-csharp-using-system-xml-см-также"></a>
### См. также

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


<a name="entry-csharp-using-zlibnative"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [한국어](KO-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative)

<a name="entry-csharp-using-zlibnative-using-zlibnative"></a>
## `using ZLibNative;`

[Пространства имён C#](RU-CSharp-Using-Index)

<a name="entry-csharp-using-zlibnative-назначение"></a>
### Назначение

Обёртка zlib для нативной интеграции движка.

Основной тип `ZLIBStream`.

<a name="entry-csharp-using-zlibnative-когда-использовать"></a>
### Когда использовать

Проверяйте сборку `ZLIBStream`, когда диагностика клиента должна установить, какая нативная обёртка сжатия загружена.

<a name="entry-csharp-using-zlibnative-подключение-в-движке"></a>
### Подключение в движке

- Явная директива `using ZLibNative;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.Utility.dll`

<a name="entry-csharp-using-zlibnative-короткий-пример--cs"></a>
### Короткий пример · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

<a name="entry-csharp-using-zlibnative-практический-пример--cs"></a>
### Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

<a name="entry-csharp-using-zlibnative-см-также"></a>
### См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)


