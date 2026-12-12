[Українська](CSharp-Using-System-Xml-Xsl-Runtime) · [Русский](RU-CSharp-Using-System-Xml-Xsl-Runtime) · [English](EN-CSharp-Using-System-Xml-Xsl-Runtime) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl-Runtime) · [Français](FR-CSharp-Using-System-Xml-Xsl-Runtime) · [Italiano](IT-CSharp-Using-System-Xml-Xsl-Runtime) · [Español](ES-CSharp-Using-System-Xml-Xsl-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl-Runtime) · [日本語](JA-CSharp-Using-System-Xml-Xsl-Runtime) · [한국어](KO-CSharp-Using-System-Xml-Xsl-Runtime)

# `using System.Xml.Xsl.Runtime;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene l’infrastruttura di esecuzione del codice generato dai fogli di stile.

Tipo rappresentativo `XmlQueryRuntime`.

## Quando usarlo

Esamina `XmlQueryRuntime` per diagnosticare i dettagli dell’XSLT compilato e in genere esegui le trasformazioni con `XslCompiledTransform`.

## Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Xsl.Runtime;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.dll`

## Esempio breve · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

## Argomenti correlati

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
