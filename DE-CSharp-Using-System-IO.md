[Українська](CSharp-Using-System-IO) · [Русский](RU-CSharp-Using-System-IO) · [English](EN-CSharp-Using-System-IO) · [Deutsch](DE-CSharp-Using-System-IO) · [Français](FR-CSharp-Using-System-IO) · [Italiano](IT-CSharp-Using-System-IO) · [Español](ES-CSharp-Using-System-IO) · [繁體中文](ZH-TW-CSharp-Using-System-IO) · [日本語](JA-CSharp-Using-System-IO) · [한국어](KO-CSharp-Using-System-IO)

# `using System.IO;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Liest und schreibt Daten in Streams und Dateien und verwaltet Verzeichnisse.

Beispieltyp `MemoryStream`.

## Wann verwenden

Setzen Sie `MemoryStream` ein, um das Lesen und Schreiben von Bytes über dieselbe `Stream`-Schnittstelle wie bei Produktivdateien zu testen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.FileSystem.AccessControl.dll`, `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.IO.Packaging.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.IO;

System.Console.WriteLine(typeof(MemoryStream).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO;
using System;

using var stream = new MemoryStream();
stream.WriteByte(65);
stream.Position = 0;
Console.WriteLine(stream.ReadByte());
```

## Verwandte Themen

- [Microsoft Learn · System.IO](https://learn.microsoft.com/dotnet/api/system.io?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
