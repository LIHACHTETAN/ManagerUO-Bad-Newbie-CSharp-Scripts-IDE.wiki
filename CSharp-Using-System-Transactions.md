[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Об’єднання дій у транзакцію з підтвердженням або відкотом.

Основний тип `TransactionScope`.

## Коли використовувати

Використовуйте `TransactionScope`, коли кілька дій із сумісним сховищем мають завершитися разом, і позначайте успіх через `Complete`.

## Підключення в рушії

- Явна директива `using System.Transactions;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Transactions.Local.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## Мінімальний приклад · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## Дивіться також

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
