[Українська](CSharp-Using-System-Runtime-Serialization-Formatters) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters)

# `using System.Runtime.Serialization.Formatters;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene enumerazioni di compatibilità provenienti dalle precedenti API dei formattatori.

Tipo rappresentativo `TypeFilterLevel`.

## Quando usarlo

Durante la migrazione dei dati legacy, interpreta `TypeFilterLevel` come una configurazione del vecchio formattatore.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.Serialization.Formatters;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Runtime.Serialization.Formatters.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Runtime.Serialization.Formatters.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
