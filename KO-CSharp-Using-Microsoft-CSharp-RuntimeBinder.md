[Українська](CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Русский](RU-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [English](EN-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Français](FR-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Italiano](IT-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [Español](ES-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [日本語](JA-CSharp-Using-Microsoft-CSharp-RuntimeBinder) · [한국어](KO-CSharp-Using-Microsoft-CSharp-RuntimeBinder)

# `using Microsoft.CSharp.RuntimeBinder;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

C# 동적 연산을 런타임에 바인딩합니다.

대표 형식 `RuntimeBinderException`.

## 사용 시점

예상한 멤버가 없을 때 RuntimeBinderException을 처리합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.CSharp.RuntimeBinder;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.CSharp.dll`

## 짧은 예제 · .cs

```csharp
using Microsoft.CSharp.RuntimeBinder;

System.Console.WriteLine(typeof(RuntimeBinderException).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.CSharp.RuntimeBinder;

dynamic value = "ore";
try { Console.WriteLine(value.MissingName); }
catch (RuntimeBinderException) { Console.WriteLine("Member unavailable"); }
```

## 관련 항목

- [Microsoft Learn · Microsoft.CSharp.RuntimeBinder](https://learn.microsoft.com/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp.runtimebinder?view=net-10.0`
