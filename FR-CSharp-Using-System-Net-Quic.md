[Українська](CSharp-Using-System-Net-Quic) · [Русский](RU-CSharp-Using-System-Net-Quic) · [English](EN-CSharp-Using-System-Net-Quic) · [Deutsch](DE-CSharp-Using-System-Net-Quic) · [Français](FR-CSharp-Using-System-Net-Quic) · [Italiano](IT-CSharp-Using-System-Net-Quic) · [Español](ES-CSharp-Using-System-Net-Quic) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Quic) · [日本語](JA-CSharp-Using-System-Net-Quic) · [한국어](KO-CSharp-Using-System-Net-Quic)

# `using System.Net.Quic;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Représente les connexions QUIC et les flux qu’elles multiplexent.

Type représentatif `QuicConnection`.

## Quand l’utiliser

Vérifiez `QuicConnection.IsSupported` avant de choisir QUIC et proposez un autre transport si la plateforme ne le prend pas en charge.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Quic;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Quic.dll`

## Exemple court · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

## Rubriques associées

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
