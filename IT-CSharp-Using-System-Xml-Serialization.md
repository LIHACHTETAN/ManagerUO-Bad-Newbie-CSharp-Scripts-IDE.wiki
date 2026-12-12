[Українська](CSharp-Using-System-Xml-Serialization) · [Русский](RU-CSharp-Using-System-Xml-Serialization) · [English](EN-CSharp-Using-System-Xml-Serialization) · [Deutsch](DE-CSharp-Using-System-Xml-Serialization) · [Français](FR-CSharp-Using-System-Xml-Serialization) · [Italiano](IT-CSharp-Using-System-Xml-Serialization) · [Español](ES-CSharp-Using-System-Xml-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Serialization) · [日本語](JA-CSharp-Using-System-Xml-Serialization) · [한국어](KO-CSharp-Using-System-Xml-Serialization)

# `using System.Xml.Serialization;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Associa i contratti dati pubblici di .NET a elementi e attributi XML.

Tipo rappresentativo `XmlSerializer`.

## Quando usarlo

Usa `XmlSerializer` se il client attende XML ottenuto da membri pubblici o da un semplice valore tipizzato.

## Disponibilità nel motore

- Direttiva esplicita `using System.Xml.Serialization;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.Xml.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XmlSerializer.dll`

## Esempio breve · .cs

```csharp
using System.Xml.Serialization;

System.Console.WriteLine(typeof(XmlSerializer).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Xml.Serialization;
using System;

var serializer = new XmlSerializer(typeof(int));
using var text = new System.IO.StringWriter();
serializer.Serialize(text, 42);
Console.WriteLine(text.ToString());
```

## Argomenti correlati

- [Microsoft Learn · System.Xml.Serialization](https://learn.microsoft.com/dotnet/api/system.xml.serialization?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
