[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains web utility methods for URL, HTML and query text encoding.

Representative type `HttpUtility`.

## When to use it

Use `HttpUtility.ParseQueryString` when compatibility code needs to read a named parameter from a URL query string.

## Availability in the engine

- Explicit directive `using System.Web;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Web.HttpUtility.dll`
- Assembly forwards types to another DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## Quick example · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## Related topics

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
