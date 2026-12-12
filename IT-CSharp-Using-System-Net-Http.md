[Українська](CSharp-Using-System-Net-Http) · [Русский](RU-CSharp-Using-System-Net-Http) · [English](EN-CSharp-Using-System-Net-Http) · [Deutsch](DE-CSharp-Using-System-Net-Http) · [Français](FR-CSharp-Using-System-Net-Http) · [Italiano](IT-CSharp-Using-System-Net-Http) · [Español](ES-CSharp-Using-System-Net-Http) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http) · [日本語](JA-CSharp-Using-System-Net-Http) · [한국어](KO-CSharp-Using-System-Net-Http)

# `using System.Net.Http;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Crea richieste HTTP e legge le risposte con supporto per l’annullamento e lo streaming.

Tipo rappresentativo `HttpClient`.

## Quando usarlo

Crea un `HttpRequestMessage` per impostare metodo, URL o intestazioni prima di inviarlo tramite un `HttpClient` riutilizzato.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Http;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Http.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Http.dll`

## Esempio breve · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
