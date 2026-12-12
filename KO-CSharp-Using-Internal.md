[Українська](CSharp-Using-Internal) · [Русский](RU-CSharp-Using-Internal) · [English](EN-CSharp-Using-Internal) · [Deutsch](DE-CSharp-Using-Internal) · [Français](FR-CSharp-Using-Internal) · [Italiano](IT-CSharp-Using-Internal) · [Español](ES-CSharp-Using-Internal) · [繁體中文](ZH-TW-CSharp-Using-Internal) · [日本語](JA-CSharp-Using-Internal) · [한국어](KO-CSharp-Using-Internal)

# `using Internal;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

CLR 내부 구현에서 사용하는 콘솔 기능을 담습니다.

대표 형식 `Internal.Console`.

## 사용 시점

CLR 종속성을 추적할 때 `Internal.Console`을 선언한 어셈블리를 확인합니다. 애플리케이션 콘솔 출력에는 `System.Console`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using Internal;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`

## 짧은 예제 · .cs

```csharp
using Internal;

System.Console.WriteLine(typeof(Internal.Console).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using Internal;
using System;

System.Console.WriteLine(typeof(Internal.Console).Assembly.GetName().Name);
```

## 관련 항목

- [Microsoft Learn · .NET 10](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
