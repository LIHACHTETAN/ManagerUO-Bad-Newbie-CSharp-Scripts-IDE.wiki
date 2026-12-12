[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Descrive i tipi di contenuto MIME, la disposizione degli allegati e le codifiche di trasferimento.

Tipo rappresentativo `ContentType`.

## Quando usarlo

Analizza la dichiarazione MIME di un allegato di testo con `ContentType` e conserva a parte il valore `charset`.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Mime;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Mail.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.Mail.dll`

## Esempio breve · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
