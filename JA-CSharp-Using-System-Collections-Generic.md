[Українська](CSharp-Using-System-Collections-Generic) · [Русский](RU-CSharp-Using-System-Collections-Generic) · [English](EN-CSharp-Using-System-Collections-Generic) · [Deutsch](DE-CSharp-Using-System-Collections-Generic) · [Français](FR-CSharp-Using-System-Collections-Generic) · [Italiano](IT-CSharp-Using-System-Collections-Generic) · [Español](ES-CSharp-Using-System-Collections-Generic) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Generic) · [日本語](JA-CSharp-Using-System-Collections-Generic) · [한국어](KO-CSharp-Using-System-Collections-Generic)

# `using System.Collections.Generic;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

型付きのリスト、辞書、集合、キューです。

代表的な型 `Dictionary<TKey,TValue>`.

## 使用する場面

アイテム ID に名前を割り当て、未登録のキーを TryGetValue で処理します。

## エンジンでの利用可否

- .csx では自動的にインポート `using System.Collections.Generic;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Collections.dll`, `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Collections.Generic;

System.Console.WriteLine(typeof(Dictionary<string,int>).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Collections.Generic;

var names = new Dictionary<int, string> { [1] = "Iron" };
if (names.TryGetValue(1, out var name)) Console.WriteLine(name);
```

## 関連項目

- [Microsoft Learn · System.Collections.Generic](https://learn.microsoft.com/dotnet/api/system.collections.generic?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic?view=net-10.0`
