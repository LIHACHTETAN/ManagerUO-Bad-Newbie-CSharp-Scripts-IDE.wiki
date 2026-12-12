[Українська](CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Input-Touch) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Input-Touch)

# `using Microsoft.Xna.Framework.Input.Touch;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

觸控接點、手勢與觸控裝置功能型別。

代表型別 `TouchLocationState`.

## 何時使用

在輸入配接器中處理按下、移動、放開等狀態轉換。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.Xna.Framework.Input.Touch;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `FNA.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.Xna.Framework.Input.Touch;

System.Console.WriteLine(typeof(TouchLocationState).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.Xna.Framework.Input.Touch;

TouchLocationState state = TouchLocationState.Pressed;
Console.WriteLine(state == TouchLocationState.Pressed);
```

## 相關主題

- [FNA](https://fna-xna.github.io/)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
