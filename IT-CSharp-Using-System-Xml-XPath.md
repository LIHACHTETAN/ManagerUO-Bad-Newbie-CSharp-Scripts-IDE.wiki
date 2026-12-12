[Українська](CSharp-Using-System-Xml-XPath) · [Русский](RU-CSharp-Using-System-Xml-XPath) · [English](EN-CSharp-Using-System-Xml-XPath) · [Deutsch](DE-CSharp-Using-System-Xml-XPath) · [Français](FR-CSharp-Using-System-Xml-XPath) · [Italiano](IT-CSharp-Using-System-Xml-XPath) · [Español](ES-CSharp-Using-System-Xml-XPath) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-XPath) · [日本語](JA-CSharp-Using-System-Xml-XPath) · [한국어](KO-CSharp-Using-System-Xml-XPath)

# `using System.Xml.XPath;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Valuta espressioni di percorso su XML e fornisce strumenti di navigazione.

Tipo rappresentativo `XPathDocument`.

## Quando usarlo

Usa `XPathDocument` e `CreateNavigator` per applicare la stessa query XPath a documenti con strutture simili.

## Disponibilità nel motore

- Direttiva esplicita `using System.Xml.XPath;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.XPath.XDocument.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XPath.XDocument.dll`, `System.Xml.XPath.dll`

## Esempio breve · .cs

```csharp
using System.Xml.XPath;

System.Console.WriteLine(typeof(XPathDocument).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.XPath;
using System;

var doc = new XPathDocument(new System.IO.StringReader("<x><n>42</n></x>"));
Console.WriteLine(doc.CreateNavigator().Evaluate("string(/x/n)"));
```

## Argomenti correlati

- [Microsoft Learn · System.Xml.XPath](https://learn.microsoft.com/dotnet/api/system.xml.xpath?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
