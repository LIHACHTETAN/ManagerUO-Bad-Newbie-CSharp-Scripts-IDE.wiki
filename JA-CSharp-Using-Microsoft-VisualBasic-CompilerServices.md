[Українська](CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [English](EN-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-CompilerServices) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-CompilerServices)

# `using Microsoft.VisualBasic.CompilerServices;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Visual Basic コンパイラの規則を実行時に実装する補助型です。

代表的な型 `Conversions`.

## 使用する場面

従来の Visual Basic の変換規則を維持する互換性アダプターに使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.VisualBasic.CompilerServices;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `Microsoft.VisualBasic.Core.dll`
- アセンブリが型を別の DLL に転送 `Microsoft.VisualBasic.Core.dll`

## 短い例 · .cs

```csharp
using Microsoft.VisualBasic.CompilerServices;

System.Console.WriteLine(typeof(Conversions).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.VisualBasic.CompilerServices;

int count = Conversions.ToInteger("42");
Console.WriteLine(count + 1);
```

## 関連項目

- [Microsoft Learn · Microsoft.VisualBasic.CompilerServices](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.compilerservices?view=net-10.0`
