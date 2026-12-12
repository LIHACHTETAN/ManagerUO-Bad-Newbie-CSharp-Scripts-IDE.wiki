[Українська](CSharp-Using-Microsoft-Xna-Framework-Storage) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Storage) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Storage) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Storage) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Storage) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Storage) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Storage)

# `using Microsoft.Xna.Framework.Storage;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

相容於 XNA 的儲存裝置和存檔容器。

代表型別 `StorageContainer`.

## 何時使用

確認移植應用程式所使用的存檔 API。存取實際資料時須先初始化容器。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.Xna.Framework.Storage;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `FNA.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.Xna.Framework.Storage;

System.Console.WriteLine(typeof(StorageContainer).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.Xna.Framework.Storage;

Console.WriteLine(typeof(StorageContainer).FullName);
```

## 相關主題

- [FNA](https://fna-xna.github.io/)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
