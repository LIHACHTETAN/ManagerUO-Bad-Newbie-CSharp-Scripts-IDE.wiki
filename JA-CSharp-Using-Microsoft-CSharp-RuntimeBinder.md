[Українська](CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Русский](RU-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [English](EN-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Français](FR-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Italiano](IT-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Español](ES-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [日本語](JA-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [한국어](KO-CSharp-Using-Microsoft-CSharp-RuntimeBinder)

# `using Microsoft.CSharp.RuntimeBinder;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

C# の動的操作を実行時に束縛します。

代表的な型 `RuntimeBinderException`.

## 使用する場面

期待したメンバーがなければ RuntimeBinderException を捕捉します。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.CSharp.RuntimeBinder;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `Microsoft.CSharp.dll`

## 短い例 · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

## 関連項目

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`
