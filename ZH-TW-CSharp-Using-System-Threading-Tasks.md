[Українська](CSharp-Using-System-Threading-Tasks) · [Русский](RU-CSharp-Using-System-Threading-Tasks) · [English](EN-CSharp-Using-System-Threading-Tasks) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks) · [Français](FR-CSharp-Using-System-Threading-Tasks) · [Italiano](IT-CSharp-Using-System-Threading-Tasks) · [Español](ES-CSharp-Using-System-Threading-Tasks) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks) · [日本語](JA-CSharp-Using-System-Threading-Tasks) · [한국어](KO-CSharp-Using-System-Threading-Tasks)

# `using System.Threading.Tasks;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

表示非同步工作，並支援取消與並行操作。

代表型別 `Task`.

## 何時使用

獨立非同步作業已開始，且下一步需要所有結果時，可使用 `Task.WhenAll`。

## 引擎中的可用性

- 在 .csx 中自動匯入 `using System.Threading.Tasks;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Private.CoreLib.dll`, `System.Threading.Tasks.Parallel.dll`
- 組件將型別轉送到另一個 DLL `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Tasks.Parallel.dll`

## 簡短範例 · .cs

```csharp
using System.Threading.Tasks;

System.Console.WriteLine(typeof(Task).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Threading.Tasks;
using System;
using System.Linq;

int[] data = await Task.WhenAll(Task.FromResult(2), Task.FromResult(3));
Console.WriteLine(data.Sum());
```

## 相關主題

- [Microsoft Learn · System.Threading.Tasks](https://learn.microsoft.com/dotnet/api/system.threading.tasks?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
