[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供繪圖和輸入元件所使用的 SDL 2 原生介面。

代表型別 `SDL`.

## 何時使用

圖形用戶端測試必須識別處理視窗與輸入的原生提供者時，可檢查 SDL 2 的 `SDL` 繫結。

## 引擎中的可用性

- 明確匯入指示詞 `using SDL2;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `FNA.dll`

## 簡短範例 · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## 相關主題

- [FNA](https://fna-xna.github.io/)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
