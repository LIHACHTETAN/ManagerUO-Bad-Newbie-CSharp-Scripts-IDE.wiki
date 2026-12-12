[Українська](CSharp-Using-System-Net-Http-Json) · [Русский](RU-CSharp-Using-System-Net-Http-Json) · [English](EN-CSharp-Using-System-Net-Http-Json) · [Deutsch](DE-CSharp-Using-System-Net-Http-Json) · [Français](FR-CSharp-Using-System-Net-Http-Json) · [Italiano](IT-CSharp-Using-System-Net-Http-Json) · [Español](ES-CSharp-Using-System-Net-Http-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Json) · [日本語](JA-CSharp-Using-System-Net-Http-Json) · [한국어](KO-CSharp-Using-System-Net-Http-Json)

# `using System.Net.Http.Json;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Serializa los cuerpos de las solicitudes HTTP y deserializa las respuestas JSON.

Tipo representativo `JsonContent`.

## Cuándo usarlo

Usa `JsonContent.Create` para convertir datos con tipo en un cuerpo HTTP JSON y revisar el resultado antes de enviarlo.

## Disponibilidad en el motor

- Directiva explícita `using System.Net.Http.Json;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Net.Http.Json.dll`

## Ejemplo breve · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

## Temas relacionados

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
