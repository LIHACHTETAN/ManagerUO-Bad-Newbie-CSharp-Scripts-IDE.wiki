[Українська](CSharp-Using-System-Windows-Markup) · [Русский](RU-CSharp-Using-System-Windows-Markup) · [English](EN-CSharp-Using-System-Windows-Markup) · [Deutsch](DE-CSharp-Using-System-Windows-Markup) · [Français](FR-CSharp-Using-System-Windows-Markup) · [Italiano](IT-CSharp-Using-System-Windows-Markup) · [Español](ES-CSharp-Using-System-Windows-Markup) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Markup) · [日本語](JA-CSharp-Using-System-Windows-Markup) · [한국어](KO-CSharp-Using-System-Windows-Markup)

# `using System.Windows.Markup;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält Metadaten, die XAML-Werkzeuge zur Serialisierung von Werten verwenden.

Beispieltyp `ValueSerializerAttribute`.

## Wann verwenden

Prüfen Sie `ValueSerializerAttribute`, wenn XAML-Werkzeuge den typabhängigen Konverter für eine Textdarstellung suchen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Windows.Markup;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.ObjectModel.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.ObjectModel.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
