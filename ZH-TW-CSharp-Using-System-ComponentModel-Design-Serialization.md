[Українська](CSharp-Using-System-ComponentModel-Design-Serialization) · [Русский](RU-CSharp-Using-System-ComponentModel-Design-Serialization) · [English](EN-CSharp-Using-System-ComponentModel-Design-Serialization) · [Deutsch](DE-CSharp-Using-System-ComponentModel-Design-Serialization) · [Français](FR-CSharp-Using-System-ComponentModel-Design-Serialization) · [Italiano](IT-CSharp-Using-System-ComponentModel-Design-Serialization) · [Español](ES-CSharp-Using-System-ComponentModel-Design-Serialization) · [繁體中文](ZH-TW-CSharp-Using-System-ComponentModel-Design-Serialization) · [日本語](JA-CSharp-Using-System-ComponentModel-Design-Serialization) · [한국어](KO-CSharp-Using-System-ComponentModel-Design-Serialization)

# `using System.ComponentModel.Design.Serialization;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

在設計階段重建元件值的描述型別。

代表型別 `InstanceDescriptor`.

## 何時使用

向設計階段序列化工具或屬性匯出工具記錄如何重新建立 TimeSpan。

## 引擎中的可用性

- 明確匯入指示詞 `using System.ComponentModel.Design.Serialization;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`
- 組件將型別轉送到另一個 DLL `System.ComponentModel.Primitives.dll`, `System.ComponentModel.TypeConverter.dll`

## 簡短範例 · .cs

```csharp
using System.ComponentModel.Design.Serialization;

System.Console.WriteLine(typeof(InstanceDescriptor).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using System.ComponentModel.Design.Serialization;

var ctor = typeof(TimeSpan).GetConstructor(new[] { typeof(long) })!;
var recipe = new InstanceDescriptor(ctor, new object[] { TimeSpan.TicksPerSecond });
Console.WriteLine(recipe.Invoke());
```

## 相關主題

- [Microsoft Learn · System.ComponentModel.Design.Serialization](https://learn.microsoft.com/dotnet/api/system.componentmodel.design.serialization?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.design.serialization?view=net-10.0`
