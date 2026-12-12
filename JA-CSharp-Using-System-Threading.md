[Українська](CSharp-Using-System-Threading) · [Русский](RU-CSharp-Using-System-Threading) · [English](EN-CSharp-Using-System-Threading) · [Deutsch](DE-CSharp-Using-System-Threading) · [Français](FR-CSharp-Using-System-Threading) · [Italiano](IT-CSharp-Using-System-Threading) · [Español](ES-CSharp-Using-System-Threading) · [繁體中文](ZH-TW-CSharp-Using-System-Threading) · [日本語](JA-CSharp-Using-System-Threading) · [한국어](KO-CSharp-Using-System-Threading)

# `using System.Threading;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

キャンセル、同期、スレッド間の調整に使うプリミティブを提供します。

代表的な型 `CancellationTokenSource`.

## 使用する場面

ウィンドウを閉じるかキャンセルを押したときに長い処理を止めるには、`CancellationTokenSource.Token` を渡します。

## エンジンでの利用可否

- .csx では自動的にインポート `using System.Threading;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

## 短い例 · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

## 関連項目

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
