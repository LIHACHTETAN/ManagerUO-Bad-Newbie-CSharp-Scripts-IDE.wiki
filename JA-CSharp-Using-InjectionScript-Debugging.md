[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

デバッガーのスナップショット、観測した呼び出し、ブレークポイントを表します。

代表的な型 `DebugVariableSnapshot`.

## 使用する場面

デバッガーでブレークポイント時点の変数値を表示するときは、`DebugVariableSnapshot` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using InjectionScript.Debugging;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `InjectionScript.dll`

## 短い例 · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
