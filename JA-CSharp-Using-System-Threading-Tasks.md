[Українська](CSharp-Using-System-Threading-Tasks) · [Русский](RU-CSharp-Using-System-Threading-Tasks) · [English](EN-CSharp-Using-System-Threading-Tasks) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks) · [Français](FR-CSharp-Using-System-Threading-Tasks) · [Italiano](IT-CSharp-Using-System-Threading-Tasks) · [Español](ES-CSharp-Using-System-Threading-Tasks) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks) · [日本語](JA-CSharp-Using-System-Threading-Tasks) · [한국어](KO-CSharp-Using-System-Threading-Tasks)

# `using System.Threading.Tasks;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

非同期の処理を表し、キャンセルや並行操作をサポートします。

代表的な型 `Task`.

## 使用する場面

個別に始めた非同期処理の結果が次の段階ですべて必要なら `Task.WhenAll` を使います。

## エンジンでの利用可否

- .csx では自動的にインポート `using System.Threading.Tasks;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Private.CoreLib.dll`, `System.Threading.Tasks.Parallel.dll`
- アセンブリが型を別の DLL に転送 `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Tasks.Parallel.dll`

## 短い例 · .cs

```csharp
using System.Threading.Tasks;

System.Console.WriteLine(typeof(Task).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Threading.Tasks;
using System;
using System.Linq;

int[] data = await Task.WhenAll(Task.FromResult(2), Task.FromResult(3));
Console.WriteLine(data.Sum());
```

## 関連項目

- [Microsoft Learn · System.Threading.Tasks](https://learn.microsoft.com/dotnet/api/system.threading.tasks?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
