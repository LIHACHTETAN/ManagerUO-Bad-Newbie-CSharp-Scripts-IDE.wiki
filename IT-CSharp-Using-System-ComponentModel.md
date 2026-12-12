[Українська](CSharp-Using-System-ComponentModel) · [Русский](RU-CSharp-Using-System-ComponentModel) · [English](EN-CSharp-Using-System-ComponentModel) · [Deutsch](DE-CSharp-Using-System-ComponentModel) · [Français](FR-CSharp-Using-System-ComponentModel) · [Italiano](IT-CSharp-Using-System-ComponentModel) · [Español](ES-CSharp-Using-System-ComponentModel) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel) · [日本語](JA-CSharp-Using-System-ComponentModel) · [한국어](KO-CSharp-Using-System-ComponentModel)

# `using System.ComponentModel;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Componenti, descrittori di proprietà e convertitori.

Tipo rappresentativo `TypeDescriptor`.

## Quando usarlo

Converti un’impostazione con il convertitore registrato e una cultura esplicita.

## Disponibilità nel motore

- Direttiva esplicita `using System.ComponentModel;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

## Argomenti correlati

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`
