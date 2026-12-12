[Українська](CSharp-Using-System-Runtime-Serialization) · [Русский](RU-CSharp-Using-System-Runtime-Serialization) · [English](EN-CSharp-Using-System-Runtime-Serialization) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization) · [Français](FR-CSharp-Using-System-Runtime-Serialization) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization) · [Español](ES-CSharp-Using-System-Runtime-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization) · [日本語](JA-CSharp-Using-System-Runtime-Serialization) · [한국어](KO-CSharp-Using-System-Runtime-Serialization)

# `using System.Runtime.Serialization;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Serializza oggetti con contratti dati espliciti e supporta risolutori personalizzati.

Tipo rappresentativo `DataContractSerializer`.

## Quando usarlo

Usa `DataContractSerializer` per scambiare nei due sensi un valore tipizzato fra componenti con lo stesso contratto dati XML.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Primitives.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Formatters.dll`, `System.Runtime.Serialization.Json.dll`, `System.Runtime.Serialization.Primitives.dll`, `System.Runtime.Serialization.Schema.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.Serialization;

System.Console.WriteLine(typeof(DataContractSerializer).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractSerializer(typeof(int));
serializer.WriteObject(data, 42);
data.Position = 0;
Console.WriteLine(serializer.ReadObject(data));
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.Serialization](https://learn.microsoft.com/dotnet/api/system.runtime.serialization?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
