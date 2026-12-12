[Українська](CSharp-Using-System-Net-PeerToPeer) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer) · [English](EN-CSharp-Using-System-Net-PeerToPeer) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer) · [Français](FR-CSharp-Using-System-Net-PeerToPeer) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer) · [Español](ES-CSharp-Using-System-Net-PeerToPeer) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer)

# `using System.Net.PeerToPeer;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene metadati obsoleti per le autorizzazioni PNRP degli assembly storici.

Tipo rappresentativo `PnrpPermission`.

## Quando usarlo

Controlla `PnrpScope` durante il porting di codice .NET Framework che registrava nomi dei peer tramite PNRP.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Net.PeerToPeer;`
- Assembly `System.Security.Permissions.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
