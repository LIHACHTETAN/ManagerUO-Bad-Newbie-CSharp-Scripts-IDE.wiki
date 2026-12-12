[Українська](CSharp-Using-System-ComponentModel-Design-Serialization) · [Русский](RU-CSharp-Using-System-ComponentModel-Design-Serialization) · [English](EN-CSharp-Using-System-ComponentModel-Design-Serialization) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design-Serialization) · [Français](FR-CSharp-Using-System-ComponentModel-Design-Serialization) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design-Serialization) · [Español](ES-CSharp-Using-System-ComponentModel-Design-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design-Serialization) · [日本語](JA-CSharp-Using-System-ComponentModel-Design-Serialization) · [한국어](KO-CSharp-Using-System-ComponentModel-Design-Serialization)

# `using System.ComponentModel.Design.Serialization;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Descrizioni per ricostruire i valori dei componenti in fase di progettazione.

Tipo rappresentativo `InstanceDescriptor`.

## Quando usarlo

Definisci come ricreare un TimeSpan per un serializzatore di progettazione o un esportatore di proprietà.

## Disponibilità nel motore

- Direttiva esplicita `using System.ComponentModel.Design.Serialization;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

## Esempio breve · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

## Argomenti correlati

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`
