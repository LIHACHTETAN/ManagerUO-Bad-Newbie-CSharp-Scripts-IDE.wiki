[Українська](CSharp-Using-System) · [Русский](RU-CSharp-Using-System) · [English](EN-CSharp-Using-System) · [Deutsch](DE-CSharp-Using-System) · [Français](FR-CSharp-Using-System) · [Italiano](IT-CSharp-Using-System) · [Español](ES-CSharp-Using-System) · [繁體中文](ZH-TW-CSharp-Using-System) · [日本語](JA-CSharp-Using-System) · [한국어](KO-CSharp-Using-System)

# `using System;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供日期、數值與例外等基礎型別。

代表型別 `DateTimeOffset`.

## 何時使用

記錄日誌時間時，可用 DateTimeOffset 保留 UTC 時差。

## 引擎中的可用性

- 在 .csx 中自動匯入 `using System;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`
- 組件將型別轉送到另一個 DLL `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Configuration.ConfigurationManager.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`, `System.Threading.Thread.dll`

## 簡短範例 · .cs

```csharp
using System;

System.Console.WriteLine(typeof(DateTimeOffset).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;

var ready = new DateTimeOffset(2026, 11, 1, 8, 0, 0, TimeSpan.Zero);
Console.WriteLine(ready.AddMinutes(15).ToString("O"));
```

## 相關主題

- [Microsoft Learn · System](https://learn.microsoft.com/dotnet/api/system?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system?view=net-10.0`
