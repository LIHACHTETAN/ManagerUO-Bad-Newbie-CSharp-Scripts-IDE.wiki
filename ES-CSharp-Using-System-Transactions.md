[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[Espacios de nombres de C#](ES-CSharp-Using-Index)

## Propósito

Agrupa operaciones en una transacción que se confirma o se revierte en conjunto.

Tipo representativo `TransactionScope`.

## Cuándo usarlo

Usa `TransactionScope` si varias operaciones de un almacén transaccional deben completarse juntas y llama a `Complete` cuando terminen correctamente.

## Disponibilidad en el motor

- Directiva explícita `using System.Transactions;`
- Cliente gráfico, Sesión en segundo plano, Editor sin conexión
- Ensamblados `System.Transactions.Local.dll`
- El ensamblado reenvía tipos a otra DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## Ejemplo breve · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## Ejemplo práctico · .cs

Ejecuta cada bloque por separado.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## Temas relacionados

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](ES-CSharp-Keyword-using)
- [DLL · NuGet](ES-CSharp-Libraries-NuGet)
