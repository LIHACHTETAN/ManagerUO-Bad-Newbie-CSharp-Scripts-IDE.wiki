[Українська](CSharp-Using-System-Windows-Markup) · [Русский](RU-CSharp-Using-System-Windows-Markup) · [English](EN-CSharp-Using-System-Windows-Markup) · [Deutsch](DE-CSharp-Using-System-Windows-Markup) · [Français](FR-CSharp-Using-System-Windows-Markup) · [Italiano](IT-CSharp-Using-System-Windows-Markup) · [Español](ES-CSharp-Using-System-Windows-Markup) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Markup) · [日本語](JA-CSharp-Using-System-Windows-Markup) · [한국어](KO-CSharp-Using-System-Windows-Markup)

# `using System.Windows.Markup;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含 XAML 工具序列化值時所用的中繼資料。

代表型別 `ValueSerializerAttribute`.

## 何時使用

XAML 工具需要找出特定型別的值轉文字機制時，可檢查 `ValueSerializerAttribute`。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Windows.Markup;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ObjectModel.dll`
- 組件將型別轉送到另一個 DLL `System.ObjectModel.dll`

## 簡短範例 · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## 相關主題

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
