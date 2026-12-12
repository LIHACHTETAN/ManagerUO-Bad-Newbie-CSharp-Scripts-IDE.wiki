[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

이메일 주소, 메시지, 첨부 파일 및 기존 SMTP 전송을 나타냅니다.

대표 형식 `MailMessage`.

## 사용 시점

보내기 전에 알림을 미리 볼 수 있도록 `MailMessage`로 받는 사람, 제목 및 본문을 구성합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Mail;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Mail.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## 관련 항목

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
