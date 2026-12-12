[Українська](CSharp-Using-System-Text-Json) · [Русский](RU-CSharp-Using-System-Text-Json) · [English](EN-CSharp-Using-System-Text-Json) · [Deutsch](DE-CSharp-Using-System-Text-Json) · [Français](FR-CSharp-Using-System-Text-Json) · [Italiano](IT-CSharp-Using-System-Text-Json) · [Español](ES-CSharp-Using-System-Text-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Json) · [日本語](JA-CSharp-Using-System-Text-Json) · [한국어](KO-CSharp-Using-System-Text-Json)

# `using System.Text.Json;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Lee JSON estructurado y serializa objetos .NET ordinarios.

Tipo representativo `JsonDocument`.

## Cuándo usarlo

Usa `JsonDocument` para leer algunas propiedades JSON y libéralo cuando termines de inspeccionarlas.

## Disponibilidad en el motor

- Directiva explícita `using System.Text.Json;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Text.Json.dll`

## Ejemplo breve · .cs

```csharp
using System.Text.Json;

System.Console.WriteLine(typeof(JsonDocument).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Text.Json;
using System;

using var json = JsonDocument.Parse("""{"count":3}""");
Console.WriteLine(json.RootElement.GetProperty("count").GetInt32());
```

## Temas relacionados

- [Microsoft Learn · System.Text.Json](https://learn.microsoft.com/dotnet/api/system.text.json?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
