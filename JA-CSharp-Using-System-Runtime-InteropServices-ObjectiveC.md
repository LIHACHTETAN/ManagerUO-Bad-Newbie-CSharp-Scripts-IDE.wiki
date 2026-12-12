[Українська](CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ObjectiveC)

# `using System.Runtime.InteropServices.ObjectiveC;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Apple プラットフォーム向けに、追跡を行う Objective-C 相互運用型を含みます。

代表的な型 `ObjectiveCTrackedTypeAttribute`.

## 使用する場面

Apple 向け Objective-C 相互運用ランタイムが追跡する型を確認するときは `ObjectiveCTrackedTypeAttribute` を参照します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.InteropServices.ObjectiveC;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`

## 短い例 · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## 関連項目

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
