[Українська](CSharp-Using-System-Security) · [Русский](RU-CSharp-Using-System-Security) · [English](EN-CSharp-Using-System-Security) · [Deutsch](DE-CSharp-Using-System-Security) · [Français](FR-CSharp-Using-System-Security) · [Italiano](IT-CSharp-Using-System-Security) · [Español](ES-CSharp-Using-System-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Security) · [日本語](JA-CSharp-Using-System-Security) · [한국어](KO-CSharp-Using-System-Security)

# `using System.Security;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

共通のセキュリティ関連例外と従来の信頼性契約を含みます。

代表的な型 `SecurityException`.

## 使用する場面

ライブラリが報告したアクセス拒否をアプリで表示や記録する場合は `SecurityException` を捕捉します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Security;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## 短い例 · .cs

```csharp
using System.Security;

System.Console.WriteLine(typeof(SecurityException).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Security;
using System;

var error = new SecurityException("Example access refusal");
Console.WriteLine(error.Message);
```

## 関連項目

- [Microsoft Learn · System.Security](https://learn.microsoft.com/dotnet/api/system.security?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
