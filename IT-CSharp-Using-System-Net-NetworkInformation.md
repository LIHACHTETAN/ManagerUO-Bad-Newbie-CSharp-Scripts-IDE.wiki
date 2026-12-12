[Українська](CSharp-Using-System-Net-NetworkInformation) · [Русский](RU-CSharp-Using-System-Net-NetworkInformation) · [English](EN-CSharp-Using-System-Net-NetworkInformation) · [Deutsch](DE-CSharp-Using-System-Net-NetworkInformation) · [Français](FR-CSharp-Using-System-Net-NetworkInformation) · [Italiano](IT-CSharp-Using-System-Net-NetworkInformation) · [Español](ES-CSharp-Using-System-Net-NetworkInformation) · [繁體中文](ZH-TW-CSharp-Using-System-Net-NetworkInformation) · [日本語](JA-CSharp-Using-System-Net-NetworkInformation) · [한국어](KO-CSharp-Using-System-Net-NetworkInformation)

# `using System.Net.NetworkInformation;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Rappresenta gli indirizzi delle interfacce di rete e ottiene statistiche locali.

Tipo rappresentativo `PhysicalAddress`.

## Quando usarlo

Usa `PhysicalAddress.Parse` in uno strumento diagnostico per convalidare un indirizzo MAC noto e controlla la lunghezza in byte.

## Disponibilità nel motore

- Direttiva esplicita `using System.Net.NetworkInformation;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Net.NetworkInformation.dll`, `System.Net.Ping.dll`, `System.Net.Primitives.dll`, `System.Security.Permissions.dll`

## Esempio breve · .cs

```csharp
using System.Net.NetworkInformation;

System.Console.WriteLine(typeof(PhysicalAddress).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Net.NetworkInformation;
using System;

var local = PhysicalAddress.Parse("02-00-00-00-00-01");
Console.WriteLine(local.GetAddressBytes().Length);
```

## Argomenti correlati

- [Microsoft Learn · System.Net.NetworkInformation](https://learn.microsoft.com/dotnet/api/system.net.networkinformation?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
