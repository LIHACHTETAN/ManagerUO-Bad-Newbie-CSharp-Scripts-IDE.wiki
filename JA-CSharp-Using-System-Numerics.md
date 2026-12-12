[Українська](CSharp-Using-System-Numerics) · [Русский](RU-CSharp-Using-System-Numerics) · [English](EN-CSharp-Using-System-Numerics) · [Deutsch](DE-CSharp-Using-System-Numerics) · [Français](FR-CSharp-Using-System-Numerics) · [Italiano](IT-CSharp-Using-System-Numerics) · [Español](ES-CSharp-Using-System-Numerics) · [繁體中文](ZH-TW-CSharp-Using-System-Numerics) · [日本語](JA-CSharp-Using-System-Numerics) · [한국어](KO-CSharp-Using-System-Numerics)

# `using System.Numerics;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

任意の大きさの整数、複素数、数値ベクトルを提供します。

代表的な型 `BigInteger`.

## 使用する場面

`long` を超える計算には `BigInteger` を使い、固定幅整数に戻す前に範囲を確認します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Numerics;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`
- アセンブリが型を別の DLL に転送 `System.Numerics.Vectors.dll`, `System.Private.CoreLib.dll`, `System.Runtime.Numerics.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Numerics;

System.Console.WriteLine(typeof(BigInteger).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Numerics;
using System;

BigInteger total = BigInteger.Pow(2, 80);
Console.WriteLine(total > long.MaxValue);
```

## 関連項目

- [Microsoft Learn · System.Numerics](https://learn.microsoft.com/dotnet/api/system.numerics?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
