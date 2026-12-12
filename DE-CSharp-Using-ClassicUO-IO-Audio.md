[Українська](CSharp-Using-ClassicUO-IO-Audio) · [Русский](RU-CSharp-Using-ClassicUO-IO-Audio) · [English](EN-CSharp-Using-ClassicUO-IO-Audio) · [Deutsch](DE-CSharp-Using-ClassicUO-IO-Audio) · [Français](FR-CSharp-Using-ClassicUO-IO-Audio) · [Italiano](IT-CSharp-Using-ClassicUO-IO-Audio) · [Español](ES-CSharp-Using-ClassicUO-IO-Audio) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO-Audio) · [日本語](JA-CSharp-Using-ClassicUO-IO-Audio) · [한국어](KO-CSharp-Using-ClassicUO-IO-Audio)

# `using ClassicUO.IO.Audio;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Clienttypen für Sound- und Musikquellen.

Beispieltyp `UOSound`.

## Wann verwenden

Erkenne UOSound in einem lokal gelesenen Ressourcenregister.

## Verfügbarkeit in der Engine

- Explizite Direktive `using ClassicUO.IO.Audio;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `ClassicUO.IO.dll`

## Kurzes Beispiel · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
