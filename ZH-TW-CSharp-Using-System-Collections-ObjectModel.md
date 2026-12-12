[Українська](CSharp-Using-System-Collections-ObjectModel) · [Русский](RU-CSharp-Using-System-Collections-ObjectModel) · [English](EN-CSharp-Using-System-Collections-ObjectModel) · [Deutsch](DE-CSharp-Using-System-Collections-ObjectModel) · [Français](FR-CSharp-Using-System-Collections-ObjectModel) · [Italiano](IT-CSharp-Using-System-Collections-ObjectModel) · [Español](ES-CSharp-Using-System-Collections-ObjectModel) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-ObjectModel) · [日本語](JA-CSharp-Using-System-Collections-ObjectModel) · [한국어](KO-CSharp-Using-System-Collections-ObjectModel)

# `using System.Collections.ObjectModel;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

含變更通知的集合包裝型別。

代表型別 `ObservableCollection<T>`.

## 何時使用

項目新增時更新介面清單。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Collections.ObjectModel;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ObjectModel.dll`, `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.ObjectModel.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 簡短範例 · .cs

```csharp
using System.Collections.ObjectModel;

System.Console.WriteLine(typeof(ObservableCollection<int>).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.Collections.ObjectModel;

var lines = new ObservableCollection<string>();
lines.CollectionChanged += (_, change) => Console.WriteLine(change.Action);
lines.Add("Ready");
```

## 相關主題

- [Microsoft Learn · System.Collections.ObjectModel](https://learn.microsoft.com/dotnet/api/system.collections.objectmodel?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.objectmodel?view=net-10.0`
