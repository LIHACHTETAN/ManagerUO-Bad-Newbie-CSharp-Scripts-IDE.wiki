[Українська](CSharp-Using-System-Collections-ObjectModel) · [Русский](RU-CSharp-Using-System-Collections-ObjectModel) · [English](EN-CSharp-Using-System-Collections-ObjectModel) · [Deutsch](DE-CSharp-Using-System-Collections-ObjectModel) · [Français](FR-CSharp-Using-System-Collections-ObjectModel) · [Italiano](IT-CSharp-Using-System-Collections-ObjectModel) · [Español](ES-CSharp-Using-System-Collections-ObjectModel) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-ObjectModel) · [日本語](JA-CSharp-Using-System-Collections-ObjectModel) · [한국어](KO-CSharp-Using-System-Collections-ObjectModel)

# `using System.Collections.ObjectModel;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

変更を通知できるコレクションのラッパーです。

代表的な型 `ObservableCollection<T>`.

## 使用する場面

要素の追加に合わせて画面の一覧を更新します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Collections.ObjectModel;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

## 関連項目

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`
