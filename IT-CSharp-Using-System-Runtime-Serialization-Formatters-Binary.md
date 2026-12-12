[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Identifica l’API obsoleta BinaryFormatter ai fini della migrazione.

Tipo rappresentativo `BinaryFormatter`.

## Quando usarlo

Durante la migrazione di un formato legacy, individua `BinaryFormatter` e pianifica un sostituto supportato con uno schema esplicito.

I metodi di serializzazione incorporati in BinaryFormatter generano PlatformNotSupportedException in .NET 10.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization.Formatters.Binary;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Runtime.Serialization.Formatters.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Runtime.Serialization.Formatters.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## Argomenti correlati

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
