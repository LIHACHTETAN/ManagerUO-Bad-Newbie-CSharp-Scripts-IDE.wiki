[Українська](CSharp-Using-System-Buffers) · [Русский](RU-CSharp-Using-System-Buffers) · [English](EN-CSharp-Using-System-Buffers) · [Deutsch](DE-CSharp-Using-System-Buffers) · [Français](FR-CSharp-Using-System-Buffers) · [Italiano](IT-CSharp-Using-System-Buffers) · [Español](ES-CSharp-Using-System-Buffers) · [繁體中文](ZH-TW-CSharp-Using-System-Buffers) · [日本語](JA-CSharp-Using-System-Buffers) · [한국어](KO-CSharp-Using-System-Buffers)

# `using System.Buffers;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

バッファープールとメモリーの抽象化です。

代表的な型 `ArrayPool<T>`.

## 使用する場面

短時間使う配列を借り、finally ブロックで返却します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Buffers;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Memory.dll`, `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Buffers;

System.Console.WriteLine(typeof(ArrayPool<int>).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Buffers;

byte[] buffer = ArrayPool<byte>.Shared.Rent(16);
try { buffer[0] = 42; Console.WriteLine(buffer[0]); }
finally { ArrayPool<byte>.Shared.Return(buffer); }
```

## 関連項目

- [Microsoft Learn · System.Buffers](https://learn.microsoft.com/dotnet/api/system.buffers?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.buffers?view=net-10.0`
