[Українська](CSharp-Using-System-Web) · [Русский](RU-CSharp-Using-System-Web) · [English](EN-CSharp-Using-System-Web) · [Deutsch](DE-CSharp-Using-System-Web) · [Français](FR-CSharp-Using-System-Web) · [Italiano](IT-CSharp-Using-System-Web) · [Español](ES-CSharp-Using-System-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Web) · [日本語](JA-CSharp-Using-System-Web) · [한국어](KO-CSharp-Using-System-Web)

# `using System.Web;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

URL, HTML 및 쿼리 문자열을 인코딩하는 웹 유틸리티를 담습니다.

대표 형식 `HttpUtility`.

## 사용 시점

호환 코드에서 URL 쿼리 문자열의 명명된 매개 변수를 읽으려면 `HttpUtility.ParseQueryString`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Web;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Web.HttpUtility.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.Permissions.dll`, `System.Web.HttpUtility.dll`

## 짧은 예제 · .cs

```csharp
using System.Web;

System.Console.WriteLine(typeof(HttpUtility).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Web;
using System;

var parsed = HttpUtility.ParseQueryString("page=2&sort=asc");
Console.WriteLine(parsed["page"]);
```

## 관련 항목

- [Microsoft Learn · System.Web](https://learn.microsoft.com/dotnet/api/system.web?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
