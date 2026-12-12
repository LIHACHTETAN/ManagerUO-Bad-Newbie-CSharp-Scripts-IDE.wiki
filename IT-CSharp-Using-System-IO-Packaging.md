[Українська](CSharp-Using-System-IO-Packaging) · [Русский](RU-CSharp-Using-System-IO-Packaging) · [English](EN-CSharp-Using-System-IO-Packaging) · [Deutsch](DE-CSharp-Using-System-IO-Packaging) · [Français](FR-CSharp-Using-System-IO-Packaging) · [Italiano](IT-CSharp-Using-System-IO-Packaging) · [Español](ES-CSharp-Using-System-IO-Packaging) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Packaging) · [日本語](JA-CSharp-Using-System-IO-Packaging) · [한국어](KO-CSharp-Using-System-IO-Packaging)

# `using System.IO.Packaging;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Legge o scrive pacchetti composti da parti e relazioni, come i contenitori Open XML.

Tipo rappresentativo `Package`.

## Quando usarlo

Usa `Package` per trovare o creare relazioni tra le parti di un documento Open XML.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.IO.Packaging;`
- Assembly `System.IO.Packaging.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.Packaging.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

## Argomenti correlati

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
