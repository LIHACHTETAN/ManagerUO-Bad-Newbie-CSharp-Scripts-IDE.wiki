[Українська](CSharp-Using-System-Windows-Input) · [Русский](RU-CSharp-Using-System-Windows-Input) · [English](EN-CSharp-Using-System-Windows-Input) · [Deutsch](DE-CSharp-Using-System-Windows-Input) · [Français](FR-CSharp-Using-System-Windows-Input) · [Italiano](IT-CSharp-Using-System-Windows-Input) · [Español](ES-CSharp-Using-System-Windows-Input) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Input) · [日本語](JA-CSharp-Using-System-Windows-Input) · [한국어](KO-CSharp-Using-System-Windows-Input)

# `using System.Windows.Input;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Defines a command contract commonly used for UI bindings.

Representative type `ICommand`.

## When to use it

Bind `ICommand` to a button in a compatible UI when the command itself should decide availability through `CanExecute`.

## Availability in the engine

- Explicit directive `using System.Windows.Input;`
- Graphical client, Background session, Offline editor
- Assemblies `System.ObjectModel.dll`
- Assembly forwards types to another DLL `System.ObjectModel.dll`

## Quick example · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

## Related topics

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
