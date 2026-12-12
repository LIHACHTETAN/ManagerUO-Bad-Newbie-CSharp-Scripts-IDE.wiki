[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

スクリプトの実行状態、名前付きリスト、保存済みの装備セットを含みます。

代表的な型 `InjectionRuntimeState`.

## 使用する場面

スクリプトの名前付きリストや保存済み装備セットの有効期間をテストするときは、`InjectionRuntimeState` を調べます。

## エンジンでの利用可否

- 明示的なディレクティブ `using InjectionScript.Runtime.State;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `InjectionScript.dll`

## 短い例 · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
