[Українська](CSharp-Using-System-Collections-Frozen) · [Русский](RU-CSharp-Using-System-Collections-Frozen) · [English](EN-CSharp-Using-System-Collections-Frozen) · [Deutsch](DE-CSharp-Using-System-Collections-Frozen) · [Français](FR-CSharp-Using-System-Collections-Frozen) · [Italiano](IT-CSharp-Using-System-Collections-Frozen) · [Español](ES-CSharp-Using-System-Collections-Frozen) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Frozen) · [日本語](JA-CSharp-Using-System-Collections-Frozen) · [한국어](KO-CSharp-Using-System-Collections-Frozen)

# `using System.Collections.Frozen;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

構築後の検索に最適化された読み取り専用コレクションです。

代表的な型 `FrozenDictionary<TKey,TValue>`.

## 使用する場面

繰り返し参照する固定カタログを一度だけ構築します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Collections.Frozen;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Collections.Immutable.dll`

## 短い例 · .cs

```csharp
using System.Collections.Frozen;

System.Console.WriteLine(typeof(FrozenDictionary<string,int>).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Collections.Frozen;
using System.Collections.Generic;

var items = new Dictionary<int, string> { [42] = "iron" }.ToFrozenDictionary();
Console.WriteLine(items[42]);
```

## 関連項目

- [Microsoft Learn · System.Collections.Frozen](https://learn.microsoft.com/dotnet/api/system.collections.frozen?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.frozen?view=net-10.0`
