[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[C# namespaces](EN-CSharp-Using-Index)

## Purpose

Groups work under a transaction with consistent completion or rollback.

Representative type `TransactionScope`.

## When to use it

Use `TransactionScope` when related operations in a transaction-aware store must succeed together, and call `Complete` after success.

## Availability in the engine

- Explicit directive `using System.Transactions;`
- Graphical client, Background session, Offline editor
- Assemblies `System.Transactions.Local.dll`
- Assembly forwards types to another DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## Quick example · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## Practical example · .cs

Run each code block separately.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## Related topics

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](EN-CSharp-Keyword-using)
- [DLL · NuGet](EN-CSharp-Libraries-NuGet)
