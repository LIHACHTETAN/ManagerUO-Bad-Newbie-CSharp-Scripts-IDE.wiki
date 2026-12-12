[Українська](CSharp-Using-System-Windows-Markup) · [Русский](RU-CSharp-Using-System-Windows-Markup) · [English](EN-CSharp-Using-System-Windows-Markup) · [Deutsch](DE-CSharp-Using-System-Windows-Markup) · [Français](FR-CSharp-Using-System-Windows-Markup) · [Italiano](IT-CSharp-Using-System-Windows-Markup) · [Español](ES-CSharp-Using-System-Windows-Markup) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Markup) · [日本語](JA-CSharp-Using-System-Windows-Markup) · [한국어](KO-CSharp-Using-System-Windows-Markup)

# `using System.Windows.Markup;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Names metadata used by XAML value serialization tooling.

Representative type `ValueSerializerAttribute`.

## When to use it

Check `ValueSerializerAttribute` when XAML tooling needs to find the type-specific mechanism for converting a value to a textual representation.

## Availability in the engine

- Explicit directive `using System.Windows.Markup;`
- Graphical client, Background session, Offline editor
- Assemblies `System.ObjectModel.dll`
- Assembly forwards types to another DLL `System.ObjectModel.dll`

## Quick example · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Related topics

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
