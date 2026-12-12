[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält Bausteine des Protokolls für die interne Pipe des Clientadapters.

Beispieltyp `PacketTypes`.

## Wann verwenden

Prüfe `PacketTypes` bei Änderungen an beiden Enden des internen Adapterkanals, damit die Nachrichtentypen übereinstimmen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using CUO_APINetPipes;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `cuoapi.dll`

## Kurzes Beispiel · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## Verwandte Themen

- [UO API](DE-Runtime-API-Alphabetical-Index)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
