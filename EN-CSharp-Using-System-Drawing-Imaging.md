[Українська](CSharp-Using-System-Drawing-Imaging) · [Русский](RU-CSharp-Using-System-Drawing-Imaging) · [English](EN-CSharp-Using-System-Drawing-Imaging) · [Deutsch](DE-CSharp-Using-System-Drawing-Imaging) · [Français](FR-CSharp-Using-System-Drawing-Imaging) · [Italiano](IT-CSharp-Using-System-Drawing-Imaging) · [Español](ES-CSharp-Using-System-Drawing-Imaging) · [繁體中文](ZH-TW-CSharp-Using-System-Drawing-Imaging) · [日本語](JA-CSharp-Using-System-Drawing-Imaging) · [한국어](KO-CSharp-Using-System-Drawing-Imaging)

# `using System.Drawing.Imaging;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Bitmap pixel layout, image codec and image transform types.

Representative type `PixelFormat`.

## When to use it

Choose a pixel format when an image-processing routine needs separate alpha, red, green and blue channels.

## Availability in the engine

- Additional assembly reference required `using System.Drawing.Imaging;`
- Assemblies `System.Drawing.Common.dll`
- Assembly forwards types to another DLL `System.Drawing.Common.dll`

## Quick example · .cs

An example for an external assembly requires the additional dependency in the bundled configuration.

```csharp
using System.Drawing.Imaging;

System.Console.WriteLine(typeof(PixelFormat).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.Drawing.Imaging;

PixelFormat format = PixelFormat.Format32bppArgb;
Console.WriteLine(format);
```

## Related topics

- [Microsoft Learn · System.Drawing.Imaging](https://learn.microsoft.com/dotnet/api/system.drawing.imaging?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.drawing.imaging?view=dotnet-plat-ext-10.0`
