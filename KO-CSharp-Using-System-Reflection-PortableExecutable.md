[Українська](CSharp-Using-System-Reflection-PortableExecutable) · [Русский](RU-CSharp-Using-System-Reflection-PortableExecutable) · [English](EN-CSharp-Using-System-Reflection-PortableExecutable) · [Deutsch](DE-CSharp-Using-System-Reflection-PortableExecutable) · [Français](FR-CSharp-Using-System-Reflection-PortableExecutable) · [Italiano](IT-CSharp-Using-System-Reflection-PortableExecutable) · [Español](ES-CSharp-Using-System-Reflection-PortableExecutable) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-PortableExecutable) · [日本語](JA-CSharp-Using-System-Reflection-PortableExecutable) · [한국어](KO-CSharp-Using-System-Reflection-PortableExecutable)

# `using System.Reflection.PortableExecutable;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

실행 파일과 DLL에서 PE 및 CLR 헤더를 검사합니다.

대표 형식 `PEReader`.

## 사용 시점

디스크의 DLL에서 메타데이터 테이블을 검사하기 전에 `PEReader.HasMetadata`로 .NET 메타데이터가 있는지 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Reflection.PortableExecutable;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Reflection.Metadata.dll`

## 짧은 예제 · .cs

```csharp
using System.Reflection.PortableExecutable;

System.Console.WriteLine(typeof(PEReader).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Reflection.PortableExecutable;
using System;

using var file = System.IO.File.OpenRead(typeof(object).Assembly.Location);
using var pe = new PEReader(file);
Console.WriteLine(pe.HasMetadata);
```

## 관련 항목

- [Microsoft Learn · System.Reflection.PortableExecutable](https://learn.microsoft.com/dotnet/api/system.reflection.portableexecutable?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
