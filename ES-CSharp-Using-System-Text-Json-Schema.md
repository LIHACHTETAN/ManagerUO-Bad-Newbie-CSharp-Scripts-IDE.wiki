[Українська](CSharp-Using-System-Text-Json-Schema) · [Русский](RU-CSharp-Using-System-Text-Json-Schema) · [English](EN-CSharp-Using-System-Text-Json-Schema) · [Deutsch](DE-CSharp-Using-System-Text-Json-Schema) · [Français](FR-CSharp-Using-System-Text-Json-Schema) · [Italiano](IT-CSharp-Using-System-Text-Json-Schema) · [Español](ES-CSharp-Using-System-Text-Json-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Schema) · [日本語](JA-CSharp-Using-System-Text-Json-Schema) · [한국어](KO-CSharp-Using-System-Text-Json-Schema)

# `using System.Text.Json.Schema;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Exporta un esquema JSON que describe un contrato de serialización .NET.

Tipo representativo `JsonSchemaExporter`.

## Cuándo usarlo

Usa `JsonSchemaExporter` para documentar o validar la forma JSON de un tipo con las opciones actuales del serializador.

## Disponibilidad en el motor

- Directiva explícita `using System.Text.Json.Schema;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

## Ejemplo breve · .cs

```csharp
using System.Text.Json.Schema;

System.Console.WriteLine(typeof(JsonSchemaExporter).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json.Schema;
using System;

var options = System.Text.Json.JsonSerializerOptions.Default;
var schema = JsonSchemaExporter.GetJsonSchemaAsNode(options, typeof(int));
Console.WriteLine(schema["type"]);
```

## Temas relacionados

- [Microsoft Learn · System.Text.Json.Schema](https://learn.microsoft.com/dotnet/api/system.text.json.schema?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
