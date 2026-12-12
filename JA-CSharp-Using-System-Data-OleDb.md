[Українська](CSharp-Using-System-Data-OleDb) · [Русский](RU-CSharp-Using-System-Data-OleDb) · [English](EN-CSharp-Using-System-Data-OleDb) · [Deutsch](DE-CSharp-Using-System-Data-OleDb) · [Français](FR-CSharp-Using-System-Data-OleDb) · [Italiano](IT-CSharp-Using-System-Data-OleDb) · [Español](ES-CSharp-Using-System-Data-OleDb) · [繁體中文](ZH-TW-CSharp-Using-System-Data-OleDb) · [日本語](JA-CSharp-Using-System-Data-OleDb) · [한국어](KO-CSharp-Using-System-Data-OleDb)

# `using System.Data.OleDb;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

既存の Windows OLE DB プロバイダー向けの ADO.NET 型です。

代表的な型 `OleDbType`.

## 使用する場面

ローカル Access データベースを読むツールで OLE DB の列型を選びます。プロバイダーを参照します。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Data.OleDb;`
- アセンブリ `System.Data.OleDb.dll`
- アセンブリが型を別の DLL に転送 `System.Data.OleDb.dll`, `System.Security.Permissions.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Data.OleDb;

System.Console.WriteLine(typeof(OleDbType).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Data.OleDb;

OleDbType quantity = OleDbType.Integer;
Console.WriteLine(quantity);
```

## 関連項目

- [Microsoft Learn · System.Data.OleDb](https://learn.microsoft.com/dotnet/api/system.data.oledb?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.oledb?view=dotnet-plat-ext-10.0`
