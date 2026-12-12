[Українська](CSharp-Using-System-Drawing-Imaging) · [Русский](RU-CSharp-Using-System-Drawing-Imaging) · [English](EN-CSharp-Using-System-Drawing-Imaging) · [Deutsch](DE-CSharp-Using-System-Drawing-Imaging) · [Français](FR-CSharp-Using-System-Drawing-Imaging) · [Italiano](IT-CSharp-Using-System-Drawing-Imaging) · [Español](ES-CSharp-Using-System-Drawing-Imaging) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Imaging) · [日本語](JA-CSharp-Using-System-Drawing-Imaging) · [한국어](KO-CSharp-Using-System-Drawing-Imaging)

# `using System.Drawing.Imaging;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Pixellayouts, Bildcodecs und Bildtransformationstypen.

Beispieltyp `PixelFormat`.

## Wann verwenden

Wähle ein Pixelformat mit eigenen Kanälen für Alpha, Rot, Grün und Blau.

## Verfügbarkeit in der Engine

- Zusätzlicher Assemblyverweis erforderlich `using System.Drawing.Imaging;`
- Assemblys `System.Drawing.Common.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Drawing.Common.dll`

## Kurzes Beispiel · .cs

Ein Beispiel für eine externe Assembly benötigt in der Standarddistribution eine zusätzliche Abhängigkeit.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

## Verwandte Themen

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`
