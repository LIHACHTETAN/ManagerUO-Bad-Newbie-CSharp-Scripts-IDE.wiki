[Українська](CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [English](EN-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Français](FR-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Español](ES-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-ObjectTypes)

# `using InjectionScript.Runtime.ObjectTypes;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

エンジンのネイティブオブジェクトカタログにある型とメンバーを記述します。

代表的な型 `NativeObjectTypeInfo`.

## 使用する場面

補完やドキュメントでエンジンオブジェクトの登録済みファクトリとメンバーを表示するときは、`NativeObjectTypeInfo` を参照します。

## エンジンでの利用可否

- 明示的なディレクティブ `using InjectionScript.Runtime.ObjectTypes;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `InjectionScript.dll`

## 短い例 · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

## 関連項目

- [UO API](JA-Runtime-API-Alphabetical-Index)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
