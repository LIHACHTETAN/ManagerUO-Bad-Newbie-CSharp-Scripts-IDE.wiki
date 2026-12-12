[Українська](CSharp-Using-System-Reflection) · [Русский](RU-CSharp-Using-System-Reflection) · [English](EN-CSharp-Using-System-Reflection) · [Deutsch](DE-CSharp-Using-System-Reflection) · [Français](FR-CSharp-Using-System-Reflection) · [Italiano](IT-CSharp-Using-System-Reflection) · [Español](ES-CSharp-Using-System-Reflection) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection) · [日本語](JA-CSharp-Using-System-Reflection) · [한국어](KO-CSharp-Using-System-Reflection)

# `using System.Reflection;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

檢查 CLR 型別、屬性、建構函式與成員。

代表型別 `BindingFlags`.

## 何時使用

診斷時可明確指定 `BindingFlags`，以 `GetProperty` 尋找執行階段型別的屬性，並處理找不到的情況。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Reflection;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.Metadata.dll`, `System.Reflection.TypeExtensions.dll`
- 組件將型別轉送到另一個 DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Reflection.DispatchProxy.dll`, `System.Reflection.TypeExtensions.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Reflection;

System.Console.WriteLine(typeof(BindingFlags).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Reflection;
using System;

var property = typeof(string).GetProperty("Length", BindingFlags.Instance | BindingFlags.Public);
Console.WriteLine(property?.PropertyType.Name);
```

## 相關主題

- [Microsoft Learn · System.Reflection](https://learn.microsoft.com/dotnet/api/system.reflection?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
