[Українська](CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Wasm)

# `using System.Runtime.Intrinsics.Wasm;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

WebAssembly ターゲット向けのパックド SIMD 命令を公開します。

代表的な型 `PackedSimd`.

## 使用する場面

WebAssembly ビルドでパックドベクトルを使う前に `PackedSimd.IsSupported` を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Intrinsics.Wasm;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

## 関連項目

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
