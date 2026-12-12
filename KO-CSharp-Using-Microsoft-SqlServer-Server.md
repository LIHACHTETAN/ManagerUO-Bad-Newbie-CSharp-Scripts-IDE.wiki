[Українська](CSharp-Using-Microsoft-SqlServer-Server) · [Русский](RU-CSharp-Using-Microsoft-SqlServer-Server) · [English](EN-CSharp-Using-Microsoft-SqlServer-Server) · [Deutsch](DE-CSharp-Using-Microsoft-SqlServer-Server) · [Français](FR-CSharp-Using-Microsoft-SqlServer-Server) · [Italiano](IT-CSharp-Using-Microsoft-SqlServer-Server) · [Español](ES-CSharp-Using-Microsoft-SqlServer-Server) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-SqlServer-Server) · [日本語](JA-CSharp-Using-Microsoft-SqlServer-Server) · [한국어](KO-CSharp-Using-Microsoft-SqlServer-Server)

# `using Microsoft.SqlServer.Server;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

기존 SQL Server 레코드, 메타데이터, 사용자 정의 형식을 다루는 보조 형식입니다.

대표 형식 `SqlMetaData`.

## 사용 시점

기존 System.Data.SqlClient 프로젝트에서 테이블 값 매개 변수의 스키마를 나타낼 때 사용합니다. 공급자 패키지를 확인합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using Microsoft.SqlServer.Server;`
- 어셈블리 `System.Data.SqlClient.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.SqlClient.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using Microsoft.SqlServer.Server;

System.Console.WriteLine(typeof(SqlMetaData).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.SqlServer.Server;

var column = new SqlMetaData("Quantity", System.Data.SqlDbType.Int);
Console.WriteLine(column.Name);
```

## 관련 항목

- [Microsoft Learn · Microsoft.SqlServer.Server](https://learn.microsoft.com/dotnet/api/microsoft.sqlserver.server?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.sqlserver.server?view=dotnet-plat-ext-10.0`
