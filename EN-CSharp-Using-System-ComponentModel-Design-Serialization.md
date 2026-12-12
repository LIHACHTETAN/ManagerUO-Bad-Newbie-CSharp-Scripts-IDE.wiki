[Українська](CSharp-Using-System-ComponentModel-Design-Serialization) · [Русский](RU-CSharp-Using-System-ComponentModel-Design-Serialization) · [English](EN-CSharp-Using-System-ComponentModel-Design-Serialization) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design-Serialization) · [Français](FR-CSharp-Using-System-ComponentModel-Design-Serialization) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design-Serialization) · [Español](ES-CSharp-Using-System-ComponentModel-Design-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design-Serialization) · [日本語](JA-CSharp-Using-System-ComponentModel-Design-Serialization) · [한국어](KO-CSharp-Using-System-ComponentModel-Design-Serialization)

# `using System.ComponentModel.Design.Serialization;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Design-time descriptions that reconstruct component values.

Representative type `InstanceDescriptor`.

## When to use it

Record how to recreate a TimeSpan for a design-time serializer or property exporter.

## Availability in the engine

- Explicit directive `using System.ComponentModel.Design.Serialization;`
- Graphical client, Background session, Offline editor
- Assemblies `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- Assembly forwards types to another DLL `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

## Quick example · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

## Related topics

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`
