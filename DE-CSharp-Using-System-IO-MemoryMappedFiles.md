[Українська](CSharp-Using-System-IO-MemoryMappedFiles) · [Русский](RU-CSharp-Using-System-IO-MemoryMappedFiles) · [English](EN-CSharp-Using-System-IO-MemoryMappedFiles) · [Deutsch](DE-CSharp-Using-System-IO-MemoryMappedFiles) · [Français](FR-CSharp-Using-System-IO-MemoryMappedFiles) · [Italiano](IT-CSharp-Using-System-IO-MemoryMappedFiles) · [Español](ES-CSharp-Using-System-IO-MemoryMappedFiles) · [繁體中文](ZH-TW-CSharp-Using-System-IO-MemoryMappedFiles) · [日本語](JA-CSharp-Using-System-IO-MemoryMappedFiles) · [한국어](KO-CSharp-Using-System-IO-MemoryMappedFiles)

# `using System.IO.MemoryMappedFiles;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Bildet einen Bereich im Speicher ab, um über Offsets auf Binärdaten zuzugreifen.

Beispieltyp `MemoryMappedFile`.

## Wann verwenden

Verwenden Sie eine Speicheransicht, um wiederholt auf binäre Felder an bekannten Offsets zuzugreifen, und prüfen Sie vorher, ob der benötigte Bereich hineinpasst.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.IO.MemoryMappedFiles;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.IO.MemoryMappedFiles.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.IO.MemoryMappedFiles.dll`

## Kurzes Beispiel · .cs

```csharp
using System.IO.MemoryMappedFiles;

System.Console.WriteLine(typeof(MemoryMappedFile).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.IO.MemoryMappedFiles;
using System;

using var map = MemoryMappedFile.CreateNew(null, 64);
using var view = map.CreateViewAccessor();
view.Write(0, 42);
Console.WriteLine(view.ReadInt32(0));
```

## Verwandte Themen

- [Microsoft Learn · System.IO.MemoryMappedFiles](https://learn.microsoft.com/dotnet/api/system.io.memorymappedfiles?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
