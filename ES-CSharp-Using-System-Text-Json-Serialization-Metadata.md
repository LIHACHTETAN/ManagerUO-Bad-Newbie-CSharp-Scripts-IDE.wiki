[Українська](CSharp-Using-System-Text-Json-Serialization-Metadata) · [Русский](RU-CSharp-Using-System-Text-Json-Serialization-Metadata) · [English](EN-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Deutsch](DE-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Français](FR-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Italiano](IT-CSharp-Using-System-Text-Json-Serialization-Metadata) · [Español](ES-CSharp-Using-System-Text-Json-Serialization-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json-Serialization-Metadata) · [日本語](JA-CSharp-Using-System-Text-Json-Serialization-Metadata) · [한국어](KO-CSharp-Using-System-Text-Json-Serialization-Metadata)

# `using System.Text.Json.Serialization.Metadata;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Personaliza el contrato obtenido mediante reflexión que utiliza el serializador JSON.

Tipo representativo `DefaultJsonTypeInfoResolver`.

## Cuándo usarlo

Usa `DefaultJsonTypeInfoResolver` para diagnosticar o personalizar el contrato de tipo que usa `JsonSerializer`.

## Disponibilidad en el motor

- Directiva explícita `using System.Text.Json.Serialization.Metadata;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

## Ejemplo breve · .cs

```csharp
using System.Text.Json.Serialization.Metadata;

System.Console.WriteLine(typeof(DefaultJsonTypeInfoResolver).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json.Serialization.Metadata;
using System;

var resolver = new DefaultJsonTypeInfoResolver();
var options = new System.Text.Json.JsonSerializerOptions { TypeInfoResolver = resolver };
Console.WriteLine(options.GetTypeInfo(typeof(int)).Type.Name);
```

## Temas relacionados

- [Microsoft Learn · System.Text.Json.Serialization.Metadata](https://learn.microsoft.com/dotnet/api/system.text.json.serialization.metadata?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
