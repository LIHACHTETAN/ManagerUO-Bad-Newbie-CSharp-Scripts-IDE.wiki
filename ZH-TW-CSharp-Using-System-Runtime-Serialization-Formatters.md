[Українська](CSharp-Using-System-Runtime-Serialization-Formatters) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters)

# `using System.Runtime.Serialization.Formatters;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含舊版格式器 API 的相容性列舉。

代表型別 `TypeFilterLevel`.

## 何時使用

移轉舊資料時，可將 `TypeFilterLevel` 視為舊版格式器設定。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Serialization.Formatters;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Runtime.Serialization.Formatters.dll`
- 組件將型別轉送到另一個 DLL `System.Runtime.Serialization.Formatters.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.Serialization.Formatters;

System.Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Serialization.Formatters;
using System;

Console.WriteLine(typeof(TypeFilterLevel).Name);
```

## 相關主題

- [Microsoft Learn · System.Runtime.Serialization.Formatters](https://learn.microsoft.com/dotnet/api/system.runtime.serialization.formatters?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
