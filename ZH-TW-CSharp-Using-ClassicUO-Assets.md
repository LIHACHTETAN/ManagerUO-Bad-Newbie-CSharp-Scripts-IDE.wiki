[Українська](CSharp-Using-ClassicUO-Assets) · [Русский](RU-CSharp-Using-ClassicUO-Assets) · [English](EN-CSharp-Using-ClassicUO-Assets) · [Deutsch](DE-CSharp-Using-ClassicUO-Assets) · [Français](FR-CSharp-Using-ClassicUO-Assets) · [Italiano](IT-CSharp-Using-ClassicUO-Assets) · [Español](ES-CSharp-Using-ClassicUO-Assets) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Assets) · [日本語](JA-CSharp-Using-ClassicUO-Assets) · [한국어](KO-CSharp-Using-ClassicUO-Assets)

# `using ClassicUO.Assets;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供圖像、動畫、地圖、色盤及圖格的載入器。

代表型別 `TileFlag`.

## 何時使用

在用戶端資源工具中以 TileFlag 檢查圖格屬性。

## 引擎中的可用性

- 明確匯入指示詞 `using ClassicUO.Assets;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `ClassicUO.Assets.dll`

## 簡短範例 · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
