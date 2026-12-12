[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

.NET Framework の信頼ポリシーで使われていた証拠オブジェクトを扱います。

代表的な型 `Evidence`.

## 使用する場面

アセンブリの由来に基づいていた従来のコードアクセスセキュリティポリシーを監査するときは `Evidence` を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Security.Policy;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Security.AccessControl.dll`
- アセンブリが型を別の DLL に転送 `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## 短い例 · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## 関連項目

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
