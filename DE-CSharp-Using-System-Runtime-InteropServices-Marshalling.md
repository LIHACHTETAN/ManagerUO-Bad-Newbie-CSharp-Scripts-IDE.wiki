[Українська](CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Marshalling) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Marshalling)

# `using System.Runtime.InteropServices.Marshalling;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Legt fest, wie generierter Interop-Code Daten zwischen verwaltetem und nativem Code konvertiert.

Beispieltyp `MarshalUsingAttribute`.

## Wann verwenden

Geben Sie mit `MarshalUsingAttribute` eine explizite Konvertierung für einen nativen Parameter an, etwa von einem .NET-String nach UTF-8.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.InteropServices.Marshalling;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.InteropServices.Marshalling;

System.Console.WriteLine(typeof(MarshalUsingAttribute).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.InteropServices.Marshalling;
using System;

var rule = new MarshalUsingAttribute(typeof(Utf8StringMarshaller));
Console.WriteLine(rule.NativeType?.Name);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.InteropServices.Marshalling](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.marshalling?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
