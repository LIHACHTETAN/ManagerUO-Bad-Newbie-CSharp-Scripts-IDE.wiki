[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Объединение действий в транзакцию с подтверждением или откатом.

Основной тип `TransactionScope`.

## Когда использовать

Используйте `TransactionScope`, когда несколько операций с поддерживающим транзакции хранилищем должны завершиться вместе, и отмечайте успех через `Complete`.

## Подключение в движке

- Явная директива `using System.Transactions;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Transactions.Local.dll`
- Сборка перенаправляет типы в другую DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## Короткий пример · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## См. также

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
