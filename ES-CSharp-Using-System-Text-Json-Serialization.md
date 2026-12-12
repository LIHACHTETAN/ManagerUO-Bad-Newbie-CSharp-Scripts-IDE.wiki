[Українська](CSharp-Using-System-Text-Json-Serialization) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization) · [English](EN-CSharp-Using-System-Text-Json-Serialization) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization) · [Français](FR-CSharp-Using-System-Text-Json-Serialization) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization) · [Español](ES-CSharp-Using-System-Text-Json-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization)

# `using System.Text.Json.Serialization;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Controla los nombres JSON, los convertidores y los contratos generados a partir del código fuente.

Tipo representativo `JsonPropertyNameAttribute`.

## Cuándo usarlo

Establece `JsonPropertyName` si un campo JSON debe conservar su nombre externo aunque se renombre la propiedad C#.

## Disponibilidad en el motor

- Directiva explícita `using System.Text.Json.Serialization;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

## Ejemplo breve · .cs

```csharp
using System.Text.Json.Serialization;

System.Console.WriteLine(typeof(JsonPropertyNameAttribute).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json.Serialization;
using System;

var value = new Reading(3);
Console.WriteLine(System.Text.Json.JsonSerializer.Serialize(value));
record Reading([property: JsonPropertyName("count")] int Count);
```

## Temas relacionados

- [Microsoft Learn · System.Text.Json.Serialization](https://learn.microsoft.com/dotnet/api/system.text.json.serialization?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
