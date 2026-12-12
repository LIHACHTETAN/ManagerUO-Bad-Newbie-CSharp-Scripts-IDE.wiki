[Українська](CSharp-Using-System-Linq) · [Русский](RU-CSharp-Using-System-Linq) · [English](EN-CSharp-Using-System-Linq) · [Deutsch](DE-CSharp-Using-System-Linq) · [Français](FR-CSharp-Using-System-Linq) · [Italiano](IT-CSharp-Using-System-Linq) · [Español](ES-CSharp-Using-System-Linq) · [繁體中文](ZH-TW-CSharp-Using-System-Linq) · [日本語](JA-CSharp-Using-System-Linq) · [한국어](KO-CSharp-Using-System-Linq)

# `using System.Linq;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

시퀀스를 필터링, 변환, 그룹화, 조인 및 집계합니다.

대표 형식 `Enumerable`.

## 사용 시점

임계값을 넘는 값을 `Where`로 걸러 `Order`로 정렬하고, 호출자가 그 시점의 결과를 배열로 받아야 하면 `ToArray`를 호출합니다.

## 엔진에서 사용 가능 여부

- .csx에서 자동으로 가져옴 `using System.Linq;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.Immutable.dll`, `System.Linq.AsyncEnumerable.dll`, `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Linq.Expressions.dll`, `System.Linq.Parallel.dll`, `System.Linq.Queryable.dll`, `System.Linq.dll`

## 짧은 예제 · .cs

```csharp
using System.Linq;

System.Console.WriteLine(typeof(Enumerable).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Linq;
using System;

int[] hits = [22, 80, 41];
int[] healthy = hits.Where(hp => hp >= 40).Order().ToArray();
Console.WriteLine(string.Join(", ", healthy));
```

## 관련 항목

- [Microsoft Learn · System.Linq](https://learn.microsoft.com/dotnet/api/system.linq?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
