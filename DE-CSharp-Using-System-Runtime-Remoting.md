[Українська](CSharp-Using-System-Runtime-Remoting) · [Русский](RU-CSharp-Using-System-Runtime-Remoting) · [English](EN-CSharp-Using-System-Runtime-Remoting) · [Deutsch](DE-CSharp-Using-System-Runtime-Remoting) · [Français](FR-CSharp-Using-System-Runtime-Remoting) · [Italiano](IT-CSharp-Using-System-Runtime-Remoting) · [Español](ES-CSharp-Using-System-Runtime-Remoting) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Remoting) · [日本語](JA-CSharp-Using-System-Runtime-Remoting) · [한국어](KO-CSharp-Using-System-Runtime-Remoting)

# `using System.Runtime.Remoting;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält ältere Kompatibilitätstypen wie ObjectHandle.

Beispieltyp `ObjectHandle`.

## Wann verwenden

Packen Sie in Kompatibilitätscode einen von der älteren Aktivierungsschnittstelle umhüllten Wert mit `ObjectHandle.Unwrap` aus.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Remoting;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Remoting;

System.Console.WriteLine(typeof(ObjectHandle).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Remoting;
using System;

var handle = new ObjectHandle("hello");
Console.WriteLine(handle.Unwrap());
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Remoting](https://learn.microsoft.com/dotnet/api/system.runtime.remoting?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
