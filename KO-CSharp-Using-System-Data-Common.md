[Українська](CSharp-Using-System-Data-Common) · [Русский](RU-CSharp-Using-System-Data-Common) · [English](EN-CSharp-Using-System-Data-Common) · [Deutsch](DE-CSharp-Using-System-Data-Common) · [Français](FR-CSharp-Using-System-Data-Common) · [Italiano](IT-CSharp-Using-System-Data-Common) · [Español](ES-CSharp-Using-System-Data-Common) · [繁體中文](ZH-TW-CSharp-Using-System-Data-Common) · [日本語](JA-CSharp-Using-System-Data-Common) · [한국어](KO-CSharp-Using-System-Data-Common)

# `using System.Data.Common;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

공급자에 독립적인 ADO.NET 기본 클래스와 도우미입니다.

대표 형식 `DbConnectionStringBuilder`.

## 사용 시점

빌더를 사용해 이름이 지정된 연결 옵션을 구성합니다. 예제는 설정만 다룹니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Data.Common;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Data.Common.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.Common.dll`, `System.Security.Permissions.dll`

## 짧은 예제 · .cs

```csharp
using System.Data.Common;

System.Console.WriteLine(typeof(DbConnectionStringBuilder).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Data.Common;

var options = new DbConnectionStringBuilder { ["Application Name"] = "Loot report" };
Console.WriteLine(options.ConnectionString);
```

## 관련 항목

- [Microsoft Learn · System.Data.Common](https://learn.microsoft.com/dotnet/api/system.data.common?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.data.common?view=net-10.0`
