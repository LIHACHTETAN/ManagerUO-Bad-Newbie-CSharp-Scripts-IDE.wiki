[Українська](CSharp-Using-System-Runtime-Intrinsics-X86) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-X86) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-X86) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-X86) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-X86) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-X86) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-X86) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-X86) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-X86) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-X86)

# `using System.Runtime.Intrinsics.X86;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

x86 と x64 のベクトル命令およびプロセッサ命令を公開します。

代表的な型 `Avx2`.

## 使用する場面

計測済みの AVX2 処理ループは `Avx2.IsSupported` で選択し、移植可能な実装も残します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Intrinsics.X86;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Intrinsics.X86;

System.Console.WriteLine(typeof(Avx2).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Intrinsics.X86;
using System;

Console.WriteLine(Avx2.IsSupported);
```

## 関連項目

- [Microsoft Learn · System.Runtime.Intrinsics.X86](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.x86?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
