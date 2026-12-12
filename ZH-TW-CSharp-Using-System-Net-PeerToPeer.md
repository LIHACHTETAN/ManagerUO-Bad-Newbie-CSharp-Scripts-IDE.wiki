[Українська](CSharp-Using-System-Net-PeerToPeer) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer) · [English](EN-CSharp-Using-System-Net-PeerToPeer) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer) · [Français](FR-CSharp-Using-System-Net-PeerToPeer) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer) · [Español](ES-CSharp-Using-System-Net-PeerToPeer) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer)

# `using System.Net.PeerToPeer;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

包含舊版組件使用的已淘汰 PNRP 權限中繼資料。

代表型別 `PnrpPermission`.

## 何時使用

移植曾透過 PNRP 登錄對等名稱的 .NET Framework 程式碼時，可查閱 `PnrpScope`。

## 引擎中的可用性

- 需要額外的組件參考 `using System.Net.PeerToPeer;`
- 組件 `System.Security.Permissions.dll`
- 組件將型別轉送到另一個 DLL `System.Security.Permissions.dll`

## 簡短範例 · .cs

發行套件中的外部組件範例需要額外的相依性。

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

## 相關主題

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
