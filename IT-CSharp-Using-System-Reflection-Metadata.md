[Українська](CSharp-Using-System-Reflection-Metadata) · [Русский](RU-CSharp-Using-System-Reflection-Metadata) · [English](EN-CSharp-Using-System-Reflection-Metadata) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata) · [Français](FR-CSharp-Using-System-Reflection-Metadata) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata) · [Español](ES-CSharp-Using-System-Reflection-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata) · [日本語](JA-CSharp-Using-System-Reflection-Metadata) · [한국어](KO-CSharp-Using-System-Reflection-Metadata)

# `using System.Reflection.Metadata;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Legge o crea metadati gestiti senza eseguire l’assembly di destinazione.

Tipo rappresentativo `BlobBuilder`.

## Quando usarlo

Usa `BlobBuilder` in uno strumento per assembly per creare la sequenza esatta di byte di un blob di metadati.

## Disponibilità nel motore

- Direttiva esplicita `using System.Reflection.Metadata;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`

## Esempio breve · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

## Argomenti correlati

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
