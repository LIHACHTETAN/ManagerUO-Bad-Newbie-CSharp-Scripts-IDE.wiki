[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

複数の処理をトランザクションにまとめ、一括で確定またはロールバックします。

代表的な型 `TransactionScope`.

## 使用する場面

トランザクション対応のストアで関連する処理をまとめて成功させるには `TransactionScope` を使い、成功後に `Complete` を呼びます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Transactions;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Transactions.Local.dll`
- アセンブリが型を別の DLL に転送 `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## 短い例 · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## 関連項目

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
