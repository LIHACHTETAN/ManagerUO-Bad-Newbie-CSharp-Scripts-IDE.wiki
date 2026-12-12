[Українська](CSharp-Using-System-Runtime-Intrinsics-Arm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Arm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Arm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Arm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Arm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Arm)

# `using System.Runtime.Intrinsics.Arm;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ARM 固有のベクトル命令と CPU 命令を公開します。

代表的な型 `AdvSimd`.

## 使用する場面

ARM Advanced SIMD を使う前に `AdvSimd.IsSupported` を確認し、他の機器用の移植可能な経路も残します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.Intrinsics.Arm;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

## 関連項目

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
