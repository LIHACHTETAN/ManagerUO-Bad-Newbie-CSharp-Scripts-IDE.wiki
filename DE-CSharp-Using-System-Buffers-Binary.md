[Українська](CSharp-Using-System-Buffers-Binary) · [Русский](RU-CSharp-Using-System-Buffers-Binary) · [English](EN-CSharp-Using-System-Buffers-Binary) · [Deutsch](DE-CSharp-Using-System-Buffers-Binary) · [Français](FR-CSharp-Using-System-Buffers-Binary) · [Italiano](IT-CSharp-Using-System-Buffers-Binary) · [Español](ES-CSharp-Using-System-Buffers-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Binary) · [日本語](JA-CSharp-Using-System-Buffers-Binary) · [한국어](KO-CSharp-Using-System-Buffers-Binary)

# `using System.Buffers.Binary;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Lesen und Schreiben binärer Werte in definierter Byte-Reihenfolge.

Beispieltyp `BinaryPrimitives`.

## Wann verwenden

Lies ein Kopfzeilenfeld entsprechend der Reihenfolge des Dateiformats.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Buffers.Binary;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Memory.dll`, `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Buffers.Binary;

System.Console.WriteLine(typeof(BinaryPrimitives).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Buffers.Binary;

byte[] field = [0x01, 0x2C];
Console.WriteLine(BinaryPrimitives.ReadUInt16BigEndian(field));
```

## Verwandte Themen

- [Microsoft Learn · System.Buffers.Binary](https://learn.microsoft.com/dotnet/api/system.buffers.binary?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.binary?view=net-10.0`
