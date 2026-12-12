[Українська](CSharp-Using-Microsoft-Win32-SafeHandles) · [Русский](RU-CSharp-Using-Microsoft-Win32-SafeHandles) · [English](EN-CSharp-Using-Microsoft-Win32-SafeHandles) · [Deutsch](DE-CSharp-Using-Microsoft-Win32-SafeHandles) · [Français](FR-CSharp-Using-Microsoft-Win32-SafeHandles) · [Italiano](IT-CSharp-Using-Microsoft-Win32-SafeHandles) · [Español](ES-CSharp-Using-Microsoft-Win32-SafeHandles) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32-SafeHandles) · [日本語](JA-CSharp-Using-Microsoft-Win32-SafeHandles) · [한국어](KO-CSharp-Using-Microsoft-Win32-SafeHandles)

# `using Microsoft.Win32.SafeHandles;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

原生控制代碼的受控包裝型別。

代表型別 `SafeFileHandle`.

## 何時使用

包裝從互通程式取得的控制代碼時，明確指定釋放責任。由包裝型別負責釋放時設定 ownsHandle。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.Win32.SafeHandles;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- 組件將型別轉送到另一個 DLL `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

## 相關主題

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`
