[Українська](CSharp-Using-System-Reflection-Metadata) · [Русский](RU-CSharp-Using-System-Reflection-Metadata) · [English](EN-CSharp-Using-System-Reflection-Metadata) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata) · [Français](FR-CSharp-Using-System-Reflection-Metadata) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata) · [Español](ES-CSharp-Using-System-Reflection-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata) · [日本語](JA-CSharp-Using-System-Reflection-Metadata) · [한국어](KO-CSharp-Using-System-Reflection-Metadata)

# `using System.Reflection.Metadata;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Liest oder erstellt verwaltete Metadaten, ohne die Zielassembly auszuführen.

Beispieltyp `BlobBuilder`.

## Wann verwenden

Erstellen Sie mit `BlobBuilder` die exakte Bytesequenz eines Metadaten-Blobs in einem Assemblywerkzeug.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Reflection.Metadata;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

## Verwandte Themen

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
