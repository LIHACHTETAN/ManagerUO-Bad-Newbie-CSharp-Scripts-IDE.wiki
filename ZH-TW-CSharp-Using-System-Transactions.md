[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

將工作納入同一筆交易，以便一併認可或回復。

代表型別 `TransactionScope`.

## 何時使用

具交易功能的儲存區中，相關作業需要一併成功時，可使用 `TransactionScope`，成功後再呼叫 `Complete`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Transactions;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Transactions.Local.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## 簡短範例 · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## 相關主題

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
