[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Contains infrastructure for data-contract metadata.

Representative type `DataContract`.

## When to use it

Inspect the `DataContract` type when diagnosing serializer implementation or assembly compatibility with its contract representation.

## Availability in the engine

- Explicit directive `using System.Runtime.Serialization.DataContracts;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Private.DataContractSerialization.dll`
- Assembly forwards types to another DLL `System.Private.DataContractSerialization.dll`

## Quick example · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## Related topics

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
