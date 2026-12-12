[Українська](CSharp-Using-System-Net-Cache) · [Русский](RU-CSharp-Using-System-Net-Cache) · [English](EN-CSharp-Using-System-Net-Cache) · [Deutsch](DE-CSharp-Using-System-Net-Cache) · [Français](FR-CSharp-Using-System-Net-Cache) · [Italiano](IT-CSharp-Using-System-Net-Cache) · [Español](ES-CSharp-Using-System-Net-Cache) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Cache) · [日本語](JA-CSharp-Using-System-Net-Cache) · [한국어](KO-CSharp-Using-System-Net-Cache)

# `using System.Net.Cache;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

기존 WebRequest API용 캐시 정책을 담습니다.

대표 형식 `HttpRequestCachePolicy`.

## 사용 시점

기존 `WebRequest` 연동에서 리소스 다시 로드 동작을 진단하려면 `HttpRequestCachePolicy`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Cache;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Primitives.dll`, `System.Net.Requests.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.Primitives.dll`, `System.Net.Requests.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Cache;

System.Console.WriteLine(typeof(HttpRequestCachePolicy).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Cache;
using System;

var policy = new HttpRequestCachePolicy(HttpRequestCacheLevel.Reload);
Console.WriteLine(policy.Level);
```

## 관련 항목

- [Microsoft Learn · System.Net.Cache](https://learn.microsoft.com/dotnet/api/system.net.cache?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
