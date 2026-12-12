[Українська](CSharp-Using-System-Runtime-Serialization-DataContracts) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-DataContracts) · [English](EN-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Français](FR-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-DataContracts) · [Español](ES-CSharp-Using-System-Runtime-Serialization-DataContracts) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-DataContracts) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-DataContracts) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-DataContracts)

# `using System.Runtime.Serialization.DataContracts;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene l’infrastruttura per i metadati dei contratti dati.

Tipo rappresentativo `DataContract`.

## Quando usarlo

Esamina `DataContract` per diagnosticare l’implementazione del serializzatore o la compatibilità con la rappresentazione del contratto.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization.DataContracts;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.DataContractSerialization.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.DataContractSerialization.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.Serialization.DataContracts;

System.Console.WriteLine(typeof(DataContract).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization.DataContracts;
using System;

Console.WriteLine(typeof(DataContract).FullName);
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.Serialization.DataContracts](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.datacontracts?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
