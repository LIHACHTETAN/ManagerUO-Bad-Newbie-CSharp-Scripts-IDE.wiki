[Українська](CSharp-Using-System-ComponentModel-DataAnnotations) · [Русский](RU-CSharp-Using-System-ComponentModel-DataAnnotations) · [English](EN-CSharp-Using-System-ComponentModel-DataAnnotations) · [Deutsch](DE-CSharp-Using-System-ComponentModel-DataAnnotations) · [Français](FR-CSharp-Using-System-ComponentModel-DataAnnotations) · [Italiano](IT-CSharp-Using-System-ComponentModel-DataAnnotations) · [Español](ES-CSharp-Using-System-ComponentModel-DataAnnotations) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-DataAnnotations) · [日本語](JA-CSharp-Using-System-ComponentModel-DataAnnotations) · [한국어](KO-CSharp-Using-System-ComponentModel-DataAnnotations)

# `using System.ComponentModel.DataAnnotations;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Regole di convalida dichiarative e metadati di visualizzazione.

Tipo rappresentativo `RangeAttribute`.

## Quando usarlo

Controlla i limiti di un intervallo prima di applicare le impostazioni.

## Disponibilità nel motore

- Direttiva esplicita `using System.ComponentModel.DataAnnotations;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.Annotations.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.Annotations.dll`

## Esempio breve · .cs

```csharp
using System.ComponentModel.DataAnnotations;

System.Console.WriteLine(typeof(RangeAttribute).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.ComponentModel.DataAnnotations;

var allowed = new RangeAttribute(1, 60);
Console.WriteLine(allowed.IsValid(30));
```

## Argomenti correlati

- [Microsoft Learn · System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-10.0`
