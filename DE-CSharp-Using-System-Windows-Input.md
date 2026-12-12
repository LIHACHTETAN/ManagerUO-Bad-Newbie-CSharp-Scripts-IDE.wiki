[Українська](CSharp-Using-System-Windows-Input) · [Русский](RU-CSharp-Using-System-Windows-Input) · [English](EN-CSharp-Using-System-Windows-Input) · [Deutsch](DE-CSharp-Using-System-Windows-Input) · [Français](FR-CSharp-Using-System-Windows-Input) · [Italiano](IT-CSharp-Using-System-Windows-Input) · [Español](ES-CSharp-Using-System-Windows-Input) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Input) · [日本語](JA-CSharp-Using-System-Windows-Input) · [한국어](KO-CSharp-Using-System-Windows-Input)

# `using System.Windows.Input;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Definiert einen Befehlsvertrag, der häufig in UI-Bindungen verwendet wird.

Beispieltyp `ICommand`.

## Wann verwenden

Binden Sie `ICommand` an eine Schaltfläche, wenn die kompatible UI deren Verfügbarkeit über `CanExecute` ermitteln soll.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Windows.Input;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ObjectModel.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ObjectModel.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

## Verwandte Themen

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
