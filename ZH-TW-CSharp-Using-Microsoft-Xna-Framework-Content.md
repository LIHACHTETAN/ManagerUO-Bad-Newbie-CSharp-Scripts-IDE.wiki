[Українська](CSharp-Using-Microsoft-Xna-Framework-Content) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Content) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Content) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Content) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Content) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Content) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Content) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Content) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Content) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Content)

# `using Microsoft.Xna.Framework.Content;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

已編譯的 XNA/FNA 資源載入與序列化中繼資料。

代表型別 `ContentSerializerAttribute`.

## 何時使用

啟動圖形或音訊執行階段前，可檢查內容模型的序列化選項。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.Xna.Framework.Content;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `FNA.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.Xna.Framework.Content;

System.Console.WriteLine(typeof(ContentSerializerAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.Xna.Framework.Content;

var field = new ContentSerializerAttribute { Optional = true };
Console.WriteLine(field.Optional);
```

## 相關主題

- [FNA](https://fna-xna.github.io/)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
