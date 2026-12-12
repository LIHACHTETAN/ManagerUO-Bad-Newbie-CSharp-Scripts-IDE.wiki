[Українська](CSharp-Using-System-IO-IsolatedStorage) · [Русский](RU-CSharp-Using-System-IO-IsolatedStorage) · [English](EN-CSharp-Using-System-IO-IsolatedStorage) · [Deutsch](DE-CSharp-Using-System-IO-IsolatedStorage) · [Français](FR-CSharp-Using-System-IO-IsolatedStorage) · [Italiano](IT-CSharp-Using-System-IO-IsolatedStorage) · [Español](ES-CSharp-Using-System-IO-IsolatedStorage) · [繁體中文](ZH-TW-CSharp-Using-System-IO-IsolatedStorage) · [日本語](JA-CSharp-Using-System-IO-IsolatedStorage) · [한국어](KO-CSharp-Using-System-IO-IsolatedStorage)

# `using System.IO.IsolatedStorage;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

アプリケーションのストレージを分離スコープに応じて管理します。

代表的な型 `IsolatedStorageFile`.

## 使用する場面

ユーザーまたはアセンブリごとにファイルストアを分ける互換コードで `IsolatedStorageScope` を使います。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.IO.IsolatedStorage;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.IO.IsolatedStorage.dll`
- アセンブリが型を別の DLL に転送 `System.IO.IsolatedStorage.dll`

## 短い例 · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

## 関連項目

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
