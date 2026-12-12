[Українська](CSharp-Using-System-Data) · [Русский](RU-CSharp-Using-System-Data) · [English](EN-CSharp-Using-System-Data) · [Deutsch](DE-CSharp-Using-System-Data) · [Français](FR-CSharp-Using-System-Data) · [Italiano](IT-CSharp-Using-System-Data) · [Español](ES-CSharp-Using-System-Data) · [繁體中文](ZH-TW-CSharp-Using-System-Data) · [日本語](JA-CSharp-Using-System-Data) · [한국어](KO-CSharp-Using-System-Data)

# `using System.Data;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

메모리 내 관계형 테이블, 데이터 집합 및 데이터 관련 열거형입니다.

대표 형식 `DataTable`.

## 사용 시점

도구에서 보고서나 내보내기를 준비할 때 표 형식 결과를 수집합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Data;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Data.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.Common.dll`, `System.Data.SqlClient.dll`

## 짧은 예제 · .cs

```csharp
using System.Data;

System.Console.WriteLine(typeof(DataTable).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data;

using var table = new DataTable("Loot");
table.Columns.Add("Quantity", typeof(int));
table.Rows.Add(42);
Console.WriteLine(table.Rows.Count);
```

## 관련 항목

- [Microsoft Learn · System.Data](https://learn.microsoft.com/dotnet/api/system.data?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data?view=net-10.0`
