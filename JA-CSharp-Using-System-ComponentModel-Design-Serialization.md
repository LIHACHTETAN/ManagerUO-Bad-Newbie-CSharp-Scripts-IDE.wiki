[Українська](CSharp-Using-System-ComponentModel-Design-Serialization) · [Русский](RU-CSharp-Using-System-ComponentModel-Design-Serialization) · [English](EN-CSharp-Using-System-ComponentModel-Design-Serialization) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design-Serialization) · [Français](FR-CSharp-Using-System-ComponentModel-Design-Serialization) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design-Serialization) · [Español](ES-CSharp-Using-System-ComponentModel-Design-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design-Serialization) · [日本語](JA-CSharp-Using-System-ComponentModel-Design-Serialization) · [한국어](KO-CSharp-Using-System-ComponentModel-Design-Serialization)

# `using System.ComponentModel.Design.Serialization;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

デザイン時にコンポーネントの値を再構成するための記述です。

代表的な型 `InstanceDescriptor`.

## 使用する場面

シリアライザーやプロパティ出力用に TimeSpan を再作成する方法を記録します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.ComponentModel.Design.Serialization;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- アセンブリが型を別の DLL に転送 `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

## 短い例 · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

## 関連項目

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`
