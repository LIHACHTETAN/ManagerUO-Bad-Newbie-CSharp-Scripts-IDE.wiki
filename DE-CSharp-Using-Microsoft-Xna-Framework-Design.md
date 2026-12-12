[Українська](CSharp-Using-Microsoft-Xna-Framework-Design) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Design) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Design) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Design) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Design) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Design) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Design) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Design) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Design) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Design)

# `using Microsoft.Xna.Framework.Design;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Konverter für mathematische FNA-Typen und Entwurfszeitwerte.

Beispieltyp `Vector2Converter`.

## Wann verwenden

Untersuche oder konvertiere einen Vektor in einer Eigenschaftenansicht mit TypeConverter-Unterstützung.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Design;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Design;

System.Console.WriteLine(typeof(Vector2Converter).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Design;

var converter = new Vector2Converter();
Console.WriteLine(converter.CanConvertTo(typeof(string)));
```

## Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
