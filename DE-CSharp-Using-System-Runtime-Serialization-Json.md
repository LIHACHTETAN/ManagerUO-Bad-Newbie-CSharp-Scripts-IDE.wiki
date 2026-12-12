[Українська](CSharp-Using-System-Runtime-Serialization-Json) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Json) · [English](EN-CSharp-Using-System-Runtime-Serialization-Json) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Json) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Json) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Json) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Json) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Json) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Json)

# `using System.Runtime.Serialization.Json;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Liest und schreibt JSON in Code, der auf Datenverträgen beruht.

Beispieltyp `DataContractJsonSerializer`.

## Wann verwenden

Verwenden Sie `DataContractJsonSerializer`, wenn ein bestehender Client auf dessen JSON-Datenvertragsformat angewiesen ist.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization.Json;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.DataContractSerialization.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
