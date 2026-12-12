[Українська](CSharp-Using-System-Linq-Expressions) · [Русский](RU-CSharp-Using-System-Linq-Expressions) · [English](EN-CSharp-Using-System-Linq-Expressions) · [Deutsch](DE-CSharp-Using-System-Linq-Expressions) · [Français](FR-CSharp-Using-System-Linq-Expressions) · [Italiano](IT-CSharp-Using-System-Linq-Expressions) · [Español](ES-CSharp-Using-System-Linq-Expressions) · [繁體中文](ZH-TW-CSharp-Using-System-Linq-Expressions) · [日本語](JA-CSharp-Using-System-Linq-Expressions) · [한국어](KO-CSharp-Using-System-Linq-Expressions)

# `using System.Linq.Expressions;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

쿼리나 동적 규칙에 사용할 수 있는 검사 가능한 식 트리를 구성합니다.

대표 형식 `Expression`.

## 사용 시점

쿼리 작성기가 구조를 검사해야 하거나 대리자로 컴파일하기 전에 구성하는 조건에는 `Expression<Func<…>>`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Linq.Expressions;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Linq.Expressions.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Linq.Expressions.dll`

## 짧은 예제 · .cs

```csharp
using System.Linq.Expressions;

System.Console.WriteLine(typeof(Expression).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Linq.Expressions;
using System;

Expression<Func<int, bool>> isHealthy = hp => hp >= 40;
Console.WriteLine(isHealthy.Compile()(55));
```

## 관련 항목

- [Microsoft Learn · System.Linq.Expressions](https://learn.microsoft.com/dotnet/api/system.linq.expressions?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
