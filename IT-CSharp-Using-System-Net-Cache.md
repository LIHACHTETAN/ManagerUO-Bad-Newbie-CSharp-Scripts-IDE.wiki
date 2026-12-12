[Українська](CSharp-Using-System-Net-Cache) · [Русский](RU-CSharp-Using-System-Net-Cache) · [English](EN-CSharp-Using-System-Net-Cache) · [Deutsch](DE-CSharp-Using-System-Net-Cache) · [Français](FR-CSharp-Using-System-Net-Cache) · [Italiano](IT-CSharp-Using-System-Net-Cache) · [Español](ES-CSharp-Using-System-Net-Cache) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Cache) · [日本語](JA-CSharp-Using-System-Net-Cache) · [한국어](KO-CSharp-Using-System-Net-Cache)

# `using System.Net.Cache;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene i criteri di cache della precedente API WebRequest.

Tipo rappresentativo `HttpRequestCachePolicy`.

## Quando usarlo

Usa `HttpRequestCachePolicy` per diagnosticare il ricaricamento delle risorse in una vecchia integrazione `WebRequest`.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Cache;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Primitives.dll`, `System.Net.Requests.dll`

## Esempio breve · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
