[Українська](CSharp-Using-System-ComponentModel) · [Русский](RU-CSharp-Using-System-ComponentModel) · [English](EN-CSharp-Using-System-ComponentModel) · [Deutsch](DE-CSharp-Using-System-ComponentModel) · [Français](FR-CSharp-Using-System-ComponentModel) · [Italiano](IT-CSharp-Using-System-ComponentModel) · [Español](ES-CSharp-Using-System-ComponentModel) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel) · [日本語](JA-CSharp-Using-System-ComponentModel) · [한국어](KO-CSharp-Using-System-ComponentModel)

# `using System.ComponentModel;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

コンポーネントのプロパティー記述子と変換器です。

代表的な型 `TypeDescriptor`.

## 使用する場面

登録済みコンバーターと明示的なカルチャを使って設定値を変換します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.ComponentModel;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `Microsoft.Win32.Primitives.dll`, `System.ComponentModel.EventBasedAsync.dll`, `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.ComponentModel;

System.Console.WriteLine(typeof(TypeDescriptor).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.ComponentModel;

var converter = TypeDescriptor.GetConverter(typeof(int));
Console.WriteLine(converter.ConvertFromInvariantString("42"));
```

## 関連項目

- [Microsoft Learn · System.ComponentModel](https://learn.microsoft.com/dotnet/api/system.componentmodel?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel?view=net-10.0`
