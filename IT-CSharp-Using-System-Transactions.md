[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Raggruppa le operazioni in una transazione che viene confermata o annullata come unità.

Tipo rappresentativo `TransactionScope`.

## Quando usarlo

Usa `TransactionScope` se operazioni correlate in uno store transazionale devono riuscire insieme e chiama `Complete` al termine.

## Disponibilità nel motore

- Direttiva esplicita `using System.Transactions;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.Transactions.Local.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## Esempio breve · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## Argomenti correlati

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
