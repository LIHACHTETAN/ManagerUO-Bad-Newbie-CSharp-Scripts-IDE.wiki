[Українська](CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Русский](RU-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [English](EN-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Deutsch](DE-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Français](FR-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Italiano](IT-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [Español](ES-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [日本語](JA-CSharp-Using-System-Runtime-Serialization-Formatters-Binary) · [한국어](KO-CSharp-Using-System-Runtime-Serialization-Formatters-Binary)

# `using System.Runtime.Serialization.Formatters.Binary;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

마이그레이션 작업에 참고할 사용 중단된 BinaryFormatter API를 표시합니다.

대표 형식 `BinaryFormatter`.

## 사용 시점

기존 형식을 마이그레이션할 때 `BinaryFormatter` 참조를 찾아 명시적 스키마가 있는 지원 형식으로 교체를 계획합니다.

.NET 10에서 BinaryFormatter의 기본 직렬화 메서드는 PlatformNotSupportedException을 throw합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Runtime.Serialization.Formatters.Binary;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Runtime.Serialization.Formatters.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Runtime.Serialization.Formatters.dll`

## 짧은 예제 · .cs

```csharp
using System.Runtime.Serialization.Formatters.Binary;

#pragma warning disable SYSLIB0011
System.Console.WriteLine(typeof(BinaryFormatter).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Runtime.Serialization.Formatters.Binary;
using System;

#pragma warning disable SYSLIB0011
Console.WriteLine(typeof(BinaryFormatter).Name);
#pragma warning restore SYSLIB0011
```

## 관련 항목

- [Microsoft Learn · BinaryFormatter](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
