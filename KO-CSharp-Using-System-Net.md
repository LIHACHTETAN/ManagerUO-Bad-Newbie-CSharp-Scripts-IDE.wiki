[Українська](CSharp-Using-System-Net) · [Русский](RU-CSharp-Using-System-Net) · [English](EN-CSharp-Using-System-Net) · [Deutsch](DE-CSharp-Using-System-Net) · [Français](FR-CSharp-Using-System-Net) · [Italiano](IT-CSharp-Using-System-Net) · [Español](ES-CSharp-Using-System-Net) · [繁體中文](ZH-TW-CSharp-Using-System-Net) · [日本語](JA-CSharp-Using-System-Net) · [한국어](KO-CSharp-Using-System-Net)

# `using System.Net;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

IP 주소, 엔드포인트, 쿠키 및 연결 구성을 나타냅니다.

대표 형식 `IPAddress`.

## 사용 시점

로컬 연결만 받는 테스트 서비스를 구성할 때 `IPEndPoint`에 `IPAddress.Loopback`과 포트를 지정합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.HttpListener.dll`, `System.Net.NameResolution.dll`, `System.Net.Primitives.dll`, `System.Net.Requests.dll`, `System.Net.WebClient.dll`, `System.Net.WebHeaderCollection.dll`, `System.Net.WebProxy.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`

## 짧은 예제 · .cs

```csharp
using System.Net;

System.Console.WriteLine(typeof(IPAddress).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net;
using System;

var endpoint = new IPEndPoint(IPAddress.Loopback, 8080);
Console.WriteLine(endpoint.Port);
```

## 관련 항목

- [Microsoft Learn · System.Net](https://learn.microsoft.com/dotnet/api/system.net?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
