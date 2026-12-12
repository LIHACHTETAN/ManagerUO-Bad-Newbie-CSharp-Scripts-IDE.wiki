[Українська](CSharp-Using-System-Diagnostics-CodeAnalysis) · [Русский](RU-CSharp-Using-System-Diagnostics-CodeAnalysis) · [English](EN-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Deutsch](DE-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Français](FR-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Italiano](IT-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Español](ES-CSharp-Using-System-Diagnostics-CodeAnalysis) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-CodeAnalysis) · [日本語](JA-CSharp-Using-System-Diagnostics-CodeAnalysis) · [한국어](KO-CSharp-Using-System-Diagnostics-CodeAnalysis)

# `using System.Diagnostics.CodeAnalysis;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

null 許容性などのコンパイラー解析に情報を与える属性です。

代表的な型 `NotNullWhenAttribute`.

## 使用する場面

成功時に値が必ず存在する Try メソッドの出力に NotNullWhen を付けます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Diagnostics.CodeAnalysis;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Diagnostics.CodeAnalysis;

if (TryLabel(" Iron ", out var label)) Console.WriteLine(label.Length);

static bool TryLabel(string input, [NotNullWhen(true)] out string? value)
{
    value = string.IsNullOrWhiteSpace(input) ? null : input.Trim();
    return value is not null;
}
```

## 関連項目

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`
