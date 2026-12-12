[Українська](CSharp-Using-System-Collections-ObjectModel) · [Русский](RU-CSharp-Using-System-Collections-ObjectModel) · [English](EN-CSharp-Using-System-Collections-ObjectModel) · [Deutsch](DE-CSharp-Using-System-Collections-ObjectModel) · [Français](FR-CSharp-Using-System-Collections-ObjectModel) · [Italiano](IT-CSharp-Using-System-Collections-ObjectModel) · [Español](ES-CSharp-Using-System-Collections-ObjectModel) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-ObjectModel) · [日本語](JA-CSharp-Using-System-Collections-ObjectModel) · [한국어](KO-CSharp-Using-System-Collections-ObjectModel)

# `using System.Collections.ObjectModel;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Sammlungs-Wrapper mit Änderungsbenachrichtigungen.

Beispieltyp `ObservableCollection<T>`.

## Wann verwenden

Aktualisiere eine UI-Liste, sobald ein Eintrag hinzukommt.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Collections.ObjectModel;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

## Verwandte Themen

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`
