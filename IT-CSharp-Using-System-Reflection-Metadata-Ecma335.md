[Українська](CSharp-Using-System-Reflection-Metadata-Ecma335) · [Русский](RU-CSharp-Using-System-Reflection-Metadata-Ecma335) · [English](EN-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Français](FR-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata-Ecma335) · [Español](ES-CSharp-Using-System-Reflection-Metadata-Ecma335) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata-Ecma335) · [日本語](JA-CSharp-Using-System-Reflection-Metadata-Ecma335) · [한국어](KO-CSharp-Using-System-Reflection-Metadata-Ecma335)

# `using System.Reflection.Metadata.Ecma335;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Crea o decodifica tabelle e token di metadati conformi a ECMA-335.

Tipo rappresentativo `MetadataBuilder`.

## Quando usarlo

Usa `MetadataBuilder.GetOrAddString` per ottenere un handle nell’heap delle stringhe per una riga di metadati .NET.

## Disponibilità nel motore

- Direttiva esplicita `using System.Reflection.Metadata.Ecma335;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Reflection.Metadata.dll`

## Esempio breve · .cs

```csharp
using System.Reflection.Metadata.Ecma335;

System.Console.WriteLine(typeof(MetadataBuilder).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Reflection.Metadata.Ecma335;
using System;

var tables = new MetadataBuilder();
var name = tables.GetOrAddString("Example");
Console.WriteLine(name.IsNil);
```

## Argomenti correlati

- [Microsoft Learn · System.Reflection.Metadata.Ecma335](https://learn.microsoft.com/dotnet/api/system.reflection.metadata.ecma335?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
