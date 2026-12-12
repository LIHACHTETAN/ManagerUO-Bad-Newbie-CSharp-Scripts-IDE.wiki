[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含用戶端配接器內部管線的通訊協定元件。

代表型別 `PacketTypes`.

## 何時使用

維護配接器內部通道的兩端時，請用 `PacketTypes` 核對訊息類型是否一致。

## 引擎中的可用性

- 明確匯入指示詞 `using CUO_APINetPipes;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `cuoapi.dll`

## 簡短範例 · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## 相關主題

- [UO API](ZH-TW-Runtime-API-Alphabetical-Index)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
