[Українська](CSharp-Using-System-Reflection-Metadata) · [Русский](RU-CSharp-Using-System-Reflection-Metadata) · [English](EN-CSharp-Using-System-Reflection-Metadata) · [Deutsch](DE-CSharp-Using-System-Reflection-Metadata) · [Français](FR-CSharp-Using-System-Reflection-Metadata) · [Italiano](IT-CSharp-Using-System-Reflection-Metadata) · [Español](ES-CSharp-Using-System-Reflection-Metadata) · [繁體中文](ZH-TW-CSharp-Using-System-Reflection-Metadata) · [日本語](JA-CSharp-Using-System-Reflection-Metadata) · [한국어](KO-CSharp-Using-System-Reflection-Metadata)

# `using System.Reflection.Metadata;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

대상 어셈블리를 실행하지 않고 관리 메타데이터를 읽거나 구성합니다.

대표 형식 `BlobBuilder`.

## 사용 시점

어셈블리 도구에서 메타데이터 Blob의 정확한 바이트열을 만들려면 `BlobBuilder`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Reflection.Metadata;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`, `System.Reflection.Metadata.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`

## 짧은 예제 · .cs

```csharp
using System.Reflection.Metadata;

System.Console.WriteLine(typeof(BlobBuilder).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Reflection.Metadata;
using System;

var blob = new BlobBuilder();
blob.WriteByte(42);
Console.WriteLine(blob.Count);
```

## 관련 항목

- [Microsoft Learn · System.Reflection.Metadata](https://learn.microsoft.com/dotnet/api/system.reflection.metadata?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
