[Українська](CSharp-Using-Microsoft-Xna-Framework-Content) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Content) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Content) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Content) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Content) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Content) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Content) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Content) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Content) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Content)

# `using Microsoft.Xna.Framework.Content;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Asset-Laden und Serialisierungsmetadaten für kompilierte XNA/FNA-Inhalte.

Beispieltyp `ContentSerializerAttribute`.

## Wann verwenden

Lies die Optionen eines Inhaltsmodells vor dem Start der Grafik- oder Audio-Laufzeit.

## Verfügbarkeit in der Engine

- Explizite Direktive `using Microsoft.Xna.Framework.Content;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `FNA.dll`

## Kurzes Beispiel · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

## Verwandte Themen

- [FNA](https://fna-xna.github.io/)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
