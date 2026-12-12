[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Risolve le entità XML da dati precaricati per l’elaborazione esplicitamente offline.

Tipo rappresentativo `XmlPreloadedResolver`.

## Quando usarlo

Usa `XmlPreloadedResolver` per risolvere risorse XML note da copie precaricate, anche durante l’elaborazione offline.

## Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Resolvers;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Esempio breve · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
