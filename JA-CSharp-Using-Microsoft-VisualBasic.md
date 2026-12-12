[Українська](CSharp-Using-Microsoft-VisualBasic) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic) · [English](EN-CSharp-Using-Microsoft-VisualBasic) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic) · [Français](FR-CSharp-Using-Microsoft-VisualBasic) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic) · [Español](ES-CSharp-Using-Microsoft-VisualBasic) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic)

# `using Microsoft.VisualBasic;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Visual Basic と共用の文字列操作や変換関数です。

代表的な型 `Strings`.

## 使用する場面

識別子の末尾を取り出す移植済みの Visual Basic ルーチンと同じ挙動が必要なときに使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.VisualBasic;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `Microsoft.VisualBasic.Core.dll`
- アセンブリが型を別の DLL に転送 `Microsoft.VisualBasic.Core.dll`, `System.CodeDom.dll`

## 短い例 · .cs

```csharp
using Microsoft.VisualBasic;

System.Console.WriteLine(typeof(Strings).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.VisualBasic;

Console.WriteLine(Strings.Right("ore-0042", 4));
```

## 関連項目

- [Microsoft Learn · Microsoft.VisualBasic](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic?view=net-10.0`
