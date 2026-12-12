[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Regroupe les opérations dans une transaction qui les valide ou les annule ensemble.

Type représentatif `TransactionScope`.

## Quand l’utiliser

Utilisez `TransactionScope` pour valider ensemble des opérations dans un stockage transactionnel, puis appelez `Complete` après leur réussite.

## Disponibilité dans le moteur

- Directive explicite `using System.Transactions;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Transactions.Local.dll`
- L’assemblage transfère les types à une autre DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## Exemple court · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## Rubriques associées

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
