[Українська](CSharp-Using-System-Runtime-InteropServices-Java) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-Java) · [English](EN-CSharp-Using-System-Runtime-InteropServices-Java) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-Java) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-Java) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-Java) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-Java) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-Java) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-Java) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-Java)

# `using System.Runtime.InteropServices.Java;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Java 런타임과의 경계를 넘는 CLR 인프라를 제공합니다.

대표 형식 `JavaMarshal`.

## 사용 시점

브리지를 제공하는 런타임에서 .NET과 Java 사이에 값을 넘기는 어댑터에는 `JavaMarshal`을 참고합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Runtime.InteropServices.Java;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`

## 짧은 예제 · .cs

```csharp
using System.Runtime.InteropServices.Java;

System.Console.WriteLine(typeof(JavaMarshal).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Runtime.InteropServices.Java;
using System;

Console.WriteLine(typeof(JavaMarshal).Assembly.GetName().Name);
```

## 관련 항목

- [Microsoft Learn · System.Runtime.InteropServices.Java](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.java?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
