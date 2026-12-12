[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[C# 命名空間](ZH-TW-CSharp-Using-Index)

## 用途

表示電子郵件地址、郵件、附件及舊版 SMTP 傳輸。

代表型別 `MailMessage`.

## 何時使用

可用 `MailMessage` 組合收件者、主旨與本文，以便在傳送前預覽通知。

## 引擎中的可用性

- 明確匯入指示詞 `using System.Net.Mail;`
- 圖形用戶端, 背景工作階段, 離線編輯器
- 組件 `System.Net.Mail.dll`
- 組件將型別轉送到另一個 DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## 簡短範例 · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## 實用範例 · .cs

請分別執行每個程式碼區塊。

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## 相關主題

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](ZH-TW-CSharp-Keyword-using)
- [DLL · NuGet](ZH-TW-CSharp-Libraries-NuGet)
