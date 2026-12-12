[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Fournit des files asynchrones producteur-consommateur à capacité limitée ou illimitée.

Type représentatif `Channel`.

## Quand l’utiliser

Utilisez `Channel.CreateBounded` si les producteurs peuvent dépasser les consommateurs et que les éléments en attente doivent être limités en mémoire.

## Disponibilité dans le moteur

- Directive explicite `using System.Threading.Channels;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Threading.Channels.dll`

## Exemple court · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## Rubriques associées

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
