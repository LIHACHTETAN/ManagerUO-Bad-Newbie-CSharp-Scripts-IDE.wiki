[Українська](CSharp-Using-System-Runtime-Serialization) · [Русский](RU-CSharp-Using-System-Runtime-Serialization) · [English](EN-CSharp-Using-System-Runtime-Serialization) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization) · [Français](FR-CSharp-Using-System-Runtime-Serialization) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization) · [Español](ES-CSharp-Using-System-Runtime-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization) · [日本語](JA-CSharp-Using-System-Runtime-Serialization) · [한국어](KO-CSharp-Using-System-Runtime-Serialization)

# `using System.Runtime.Serialization;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Serialisiert Objekte mit expliziten Datenverträgen und unterstützt benutzerdefinierte Resolver.

Beispieltyp `DataContractSerializer`.

## Wann verwenden

Verwenden Sie `DataContractSerializer`, wenn Komponenten mit gemeinsamem XML-Datenvertrag einen typisierten Wert im Roundtrip austauschen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
