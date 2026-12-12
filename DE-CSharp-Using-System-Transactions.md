[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[C#-Namespaces](DE-CSharp-Using-Index)

## Zweck

Fasst mehrere Arbeitsschritte in einer Transaktion zusammen, die gemeinsam bestätigt oder zurückgesetzt wird.

Beispieltyp `TransactionScope`.

## Wann verwenden

Verwenden Sie `TransactionScope`, wenn zusammengehörige Operationen in einem Transaktionsspeicher gemeinsam erfolgreich sein müssen, und rufen Sie danach `Complete` auf.

## Verfügbarkeit in der Engine

- Explizite Direktive `using System.Transactions;`
- Grafischer Client, Hintergrundsitzung, Offline-Editor
- Assemblys `System.Transactions.Local.dll`
- Assembly leitet Typen an eine andere DLL weiter `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## Kurzes Beispiel · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## Praxisbeispiel · .cs

Jeden Codeblock separat ausführen.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## Verwandte Themen

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](DE-CSharp-Keyword-using)
- [DLL · NuGet](DE-CSharp-Libraries-NuGet)
