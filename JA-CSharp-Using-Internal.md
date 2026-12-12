[Українська](CSharp-Using-Internal) · [Русский](RU-CSharp-Using-Internal) · [English](EN-CSharp-Using-Internal) · [Deutsch](DE-CSharp-Using-Internal) · [Français](FR-CSharp-Using-Internal) · [Italiano](IT-CSharp-Using-Internal) · [Español](ES-CSharp-Using-Internal) · [繁體中文](ZH-TW-CSharp-Using-Internal) · [日本語](JA-CSharp-Using-Internal) · [한국어](KO-CSharp-Using-Internal)

# `using Internal;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

CLR の内部実装で使うコンソール機能を含みます。

代表的な型 `Internal.Console`.

## 使用する場面

CLR の依存関係を調べるときは、`Internal.Console` の宣言元アセンブリを確認します。アプリのコンソール出力には `System.Console` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using Internal;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

## 関連項目

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
