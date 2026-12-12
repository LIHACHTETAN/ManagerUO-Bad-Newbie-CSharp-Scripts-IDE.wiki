[Українська](CSharp-Using-System-Collections) · [Русский](RU-CSharp-Using-System-Collections) · [English](EN-CSharp-Using-System-Collections) · [Deutsch](DE-CSharp-Using-System-Collections) · [Français](FR-CSharp-Using-System-Collections) · [Italiano](IT-CSharp-Using-System-Collections) · [Español](ES-CSharp-Using-System-Collections) · [繁體中文](ZH-TW-CSharp-Using-System-Collections) · [日本語](JA-CSharp-Using-System-Collections) · [한국어](KO-CSharp-Using-System-Collections)

# `using System.Collections;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

非ジェネリックのコレクション用インターフェイスとコンテナーです。

代表的な型 `ArrayList`.

## 使用する場面

IList を受け取り、要素を object として返す旧 API を接続するときに使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Collections;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Collections.NonGeneric.dll`, `System.Collections.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Collections;

System.Console.WriteLine(typeof(ArrayList).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Collections;

IList oldList = new ArrayList { "iron", "copper" };
Console.WriteLine(oldList.Count);
```

## 関連項目

- [Microsoft Learn · System.Collections](https://learn.microsoft.com/dotnet/api/system.collections?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-10.0`
