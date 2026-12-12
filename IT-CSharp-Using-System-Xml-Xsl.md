[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Configura gli argomenti XSLT ed esegue le trasformazioni dei fogli di stile.

Tipo rappresentativo `XsltArgumentList`.

## Quando usarlo

Parametrizza una trasformazione XSLT riutilizzabile con `XsltArgumentList`, ad esempio per assegnare un limite di elementi a ogni report.

## Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Xsl;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Esempio breve · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## Argomenti correlati

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
