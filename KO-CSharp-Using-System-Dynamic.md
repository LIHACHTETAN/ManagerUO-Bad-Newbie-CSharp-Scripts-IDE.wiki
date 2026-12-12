[Українська](CSharp-Using-System-Dynamic) · [Русский](RU-CSharp-Using-System-Dynamic) · [English](EN-CSharp-Using-System-Dynamic) · [Deutsch](DE-CSharp-Using-System-Dynamic) · [Français](FR-CSharp-Using-System-Dynamic) · [Italiano](IT-CSharp-Using-System-Dynamic) · [Español](ES-CSharp-Using-System-Dynamic) · [繁體中文](ZH-TW-CSharp-Using-System-Dynamic) · [日本語](JA-CSharp-Using-System-Dynamic) · [한국어](KO-CSharp-Using-System-Dynamic)

# `using System.Dynamic;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

동적 언어 바인딩 추상화와 확장 가능한 개체 구조입니다.

대표 형식 `ExpandoObject`.

## 사용 시점

호환 어댑터가 런타임에 멤버를 채울 임시 개체를 만듭니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Dynamic;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Linq.Expressions.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Linq.Expressions.dll`

## 짧은 예제 · .cs

```csharp
using System.Dynamic;

System.Console.WriteLine(typeof(ExpandoObject).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Dynamic;

dynamic row = new ExpandoObject();
row.Quantity = 42;
Console.WriteLine(row.Quantity);
```

## 관련 항목

- [Microsoft Learn · System.Dynamic](https://learn.microsoft.com/dotnet/api/system.dynamic?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.dynamic?view=net-10.0`
