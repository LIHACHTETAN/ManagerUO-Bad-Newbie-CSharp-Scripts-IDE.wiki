[Українська](CSharp-Using-System-Runtime-InteropServices) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices) · [English](EN-CSharp-Using-System-Runtime-InteropServices) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices) · [Français](FR-CSharp-Using-System-Runtime-InteropServices) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices) · [Español](ES-CSharp-Using-System-Runtime-InteropServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices)

# `using System.Runtime.InteropServices;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce dettagli della piattaforma e descrive l’interoperabilità tra codice gestito e nativo.

Tipo rappresentativo `RuntimeInformation`.

## Quando usarlo

Usa `RuntimeInformation.ProcessArchitecture` per selezionare la build nativa adatta all’architettura del processo in esecuzione.

## Disponibilità nel motore

- Direttiva esplicita `using System.Runtime.InteropServices;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## Esempio breve · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

## Argomenti correlati

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
