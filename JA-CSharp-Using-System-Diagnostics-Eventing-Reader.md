[Українська](CSharp-Using-System-Diagnostics-Eventing-Reader) · [Русский](RU-CSharp-Using-System-Diagnostics-Eventing-Reader) · [English](EN-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Français](FR-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Italiano](IT-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Español](ES-CSharp-Using-System-Diagnostics-Eventing-Reader) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Eventing-Reader) · [日本語](JA-CSharp-Using-System-Diagnostics-Eventing-Reader) · [한국어](KO-CSharp-Using-System-Diagnostics-Eventing-Reader)

# `using System.Diagnostics.Eventing.Reader;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

Windows イベントログのリーダー、クエリ、メタデータです。

代表的な型 `PathType`.

## 使用する場面

診断用に名前付きログまたはファイルを選びます。実際の参照には Windows と EventLog ライブラリが必要です。

## エンジンでの利用可否

- 追加のアセンブリ参照が必要 `using System.Diagnostics.Eventing.Reader;`
- アセンブリ `System.Diagnostics.EventLog.dll`
- アセンブリが型を別の DLL に転送 `System.Diagnostics.EventLog.dll`

## 短い例 · .cs

外部アセンブリを使う例には、配布構成に追加の依存関係が必要です。

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

## 関連項目

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`
