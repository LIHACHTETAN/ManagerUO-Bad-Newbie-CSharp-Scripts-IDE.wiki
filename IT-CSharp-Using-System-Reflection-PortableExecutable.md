[Українська](CSharp-Using-System-Reflection-PortableExecutable) · [Русский](RU-CSharp-Using-System-Reflection-PortableExecutable) · [English](EN-CSharp-Using-System-Reflection-PortableExecutable) · [Deutsch](DE-CSharp-Using-System-Reflection-PortableExecutable) · [Français](FR-CSharp-Using-System-Reflection-PortableExecutable) · [Italiano](IT-CSharp-Using-System-Reflection-PortableExecutable) · [Español](ES-CSharp-Using-System-Reflection-PortableExecutable) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-PortableExecutable) · [日本語](JA-CSharp-Using-System-Reflection-PortableExecutable) · [한국어](KO-CSharp-Using-System-Reflection-PortableExecutable)

# `using System.Reflection.PortableExecutable;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Ispeziona le intestazioni PE e CLR nei file eseguibili e nelle DLL.

Tipo rappresentativo `PEReader`.

## Quando usarlo

Controlla con `PEReader.HasMetadata` se una DLL su disco contiene metadati .NET prima di ispezionare le tabelle.

## Disponibilità nel motore

- Direttiva esplicita `using System.Reflection.PortableExecutable;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Reflection.Metadata.dll`

## Esempio breve · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

## Argomenti correlati

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
