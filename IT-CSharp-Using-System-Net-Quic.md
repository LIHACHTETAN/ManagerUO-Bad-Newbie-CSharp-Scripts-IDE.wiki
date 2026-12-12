[Українська](CSharp-Using-System-Net-Quic) · [Русский](RU-CSharp-Using-System-Net-Quic) · [English](EN-CSharp-Using-System-Net-Quic) · [Deutsch](DE-CSharp-Using-System-Net-Quic) · [Français](FR-CSharp-Using-System-Net-Quic) · [Italiano](IT-CSharp-Using-System-Net-Quic) · [Español](ES-CSharp-Using-System-Net-Quic) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Quic) · [日本語](JA-CSharp-Using-System-Net-Quic) · [한국어](KO-CSharp-Using-System-Net-Quic)

# `using System.Net.Quic;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta le connessioni QUIC e i flussi che vi sono multiplexati.

Tipo rappresentativo `QuicConnection`.

## Quando usarlo

Controlla `QuicConnection.IsSupported` prima di scegliere QUIC e prevedi un altro trasporto se la piattaforma non lo supporta.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.Quic;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.Quic.dll`

## Esempio breve · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
