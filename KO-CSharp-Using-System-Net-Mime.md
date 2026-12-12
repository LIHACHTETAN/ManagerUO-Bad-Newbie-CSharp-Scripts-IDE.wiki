[Українська](CSharp-Using-System-Net-Mime) · [Русский](RU-CSharp-Using-System-Net-Mime) · [English](EN-CSharp-Using-System-Net-Mime) · [Deutsch](DE-CSharp-Using-System-Net-Mime) · [Français](FR-CSharp-Using-System-Net-Mime) · [Italiano](IT-CSharp-Using-System-Net-Mime) · [Español](ES-CSharp-Using-System-Net-Mime) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mime) · [日本語](JA-CSharp-Using-System-Net-Mime) · [한국어](KO-CSharp-Using-System-Net-Mime)

# `using System.Net.Mime;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

MIME 콘텐츠 형식, 첨부 파일의 표시 방법 및 전송 인코딩을 설명합니다.

대표 형식 `ContentType`.

## 사용 시점

`ContentType`으로 텍스트 첨부의 MIME 선언을 분석하고 `charset` 값을 따로 보관합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Mime;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Mail.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.Mail.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Mime;

System.Console.WriteLine(typeof(ContentType).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Mime;
using System;

var mime = new ContentType("text/plain; charset=utf-8");
Console.WriteLine(mime.MediaType);
```

## 관련 항목

- [Microsoft Learn · System.Net.Mime](https://learn.microsoft.com/dotnet/api/system.net.mime?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
