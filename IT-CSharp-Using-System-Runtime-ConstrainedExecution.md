[Українська](CSharp-Using-System-Runtime-ConstrainedExecution) · [Русский](RU-CSharp-Using-System-Runtime-ConstrainedExecution) · [English](EN-CSharp-Using-System-Runtime-ConstrainedExecution) · [Deutsch](DE-CSharp-Using-System-Runtime-ConstrainedExecution) · [Français](FR-CSharp-Using-System-Runtime-ConstrainedExecution) · [Italiano](IT-CSharp-Using-System-Runtime-ConstrainedExecution) · [Español](ES-CSharp-Using-System-Runtime-ConstrainedExecution) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ConstrainedExecution) · [日本語](JA-CSharp-Using-System-Runtime-ConstrainedExecution) · [한국어](KO-CSharp-Using-System-Runtime-ConstrainedExecution)

# `using System.Runtime.ConstrainedExecution;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene i contratti di affidabilità storici e i marcatori di esecuzione vincolata.

Tipo rappresentativo `Cer`.

## Quando usarlo

Durante il porting da .NET Framework, verifica `Cer` e le vecchie annotazioni di affidabilità rispetto alle garanzie del runtime di destinazione.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.ConstrainedExecution;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Private.CoreLib.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.ConstrainedExecution;

System.Console.WriteLine(typeof(Cer).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.ConstrainedExecution;
using System;

Console.WriteLine(Cer.Success);
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.ConstrainedExecution](https://learn.microsoft.com/dotnet/api/system.runtime.constrainedexecution?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
