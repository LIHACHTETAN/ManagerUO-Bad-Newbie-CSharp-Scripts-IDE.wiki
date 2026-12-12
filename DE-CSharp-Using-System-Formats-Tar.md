[Українська](CSharp-Using-System-Formats-Tar) · [Русский](RU-CSharp-Using-System-Formats-Tar) · [English](EN-CSharp-Using-System-Formats-Tar) · [Deutsch](DE-CSharp-Using-System-Formats-Tar) · [Français](FR-CSharp-Using-System-Formats-Tar) · [Italiano](IT-CSharp-Using-System-Formats-Tar) · [Español](ES-CSharp-Using-System-Formats-Tar) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Tar) · [日本語](JA-CSharp-Using-System-Formats-Tar) · [한국어](KO-CSharp-Using-System-Formats-Tar)

# `using System.Formats.Tar;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Typen zum Lesen und Schreiben von TAR-Headern und Archiveinträgen.

Beispieltyp `TarWriter`.

## Wann verwenden

Erstelle ein kleines Archiv im Arbeitsspeicher, bevor du dessen Bytes speicherst oder weitergibst.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Formats.Tar;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Formats.Tar.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Formats.Tar;

System.Console.WriteLine(typeof(TarWriter).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Formats.Tar;

using var archive = new System.IO.MemoryStream();
using var data = new System.IO.MemoryStream("42"u8.ToArray());
using (var writer = new TarWriter(archive, leaveOpen: true))
    writer.WriteEntry(new PaxTarEntry(TarEntryType.RegularFile, "count.txt") { DataStream = data });
archive.Position = 0;
using var reader = new TarReader(archive);
Console.WriteLine(reader.GetNextEntry()!.Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Formats.Tar](https://learn.microsoft.com/dotnet/api/system.formats.tar?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.tar?view=net-10.0`
