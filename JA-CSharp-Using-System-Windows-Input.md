[Українська](CSharp-Using-System-Windows-Input) · [Русский](RU-CSharp-Using-System-Windows-Input) · [English](EN-CSharp-Using-System-Windows-Input) · [Deutsch](DE-CSharp-Using-System-Windows-Input) · [Français](FR-CSharp-Using-System-Windows-Input) · [Italiano](IT-CSharp-Using-System-Windows-Input) · [Español](ES-CSharp-Using-System-Windows-Input) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Input) · [日本語](JA-CSharp-Using-System-Windows-Input) · [한국어](KO-CSharp-Using-System-Windows-Input)

# `using System.Windows.Input;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

UI バインディングでよく使うコマンドの契約を定義します。

代表的な型 `ICommand`.

## 使用する場面

対応 UI のボタンをコマンド側の `CanExecute` に従って利用可能にするには `ICommand` をバインドします。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Windows.Input;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.ObjectModel.dll`
- アセンブリが型を別の DLL に転送 `System.ObjectModel.dll`

## 短い例 · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

## 関連項目

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
