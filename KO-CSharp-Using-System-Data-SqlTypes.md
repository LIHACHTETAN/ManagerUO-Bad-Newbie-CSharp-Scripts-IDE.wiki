[Українська](CSharp-Using-System-Data-SqlTypes) · [Русский](RU-CSharp-Using-System-Data-SqlTypes) · [English](EN-CSharp-Using-System-Data-SqlTypes) · [Deutsch](DE-CSharp-Using-System-Data-SqlTypes) · [Français](FR-CSharp-Using-System-Data-SqlTypes) · [Italiano](IT-CSharp-Using-System-Data-SqlTypes) · [Español](ES-CSharp-Using-System-Data-SqlTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Data-SqlTypes) · [日本語](JA-CSharp-Using-System-Data-SqlTypes) · [한국어](KO-CSharp-Using-System-Data-SqlTypes)

# `using System.Data.SqlTypes;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

null을 허용하는 정수와 소수 등 SQL 호환 스칼라 형식입니다.

대표 형식 `SqlInt32`.

## 사용 시점

데이터베이스 결과를 처리할 때 SQL NULL과 숫자 0을 구분합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Data.SqlTypes;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Data.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## 짧은 예제 · .cs

```csharp
using System.Data.SqlTypes;

System.Console.WriteLine(typeof(SqlInt32).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data.SqlTypes;

SqlInt32 quantity = SqlInt32.Null;
Console.WriteLine(quantity.IsNull ? "Missing" : quantity.Value.ToString());
```

## 관련 항목

- [Microsoft Learn · System.Data.SqlTypes](https://learn.microsoft.com/dotnet/api/system.data.sqltypes?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes?view=net-10.0`
