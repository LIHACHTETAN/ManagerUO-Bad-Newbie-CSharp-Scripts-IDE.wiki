[Українська](CSharp-Using-System-Net-Http-Headers) · [Русский](RU-CSharp-Using-System-Net-Http-Headers) · [English](EN-CSharp-Using-System-Net-Http-Headers) · [Deutsch](DE-CSharp-Using-System-Net-Http-Headers) · [Français](FR-CSharp-Using-System-Net-Http-Headers) · [Italiano](IT-CSharp-Using-System-Net-Http-Headers) · [Español](ES-CSharp-Using-System-Net-Http-Headers) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Headers) · [日本語](JA-CSharp-Using-System-Net-Http-Headers) · [한국어](KO-CSharp-Using-System-Net-Http-Headers)

# `using System.Net.Http.Headers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Analizza e formatta le intestazioni HTTP tipizzate.

Tipo rappresentativo `MediaTypeHeaderValue`.

## Quando usarlo

Usa `MediaTypeHeaderValue` per leggere separatamente tipo di supporto e codifica dei caratteri da un’intestazione `Content-Type` ricevuta.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Http.Headers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Http.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Http.dll`

## Esempio breve · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
