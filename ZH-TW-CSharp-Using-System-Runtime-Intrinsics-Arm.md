[Українська](CSharp-Using-System-Runtime-Intrinsics-Arm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Arm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Arm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Arm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Arm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Arm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Arm)

# `using System.Runtime.Intrinsics.Arm;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供 ARM 專用的向量與處理器指令。

代表型別 `AdvSimd`.

## 何時使用

採用 ARM Advanced SIMD 路徑前請檢查 `AdvSimd.IsSupported`，並保留可在其他硬體執行的路徑。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Runtime.Intrinsics.Arm;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`

## 簡短範例 · .cs

```csharp
using System.Runtime.Intrinsics.Arm;

System.Console.WriteLine(typeof(AdvSimd).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Runtime.Intrinsics.Arm;
using System;

Console.WriteLine(AdvSimd.IsSupported);
```

## 相關主題

- [Microsoft Learn · System.Runtime.Intrinsics.Arm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.arm?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
