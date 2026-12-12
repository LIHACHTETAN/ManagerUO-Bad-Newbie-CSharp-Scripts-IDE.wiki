[Українська](CSharp-Using-System-Runtime-Loader) · [Русский](RU-CSharp-Using-System-Runtime-Loader) · [English](EN-CSharp-Using-System-Runtime-Loader) · [Deutsch](DE-CSharp-Using-System-Runtime-Loader) · [Français](FR-CSharp-Using-System-Runtime-Loader) · [Italiano](IT-CSharp-Using-System-Runtime-Loader) · [Español](ES-CSharp-Using-System-Runtime-Loader) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Loader) · [日本語](JA-CSharp-Using-System-Runtime-Loader) · [한국어](KO-CSharp-Using-System-Runtime-Loader)

# `using System.Runtime.Loader;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

アセンブリの読み込みコンテキストと解決ルールを分離します。

代表的な型 `AssemblyLoadContext`.

## 使用する場面

プラグインを使うアプリで、特定のアセンブリをどのコンテキストが読み込んだかは `AssemblyLoadContext.GetLoadContext` で調べます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Loader;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Loader;

System.Console.WriteLine(typeof(AssemblyLoadContext).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Loader;
using System;

var current = AssemblyLoadContext.GetLoadContext(typeof(object).Assembly);
Console.WriteLine(current?.Name);
```

## 関連項目

- [Microsoft Learn · System.Runtime.Loader](https://learn.microsoft.com/dotnet/api/system.runtime.loader?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
