[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Contiene funciones web para codificar URL, HTML y cadenas de consulta.

Tipo representativo `HttpUtility`.

## Cuándo usarlo

Usa `HttpUtility.ParseQueryString` en código de compatibilidad para leer un parámetro con nombre de la consulta de una URL.

## Disponibilidad en el motor

- Directiva explícita `using System.Web;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Web.HttpUtility.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## Ejemplo breve · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## Temas relacionados

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
