[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene utilità Web per codificare URL, HTML e stringhe di query.

Tipo rappresentativo `HttpUtility`.

## Quando usarlo

Usa `HttpUtility.ParseQueryString` nel codice di compatibilità per leggere un parametro con nome dalla query di un URL.

## Disponibilità nel motore

- Direttiva esplicita `using System.Web;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Web.HttpUtility.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## Esempio breve · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## Argomenti correlati

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
