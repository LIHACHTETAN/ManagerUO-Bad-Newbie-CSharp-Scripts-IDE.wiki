[Українська](CSharp-Using-System-Collections-Specialized) · [Русский](RU-CSharp-Using-System-Collections-Specialized) · [English](EN-CSharp-Using-System-Collections-Specialized) · [Deutsch](DE-CSharp-Using-System-Collections-Specialized) · [Français](FR-CSharp-Using-System-Collections-Specialized) · [Italiano](IT-CSharp-Using-System-Collections-Specialized) · [Español](ES-CSharp-Using-System-Collections-Specialized) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Specialized) · [日本語](JA-CSharp-Using-System-Collections-Specialized) · [한국어](KO-CSharp-Using-System-Collections-Specialized)

# `using System.Collections.Specialized;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Spezialisierte Listen und Schlüssel-Wert-Sammlungen.

Beispieltyp `NameValueCollection`.

## Wann verwenden

Verarbeite mehrere Werte eines Schlüssels in alten Einstellungen mit NameValueCollection.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Collections.Specialized;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Collections.NonGeneric.dll`, `System.Collections.Specialized.dll`, `System.ObjectModel.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Collections.Specialized;

System.Console.WriteLine(typeof(NameValueCollection).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System;
using System.Collections.Specialized;

var options = new NameValueCollection();
options.Add("filter", "ore");
options.Add("filter", "wood");
Console.WriteLine(string.Join(", ", options.GetValues("filter")!));
```

## Verwandte Themen

- [Microsoft Learn · System.Collections.Specialized](https://learn.microsoft.com/dotnet/api/system.collections.specialized?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.specialized?view=net-10.0`
