# C# 네임스페이스 3

<a name="entry-csharp-using-zlibnative"></a>

[Українська](CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [Русский](RU-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [English](EN-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Deutsch](DE-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Français](FR-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Italiano](IT-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [Español](ES-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [繁體中文](ZH-TW-CSharp-Namespace-Reference-02#entry-csharp-using-zlibnative) · [日本語](JA-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative) · [한국어](KO-CSharp-Namespace-Reference-03#entry-csharp-using-zlibnative)

<a name="entry-csharp-using-zlibnative-using-zlibnative"></a>
## `using ZLibNative;`

[C# 네임스페이스](KO-CSharp-Using-Index)

<a name="entry-csharp-using-zlibnative-용도"></a>
### 용도

엔진의 네이티브 통합 코드에서 쓰는 zlib 압축을 래핑합니다.

대표 형식 `ZLIBStream`.

<a name="entry-csharp-using-zlibnative-사용-시점"></a>
### 사용 시점

클라이언트가 로드하는 네이티브 압축 래퍼를 진단하려면 `ZLIBStream`을 정의하는 어셈블리를 확인합니다.

<a name="entry-csharp-using-zlibnative-엔진에서-사용-가능-여부"></a>
### 엔진에서 사용 가능 여부

- 명시적 지시문 `using ZLibNative;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

<a name="entry-csharp-using-zlibnative-짧은-예제--cs"></a>
### 짧은 예제 · .cs

```csharp
using ZLibNative;

System.Console.WriteLine(typeof(ZLIBStream).Name);
```

<a name="entry-csharp-using-zlibnative-실용-예제--cs"></a>
### 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using ZLibNative;
using System;

Console.WriteLine(typeof(ZLIBStream).Assembly.GetName().Name);
```

<a name="entry-csharp-using-zlibnative-관련-항목"></a>
### 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)


