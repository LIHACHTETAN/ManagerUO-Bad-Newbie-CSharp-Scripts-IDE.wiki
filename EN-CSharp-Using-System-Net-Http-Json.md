[Українська](CSharp-Using-System-Net-Http-Json) · [Русский](RU-CSharp-Using-System-Net-Http-Json) · [English](EN-CSharp-Using-System-Net-Http-Json) · [Deutsch](DE-CSharp-Using-System-Net-Http-Json) · [Français](FR-CSharp-Using-System-Net-Http-Json) · [Italiano](IT-CSharp-Using-System-Net-Http-Json) · [Español](ES-CSharp-Using-System-Net-Http-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Json) · [日本語](JA-CSharp-Using-System-Net-Http-Json) · [한국어](KO-CSharp-Using-System-Net-Http-Json)

# `using System.Net.Http.Json;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Serializes HTTP request bodies and decodes JSON responses.

Representative type `JsonContent`.

## When to use it

Use `JsonContent.Create` when turning a typed payload into an HTTP JSON body and checking the resulting representation before sending.

## Availability in the engine

- Explicit directive `using System.Net.Http.Json;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Net.Http.Json.dll`

## Quick example · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

## Related topics

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
