[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

URL、HTML、クエリ文字列をエンコードする Web 向けの補助機能を含みます。

代表的な型 `HttpUtility`.

## 使用する場面

互換コードで URL のクエリ文字列から名前付きパラメーターを読むには `HttpUtility.ParseQueryString` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Web;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Web.HttpUtility.dll`
- アセンブリが型を別の DLL に転送 `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## 短い例 · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## 関連項目

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
