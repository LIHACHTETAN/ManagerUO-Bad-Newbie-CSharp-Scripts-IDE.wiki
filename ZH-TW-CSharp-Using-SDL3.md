[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供受支援的圖形和輸入元件所用的 SDL 3 原生介面。

代表型別 `SDL`.

## 何時使用

驗證 SDL 3 提供者設定及原生程式庫相容性時，可檢查其 `SDL` 繫結。

## 引擎中的可用性

- 明確匯入指示詞 `using SDL3;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `FNA.dll`

## 簡短範例 · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## 相關主題

- [FNA](https://fna-xna.github.io/)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
