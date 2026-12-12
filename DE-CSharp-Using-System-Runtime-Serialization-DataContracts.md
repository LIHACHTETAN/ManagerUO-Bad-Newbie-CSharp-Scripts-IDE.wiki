[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Enthält die Infrastruktur für Metadaten von Datenverträgen.

Beispieltyp `DataContract`.

## Wann verwenden

Untersuchen Sie `DataContract`, wenn Sie Serialisiererfehler oder die Assembly-Kompatibilität mit der Vertragsdarstellung prüfen.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Runtime.Serialization.DataContracts;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Private.DataContractSerialization.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Private.DataContractSerialization.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## Verwandte Themen

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
