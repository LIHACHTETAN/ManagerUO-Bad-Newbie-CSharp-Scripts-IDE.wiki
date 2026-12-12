[Українська](CSharp-Using-System-Buffers-Text) · [Русский](RU-CSharp-Using-System-Buffers-Text) · [English](EN-CSharp-Using-System-Buffers-Text) · [Deutsch](DE-CSharp-Using-System-Buffers-Text) · [Français](FR-CSharp-Using-System-Buffers-Text) · [Italiano](IT-CSharp-Using-System-Buffers-Text) · [Español](ES-CSharp-Using-System-Buffers-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers-Text) · [日本語](JA-CSharp-Using-System-Buffers-Text) · [한국어](KO-CSharp-Using-System-Buffers-Text)

# `using System.Buffers.Text;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Parser und Formatierer für UTF-8-Puffer.

Beispieltyp `Utf8Parser`.

## Wann verwenden

Lies einen numerischen Präfix und verwende die verbrauchte Byte-Anzahl für das nächste Feld.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Buffers.Text;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Buffers.Text;

System.Console.WriteLine(typeof(Utf8Parser).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Buffers.Text;

if (Utf8Parser.TryParse("42,iron"u8, out int amount, out int consumed))
    Console.WriteLine($"{amount} ({consumed} bytes)");
```

## Verwandte Themen

- [Microsoft Learn · System.Buffers.Text](https://learn.microsoft.com/dotnet/api/system.buffers.text?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers.text?view=net-10.0`
