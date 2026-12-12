[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[C# 名前空間](JA-CSharp-Using-Index)

## 用途

メールアドレス、メッセージ、添付ファイル、従来の SMTP 転送を表します。

代表的な型 `MailMessage`.

## 使用する場面

送信前の通知プレビュー用に、`MailMessage` で宛先、件名、本文を組み立てます。

## エンジンでの利用可否

- 明示的なディレクティブ `using System.Net.Mail;`
- グラフィカルクライアント, バックグラウンドセッション, オフラインエディター
- アセンブリ `System.Net.Mail.dll`
- アセンブリが型を別の DLL に転送 `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## 短い例 · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## 実用例 · .cs

各コードブロックは個別に実行してください。

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## 関連項目

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](JA-CSharp-Keyword-using)
- [DLL · NuGet](JA-CSharp-Libraries-NuGet)
