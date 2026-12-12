[Українська](CSharp-Using-System-Reflection) · [Русский](RU-CSharp-Using-System-Reflection) · [English](EN-CSharp-Using-System-Reflection) · [Deutsch](DE-CSharp-Using-System-Reflection) · [Français](FR-CSharp-Using-System-Reflection) · [Italiano](IT-CSharp-Using-System-Reflection) · [Español](ES-CSharp-Using-System-Reflection) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection) · [日本語](JA-CSharp-Using-System-Reflection) · [한국어](KO-CSharp-Using-System-Reflection)

# `using System.Reflection;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Untersucht CLR-Typen, Attribute, Konstruktoren und Member.

Beispieltyp `BindingFlags`.

## Wann verwenden

Suchen Sie per `GetProperty` und expliziten `BindingFlags` nach Eigenschaften eines Laufzeittyps und behandeln Sie fehlende Treffer.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Reflection;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
