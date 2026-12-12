[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

查詢 Windows 服務並提供服務控制介面。

代表型別 `ServiceController`.

## 何時使用

Windows 管理工具需要依系統名稱辨識已安裝的服務時，可使用 `ServiceController`。

## 引擎中的可用性

- 需要額外的組件參考 `using System.ServiceProcess;`
- 組件 `System.ServiceProcess.ServiceController.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## 相關主題

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
