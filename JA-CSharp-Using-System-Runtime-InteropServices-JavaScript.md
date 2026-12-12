[Українська](CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [English](EN-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-JavaScript) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-JavaScript)

# `using System.Runtime.InteropServices.JavaScript;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

対応ブラウザーや WebAssembly ランタイムで .NET と JavaScript を連携させます。

代表的な型 `JSImportAttribute`.

## 使用する場面

ブラウザー上の .NET アプリから読み込み済みの JavaScript モジュールの関数を呼ぶときは、対応する部分宣言に `JSImport` を付けます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.InteropServices.JavaScript;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Runtime.InteropServices.JavaScript.dll`

## 短い例 · .cs

```csharp
using System.Runtime.InteropServices.JavaScript;

System.Console.WriteLine(typeof(JSImportAttribute).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.InteropServices.JavaScript;
using System;

Console.WriteLine(typeof(JSImportAttribute).Name);
```

## 関連項目

- [Microsoft Learn · System.Runtime.InteropServices.JavaScript](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.javascript?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
