[Українська](CSharp-Using-System-Runtime-Intrinsics) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics) · [English](EN-CSharp-Using-System-Runtime-Intrinsics) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics)

# `using System.Runtime.Intrinsics;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

데이터 병렬 연산을 위한 고정 너비 벡터 값을 만듭니다.

대표 형식 `Vector128`.

## 사용 시점

자주 실행되는 루프에서 같은 너비의 요소를 함께 처리하는 효과가 측정되면 `Vector128`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Runtime.Intrinsics;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`

## 짧은 예제 · .cs

```csharp
using System.Runtime.Intrinsics;

System.Console.WriteLine(typeof(Vector128).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Runtime.Intrinsics;
using System;

var vector = Vector128.Create(4);
Console.WriteLine(vector.GetElement(0));
```

## 관련 항목

- [Microsoft Learn · System.Runtime.Intrinsics](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
