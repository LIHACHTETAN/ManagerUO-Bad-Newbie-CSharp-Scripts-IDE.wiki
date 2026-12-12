[Українська](CSharp-Using-ZLibNative) · [Русский](RU-CSharp-Using-ZLibNative) · [English](EN-CSharp-Using-ZLibNative) · [Deutsch](DE-CSharp-Using-ZLibNative) · [Français](FR-CSharp-Using-ZLibNative) · [Italiano](IT-CSharp-Using-ZLibNative) · [Español](ES-CSharp-Using-ZLibNative) · [繁體中文](ZH-TW-CSharp-Using-ZLibNative) · [日本語](JA-CSharp-Using-ZLibNative) · [한국어](KO-CSharp-Using-ZLibNative)

# `using ZLibNative;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

엔진의 네이티브 통합 코드에서 쓰는 zlib 압축을 래핑합니다.

대표 형식 `ZLIBStream`.

## 사용 시점

클라이언트가 로드하는 네이티브 압축 래퍼를 진단하려면 `ZLIBStream`을 정의하는 어셈블리를 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ZLibNative;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

## 짧은 예제 · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
