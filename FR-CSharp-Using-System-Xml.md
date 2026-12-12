[Українська](CSharp-Using-System-Xml) · [Русский](RU-CSharp-Using-System-Xml) · [English](EN-CSharp-Using-System-Xml) · [Deutsch](DE-CSharp-Using-System-Xml) · [Français](FR-CSharp-Using-System-Xml) · [Italiano](IT-CSharp-Using-System-Xml) · [Español](ES-CSharp-Using-System-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Xml) · [日本語](JA-CSharp-Using-System-Xml) · [한국어](KO-CSharp-Using-System-Xml)

# `using System.Xml;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Lit et écrit du XML à l’aide de lecteurs et de rédacteurs en flux et du DOM.

Type représentatif `XmlReader`.

## Quand l’utiliser

Utilisez `XmlReader` pour parcourir le XML en flux et extraire des éléments sans charger l’arbre entier.

## Disponibilité dans le moteur

- Directive explicite `using System.Xml;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- L’assemblage transfère les types à une autre DLL `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

## Exemple court · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

## Rubriques associées

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
