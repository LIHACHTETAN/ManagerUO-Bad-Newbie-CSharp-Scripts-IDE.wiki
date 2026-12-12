[Українська](CSharp-Using-System-Xml-Linq) · [Русский](RU-CSharp-Using-System-Xml-Linq) · [English](EN-CSharp-Using-System-Xml-Linq) · [Deutsch](DE-CSharp-Using-System-Xml-Linq) · [Français](FR-CSharp-Using-System-Xml-Linq) · [Italiano](IT-CSharp-Using-System-Xml-Linq) · [Español](ES-CSharp-Using-System-Xml-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Linq) · [日本語](JA-CSharp-Using-System-Xml-Linq) · [한국어](KO-CSharp-Using-System-Xml-Linq)

# `using System.Xml.Linq;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta alberi XML che si possono interrogare e modificare tramite LINQ.

Tipo rappresentativo `XElement`.

## Quando usarlo

Usa `XElement` se un piccolo documento XML entra in memoria e serve accedere direttamente a elementi e attributi.

## Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Linq;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.Linq.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.Linq.dll`, `System.Xml.XDocument.dll`

## Esempio breve · .cs

```csharp
using System.Xml.Linq;

System.Console.WriteLine(typeof(XElement).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Linq;
using System;

var xml = XElement.Parse("<items><item id='1'/></items>");
Console.WriteLine((int?)xml.Element("item")?.Attribute("id"));
```

## Argomenti correlati

- [Microsoft Learn · System.Xml.Linq](https://learn.microsoft.com/dotnet/api/system.xml.linq?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
