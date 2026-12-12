[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit des canaux nommés et anonymes pour la communication entre processus locaux.

Type représentatif `NamedPipeClientStream`.

## Quand l’utiliser

Utilisez `NamedPipeClientStream` si un processus client se connecte à un service local par un nom de canal convenu.

## Disponibilité dans le moteur

- Directive explicite `using System.IO.Pipes;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.IO.Pipes.dll`
- L’assemblage transfère les types à une autre DLL `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## Exemple court · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## Rubriques associées

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
