[Українська](CSharp-Using-System-IO-Pipelines) · [Русский](RU-CSharp-Using-System-IO-Pipelines) · [English](EN-CSharp-Using-System-IO-Pipelines) · [Deutsch](DE-CSharp-Using-System-IO-Pipelines) · [Français](FR-CSharp-Using-System-IO-Pipelines) · [Italiano](IT-CSharp-Using-System-IO-Pipelines) · [Español](ES-CSharp-Using-System-IO-Pipelines) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipelines) · [日本語](JA-CSharp-Using-System-IO-Pipelines) · [한국어](KO-CSharp-Using-System-IO-Pipelines)

# `using System.IO.Pipelines;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Collega produttori e consumatori di sequenze di byte con buffer.

Tipo rappresentativo `Pipe`.

## Quando usarlo

Usa `Pipe` quando un componente produce blocchi di byte analizzati gradualmente da un altro, poi segnala i byte consumati con `AdvanceTo`.

## Disponibilità nel motore

- Direttiva esplicita `using System.IO.Pipelines;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.Pipelines.dll`

## Esempio breve · .cs

```csharp
using System.IO.Pipelines;

System.Console.WriteLine(typeof(Pipe).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Pipelines;
using System;

var pipe = new Pipe();
await pipe.Writer.WriteAsync(new byte[] { 1, 2 });
pipe.Writer.Complete();
var result = await pipe.Reader.ReadAsync();
Console.WriteLine(result.Buffer.Length);
pipe.Reader.AdvanceTo(result.Buffer.End);
pipe.Reader.Complete();
```

## Argomenti correlati

- [Microsoft Learn · System.IO.Pipelines](https://learn.microsoft.com/dotnet/api/system.io.pipelines?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
