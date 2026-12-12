[Українська](CSharp-Using-System-Runtime-ExceptionServices) · [Русский](RU-CSharp-Using-System-Runtime-ExceptionServices) · [English](EN-CSharp-Using-System-Runtime-ExceptionServices) · [Deutsch](DE-CSharp-Using-System-Runtime-ExceptionServices) · [Français](FR-CSharp-Using-System-Runtime-ExceptionServices) · [Italiano](IT-CSharp-Using-System-Runtime-ExceptionServices) · [Español](ES-CSharp-Using-System-Runtime-ExceptionServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-ExceptionServices) · [日本語](JA-CSharp-Using-System-Runtime-ExceptionServices) · [한국어](KO-CSharp-Using-System-Runtime-ExceptionServices)

# `using System.Runtime.ExceptionServices;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

例外の伝播に関する詳細を保持して、例外情報を受け渡します。

代表的な型 `ExceptionDispatchInfo`.

## 使用する場面

例外を元のスタック情報付きで後から再スローするには `ExceptionDispatchInfo.Capture` で捕捉します。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Runtime.ExceptionServices;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 短い例 · .cs

```csharp
using System.Runtime.ExceptionServices;

System.Console.WriteLine(typeof(ExceptionDispatchInfo).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Runtime.ExceptionServices;
using System;

try { throw new InvalidOperationException("example"); }
catch (Exception error)
{
    var captured = ExceptionDispatchInfo.Capture(error);
    Console.WriteLine(captured.SourceException.Message);
}
```

## 関連項目

- [Microsoft Learn · System.Runtime.ExceptionServices](https://learn.microsoft.com/dotnet/api/system.runtime.exceptionservices?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
