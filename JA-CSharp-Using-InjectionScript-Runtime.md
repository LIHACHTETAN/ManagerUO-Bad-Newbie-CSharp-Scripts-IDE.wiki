[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

ゲーム呼び出し、状態、移動に関する Injection 互換の契約を含みます。

代表的な型 `FollowComparison`.

## 使用する場面

高さや距離をしきい値と比較する `Follow` の停止条件には、`FollowComparison` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using InjectionScript.Runtime;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `InjectionScript.dll`

## 短い例 · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
