[Українська](CSharp-Using-Microsoft-Win32) · [Русский](RU-CSharp-Using-Microsoft-Win32) · [English](EN-CSharp-Using-Microsoft-Win32) · [Deutsch](DE-CSharp-Using-Microsoft-Win32) · [Français](FR-CSharp-Using-Microsoft-Win32) · [Italiano](IT-CSharp-Using-Microsoft-Win32) · [Español](ES-CSharp-Using-Microsoft-Win32) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32) · [日本語](JA-CSharp-Using-Microsoft-Win32) · [한국어](KO-CSharp-Using-Microsoft-Win32)

# `using Microsoft.Win32;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

提供 Windows 登錄的機碼、登錄區及檢視。

代表型別 `RegistryHive`.

## 何時使用

Windows 工具可用 RegistryHive 表示設定的儲存範圍。

## 引擎中的可用性

- 明確匯入指示詞 `using Microsoft.Win32;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `Microsoft.Win32.Registry.dll`
- 組件將型別轉送到另一個 DLL `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

## 簡短範例 · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

## 相關主題

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`
