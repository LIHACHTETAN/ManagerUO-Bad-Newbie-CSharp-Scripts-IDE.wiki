[Українська](CSharp-Using-System-Runtime-InteropServices-Swift) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Swift) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Swift) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Swift) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Swift) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Swift) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Swift) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Swift) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Swift) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Swift)

# `using System.Runtime.InteropServices.Swift;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Swift の呼び出し規約に従って渡される値を表します。

代表的な型 `SwiftError`.

## 使用する場面

Swift ABI の境界で専用のエラー引数を表すネイティブ宣言には `SwiftError` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.InteropServices.Swift;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using System.Runtime.InteropServices.Swift;

System.Console.WriteLine(typeof(SwiftError).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.InteropServices.Swift;
using System;

Console.WriteLine(typeof(SwiftError).IsValueType);
```

## 関連項目

- [Microsoft Learn · System.Runtime.InteropServices.Swift](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.swift?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
