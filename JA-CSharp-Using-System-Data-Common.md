[Українська](CSharp-Using-System-Data-Common) · [Русский](RU-CSharp-Using-System-Data-Common) · [English](EN-CSharp-Using-System-Data-Common) · [Deutsch](DE-CSharp-Using-System-Data-Common) · [Français](FR-CSharp-Using-System-Data-Common) · [Italiano](IT-CSharp-Using-System-Data-Common) · [Español](ES-CSharp-Using-System-Data-Common) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Common) · [日本語](JA-CSharp-Using-System-Data-Common) · [한국어](KO-CSharp-Using-System-Data-Common)

# `using System.Data.Common;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

プロバイダー共通の ADO.NET 基底クラスとヘルパーです。

代表的な型 `DbConnectionStringBuilder`.

## 使用する場面

ビルダーで名前付きの接続オプションを作成します。例では設定だけを扱います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Data.Common;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Data.Common.dll`
- アセンブリが型を別の DLL に転送 `System.Data.Common.dll`, `System.Security.Permissions.dll`

## 短い例 · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

## 関連項目

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`
