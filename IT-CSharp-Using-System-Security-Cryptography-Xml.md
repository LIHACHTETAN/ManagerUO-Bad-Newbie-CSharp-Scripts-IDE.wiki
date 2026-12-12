[Українська](CSharp-Using-System-Security-Cryptography-Xml) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Xml) · [English](EN-CSharp-Using-System-Security-Cryptography-Xml) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Xml) · [Français](FR-CSharp-Using-System-Security-Cryptography-Xml) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Xml) · [Español](ES-CSharp-Using-System-Security-Cryptography-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Xml) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Xml) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Xml)

# `using System.Security.Cryptography.Xml;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce formati per la firma e la cifratura dei documenti XML.

Tipo rappresentativo `SignedXml`.

## Quando usarlo

Usa un oggetto `Reference` con un identificatore di elemento se la firma XML copre una parte specifica del documento.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Security.Cryptography.Xml;`
- Assembly `System.Security.Cryptography.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

## Argomenti correlati

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
