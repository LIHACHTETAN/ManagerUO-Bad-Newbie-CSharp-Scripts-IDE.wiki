[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Fornisce pipe anonime e denominate per la comunicazione tra processi locali.

Tipo rappresentativo `NamedPipeClientStream`.

## Quando usarlo

Usa `NamedPipeClientStream` quando un processo client si connette a un servizio locale tramite un nome di pipe concordato.

## Disponibilità nel motore

- Direttiva esplicita `using System.IO.Pipes;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.Pipes.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## Esempio breve · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## Argomenti correlati

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
