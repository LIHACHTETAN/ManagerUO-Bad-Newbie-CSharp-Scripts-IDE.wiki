[Українська](CSharp-Using-System-Runtime-Serialization-Json) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Json) · [English](EN-CSharp-Using-System-Runtime-Serialization-Json) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Json) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Json) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Json) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Json) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Json) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Json)

# `using System.Runtime.Serialization.Json;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Legge e scrive JSON nel codice basato su contratti dati.

Tipo rappresentativo `DataContractJsonSerializer`.

## Quando usarlo

Usa `DataContractJsonSerializer` per mantenere la compatibilità con un client che dipende già dalla sua rappresentazione JSON.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization.Json;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.DataContractSerialization.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.DataContractSerialization.dll`, `System.Runtime.Serialization.Json.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.Serialization.Json;

System.Console.WriteLine(typeof(DataContractJsonSerializer).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization.Json;
using System;

using var data = new System.IO.MemoryStream();
var serializer = new DataContractJsonSerializer(typeof(int));
serializer.WriteObject(data, 42);
Console.WriteLine(System.Text.Encoding.UTF8.GetString(data.ToArray()));
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.Serialization.Json](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.json?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
