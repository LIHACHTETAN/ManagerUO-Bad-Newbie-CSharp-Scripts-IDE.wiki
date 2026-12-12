[Українська](CSharp-Using-Microsoft-Xna-Framework-Input) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input)

# `using Microsoft.Xna.Framework.Input;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

キーボード、ゲームパッド、マウスと各入力状態の型です。

代表的な型 `Keys`.

## 使用する場面

入力を読み取る前にキーバインド設定へ選択済みのショートカットを保持します。

## エンジンでの利用可否

- 明示的なディレクティブ `using Microsoft.Xna.Framework.Input;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `FNA.dll`

## 短い例 · .cs

```csharp
using Microsoft.Xna.Framework.Input;

System.Console.WriteLine(typeof(Keys).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System;
using Microsoft.Xna.Framework.Input;

Keys hotkey = Keys.F5;
Console.WriteLine(hotkey);
```

## 関連項目

- [FNA](https://fna-xna.github.io/)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
